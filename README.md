# 나우다 제휴사 모집 안내 사이트

정적 사이트(HTML/CSS/JS)입니다. 서버와 데이터베이스가 없고, 웹페이지에는 입력칸이 없습니다.
신청은 네이버폼(https://form.naver.com/response/Se_FugRZcUjuPn7nYma2QA)으로 받고, 문의는 nowda@ijto.or.kr 이메일과 064-740-6078로 받습니다.

이전에 쓰던 이메일 접수 안내와 서식 받기 버튼은 `index.html`의 `#apply-mail` 블록에 `hidden`으로 감춰 두었습니다. 다시 쓰려면 `hidden`을 빼고 네이버폼 블록(`#apply`)을 감추세요. 서식 파일(`downloads/`)은 그대로 있습니다.

## 구성

```
index.html            제휴 제안 페이지 (한 페이지, 제안서 PPT 구성·디자인 기반)
assets/nowda/         제안서 PPT에서 가져온 나우다 캐릭터·로고·배지·화면 이미지
favicon.svg, share.jpg  탭 아이콘, 링크 공유 이미지
assets/               이전 버전의 디자인 키트와 사진 (지금 페이지는 assets/nowda만 씀)
downloads/            예전 신청 서식 (PDF, HWPX, DOCX, 지금 페이지에서는 감춤)
form-source/          서식 원본: PDF용 HTML, 한글(HWPX) 생성 스크립트 (저장소에는 올리지 않음, 이 컴퓨터에만 있음)
```

색은 `index.html` 맨 위 `:root`의 `--yellow`, `--green`, `--red`, `--ink` 값에서 바꿉니다 (제안서 PPT의 나우다 색).
가입자·제휴사 수(37만 명, 295곳)는 2026년 11월 기준이니, 바뀌면 히어로 말풍선·성장 그래프·제휴사 수 문구를 함께 고치세요.

## 서식 고치기

문구를 바꿀 때는 PDF·한글·Word 세 서식을 함께 고치세요.

- 한글: `downloads/nowda-partner-form.hwpx`를 한글에서 바로 고쳐 저장하거나, `form-source/make_hwpx.py`(python-hwpx 필요)를 고쳐 다시 만듭니다.
- Word: `downloads/nowda-partner-form.docx`를 Word에서 고칩니다.
- PDF: `form-source/nowda-partner-form.html`을 고친 뒤 아래 명령으로 다시 만듭니다.

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf=downloads/nowda-partner-form.pdf "file://$PWD/form-source/nowda-partner-form.html"
```

## 해야 할 일

1. **확인 필요**: 검토 기간, 제휴 확정 뒤 QR 전달 방식, 받은 서류의 보관·파기 안내.

## 공개 전 정리 (권장)

- `참고파일/`, `.claude/`, `.taste-skill/`, `shots/` 폴더는 올리지 마세요.
- 지금 페이지는 `assets/nowda/`만 씁니다. `assets/` 안의 나머지 폴더는 지워도 됩니다. 지운 뒤 페이지가 똑같이 보이는지 한 번 확인하세요.

## GitHub Pages로 공개하기

1. 이 폴더를 GitHub 저장소로 올립니다.
2. 저장소 Settings > Pages > Branch를 `main`, 폴더를 `/ (root)`로 선택합니다.
3. 몇 분 뒤 `https://<계정>.github.io/<저장소>/` 주소로 열립니다.
