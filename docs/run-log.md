# 클라우드 인스턴스 및 AI API 실행 기록

작성일: 2026-12-31 (KST). CloudTrail의 시각은 UTC로 기록했습니다.

## 1. 실습 환경

| 항목 | 실제 확인 결과 |
|---|---|
| AWS 계정 요금 플랜 | 가입 화면에서 Free 플랜 선택 |
| 리전 | ap-northeast-2 (서울) |
| 인스턴스 | t3.micro, Amazon Linux 2023 |
| AMI | ami-0cf9372f49658108b |
| 루트 디스크 | 8 GiB, gp3, 종료 시 삭제 설정 true |
| 실습 IAM 사용자 | mission3-1-user |
| 키 페어 | mission3-1-key |
| 웹 서버 | nginx |
| 최종 상태 | EC2 terminated, EBS 삭제, 키 페어·보안 그룹 삭제 |

AWS는 Free 플랜과 EC2 무료 사용 자격을 설명하지만, 이 기록에서는 Billing 화면의 실제 잔액이나 청구 금액을 조회하지 않았습니다. 따라서 실제 청구액을 단정하지 않습니다. 현재 플랜·사용량은 [AWS Free Tier](https://aws.amazon.com/free/) 및 Billing 화면에서 확인할 수 있습니다. EC2와 EBS 자격은 [EC2 Free Tier 안내](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)와 [EBS 요금](https://aws.amazon.com/ebs/pricing/)을 참고했습니다.

## 2. IAM 사용자와 리전 확인

CloudShell에서 실행:

~~~console
aws sts get-caller-identity
~~~

확인한 ARN은 arn:aws:iam::[공개 저장소에서 가림]:user/mission3-1-user였습니다. 계정 번호와 UserId는 공개 저장소에 노출하지 않도록 가렸습니다. 콘솔 리전은 ap-northeast-2였습니다.

실습 IAM 사용자에게 연결된 정책은 AmazonEC2FullAccess, AWSCloudShellFullAccess, AWSCloudTrail_ReadOnlyAccess, IAMUserChangePassword였습니다.

## 3. 인스턴스와 웹 서버

CloudTrail 생성 이벤트:

~~~json
[
  {
    "Time": "2026-12-31T08:26:11+00:00",
    "User": "mission3-1-user",
    "Event": "RunInstances"
  }
]
~~~

| 자원 | 실제 값 |
|---|---|
| 인스턴스 ID | i-0382daa7be11a3220 |
| 생성 시각 | 2026-12-31 08:26:11 UTC / 17:26:11 KST |
| AMI | ami-0cf9372f49658108b (Amazon Linux 2023) |
| 유형 | t3.micro |
| 루트 EBS | vol-00f6418f197f34212, 8 GiB gp3 |
| 키 페어 | mission3-1-key (AWS 키 페어 ID: key-02663434654496440) |
| 보안 그룹 | mission3-1-web (sg-09effab506019cae1) |
| HTTP 인바운드 | TCP 80, 0.0.0.0/0 |
| SSH 인바운드 | TCP 22, CloudShell 송신 공인 IP의 /32 |
| 최초 공인 IPv4 | 3.36.43.62 |
| 재시작 후 공인 IPv4 | 15.165.40.11 |

키 페어 개인 키는 CloudShell의 /home/cloudshell-user/.ssh/mission3-1-key.pem에 보관했습니다. 개인 키 내용은 출력하거나 저장소에 넣지 않았으며, 자원 정리 때 파일을 삭제했습니다.

CloudShell에서 웹 페이지 응답을 확인한 실제 결과:

~~~console
curl -i --max-time 10 http://3.36.43.62/
HTTP/1.1 200 OK
Server: nginx/1.30.8
Date: Thu, 31 Dec 2026 08:27:39 GMT
Content-Type: text/html
Content-Length: 33
Last-Modified: Thu, 31 Dec 2026 08:26:54 GMT
Connection: keep-alive
ETag: "6b3611ce-21"
Accept-Ranges: bytes

mission3-1 web server is running
~~~

SSH 접속 후 확인한 실제 출력:

~~~console
ip-172-31-51-152.ap-northeast-2.compute.internal
ec2-user
2026-12-31T08:35:24+00:00
~~~

첫 IP로 접속한 뒤 중지·시작을 수행했습니다. 재시작 후 새 공인 IP 15.165.40.11로 HTTP 200을 다시 확인했고 SSH 접속도 다시 확인했습니다. 재시작 후 HTTP 응답 전체 헤더 원문은 별도로 보존하지 않았습니다.

## 4. 중지·시작 비교

CloudTrail에서 확인한 이벤트 시각:

| 이벤트 | UTC | KST |
|---|---|---|
| StopInstances | 2026-12-31T08:36:36+00:00 | 2026-12-31 17:36:36 |
| StartInstances | 2026-12-31T08:37:23+00:00 | 2026-12-31 17:37:23 |

| 항목 | 중지 전 | 다시 시작한 뒤 |
|---|---|---|
| 인스턴스 ID | i-0382daa7be11a3220 | i-0382daa7be11a3220 |
| 루트 EBS | vol-00f6418f197f34212 | 같은 볼륨으로 유지 |
| 키 페어·보안 그룹 | 연결됨 | 계속 연결됨 |
| 공인 IPv4 | 3.36.43.62 | 15.165.40.11로 변경 |
| 웹 서버 | HTTP 200 | HTTP 200 재확인 |

중지 상태에서도 EBS와 보안 그룹은 남아 있었습니다. 완전한 비용 정리를 위해 마지막에 인스턴스를 종료하고 연결 디스크와 실습용 네트워크·키 자원을 삭제했습니다.

## 5. Gemini API 단계

AWS CloudShell에서 Gemini API를 실제 호출했습니다. 키 값은 `read -rsp`로 숨김 입력했고, 요청에는 환경 변수 `$GEMINI_API_KEY`를 사용했습니다. 개인 정보가 없는 짧은 테스트 문장을 보냈습니다.

~~~console
curl -sS --max-time 20 \
  'https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent' \
  -H 'Content-Type: application/json' \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -X POST \
  -d '{"contents":[{"parts":[{"text":"Write one short generic greeting for a cloud test."}]}]}'
HTTP_STATUS:200
응답: Hello from the cloud! System test initialized successfully.
모델: gemini-3.5-flash-lite
총 토큰: 21
~~~

호출 후 CloudShell에서 `unset GEMINI_API_KEY`를 실행해 환경 변수가 없는 것을 확인했습니다. API 키 원문은 로그나 저장소에 남기지 않았습니다. 모델 `gemini-2.5-flash`는 새 사용자에게 더 이상 제공되지 않는다는 오류를 반환했고, 안내에 따라 `gemini-3.5-flash-lite`로 다시 호출해 HTTP 200을 확인했습니다. 참고: [Gemini API 시작하기](https://ai.google.dev/gemini-api/docs/get-started).

## 6. 종료 및 확인

종료 명령:

~~~console
aws ec2 terminate-instances --region ap-northeast-2 --instance-ids i-0382daa7be11a3220
~~~

명령 응답에서 CurrentState가 shutting-down, PreviousState가 running으로 확인됐습니다. waiter 완료 후 조회 결과:

~~~json
[
  {
    "Id": "i-0382daa7be11a3220",
    "State": "terminated"
  }
]
~~~

루트 볼륨 자동 삭제 설정은 true였고, 종료 후 describe-volumes는 InvalidVolume.NotFound를 반환했습니다. 키 페어 삭제 응답은 Return=true, 키 페어 ID key-02663434654496440이었습니다. 보안 그룹 삭제 응답은 Return=true, 그룹 ID sg-09effab506019cae1이었습니다. 개인 키 파일 확인 결과는 LOCAL_KEY_REMOVED였습니다.

CloudTrail 종료 이벤트:

~~~json
[
  {
    "Time": "2026-12-31T09:06:23+00:00",
    "User": "mission3-1-user",
    "Event": "TerminateInstances"
  }
]
~~~

## 7. 보안 기록

- API 키와 AWS 암호를 저장소에 넣지 않았습니다.
- SSH 개인 키 파일은 CloudShell에만 있었으며 삭제했습니다.
- AWS 계정 번호와 UserId는 공개 저장소에서 가렸습니다.
- 과제 상태를 정확하게 보이기 위해 완료하지 않은 AI API 호출을 완료로 표시하지 않았습니다.
