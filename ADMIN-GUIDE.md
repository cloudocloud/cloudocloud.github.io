# 관리자(게시판) 사용 안내

이 사이트는 **cloudocloud.com/admin** 에서 Hub 글과 Works 프로젝트를 작성·수정합니다.
저장하면 GitHub 저장소에 자동으로 커밋되고, GitHub Pages가 1~2분 안에 사이트를 다시 만들어 반영합니다.
(이 파일은 사이트에 게시되지 않습니다.)

## 처음 한 번: 로그인 준비

1. GitHub에서 **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. Repository access: **Only select repositories → cloudocloud/cloudocloud.github.io**
3. Permissions → Repository permissions → **Contents: Read and write**
4. 만든 토큰을 복사해 둡니다(다시 볼 수 없으니 안전한 곳에 보관).
5. cloudocloud.com/admin → **액세스 토큰으로 로그인** → 토큰 붙여넣기

> "GitHub로 로그인" 버튼은 별도 인증 서버(OAuth)가 있어야 동작합니다. 지금은 토큰 로그인을 쓰세요.
> 토큰은 비밀번호와 같습니다. 다른 사람과 공유하지 마세요.

## 새 글 쓰기

- 왼쪽에서 **Hub 게시판** 또는 **Works 프로젝트** → **새로 만들기**
- **주소 (영문)**: 예) `porto-atmosphere` → `cloudocloud.com/hub-porto-atmosphere.html`
  처음 저장한 뒤에는 바꾸지 마세요.
- **구분**(Hub만): Article(에세이 및 기고) / News 중 어디에 보일지
- **목록 카드**: 게시판 목록에 보이는 태그·한 줄 소개·썸네일
- **대표 이미지**: 글 상단 큰 사진
- **본문**: 블록을 추가해 쌓습니다
  - 본문 섹션: 소제목 + 내용(굵게, 링크, 사진 삽입 가능) + 섹션 사진/2열 갤러리
  - 요약: 국문/영문 요약 박스
  - 2열 사진 갤러리, 단독 사진, 시리즈 노트 박스, 크레딧
- 사진은 각 사진 칸에서 바로 업로드할 수 있고 `Images/uploads/` 에 저장됩니다.
  업로드 전에 긴 변 2000px 안팎으로 줄이면 페이지가 빨라집니다.

## 공개 / 비공개

- **공개** 스위치를 끄면 사이트에서 숨겨집니다(초안처럼 사용).
- 예전 예시 페이지 15개(목록에 연결되지 않았던 글)는 비공개 상태로 옮겨져 있습니다.

## 파일 구조 (개발자용)

- `_hub/*.md`, `_works/*.md` — 글 데이터(앞부분 YAML)
- `_layouts/post.html`, `_includes/*.html` — 상세 페이지·카드 템플릿
- `hub.html`, `works.html` — 게시판 목록(데이터에서 자동 생성)
- `admin/config.yml` — 관리자 입력 항목 설정
