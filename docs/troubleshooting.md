# EC2를 시작할 수 없었던 이유

2026년 12월 26일, 서울 리전의 실습용 IAM 계정으로 확인했다.

## 1. 증상

Ubuntu 24.04를 선택하고 인스턴스 시작을 눌렀다. 화면에 `Instance launch failed`가 나왔고 시작 로그에서 `Launch initiation`이 실패했다.

## 2. 가설

오류가 인스턴스를 만들기 전에 발생했다. Nginx나 80번 포트보다 서버 생성 권한을 먼저 확인하기로 했다.

## 3. 검증

AWS 오류 메시지에서 다음 두 부분을 확인했다. 계정 번호와 사용자 정보는 생략했다.

```text
ec2:RunInstances on resource: arn:aws:ec2:ap-northeast-2::image/ami-02b1f54355f068a87
because no identity-based policy allows the ec2:RunInstances action.
```

기존 정책은 이미지 소유자 조건을 사용했다. 요청한 이미지에 대한 허용이 적용되지 않았다는 점은 확인했지만, 소유자 조건이 일치하지 않은 세부 이유는 오류에 나오지 않았다.

## 4. 조치

AWS 시작 화면에서 선택한 Ubuntu 이미지의 ID를 다시 확인했다. 정책에서 소유자 조건을 빼고 위 이미지 한 개만 명시했다. 서울 리전, 실습 태그, 인스턴스 사양 제한은 그대로 유지했다.

## 5. 결과

같은 사양으로 다시 실행하자 인스턴스 한 대가 `Running` 상태가 됐다. 외부에서 웹페이지를 요청했을 때 `HTTP/1.1 200 OK`와 `Hello, Cloud!`를 확인했다.

## 6. 재발 방지

Ubuntu 버전이 같아도 리전이나 이미지 업데이트에 따라 AMI ID가 달라질 수 있다. 다음 실습에서는 시작 화면의 ID와 [정책](iam-policy.json)의 `UseCanonicalImage` 항목을 먼저 비교한다.

## VPC 조회 오류도 확인했다

VPC 생성은 성공했지만 상세 화면에서 `ec2:DescribeDhcpOptions` 권한이 없다는 문구가 나왔다. 서울 리전에 이 조회 권한을 추가하고 새로고침하자 VPC 상태가 `Available`로 표시됐고 DHCP 옵션을 볼 수 있었다.

VPC를 삭제할 때도 콘솔에서 연결된 자원을 확인하는 중에 오류가 났다. 메시지에는 `ec2:DescribeEgressOnlyInternetGateways`가 표시됐다. IPv6 전용 게이트웨이를 만들지 않았어도 콘솔은 연결 여부를 조회했다. 정리할 때 필요한 네트워크 조회 권한을 서울 리전에 한정해 추가한 뒤 다시 시도했다. VPC가 삭제됐고 목록에서도 사라졌다.
