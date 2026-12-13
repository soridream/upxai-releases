# UP×AI 개인정보 처리방침

시행일: 2026년 12월 13일 (시범 단계 초안, 유료 판매 전 확정본으로 바꿉니다)

판매자: 업프리(개인). 문의는 앱의 '의견 보내기' 또는 플레이 스토어에 적힌 연락처 이메일로 받습니다.

## 한눈에

- UP×AI는 사용자가 **자기 PC에 설치한 UP×AI**로 자기 폰의 통화기록·문자 등을 옮겨 업무 목록으로 정리하는 프로그램입니다.
- 통화·문자·연락처·녹음 같은 업무 자료는 **사용자 본인의 PC에만** 저장됩니다. 판매자는 이 내용을 받지도, 읽지도 못합니다.
- 폰 앱은 **통화를 녹음하지 않습니다.** 문자를 보내거나 전화를 걸지도 않습니다.

## 폰 앱이 읽는 자료와 쓰임

| 자료 | 쓰임 | 어디로 가나 |
| --- | --- | --- |
| 문자(SMS·MMS) | PC 업무 목록에 문자를 보여 주기 | 짝을 맞춘 내 PC로만 |
| 통화기록(번호·시각·통화 길이) | PC 업무 목록에 통화를 보여 주기 | 짝을 맞춘 내 PC로만 |
| 연락처(이름·번호) | 번호 대신 이름으로 보여 주기 | 짝을 맞춘 내 PC로만 |
| 통화 녹음 파일 | 갤럭시가 이미 저장한 녹음을, 사용자가 켠 경우에만 PC로 옮겨 받아쓰기·요약 | 짝을 맞춘 내 PC로만 |
| 기기 표시값(무작위 번호) | 어느 폰과 짝을 맞췄는지 구분 | 짝을 맞춘 내 PC로만 |

- 사용자가 '보내지 않을 사람'으로 고른 상대의 통화·문자·녹음·연락처는 폰에서부터 보내지 않습니다.
- 권한을 주지 않으면 그 자료만 빠지고 나머지 기능은 계속 씁니다.

## 전송과 보안

- 폰과 PC 사이 자료는 두 겹으로 암호화됩니다(바깥 통로 AES-256-GCM-SIV, 안쪽 XChaCha20).
- 같은 와이파이에서는 PC로 바로 갑니다. 밖에 있을 때는 연결을 잇기 위해 중계(Supabase, 서울 지역)를 거칠 수 있습니다. 중계는 **암호문만** 넘겨주며 내용을 읽거나 저장하지 않습니다.

## AI 처리

받아쓰기·요약 같은 AI 요청은 사용자 PC에서 **사용자 본인의 Anthropic 계정**으로 바로 갑니다. 판매자를 거치지 않습니다.

## 판매자가 받는 정보

| 정보 | 언제 | 보관 |
| --- | --- | --- |
| 의견·버그 신고(사용자가 보내기 전에 확인한 글, 가린 화면 캡처, 가린 진단 자료) | 사용자가 '의견 보내기'를 누를 때 | 처리 뒤 90일이 지나면 자동 삭제 |
| 설치 식별값(무작위 번호), 앱 버전, 설치 방식, 직군 | 처음 등록할 때 | 해지 뒤 90일이 지나면 자동 삭제 |
| 익명 운영 통계(연결 횟수 등, 내용·번호 없음) | 사용자가 첫 설정에서 켠 경우만 | 90일이 지나면 자동 삭제 |
| 라이선스와 연락용 이메일 | 유료 이용을 시작할 때 | 해지 뒤 90일이 지나면 연락처 자동 삭제(법이 정한 거래 기록은 그 기간만큼) |

진단 자료에는 내용·전화번호·키가 들어가지 않도록 앱이 가린 뒤, 사용자가 미리 보고 보냅니다. 위 정보는 Supabase(서울 지역)에 보관합니다. 광고나 분석 도구는 쓰지 않고, 누구에게도 팔거나 넘기지 않습니다.

## 지우기

- 업무 자료: PC의 UP×AI 화면에서 지우거나 프로그램을 지우면 사라집니다. 폰 앱을 지우면 폰에 남은 전송 대기 자료도 지워집니다.
- 판매자가 받은 정보: '의견 보내기'나 연락처 이메일로 요청하면 지웁니다.

## 아동

UP×AI는 업무용이며 만 14세 미만을 대상으로 하지 않습니다.

## 바뀔 때

바뀌면 이 페이지와 앱에서 알립니다.

---

## English summary

UP×AI syncs the user's own SMS, call log, contacts and (only if the user turns it on) existing Galaxy call-recording files from their phone to the UP×AI server on **the user's own PC**. The app does not record calls, send SMS or place calls. This data is end-to-end encrypted and stored only on the user's PC; the developer cannot read it. When away from home Wi-Fi, encrypted data may pass through a relay (Supabase, Seoul) that forwards ciphertext only and stores nothing. AI requests go from the user's PC directly to the user's own Anthropic account. The developer only receives feedback the user chooses to send (redacted), a random install ID, app version, optional anonymous usage counts, and a license email for paid users; these are auto-deleted 90 days after they are no longer needed. No ads, no analytics SDKs, no sale or sharing of data. Contact: the email on the Google Play listing.
