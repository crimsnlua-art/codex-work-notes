---
name: ptw-verify
description: PTW GUARDIAN 정적 웹(B안)을 Node·파이썬 없이 Edge 헤드리스로 검증할 때 쓴다. verify.html 결과 읽기, PC 화면 사진, 휴대폰 폭 넘침 검사.
---

# Edge 헤드리스 검증 (Node·파이썬 없는 노트북) — 2026-12-15 예행연습에서 실제로 확인한 방법

## 1. Edge 찾기
```powershell
$edge = (Get-ChildItem "C:\Program Files*\Microsoft\Edge\Application\msedge.exe" | Select-Object -First 1).FullName
```

## 2. 검증 결과 읽기
`& $edge ... --dump-dom` 은 PowerShell 에서 출력이 비어 나온다. **Start-Process 로 파일에 받아야 한다.**
```powershell
$p = (Resolve-Path .\verify.html).Path -replace '\\','/'
$out = "$env:TEMP\ptw_dom.txt"
Start-Process -FilePath $edge -ArgumentList @("--headless=new","--disable-gpu","--no-first-run","--user-data-dir=$env:TEMP\ptw_edge","--virtual-time-budget=30000","--dump-dom","file:///$p") -RedirectStandardOutput $out -NoNewWindow -Wait
((Get-Content $out -Raw -Encoding UTF8) -replace '<script[\s\S]*?</script>','' -replace '<[^>]+>',' ' -replace '\s+',' ')
```
결과 글에 "시험 사례 N/N"(N 40 이상), "두 엔진 일치 1000/1000", "시정 K/K 정상" 이 있어야 통과.

## 3. PC 화면 사진
```powershell
$i = (Resolve-Path .\index.html).Path -replace '\\','/'
Start-Process -FilePath $edge -ArgumentList @("--headless=new","--disable-gpu","--no-first-run","--hide-scrollbars","--user-data-dir=$env:TEMP\ptw_edge","--virtual-time-budget=12000","--window-size=1280,900","--screenshot=$PWD\shot_pc.png","file:///$i#/") -NoNewWindow -Wait
```
찍은 사진은 직접 열어 확인한다(빈 화면·글자 깨짐·겹침).

## 4. 휴대폰 폭(390px) 검사 — 헤드리스 창 크기 말고 iframe 으로
Edge 헤드리스는 좁은 창(390)을 제대로 맞추지 못해 **화면이 잘린 것처럼 찍힌다(실제로는 정상).** 그래서 사진 대신:
- `mobile-check.html` 을 만든다: 너비 390px·높이 844px iframe 6개에 주요 화면(`index.html#/`, 목록, 상세, 통계, 이력, 설정)을 차례로 띄우고, 각 iframe 문서의 `scrollWidth <= 390` 인지 검사해 `<pre id="result">` 에 "넘침 0/6" 형식으로 쓴다.
- 2번과 같은 방법으로 dump-dom 해서 결과를 읽는다.
- 최종 확인은 사람이 Edge 로 열어 F12 → 기기 도구(휴대폰 모양)로 한 번 본다.

## 5. 주의
- 사진 데이터를 file:// 용으로 JS 에 내장할 때는 **파일 하나가 5MB 를 넘지 않게**(깃허브 웹 업로드 25MB 제한·휴대폰 로딩). 배포 주소(https)에서는 PNG 를 바로 읽고, 내장본은 file:// 일 때만 불러온다.
- 브라우저 검사는 한 번에 2개 창까지.
