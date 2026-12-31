# 오류 및 조치 기록

실제로 발생했거나 직접 확인한 문제만 기록했습니다.

## 1. Systems Manager AMI 파라미터 조회 권한 부족

- 단계: 최신 Amazon Linux AMI를 SSM public parameter로 조회
- 관찰: AWS에서 ssm:GetParameter 권한 부족으로 요청이 거부됐습니다. 원문 전체는 기록하지 않았습니다.
- 조치: EC2 describe-images로 서울 리전의 공개 Amazon Linux 2023 AMI를 확인해 사용했습니다.
- 사용한 AMI: ami-0cf9372f49658108b
- 결과: 인스턴스 생성과 웹 서버 응답 확인에 성공했습니다.

## 2. SSH 첫 연결이 부팅 중 종료됨

- 단계: EC2 첫 SSH 접속
- 관찰: 최초 연결에서 SSH 호스트 키 확인이 나왔고, 확인 후 첫 연결이 종료됐습니다. 인스턴스가 부팅 중인 상태였습니다.
- 조치: EC2 상태 검사를 기다린 뒤 같은 키로 다시 접속했습니다.
- 결과: 성공했고 다음을 확인했습니다.

~~~text
ip-172-31-51-152.ap-northeast-2.compute.internal
ec2-user
2026-12-31T08:35:24+00:00
~~~

## 3. IAM 초기 암호 CSV를 복사해 로그인하는 데 실패

- 단계: 새 IAM 실습 사용자 콘솔 로그인
- 관찰: 다운로드한 CSV의 임시 암호를 복사해 입력했지만 인증되지 않았습니다. 암호 문자열은 이 문서에 기록하지 않습니다.
- 조치: 루트 계정으로 IAM 사용자 암호를 재설정한 뒤 실습 사용자로 로그인했습니다.
- 결과: mission3-1-user로 AWS 콘솔과 CloudShell을 사용할 수 있었습니다.

## 4. Gemini API 첫 호출 실패 후 재시도

- 단계: AWS CloudShell에서 Gemini API 호출
- 관찰: 첫 숨김 입력 전달이 잘못되어 HTTP 401이 발생했습니다. 입력 길이를 확인하고 키를 다시 숨김 입력으로 넣었습니다. 이후 `gemini-3.8-flash`는 HTTP 503(일시적 혼잡), `gemini-3.7-flash`는 20초 시간 초과를 반환했습니다. `gemini-2.5-flash`는 새 사용자에게 제공되지 않는 모델이라는 HTTP 404를 반환했습니다.
- 조치: 오류 안내에 나온 `gemini-3.5-flash-lite`를 사용하고, 공식 `generateContent` 경로로 일반 테스트 문장을 한 번 호출했습니다.
- 결과: HTTP 200. 응답은 “Hello from the cloud! System test initialized successfully.”였습니다. 호출 후 `unset GEMINI_API_KEY`를 실행했고, 키 원문은 저장소에 기록하지 않았습니다.

## 5. 자원 삭제 후 조회 결과

- 인스턴스는 describe-instances에서 terminated였습니다.
- 루트 볼륨 조회는 InvalidVolume.NotFound였습니다. 인스턴스 종료 시 삭제 설정이 true였고, 볼륨이 남지 않았음을 확인했습니다.
- 키 페어 목록은 []였습니다.
- 보안 그룹 조회는 InvalidGroup.NotFound였습니다.
- CloudShell 개인 키 검사 결과는 LOCAL_KEY_REMOVED였습니다.

## 6. Gemini 오류 비교와 원인 구분

| 응답 | 원인 구분 | 조치와 결과 |
|---|---|---|
| 401 `API key not valid` | 첫 숨김 입력 붙여넣기가 잘못 전달됨. 키 원문 대신 입력 길이만 확인했습니다. | `read -rsp`로 다시 입력하고 길이 53을 확인했습니다. 이후 요청은 인증 오류 대신 모델 상태 응답을 받았습니다. |
| 503 `currently experiencing high demand` | 응답 본문에서 `gemini-3.8-flash`의 높은 수요를 명시했습니다. | 다른 모델을 시도했습니다. |
| curl 28, 20초 동안 응답 0바이트 | `gemini-3.7-flash` 요청 시간 초과. 원격 모델 혼잡인지 연결 문제인지는 확정하지 않았습니다. | 다른 요청 경로를 사용했습니다. |
| 404 `gemini-2.5-flash` unavailable to new users | 모델이 신규 사용자에게 더 이상 제공되지 않는다고 응답 본문에 명시됐습니다. | 안내된 `gemini-3.5-flash-lite`로 바꿔 `generateContent` 호출에 성공했습니다. |
| 200 `gemini-3.5-flash-lite` | 키 인증과 모델 요청 성공 | 응답 텍스트와 총 토큰 21을 확인했습니다. |

## 7. 유출 경로와 개인 키 분실 영향

- Gemini API 키는 공개 Git 커밋, 소스 코드나 `.env`, 셸 명령 기록, `echo`/디버그 출력, 화면 캡처 또는 채팅에 포함되면 노출될 수 있습니다. 다른 사람이 키를 복사하면 해당 프로젝트의 API 요청에 사용할 수 있습니다. 이 실습에서는 `read -rsp` 숨김 입력, `$GEMINI_API_KEY` 환경 변수, 값 미출력, 호출 후 `unset`을 사용했고 GitHub에는 원문을 저장하지 않았습니다. 노출이 의심되면 AI Studio에서 해당 키를 삭제하고 교체합니다.
- `.pem` 개인 키를 잃으면 그 키로 SSH 인증할 수 없습니다. AWS는 원본 개인 키를 다시 내려주지 않습니다. 미리 준비한 Systems Manager/EC2 Instance Connect 같은 별도 인증 경로가 없다면 새 공개 키를 인스턴스에 설치하는 복구 절차 또는 인스턴스 재구성이 필요합니다. 현재 실습 인스턴스는 종료되어 접속 대상이 없습니다.
