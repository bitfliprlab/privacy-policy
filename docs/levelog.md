# 개인정보처리방침 (레벨로그)

**시행일:** 2026-11-30  
**앱 이름:** 레벨로그: 갑상선 약 알림·검사 기록 (Levelog)  
**개발자(운영자):** FliprLab

FliprLab(이하 "개발자")은 레벨로그(이하 "앱") 이용자의 개인정보를 중요하게 생각하며, 관련 법령과 Google Play 정책을 지킵니다.

**요약:** 회원 가입·로그인과 서버가 없습니다. 복약·검사 기록은 이용자의 휴대폰에 저장되며 개발자는 이를 받거나 볼 수 없습니다. 분석·광고·크래시 수집 도구를 쓰지 않고, 앱에는 인터넷 권한이 없습니다.

## 1. 기기에 저장하는 정보

아래 정보는 이용자가 직접 입력한 것이며, 이용자의 기기에만 저장합니다. 개발자에게 전송하지 않습니다.

- 약 이름·성분·함량, 처방(용량·요일·시작일), 복용 시각과 알림 설정
- 복용 기록(복용·건너뜀, 시각, 메모)
- 검사 결과(항목·수치·단위·기준범위·검사기관), 담당의가 안내한 목표 범위, 진료 일정, 약 사이 간격 규칙
- 이용자가 적은 진단(예: 갑상선암·갑상선기능저하증)과 치료 이력(수술·방사성요오드 치료의 날짜와 종류) — 선택 입력
- 앱 설정(알림 옵션, 앱 잠금 여부 등)

이 정보에는 건강에 관한 정보가 포함될 수 있습니다. 이름·연락처·위치·기기 식별자는 수집하지 않습니다. 진료용 PDF에 이름을 넣는 칸은 선택이며, 입력한 이름은 그 PDF에만 들어가고 앱에 저장되지 않습니다.

## 2. 백업과 내보내기

**Android 백업(자동):** 휴대폰의 Google 백업이 켜져 있으면, 앱을 다시 설치하거나 휴대폰을 바꿀 때 기록을 되살릴 수 있도록 Android가 기록 데이터베이스와 앱 설정을 이용자 본인의 Google 계정에 백업합니다. 앱은 이 백업을 **화면 잠금(PIN·패턴·비밀번호)으로 종단간 암호화될 때만** 허용하며, 암호화할 수 없으면 백업하지 않습니다. 개발자와 Google은 백업 내용을 볼 수 없습니다. Android 8.x에서는 사용하지 않습니다. 휴대폰의 [설정 > Google > 백업]에서 끄거나 삭제할 수 있습니다(제조사에 따라 메뉴 이름이 다를 수 있음). 새 휴대폰으로 직접 옮기는 기기 간 전송도 같은 범위로 지원합니다.

**백업 파일·CSV·PDF(직접):** 앱의 [백업·복원]과 [데이터 내보내기]로 만든 파일은 이용자가 고른 곳(기기 저장소, Google 드라이브 등 파일 앱, 메일·메신저 등 공유 대상)에만 저장·전송됩니다. 앱이 직접 올리거나 보내지 않습니다. 백업 파일은 암호로 보호(AES-256-GCM)할 수 있으며, 암호는 저장하지 않으므로 잊으면 복원할 수 없습니다. 만든 파일의 보관과 삭제는 이용자가 관리합니다.

## 3. 개발자가 받는 정보

앱을 통해 개발자가 받는 정보는 없습니다. 다만 이용자가 앱의 [설정 > 정보 > 문의·오류 신고]로 직접 메일 등을 보내면, 개발자는 이용자가 보낸 내용과 보낸 주소를 받습니다. 앱이 미리 채우는 내용은 앱 버전, 기기 모델과 Android 버전, 알림·정확한 알람 허용 여부뿐이며 복약·검사 기록은 포함하지 않습니다. 받은 문의는 답변에만 쓰며 처리 완료 후 1년 이내에 삭제합니다.

## 4. 제3자 제공과 처리 위탁

개발자는 기록을 받지 않으므로 제3자에게 제공하거나 처리를 위탁하지 않습니다. 2항의 Android 백업은 이용자의 휴대폰과 Google 계정 사이에서 Android가 수행하며, 종단간 암호화되어 Google도 내용을 볼 수 없습니다.

## 5. 앱 권한

- 알림: 복약·진료 일정 알림에 사용합니다.
- 알람 및 리마인더(정확한 알람): 정해진 시각에 정확히 알리는 데 사용합니다.
- 부팅 완료 수신: 휴대폰을 다시 켠 뒤 알림을 복구하는 데 사용합니다.
- 진동: 알림 진동에 사용합니다.
- 생체 인증: 선택 기능인 앱 잠금에 사용합니다. 지문·얼굴 정보는 Android가 처리하며 앱은 인증 성공 여부만 받습니다.
- 네트워크 상태 확인·깨우기 유지: 매일 알림을 다시 맞추는 Android 작업 도구(WorkManager)가 기본으로 선언하는 권한이며, 앱은 네트워크를 사용하지 않습니다.

## 6. 보관과 파기

- 기기 안의 기록은 앱에서 지우거나 앱을 삭제하면 기기에서 삭제됩니다.
- Android 백업은 Google 계정의 백업 설정에서 삭제할 수 있으며, 사용하지 않는 기기의 백업은 Google 정책에 따라 일정 기간 후 삭제됩니다.
- 이용자가 만든 백업 파일·CSV·PDF는 이용자가 직접 삭제합니다.
- 문의 메일은 처리 완료 후 1년 이내에 삭제합니다.

## 7. 안전성 확보 조치

기록은 Android의 앱 전용 저장소에 보관되어 다른 앱이 읽을 수 없습니다. 앱 잠금, 최근 앱 화면 가리기·화면 캡처 차단, 백업 파일 암호화, 알림에 약 이름 숨기기 기능을 제공합니다.

## 8. 아동의 개인정보

앱은 만 14세 이상을 대상으로 하며, 처음 실행할 때 이를 확인합니다. 개발자는 아동의 개인정보를 알고서 수집하지 않습니다.

## 9. 이용자의 권리

모든 기록은 앱에서 직접 열람·수정·삭제할 수 있고, [데이터 내보내기]로 CSV·PDF 사본을 받을 수 있습니다. 개발자는 기록을 갖고 있지 않으므로 별도 열람·삭제 요청 절차가 필요하지 않습니다. 개인정보 침해 신고·상담은 개인정보침해신고센터(privacy.kisa.or.kr, 국번 없이 118)에 할 수 있습니다.

## 10. 의료기기가 아님

앱은 복약 일정과 검사 결과를 스스로 기록하기 위한 도구이며 의료기기가 아닙니다. 질병의 진단·치료·예방에 사용할 수 없으며, 약의 용량 변경은 담당 의료진과 상의하세요.

## 11. 방침의 변경

법령이나 앱의 기능이 바뀌면 이 방침을 고칠 수 있으며, 고친 내용은 이 페이지에 게시합니다. 정보를 처리하는 방식이 크게 바뀌는 경우(예: 기기 밖으로 새로운 전송이 생기는 경우) 앱 안에서 먼저 알리고 동의를 받습니다.

## 12. 문의처

- 이메일: bitflipr.lab@gmail.com
- 개발자: FliprLab

---

# Privacy Policy (Levelog)

**Effective date:** November 30, 2026  
**App:** Levelog (레벨로그: 갑상선 약 알림·검사 기록)  
**Developer:** FliprLab

**Summary:** No sign-up, sign-in or server. Your medication and lab records are stored on your phone, and the developer never receives or sees them. No analytics, ads or crash-reporting tools; the app has no internet permission.

## 1. Data stored on your device

Only what you enter: medications and prescriptions (dose, days, start date), reminder times, dose records (taken or skipped, time, notes), lab results (test, value, unit, reference range, lab), targets your care team gave you, appointments, interval rules between medications, optional diagnoses (e.g. thyroid cancer, hypothyroidism) and treatment history (dates and types of surgery or radioiodine therapy), and app settings. This may include health information. It is stored on your device only and never sent to the developer. No name, contact details, location or device identifiers are collected. The optional name on a clinic PDF goes into that PDF only.

## 2. Backups and exports

**Android backup:** if your phone's Google backup is on, Android backs up the records database and app settings to your own Google account so a reinstall or a new phone gets them back. The app allows this only when it is end-to-end encrypted with your screen lock (PIN, pattern or password); otherwise nothing is backed up. Neither the developer nor Google can read it. Not used on Android 8.x. You can turn it off or delete it in your phone's Settings > Google > Backup. Direct phone-to-phone transfer is also supported.

**Files you create:** backup files, CSV and PDF go only where you choose (device storage, a files app such as Google Drive, or an app you share to). The app never uploads or sends them itself. Backup files can be password-protected (AES-256-GCM); the password is never stored, so a forgotten password cannot be recovered. You manage and delete these files.

## 3. Data the developer receives

None through the app. If you choose to send a message from Settings > About > Contact, the developer receives what you send and your address. The app pre-fills only the app version, device model, Android version and notification permission status, never your records. Messages are used only to reply and are deleted within one year after the matter is closed.

## 4. Sharing

The developer holds no records, so nothing is shared with or processed by third parties. Android backup runs between your phone and your Google account, end-to-end encrypted.

## 5. Permissions

Notifications and alarms & reminders (on-time reminders), boot completed (restore reminders after a restart), vibrate, and biometrics for the optional app lock (Android handles fingerprints and faces; the app only learns success or failure). Network state and wake lock are declared by Android's WorkManager, which re-plans reminders daily; the app does not use the network.

## 6. Retention

Records on the device are deleted when you delete them or uninstall the app. Android backups can be deleted in your Google account's backup settings and expire under Google's policy when a device stops being used. You delete the files you create. Contact messages are deleted within one year after the matter is closed.

## 7. Security

Records are kept in the app's private storage, which other apps cannot read. The app offers an app lock, hiding the app in recent apps and blocking screenshots, password-protected backup files, and notifications without medication names.

## 8. Children

The app is meant for users aged 14 and over and confirms this on first launch. The developer does not knowingly collect personal data from children.

## 9. Your rights

You can view, edit, delete and export (CSV, PDF) all records in the app. The developer holds no records, so no separate request process is needed.

## 10. Not a medical device

Levelog is a self-tracking tool, not a medical device. It must not be used to diagnose, treat or prevent disease. Talk to your doctor before changing your dose.

## 11. Changes and contact

This policy may change with the law or the app's features; changes are posted on this page. If the way data is handled changes materially (for example, a new transfer off the device), the app will tell you and ask for consent first.

- Email: bitflipr.lab@gmail.com
- Developer: FliprLab
