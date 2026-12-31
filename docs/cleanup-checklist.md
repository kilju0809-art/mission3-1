# AWS 자원·비용 정리 체크리스트

리전: ap-northeast-2 (서울)
확인일: 2026-12-31
EC2 인스턴스: i-0382daa7be11a3220

## 종료한 자원

| 자원 | 식별자 | 종료·삭제 확인 |
|---|---|---|
| EC2 | i-0382daa7be11a3220 | describe-instances 결과 State=terminated |
| 루트 EBS | vol-00f6418f197f34212 | DeleteOnTermination=true였고 종료 후 InvalidVolume.NotFound |
| 키 페어 | mission3-1-key / key-02663434654496440 | 삭제 명령 Return=true, 이후 목록 [] |
| 보안 그룹 | mission3-1-web / sg-09effab506019cae1 | 연결 ENI 조회 [] 후 삭제 Return=true, 이후 InvalidGroup.NotFound |
| CloudShell 개인 키 | /home/cloudshell-user/.ssh/mission3-1-key.pem | 삭제 후 검사 결과 LOCAL_KEY_REMOVED |
| Elastic IP | 별도 할당하지 않음 | 인스턴스에 자동 할당된 임시 공인 IP만 사용 |

## 확인한 실제 결과

EC2 종료 시각은 CloudTrail 기준 2026-12-31T09:06:23+00:00이며, 이벤트 사용자는 mission3-1-user입니다.

~~~console
aws ec2 describe-instances --region ap-northeast-2 --instance-ids i-0382daa7be11a3220 --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name}' --output json
~~~

~~~json
[
  {
    "Id": "i-0382daa7be11a3220",
    "State": "terminated"
  }
]
~~~

EBS 조회는 InvalidVolume.NotFound, 키 페어 조회는 [], 보안 그룹 조회는 InvalidGroup.NotFound를 반환했습니다. 이는 해당 자원이 더 이상 조회되지 않는 상태입니다. CloudShell 개인 키 파일도 존재하지 않음을 확인했습니다.

## CloudTrail

| 이벤트 | 시각 (UTC) | 사용자 |
|---|---|---|
| RunInstances | 2026-12-31T08:26:11+00:00 | mission3-1-user |
| TerminateInstances | 2026-12-31T09:06:23+00:00 | mission3-1-user |

## 비용 확인

AWS 계정 가입 과정에서 Free 플랜을 선택했습니다. 실습에는 t3.micro 인스턴스와 8 GiB gp3 볼륨을 사용했습니다. AWS Free Tier 문서에서 이 유형의 무료 사용 자격을 확인했지만, AWS Billing 화면의 실제 월 사용량·크레딧 잔액·청구 금액은 조회하지 않았습니다. 따라서 이 문서에는 확정 청구 금액을 적지 않습니다.

공식 참고:
- [AWS Free Tier](https://aws.amazon.com/free/)
- [EC2 Free Tier 사용 안내](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)
- [EC2 요금](https://aws.amazon.com/ec2/pricing/)
- [EBS 요금](https://aws.amazon.com/ebs/pricing/)
- [VPC 공인 IPv4 요금](https://aws.amazon.com/vpc/pricing/)

AI API 키는 발급하지 않았고 GEMINI_API_KEY도 만들지 않았으므로 API 키 해제 대상은 없습니다.
