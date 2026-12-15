---
name: ptw-deploy
description: PTW GUARDIAN 을 git·Node 없이 깃허브 웹 업로드와 Vercel 가져오기로 배포할 때 쓴다. 사람이 할 클릭 순서를 안내한다.
---

# 배포 (git·Node 없는 노트북)

Codex 는 배포할 파일 목록을 정리하고, 사람에게 아래 순서를 짧게 안내한다(로그인·클릭은 사람이 한다).

## 가장 빠른 길: Vercel Drop (git·깃허브 없이)
1. 배포 폴더(맨 위에 `index.html`)를 zip 하나로 묶는다(PowerShell `Compress-Archive`).
2. 사람이 브라우저에서 vercel.com 로그인 → Drop 화면(vercel.com/drop)에 zip 또는 폴더를 끌어다 놓기 → 나온 주소를 기록.
3. 로그인 없이 올린 배포는 만료될 수 있으니 반드시 로그인한 계정으로 올린다. 고칠 때는 새 zip 으로 다시 Drop.

## 첫 배포(깃허브 경유)
1. 배포 폴더 확인: `index.html` 이 맨 위에 있고, 필요 없는 파일(`docs/작업기록.md` 의 임시 사진 등) 제외. 파일 수 세기(깃허브 웹은 한 번에 100개 이하).
2. 깃허브 웹: New repository(비공개 가능) → "uploading an existing file" → 폴더 안 파일을 끌어다 놓기 → Commit.
3. Vercel 웹: Add New → Project → 그 저장소 Import → Framework Preset "Other", Build Command 비움, Output Directory 비움 → Deploy.
4. 나온 주소로 열어 대시보드·상세·체험 확인. 주소를 `docs/작업기록.md` 에 남긴다.

## 고칠 때
- 바뀐 파일만 깃허브 웹에서 다시 올리면 Vercel 이 자동으로 다시 배포한다(1~2분).

## Node 가 되는 경우(A안)
- `npx.cmd vercel` 로그인 후 `npx.cmd vercel --prod`. 로그인은 사람이 브라우저에서 한다.
