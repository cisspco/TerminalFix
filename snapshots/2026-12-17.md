# TerminalFix Snapshot — 2026-12-17 UTC

## 수집 상태
- 페치 성공: [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) (재확인, 변동 없음), [Google Threat Intelligence 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) (TerminalFix 관련 게시물 없음)
- 페치 차단: www.sophos.com, cybersecuritynews.com, www.csoonline.com, www.scworld.com, www.malwarebytes.com, socprime.com
- seed: 0 (전량 이전 실행에서 검증 완료) / 신규 검증: 0 / 미검증: 0

## 캠페인 개요
변동 없음. 가짜 Cloudflare Turnstile CAPTCHA가 클립보드에 PowerShell 명령을 심고, 이를 Windows Terminal/PowerShell에 붙여넣도록 유도하는 ClickFix 계열 캠페인. ZIP 다운로드 → DLL 사이드로딩(`LockScreenContentServer.exe` + `dui70.dll`) → PNG 스테가노그래피 2차 페이로드 → 지속성(Run 키 + 예약 작업) → 내부 정찰 → 비동기 명령 루프 → `gitnow[.]dev`로의 TLS/WebSocket 역방향 터널로 이어짐. 이번 실행에서 Microsoft 원본 블로그를 재확인했고, 발행일 2026-08-28 그대로 업데이트 표시는 없다. 공격 체인·3개 공격자 인프라 도메인·1개 손상된 사이트·11개 해시 모두 변동 없이 재확인됨. 권한 상승·보안 통제 변조·탈취·랜섬웨어 배포는 계속 미관찰로 명시됨("Microsoft did not observe the downstream actions described below in the analyzed chain"). gitnow[.]dev 싱크홀/테이크다운 관련 언급도 없음. WebSearch로 "TerminalFix campaign December 2026" 등 5개 쿼리를 수행했으나 신규(2026-12) TerminalFix 전용 보도는 발견되지 않았고, 2차 보도는 기존에 이미 로그된 Sophos(STAC4924/Lorem Ipsum Loader), Malwarebytes, SOC Prime, RH-ISAC, HivePro, Dark Reading(명명 회의론) 범위에 머물러 있다.

## 공격 체인
1. 가짜 CAPTCHA 유도 — 손상된 정상 사이트(`linked-log[.]com`)에 가짜 Cloudflare Turnstile 화면이 뜨고, 체크박스 클릭 시 악성 PowerShell 명령이 클립보드에 복사됨 (T1204.004)
2. 초기 페이로드 실행 — 클립보드 명령이 ZIP(`verify_pkg.zip`)을 다운로드해 `C:\ProgramData\<16-hex>\`에 압축 해제 후 `1.bat` 실행
3. DLL 사이드로딩 — 정상 서명된 `LockScreenContentServer.exe`가 같은 디렉터리의 악성 `dui70.dll`을 로드 (정상 위치는 `C:\Windows\SystemApps`)
4. 스테가노그래피 페이로드 — 3개 PNG 이미지의 RGBA 픽셀 데이터에서 후속 실행 파일/DLL을 재조립 후 PNG 삭제
5. 지속성 — HKCU Run 키 및 약 60분 주기 예약 작업(`LockScreenContentServer_MuODG5yBM`)이 `LockScreenContentServer.exe`를 재실행; 페이로드 폴더는 숨김+시스템 속성
6. 내부 정찰 — `nltest`, `net group "domain admins" /domain`, ADSI 질의(도메인 트러스트, Domain Admins, AD 사용자/컴퓨터), 내부 서버 핑 스윕
7. 비동기 명령 실행 — PowerShell 파일감시 루프가 텍스트 파일의 명령을 `Invoke-Expression`으로 실행하고 결과를 다른 파일에 기록
8. 역방향 터널 — 내장형 Python 3.14.5 런타임의 `pythonw.exe`가 `client.py`(`--server`, `--uuid`, `cert.pem`)를 실행, TLS/WebSocket으로 `gitnow[.]dev:443`에 연결하여 내부 IPv4/IPv6/호스트명으로 임의 TCP 중계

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
전날 대비 신규 항목 없음. 상세는 `host-iocs.md` 참조 — ProgramData 16진수 스테이징 폴더, `1.bat`, `LockScreenContentServer.exe`/`dui70.dll` 사이드로딩, HKCU Run 키 및 예약 작업(`LockScreenContentServer_MuODG5yBM`), `client.py` 역방향 터널, 영어/스페인어/독일어 다국어 정찰 스크립트 모두 이번 실행에서 재확인됨.

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(seed→검증): 없음 (전량 이전 실행에서 이미 검증 완료)
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음. Microsoft 원본 블로그 재확인 성공 — 공격 체인·도메인 4개(공격자 3 + 손상 1)·해시 11개 모두 동일하게 재확인됨. 발행일 2026-08-28 그대로, 업데이트 표시 없음. Google Threat Intelligence 블로그 목록도 재확인했으나 TerminalFix 관련 게시물 없음. 6개 2차 보도 도메인(sophos.com, cybersecuritynews.com, csoonline.com, scworld.com, malwarebytes.com, socprime.com)은 모두 DNS 미해결(세션 네트워크 정책)로 신규 확인 실패.

## 인접 캠페인 (참고)
- ⚠️ (미검증) Sophos, "TerminalFix and Lorem Ipsum Loader enable covert tunneling" — TerminalFix를 자사 추적 명칭 STAC4924(2026년 3월부터 활동) 및 "Lorem Ipsum Loader"(BlueVoyant가 2026년 2월 최초 포착)와 연계, GOLD VICTOR 클러스터로 매핑. Sophos는 이 캠페인에서 암호화(랜섬웨어)는 관찰하지 못했다고 명시. 직접 페치는 계속 차단되어 본문 미확인.
- ⚠️ (미검증) SOC Prime — "Vice Spider"(Rhysida 별칭) 연계 주장 및 "잠재적 랜섬웨어 배포" 위험 평가 — Microsoft의 명시적 "미관찰" 설명과 상충하므로 확인된 관찰이 아닌 위험 주장으로 기록.
- ⚠️ (미검증) Dark Reading — Proofpoint 연구원 Tommy Madjar가 "TerminalFix" 명명에 회의적 견해 제시(Terminal 기반 ClickFix 유인은 2024년부터 존재).
- 광역 ClickFix/가짜 Cloudflare Turnstile 웨이브(Menlo Security, 2026-03-25 시작), 2025-11 PNG 스테가노그래피 웨이브(Huntress/Mishcon, LummaC2/Rhadamanthys), Windows-Terminal 남용 ClickFix(→Lumma Stealer), DOUBLECUP ClickFix-as-a-service(캐시된 PNG 선탑재, CountLoader/DeviceManager RAT) — 모두 다른 유인/페이로드로 TerminalFix와 무관, 인접 캠페인으로만 기록.

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line — attacker infrastructure only)
```
bestsocialmedianewspapper.com
gitnow.dev
offlineupdater.com
```

## 출처
- [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) — 2026-08-28 — fetched
- [Google Threat Intelligence — Threat Intelligence blog listing](https://cloud.google.com/blog/topics/threat-intelligence) — N/A — fetched (no TerminalFix content)
- [TerminalFix and Lorem Ipsum Loader enable covert tunneling](https://www.sophos.com/en-us/blog/terminalfix-and-lorem-ipsum-loader-enable-covert-tunneling) — 2026 — blocked
- [TerminalFix looks like ClickFix, but delivers a very different payload](https://www.malwarebytes.com/blog/news/2026/09/terminalfix-looks-like-clickfix-but-delivers-a-very-different-payload) — 2026-09 — blocked
- [Fake Cloudflare CAPTCHA tricks victims into opening a tunnel for attackers](https://www.csoonline.com/article/4216927/fake-cloudflare-captcha-tricks-victims-into-opening-a-tunnel-for-attackers.html) — 2026 — blocked
- [Bogus Cloudflare Turnstile leveraged in new ClickFix-style intrusion](https://www.scworld.com/news/microsoft-identifies-terminalfix-campaign-spreading-python-reverse-tunnel) — 2026 — blocked
- [Saturday, December 12, 2026 — Fake Cloudflare CAPTCHA](https://cybersecuritynews.com/fake-cloudflare-captcha/) — 날짜 배너(사이트 현재일), 실제 발행일 미상 — blocked
- [TerminalFix Campaign Builds Reverse Tunnels for Persistent Access](https://socprime.com/active-threats/terminalfix-campaign-builds-reverse-tunnels-for-persistent-access/) — 2026 — blocked
