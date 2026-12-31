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
