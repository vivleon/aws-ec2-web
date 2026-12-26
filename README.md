# 내 웹사이트를 AWS에 올리기

서울 리전의 EC2에 Nginx를 설치하고 [17줄짜리 웹페이지](index.html)를 올렸다. 외부 브라우저에서 **Hello, Cloud!**를 확인한 뒤 서버를 종료하고 실습 자원을 삭제했다.

[구성도](docs/architecture.png) · [접속 증빙](docs/http-check.png) · [문제 해결 기록](docs/troubleshooting.md) · [정리 체크리스트](docs/cleanup-checklist.md)

## 외부 접속 확인 · 방식 A

2026년 12월 26일 오후 4시 50분(한국 시간)에 GitHub Actions의 Firefox에서 `http://54.117.126.91/`을 열었다. **이 주소는 검증 당시의 기록이다.** 서버 종료 후 IP를 반환했으므로 아래 화면으로 결과를 확인할 수 있다.

![외부 Firefox에서 열린 Hello, Cloud! 페이지](docs/external-access.png)

| 확인한 내용 | 결과 |
| --- | --- |
| 외부에서 웹페이지 요청 | `HTTP/1.1 200 OK` |
| EC2에서 Nginx 상태 확인 | `active` |
| EC2에서 자기 자신에게 요청 | `http://localhost/` → 200 |
| EC2에서 인터넷으로 요청 | `https://example.com/` → 200 |

아래 화면의 위쪽은 외부에서 받은 응답이다. 아래쪽은 EC2가 직접 검사하고 `checks.txt`에 저장한 결과다. 화면의 07:52 UTC는 한국 시간 16:52다.

![당시 IP, HTTP 응답과 EC2 내부 검사 결과](docs/http-check.png)

[브라우저 실행 기록](https://github.com/vivleon/aws-ec2-web/actions/runs/51917829752) · [HTTP 검사 기록](https://github.com/vivleon/aws-ec2-web/actions/runs/51918037621)

## 요청은 어떻게 서버까지 갈까?

![인터넷 게이트웨이를 통해 웹 요청이 EC2까지 도착하는 과정](docs/architecture.png)

1. **VPC**는 AWS 안에서 따로 만든 네트워크다. 그 안에 서버가 사용할 주소 범위인 **서브넷**을 만들었다.
2. **인터넷 게이트웨이**는 VPC를 인터넷에 연결한다. **라우팅 테이블**에는 인터넷으로 나가는 경로를 등록했다.
3. 방문자가 EC2의 퍼블릭 IP로 요청하면 게이트웨이가 서버의 사설 IP로 연결한다. **보안 그룹**이 80번 포트 접속을 허용하면 Nginx가 `index.html`을 보낸다.

| 설정 | 실습에 사용한 값 |
| --- | --- |
| VPC / 퍼블릭 서브넷 | `10.0.0.0/16` / `10.0.1.0/24` · 서울 `ap-northeast-2c` |
| 서브넷의 기본 경로 | `0.0.0.0/0` → Internet Gateway |
| EC2 한 대 | Ubuntu Server 24.04 LTS · `t3.micro` · EBS gp3 8 GiB · 퍼블릭 IPv4 자동 할당 |
| 보안 그룹 인바운드 | HTTP 80은 전체 IPv4(`0.0.0.0/0`), SSH 22는 내 공인 IP 한 개(`/32`)만 허용 |

**IAM**은 AWS에서 누가 어떤 작업을 할 수 있는지 정한다. 실습 사용자에게 [제한 정책](docs/iam-policy.json) 하나만 연결했다. 서버 사양과 리전을 제한하고, 실습용 자원에는 `Project=aws-ec2-web` 태그를 붙였다. 관리자 권한과 액세스 키는 부여하지 않았다.

## 배포 방법

EC2를 처음 켤 때 자동으로 실행되는 **사용자 데이터**에 설치와 검사 명령을 넣었다. Nginx가 읽는 폴더는 `/var/www/html`이다. 실습을 깜빡하고 켜 두는 일을 막기 위해 종료 동작을 `Terminate`로 정하고 35분 후 종료를 예약했다. 실제로는 검증 직후 직접 종료했다.

<details>
<summary>실제로 실행한 명령 보기</summary>

```bash
#!/bin/bash
shutdown -P +35
set -e
apt-get -o Acquire::Retries=3 update
apt-get -y install nginx
cd /var/www/html
curl -fsS --retry 3 https://raw.githubusercontent.com/vivleon/aws-ec2-web/1db679f2368af0db906eb271f824aa2b9f2c8b9b/index.html -o index.html
systemctl enable --now nginx
{
  echo "Nginx: $(systemctl is-active nginx)"
  echo "SSH: $(systemctl is-active ssh.socket)"
  curl -sS -o /dev/null -w 'GET http://localhost/  %{http_code}\n' http://localhost/
  curl -sS -o /dev/null -w 'GET https://example.com/  %{http_code}\n' https://example.com/
} > checks.txt
```

</details>

### SSH 확인 범위

서버가 SSH 접속을 기다리는 상태(`ssh.socket` 활성)와 키 페어 지문 일치를 확인했다. 작업 환경에서 22번 포트로 연결할 때 `Operation not permitted`가 발생해 **실제 SSH 로그인은 확인하지 못했다.** 위 화면의 `SSH: active`는 서버 상태를 뜻한다.

다시 실습할 때는 새 키를 안전하게 저장하고 새 서버의 IP로 접속한다.

```bash
chmod 400 codyssey-web-key.pem
ssh -i codyssey-web-key.pem ubuntu@새_퍼블릭_IP
```

### 계정과 비용

프리 티어 기간이 끝나 유료 플랜에서 짧게 실행했다. 루트 세션은 전용 IAM 사용자와 정책을 만들고 권한을 조정한 뒤 삭제하는 데 사용했다. VPC 및 EC2 구성과 삭제는 전용 IAM 사용자로 진행했다. [정리 기록](docs/cleanup-checklist.md)에 자원별 확인 시각을 남겼다.
