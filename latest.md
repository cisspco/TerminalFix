# TerminalFix Snapshot — 2027-01-01 UTC

## 수집 상태
- 페치 성공: [microsoft.com/security/blog/terminalfix-campaign](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/), [cloud.google.com/blog/topics/threat-intelligence](https://cloud.google.com/blog/topics/threat-intelligence)
- 페치 차단: www.sophos.com, blog.gridinsoft.com, www.hivepro.com, anavem.com, www.malwarebytes.com (모두 DNS 해석 실패)
- seed: 전체 항목 / 신규 검증: 0 / 미검증: 0 (신규 미검증 없음; 기존 인접 캠페인 항목은 누적 유지)

## 캠페인 개요
변동 없음. TerminalFix는 Microsoft Threat Intelligence가 2026-08-28 최초 공개한 ClickFix 변종으로, 손상된 사이트(linked-log[.]com)의 가짜 Cloudflare Turnstile CAPTCHA가 클립보드에 PowerShell 명령을 복사시켜 사용자가 Windows Terminal/PowerShell에 붙여넣도록 유도한다. 이후 ZIP 다운로드 → DLL 사이드로딩(LockScreenContentServer.exe + dui70.dll) → PNG 스테가노그래피 페이로드 재조립 → 레지스트리/예약 작업 지속성 → 내부 정찰 → 비동기 PowerShell 명령 채널 → gitnow[.]dev로의 TLS/WebSocket 역방향 터널로 이어진다. Microsoft는 분석한 체인에서 권한 상승, 보안 제어 무력화, 데이터 유출, 랜섬웨어 배포를 관찰하지 못했다고 명시한다.

## 공격 체인
1. 가짜 CAPTCHA 유도 — 손상된 사이트 linked-log[.]com에 가짜 Cloudflare Turnstile 오버레이가 표시되고, 클릭 시 PowerShell 명령이 클립보드에 복사되어 Windows Terminal/PowerShell에 붙여넣도록 유도 (T1204.004)
2. 초기 페이로드 실행 — PowerShell이 ZIP을 다운로드해 `C:\ProgramData\<16-hex>\`(관측 예: `f47f2a8c21c9df4e`)에 압축 해제 후 `1.bat` 실행
3. DLL 사이드로딩 — 정상 서명된 Microsoft `LockScreenContentServer.exe`가 동일 디렉터리의 악성 `dui70.dll`을 로드 (정상 위치는 `C:\Windows\SystemApps`)
4. 스테가노그래피 페이로드 — PNG 이미지 3개의 RGBA 픽셀 데이터에서 실행 파일/DLL 조각을 재조립
5. 지속성 — HKCU Run 키 및 약 60분 주기로 `LockScreenContentServer.exe`를 재실행하는 예약 작업(`LockScreenContentServer_MuODG5yBM`); 페이로드 디렉터리에 hidden+system 속성 설정
6. 내부 정찰 — `nltest`, `net group`, ADSI 쿼리로 도메인 신뢰 관계/Domain Admins/AD 사용자·컴퓨터 열거, 내부 서버 ping 스윕
7. 비동기 명령 실행 — PowerShell 파일 감시 루프가 텍스트 파일에서 명령을 읽어 `Invoke-Expression`으로 실행하고 결과를 다른 파일에 기록
8. 역방향 터널 — 공식 임베더블 Python 3.14.5 런타임의 `pythonw.exe`가 `client.py`를 `--server`, `--uuid`, `cert.pem` 인자와 함께 실행, TLS/WebSocket으로 `gitnow.dev:443`에 연결해 내부 IPv4/IPv6/호스트명으로 임의 TCP 중계

## 공격자 인프라 (차단 대상) (3)
- gitnow[.]dev — 역방향 터널 C2, TCP/443 — seed
- bestsocialmedianewspapper[.]com — 스테가노그래피 페이로드 전달 — seed
- offlineupdater[.]com — 페이로드 전달 failover — seed

## 손상된 정상 사이트 (차단 금지, 모니터링만) (1)
- linked-log[.]com — 가짜 CAPTCHA 호스팅, 피해자 사이트 — seed

## 파일 해시 (11)
### SHA-256
- `18c2090e8a0ae0568af9b87e59eaf8270f23d2909600ed9db91a9444fd8b278f` — 초기 ZIP (verify_pkg.zip) — seed
- `b8d107800403b9197e5b7609ceacd8e4cac1b0f9a1d156e6dacd6c3f7794b36a` — 역방향 터널 client.py — seed
- `026478003fe354134c03acf6890e7d3b153ba08a836eca42350db48f213872ab` — 악성 dui70.dll — seed
- `032b529fac61e550f5dc9489686f519b82d64625fa05a8d9ecf8ba8be9b2ad22` — 악성 dui70.dll — seed
- `342df92235c9dec81203b837addaa38bb85b64b4a48fe71b5303ca86d991991e` — 악성 dui70.dll — seed
- `5d43abf5c36ea203176d3300ff14af27b4be81810ad2679b3a62b255e3d6e1c8` — 악성 dui70.dll — seed
- `9a7b4dcd51d9251c177d323d6aaecdfc86674f69bc1af048dc872926d22aaa24` — 악성 dui70.dll — seed
- `ba77feed86bcda49308746421bdc684a432dd5d68c363975b2a3c6831bda3f07` — 악성 dui70.dll — seed
- `df8221a933b38284ebdcb8bffc2df62123c9f5b5f421dd0b070e13e668b3eabf` — 악성 dui70.dll — seed
- `eb1b4be34d05b394fb74efdeb95faecd1d1963be6ecc1b9db2b4757b491f01f0` — 악성 dui70.dll — seed
- `ededeacf30e493dd632d477fe770ba419aa2848f685ea049381a0a8d2cc3e84d` — 악성 dui70.dll — seed

## 호스트 IOC · 행위
전체 누적 목록은 `host-iocs.md` 참조. 핵심 요약: `C:\ProgramData\<16-hex>\` 스테이징 경로, `1.bat`, `LockScreenContentServer.exe`의 비정상 경로 실행, `dui70.dll` 사이드로딩, HKCU Run 키 + 예약 작업 `LockScreenContentServer_MuODG5yBM`, `nltest`/`net group`/ADSI 정찰, `pythonw.exe`로 실행되는 `client.py` 역방향 터널(`--server`/`--uuid`/`cert.pem`, `/tunnel` WebSocket 경로, `CERT_NONE`, 7바이트 프레이밍 헤더).

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(seed→검증): 없음
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음 (Microsoft 원본 재확인만 성공; 그 외 모든 2차 보도는 기존에 이미 기록된 내용 반복)

## 인접 캠페인 (참고)
- 기존에 기록된 인접/미검증 항목(DOUBLECUP, Windows-Terminal 경유 Lumma Stealer 변종, Berlin/BSI/Rhysida 미확인 주장, Sophos의 STAC4924/Lorem Ipsum Loader/GOLD VICTOR 귀속, SOC Prime의 Vice Spider 연계 주장, Dark Reading의 "TerminalFix" 명명 회의론)은 이번 실행에서 재검색하지 않았으며 변동 없음. 이번 실행 검색에서는 BleepingComputer의 SOCKS5 방식 프록시 설명, Sophos의 STAC4924/Lorem Ipsum Loader 귀속, TerminalFix와 무관한 일반 ClickFix/가짜 CAPTCHA 보도(Okta, Splunk, CSO Online, SentinelOne)와 2025-11 PNG 스테가노그래피 ClickFix(Huntress/Malwarebytes, LummaC2/Rhadamanthys)만 반복적으로 노출됨 — 모두 TerminalFix와 무관한 인접 활동으로 분류.

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line — attacker infrastructure only)
```
bestsocialmedianewspapper.com
gitnow.dev
offlineupdater.com
```

## 출처
- [TerminalFix campaign deploys a reverse tunnel through multistage intrusion](https://www.microsoft.com/en-us/security/blog/2026/08/28/terminalfix-campaign-deploys-reverse-tunnel-through-multistage-intrusion/) — 2026-08-28 — fetched (재확인, 변경 없음)
- [Google Threat Intelligence Blog listing](https://cloud.google.com/blog/topics/threat-intelligence) — fetched (TerminalFix 관련 게시물 없음)
- [Sophos: TerminalFix and Lorem Ipsum Loader enable covert tunneling](https://www.sophos.com/en-us/blog/terminalfix-and-lorem-ipsum-loader-enable-covert-tunneling) — blocked (DNS 해석 실패)
- [GridinSoft: TerminalFix Turns Fake CAPTCHA Into a Network Tunnel](https://blog.gridinsoft.com/terminalfix-fake-captcha-reverse-tunnel/) — blocked (DNS 해석 실패)
- [HivePro: TerminalFix: Fake Cloudflare Checks Open a Reverse Tunnel](https://www.hivepro.com/threat-advisory/terminalfix-fake-cloudflare-checks-open-a-reverse-tunnel) — blocked (DNS 해석 실패)
- [Anavem: TerminalFix ClickFix fake Cloudflare CAPTCHA reverse tunnel backdoor](https://anavem.com/news/terminalfix-clickfix-fake-cloudflare-captcha-reverse-tunnel-backdoor) — blocked (DNS 해석 실패)
- [Malwarebytes: TerminalFix looks like ClickFix, but delivers a very different payload](https://www.malwarebytes.com/blog/news/2026/09/terminalfix-looks-like-clickfix-but-delivers-a-very-different-payload) — blocked (DNS 해석 실패)
