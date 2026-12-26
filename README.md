# 내 웹사이트를 AWS에 올리기

목표는 브라우저에서 EC2의 퍼블릭 IP를 열었을 때 **Hello, Cloud!**가 보이게 하는 것이다. Nginx가 [index.html](index.html) 한 파일을 전송한다.

## 외부 접속 확인 — 방식 A

| 항목 | 기록 |
| --- | --- |
| 검증 방법 | EC2 밖의 브라우저에서 `http://<퍼블릭 IPv4>/` 열기 |
| 실제 접속 URL과 시각 | 아직 배포 전 |
| 주소창과 페이지가 함께 나온 화면 | 아직 촬영 전 |
| 리소스 정리 | [체크리스트](docs/cleanup-checklist.md)에서 확인 |

## 요청이 도착하는 과정

![웹 브라우저와 관리용 컴퓨터에서 서울 리전 EC2까지의 통신 경로](docs/architecture.png)

VPC는 내 전용 네트워크이고, 서브넷은 그 안에서 서버에 쓸 주소 범위다. 서브넷의 라우팅 테이블에 인터넷 게이트웨이로 가는 길을 만든다. 외부에서는 EC2의 퍼블릭 IP로 접속한다. 게이트웨이가 이 주소와 서버의 사설 IP를 연결한다.

**보안 그룹**은 누가 어떤 포트에 접속할 수 있는지 정한다. **IAM**은 로그인한 사람이 AWS에서 어떤 작업을 할 수 있는지 정한다.

## 서울 리전에서 만들기

먼저 계정의 [프리 티어 잔여 한도](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)와 [퍼블릭 IPv4 비용](https://aws.amazon.com/vpc/pricing/)을 확인한다. 무료 범위가 확인된 경우에만 생성한다.

1. 루트가 아닌 관리 담당자가 실습용 IAM 사용자에 [권한 정책 초안](docs/iam-policy.json)을 적용한다. 실습은 이 사용자로만 한다. 관리자 권한은 주지 않는다. 정책은 서울 리전의 EC2·네트워크 작업으로 범위를 좁히며 다른 프로젝트의 자원을 실수로 삭제할 위험을 줄인다.
2. 리전을 서울(`ap-northeast-2`)로 정한다. 아래 자원은 **생성할 때** 모두 `Project=aws-ec2-web` 태그를 붙인다. EC2의 태그 대상에는 인스턴스와 볼륨을 모두 선택한다.
3. VPC만 만들기에서 `10.0.0.0/16`을 입력한다. 그 안에 서브넷 `10.0.1.0/24` 하나를 만든다.
4. Internet Gateway를 만들고 VPC에 연결한다. 새 Route Table에 `0.0.0.0/0 → Internet Gateway` 경로를 추가하고 서브넷을 연결한다.
5. 같은 VPC에 보안 그룹을 만든다. 아래 두 인바운드 규칙만 추가하고, 웹 패키지 설치에 필요한 아웃바운드는 기본 허용을 유지한다.
6. 키 페어 `cloud-key`를 만들고 `cloud-key.pem`은 Mac의 다운로드 폴더에 보관한다. 저장소에는 올리지 않는다.
7. 위 서브넷에 EC2 한 대를 시작한다. Ubuntu Server 24.04 LTS(64비트 x86), `t3.micro`, gp3 8 GiB, 종료 시 볼륨 삭제, 퍼블릭 IPv4 자동 할당을 선택한다. 앞에서 만든 보안 그룹과 키를 지정한다.

| 용도 | 포트 | 허용할 출발지 |
| --- | --- | --- |
| 웹페이지 보기 | TCP 80 | 모든 IPv4 주소 `0.0.0.0/0` |
| 서버 관리 | TCP 22 | 내 공인 IP 하나 `/32` |

## 파일 올리기

Mac 터미널에서 이 저장소 폴더를 연다. 첫 줄의 따옴표 안을 EC2의 실제 퍼블릭 IPv4로 바꾼다.

```bash
IP="퍼블릭_IP"
KEY="$HOME/Downloads/cloud-key.pem"
chmod 400 "$KEY"
scp -i "$KEY" index.html "ubuntu@$IP":
ssh -i "$KEY" "ubuntu@$IP"
```

SSH로 접속한 다음 EC2에서 실행한다.

```bash
curl -I https://example.com
sudo apt update
sudo apt install -y nginx
sudo cp index.html /var/www/html/index.html
sudo systemctl enable --now nginx
systemctl is-active nginx
curl -i http://localhost/
```

첫 명령은 인터넷으로 나갈 수 있는지 확인한다. 마지막 두 명령에서 `active`, `200 OK`와 `Hello, Cloud!`를 확인한다.

Mac 브라우저에서 위 IP를 **http://** 뒤에 넣고 연다. 주소창과 본문이 보이는 화면을 `docs/external-access.png`로 저장해 위 표에 연결한다. 검증 후에는 [정리 순서](docs/cleanup-checklist.md)를 따른다.

[SSH 개인 키 권한 오류와 해결 과정](docs/troubleshooting.md)
