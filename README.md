# mission3-1 — 클라우드 작업 공간과 AI 연결

AWS 서울 리전(ap-northeast-2)에서 EC2 웹 서버를 실행하고, 재시작 동작과 자원 정리를 확인한 실습 기록입니다.

## 현재 진행 상태

- EC2 웹 서버 실행, HTTP 200 응답, 중지·시작 비교, CloudTrail 생성·종료 이벤트 확인을 마쳤습니다.
- EC2, 연결된 EBS, 실습용 보안 그룹과 키 페어를 정리했습니다. CloudShell에 보관했던 개인 키 파일도 삭제했습니다.
- AWS CloudShell에서 Gemini API 호출을 완료했습니다. `gemini-3.5-flash-lite`가 HTTP 200으로 응답했고, 실제 호출 기록은 [실행 기록](docs/run-log.md)에 있습니다.
- API 키 값은 저장소에 넣지 않았고, 호출 후 CloudShell의 환경 변수도 지웠습니다. 프롬프트에는 개인 정보를 넣지 않았습니다.

## 산출물

- [실제 실행 기록](docs/run-log.md)
- [비용·자원 정리 기록](docs/cleanup-checklist.md)
- [오류 및 조치 기록](docs/troubleshooting.md)

문서에는 확인한 실제 출력과 결과를 기록했습니다. 계정 식별자는 공개 저장소에 올리지 않도록 가렸고, 비밀번호·API 키·개인 키 내용은 포함하지 않았습니다.
