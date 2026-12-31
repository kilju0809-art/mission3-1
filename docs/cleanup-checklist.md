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

## 추적 범위와 누락 여부

이 확인은 이번 실습에서 직접 만든 EC2·키 페어·보안 그룹과 EC2 시작에 동반된 루트 EBS·기본 ENI·임시 공인 IPv4를 대상으로 합니다. 동일 인스턴스 ID를 `RunInstances → StopInstances → StartInstances → TerminateInstances` CloudTrail 이벤트에서 연결했습니다. 루트 EBS는 `DeleteOnTermination=true`와 종료 후 `InvalidVolume.NotFound`, 키 페어는 목록 `[]`, 보안 그룹은 `InvalidGroup.NotFound`, CloudShell 개인 키는 `LOCAL_KEY_REMOVED`로 각각 대조했습니다. 별도 EBS·스냅샷·Elastic IP·로드밸런서는 이 실습에 생성하지 않았습니다. 계정 전체의 다른 작업이나 Billing 내역을 전수 조사한 것은 아닙니다.

## CloudTrail

| 이벤트 | 시각 (UTC) | 사용자 |
|---|---|---|
| RunInstances | 2026-12-31T08:26:11+00:00 | mission3-1-user |
| TerminateInstances | 2026-12-31T09:06:23+00:00 | mission3-1-user |

## 비용 확인

가입 화면에서는 Free 플랜을 선택했지만 Billing의 실제 무료 자격·크레딧·청구 금액은 확인하지 않았습니다. 아래는 요금이 계산되기 시작하고 끝나는 시점이며, 확정 청구액은 아닙니다.

| 자원 | 과금 시작 | 과금 종료·중지 | 이번 실습 시간·확인 |
|---|---|---|---|
| EC2 컴퓨팅 | 인스턴스가 `running`이 될 때. Linux On-Demand는 초 단위, 실행 구간별 최소 60초 기준이 적용될 수 있습니다. | `stopped` 또는 `terminated`에서 컴퓨팅 과금이 멈춥니다. 다시 시작하면 새 실행 구간입니다. | RunInstances 08:26:11→StopInstances 08:36:36 UTC, StartInstances 08:37:23→TerminateInstances 09:06:23 UTC. CloudTrail 이벤트 시각 기준 근사 구간입니다. |
| 루트 EBS gp3 8 GiB | 볼륨을 provision한 동안 저장 크기 기준으로 계산되며 EC2가 중지돼도 유지됩니다. | 볼륨을 삭제하거나 인스턴스 종료 시 `DeleteOnTermination=true`로 삭제되면 종료됩니다. | 시작 때 자동 생성, 종료 후 `InvalidVolume.NotFound` 확인. |
| 자동 공인 IPv4 | 할당된 주소 사용 시간으로 측정됩니다. 계정 무료 자격은 별도 확인해야 합니다. | 이 구성의 임시 주소는 중지 때 해제되고 Start 뒤 새 주소로 바뀌었습니다. 종료 뒤 유지되는 IP는 없습니다. | `3.36.43.62` → 중지/시작 → `15.165.40.11`; Elastic IP는 만들지 않았습니다. |
| 보안 그룹·키 페어 | 이 구성에서는 그룹/키 페어 자체에 EC2 시간당 컴퓨팅 요금은 없습니다. | 실습 자원을 삭제해 불필요한 연결을 없앴습니다. | 삭제 결과는 종료 표에 기록했습니다. |
| 인터넷 데이터 전송 | 송신량·대상에 따라 별도 과금될 수 있습니다. | 전송이 끝나면 사용량 증가도 끝납니다. | 실제 전송량·Billing 금액은 조회하지 않았습니다. |

EC2 실행 요금은 실행 중인 초(최소 60초) 기준입니다. EBS 저장 요금은 provisioned 용량이 해제될 때까지 이어집니다. 공인 IPv4는 시간 단위로 측정됩니다. 무료 사용 자격이나 크레딧 적용 여부와 실제 청구액은 Billing 화면에서 확인해야 합니다.

공식 참고:
- [AWS Free Tier](https://aws.amazon.com/free/)
- [EC2 Free Tier 사용 안내](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)
- [EC2 On-Demand 과금 기준](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)
- [EC2 요금](https://aws.amazon.com/ec2/pricing/on-demand/)
- [EBS 요금](https://aws.amazon.com/ebs/pricing/)
- [VPC 공인 IPv4 요금](https://aws.amazon.com/vpc/pricing/)

Gemini 키는 AWS 자원이 아니라 Google AI Studio의 자격 증명입니다. CloudShell의 `GEMINI_API_KEY` 환경 변수는 호출 뒤 `unset`으로 제거했습니다. 키 값은 GitHub 저장소에 없으며 AI Studio에서 유지·삭제하는 일은 AWS 자원 정리와 별도입니다.
