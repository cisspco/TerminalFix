# TerminalFix Snapshot — 2026-12-19 UTC

## 수집 상태
- 페치 성공: [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) (재확인, 변동 없음), [Google Threat Intelligence 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) (TerminalFix 관련 게시물 없음 확인)
- 페치 차단: 없음 (이번 실행은 추가 페치를 시도하지 않음, 두 건 모두 성공)
- seed: 0 (전량 이전 실행에서 검증 완료) / 신규 검증: 0 / 미검증: 0

## 캠페인 개요
변동 없음. 가짜 Cloudflare Turnstile CAPTCHA가 클립보드에 PowerShell 명령을 심고, 이를 Windows Terminal/PowerShell에 붙여넣도록 유도하는 ClickFix 계열 캠페인. ZIP 다운로드 → DLL 사이드로딩(`LockScreenContentServer.exe` + `dui70.dll`) → PNG 스테가노그래피 2차 페이로드 → 지속성(Run 키 + 예약 작업) → 내부 정찰 → 비동기 명령 루프 → `gitnow[.]dev`로의 TLS/WebSocket 역방향 터널로 이어짐. 이번 실행에서 Microsoft 원본 블로그를 재확인했고, 발행일 2026-08-28 그대로이며 정정/업데이트 공지는 없다. 공격 체인·3개 공격자 인프라 도메인·1개 손상된 사이트·11개 해시 모두 변동 없이 재확인됨. 권한 상승·보안 통제 변조·탈취·랜섬웨어 배포는 계속 미관찰로 명시됨. `gitnow[.]dev` 싱크홀/테이크다운 관련 언급도 없음. WebSearch 5개 쿼리(2026-12월 전용 검색 포함)를 수행했으나 신규 TerminalFix 전용 보도는 발견되지 않았다. "2026-12-12" 날짜 배너가 붙은 cybersecuritynews.com 페이지들이 재차 검색에 노출되었으나, 본문은 기존 일반 ClickFix/가짜 CAPTCHA/스테가노그래피 기사들이며 신규 TerminalFix 보도로 보지 않는다.

## 공격 체인
1. 가짜 CAPTCHA 유도 — 손상된 정상 사이트(`linked-log[.]com`)에 가짜 Cloudflare Turnstile 화면이 뜨고, 체크박스 클릭 시 악성 PowerShell 명령이 클립보드에 복사됨 (T1204.004)
2. 초기 페이로드 실행 — 클립보드 명령이 ZIP(`verify_pkg.zip`)을 다운로드해 `C:\ProgramData\<16-hex>\`에 압축 해제 후 `1.bat` 실행
3. DLL 사이드로딩 — 정상 서명된 `LockScreenContentServer.exe`가 같은 디렉터리의 악성 `dui70.dll`을 로드 (정상 위치는 `C:\Windows\SystemApps`)
4. 스테가노그래피 페이로드 — 3개 PNG 이미지의 RGBA 픽셀 데이터에서 후속 실행 파일/DLL을 재조립 후 원본 PNG 삭제
5. 지속성 — HKCU Run 키 및 약 60분 주기 예약 작업(`LockScreenContentServer_MuODG5yBM`)이 `LockScreenContentServer.exe`를 재실행; 페이로드 폴더는 숨김+시스템 속성(`attrib +h +s`)
6. 내부 정찰 — `nltest`, `net group "domain admins" /domain`, ADSI 질의(도메인 트러스트, Domain Admins, AD 사용자/컴퓨터), 내부 서버 핑 스윕, 영어/스페인어/독일어 로캘의 `systeminfo`
7. 비동기 명령 실행 — PowerShell 파일감시 루프가 텍스트 파일의 명령을 `Invoke-Expression`으로 실행하고 결과를 다른 파일에 기록
8. 역방향 터널 — 내장형 Python 3.14.5 런타임의 `pythonw.exe`가 `client.py`(`--server`, `--uuid`, `cert.pem`)를 실행, TLS/WebSocket(`/tunnel` 경로)으로 `gitnow[.]dev:443`에 연결하여 내부 IPv4/IPv6/호스트명으로 임의 TCP 중계. 인증서 검증 비활성화, User-Agent 로테이션, 스트림 다중화, 원격 종료 지원.

## 공격자 인프라 (차단 대상) (3)
- gitnow[.]dev — 역방향 터널 C2, TCP/443 — verified
- bestsocialmedianewspapper[.]com — 스테가노그래피 페이로드 전달(PNG RGBA 임베딩) — verified
- offlineupdater[.]com — 페이로드 전달 failover — verified

## 손상된 정상 사이트 (차단 금지, 모니터링만) (1)
- linked-log[.]com — 가짜 Cloudflare Turnstile CAPTCHA 호스팅, 피해자 사이트 — verified

## 파일 해시 (11)
### SHA-256
- 18c2090e8a0ae0568af9b87e59eaf8270f23d2909600ed9db91a9444fd8b278f — 초기 ZIP (verify_pkg.zip) — verified
- b8d107800403b9197e5b7609ceacd8e4cac1b0f9a1d156e6dacd6c3f7794b36a — 역방향 터널 client.py — verified
- ba77feed86bcda49308746421bdc684a432dd5d68c363975b2a3c6831bda3f07 — 악성 dui70.dll — verified
- 026478003fe354134c03acf6890e7d3b153ba08a836eca42350db48f213872ab — 악성 dui70.dll — verified
- 032b529fac61e550f5dc9489686f519b82d64625fa05a8d9ecf8ba8be9b2ad22 — 악성 dui70.dll — verified
- df8221a933b38284ebdcb8bffc2df62123c9f5b5f421dd0b070e13e668b3eabf — 악성 dui70.dll — verified
- eb1b4be34d05b394fb74efdeb95faecd1d1963be6ecc1b9db2b4757b491f01f0 — 악성 dui70.dll — verified
- 5d43abf5c36ea203176d3300ff14af27b4be81810ad2679b3a62b255e3d6e1c8 — 악성 dui70.dll — verified
- 9a7b4dcd51d9251c177d323d6aaecdfc86674f69bc1af048dc872926d22aaa24 — 악성 dui70.dll — verified
- 342df92235c9dec81203b837addaa38bb85b64b4a48fe71b5303ca86d991991e — 악성 dui70.dll — verified
- ededeacf30e493dd632d477fe770ba419aa2848f685ea049381a0a8d2cc3e84d — 악성 dui70.dll — verified

## 호스트 IOC · 행위
전날 대비 신규 항목 없음. 상세는 `host-iocs.md` 참조 — ProgramData 16진수 스테이징 폴더, `1.bat`, `LockScreenContentServer.exe`/`dui70.dll` 사이드로딩, HKCU Run 키 및 예약 작업(`LockScreenContentServer_MuODG5yBM`), 숨김+시스템 속성, `client.py` 역방향 터널(`/tunnel`, 인증서 검증 비활성화, UA 로테이션, 스트림 다중화, 원격 종료), 영어/스페인어/독일어 다국어 정찰 스크립트 모두 이번 실행에서 재확인됨.

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(seed→검증): 없음 (전량 이전 실행에서 이미 검증 완료)
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음

## 인접 캠페인 (참고)
- Sophos가 추적하는 활동군 STAC4924("Lorem Ipsum Loader", GOLD VICTOR 클러스터)이 TerminalFix와 전술적으로 연관될 수 있다는 2차 보도 (STAC4924는 2026-03부터 활동, 암호화/랜섬웨어는 관찰되지 않았다고 Sophos 명시) — 이번 검색에서도 재확인(스니펫)
- SOC Prime이 독일 매체/BSI 권고를 인용해 제기한 "Vice Spider" 연관성 주장 — Berlin/BSI/Rhysida 서사의 연장선, 여전히 미검증 (Microsoft 원문에는 언급 없음)
- Dark Reading이 전하는 명명 회의론(Proofpoint Tommy Madjar: Windows Terminal 기반 ClickFix는 2024년부터 존재)
- 가짜 Cloudflare Turnstile 클론 + Nuitka 로더 + Python 인포스틸러를 사용하는 별개의 ClickFix 변종(SecurityWeek/SlashNext 보도, TerminalFix와 무관)
- PNG RGBA 레드 채널에 셸코드/전체 실행 파일을 숨기는 별개의 ClickFix 스테가노그래피 웨이브(Huntress 보도, LummaC2/Rhadamanthys 전달, 2025-11, TerminalFix와는 다른 캠페인)
- Menlo Security가 보고한 서버사이드 폴리모픽 ClickFix 웨이브(2026-03 시작, TerminalFix와 무관)

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line — attacker infrastructure only)
```
bestsocialmedianewspapper.com
gitnow.dev
offlineupdater.com
```

## 출처
- [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) — 2026-08-28 — fetched (재확인)
- [Google Threat Intelligence 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) — 상시 갱신 — fetched (TerminalFix 관련 게시물 없음)
- Sophos — "TerminalFix and Lorem Ipsum Loader enable covert tunneling" — 날짜 미상 — blocked (스니펫만 확인)
- Malwarebytes — "TerminalFix looks like ClickFix, but delivers a very different payload" — 2026-09 — blocked (스니펫만 확인)
- SOC Prime — "TerminalFix campaign builds reverse tunnels for persistent access" — 날짜 미상 — blocked (스니펫만 확인)
- Dark Reading — "TerminalFix campaign weaponizes PowerShell for enterprise attacks" — 날짜 미상 — blocked (스니펫만 확인)
- RH-ISAC — "TerminalFix Campaign Targets Multiple Critical Sectors with ClickFix Variant" — 날짜 미상 — blocked (스니펫만 확인)
- (seed) Microsoft Threat Intelligence, 2026-08-28; The Hacker News 2차 보도, 2026-08 — seed
