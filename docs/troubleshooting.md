# SSH에서 개인 키를 읽지 못한 문제

2026-12-26 · macOS · OpenSSH 10.6p1

EC2 접속 전에 Mac에서 일회용 키로 파일 권한 오류를 재현했다. 실제 서버의 키와 네트워크는 사용하지 않았다.

## 1. 증상

개인 키를 읽어 공개 키를 출력하는 명령이 실패했다. 화면에는 다음 오류가 나왔다.

```text
Permissions 0644 for 'practice.pem' are too open.
Load key "practice.pem": bad permissions
```

## 2. 가설

다른 사용자도 개인 키 파일을 읽을 수 있어서 OpenSSH가 사용을 거부한 것으로 보았다.

## 3. 검증

임시 폴더에서 만든 연습용 키의 권한을 확인했다. 공개 키 내용은 화면에 출력하지 않았다.

```bash
ls -l practice.pem
ssh-keygen -y -f practice.pem > /dev/null
echo $?
```

권한은 `-rw-r--r--`(644)였고 종료 코드는 `255`였다. 이 명령은 서버에 연결하지 않으므로 보안 그룹을 바꿀 이유가 없었다.

## 4. 조치

파일 소유자만 읽을 수 있도록 바꿨다.

```bash
chmod 400 practice.pem
```

## 5. 결과

같은 파일이 `-r--------`(400)으로 바뀌었다. 다시 검사하니 오류 없이 종료 코드 `0`이 나왔다. 확인 후 임시 키를 삭제했다.

## 6. 재발 방지

실제 키도 다운로드 직후 `chmod 400`을 적용한다. 개인 키는 저장소 밖에 보관하고, SSH 접속이 안 되더라도 22번 포트를 전체에 열지 않는다.

[AWS의 개인 키 권한 오류 안내](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)
