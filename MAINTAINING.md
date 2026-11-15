# 사이트 / CV 관리 가이드

이 레포의 `gh-pages` 브랜치가 https://jihyuk-byun.github.io/ 로 그대로 배포됩니다
(정적 HTML, `.nojekyll`, 빌드 과정 없음). `main` 브랜치는 placeholder이므로 작업하지 마세요.

## 새 컴퓨터에서 시작하기

```bash
git clone git@github.com:JiHyuk-Byun/JiHyuk-Byun.github.io.git
cd JiHyuk-Byun.github.io
git checkout gh-pages
```

## 작업 흐름

```bash
git pull                 # 항상 먼저 (다른 컴퓨터 / 블로그 배포 워크플로가 커밋했을 수 있음)
# ... 수정 ...
git add <files> && git commit -m "..."
git push                 # 1~2분 뒤 사이트 반영
```

로컬 미리보기: `python3 -m http.server 8080` 후 http://localhost:8080

## 주요 파일

| 내용 | 파일 |
| --- | --- |
| 메인 페이지 (소개, 뉴스, 대표 논문) | `index.html` |
| 뉴스 전체 | `news/index.html` |
| 논문 목록 | `publications/index.html` |
| CV 웹 페이지 | `cv/index.html` |
| CV PDF 원본 (LaTeX) | `cv-source/` (README 참고) |
| CV 요약 데이터 | `assets/json/resume.json` |
| 논문 PDF / 썸네일 | `assets/pdf/`, `assets/img/publication_teasers/` |

## 블로그

블로그 글은 `blog-source` 브랜치에 push하면 GitHub Actions("Deploy blog")가 `gh-pages`로 배포합니다.

## CV 수정 시

1. `cv-source/cv_jihyuk_byun.tex` 수정 → `cd cv-source && make publish`
2. `cv/index.html` (웹 CV), 필요하면 `assets/json/resume.json`도 같은 내용으로 수정
3. commit & push
