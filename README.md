# QuestNote

게임처럼 퀘스트와 XP로 학습하는 웹 앱입니다. 컴퓨터과학·코딩 과목을 단원별 퀘스트로 나누어 문제를 풀고 XP와 등급을 쌓는 방식이고, 설치 없이 브라우저에서 바로 쓸 수 있습니다.

- 배포 주소: https://2jygrey-png.github.io/questnote/
- 만든 사람: 이지윤 (@2jygrey-png)

## 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 앱 본체(단일 파일, HTML·CSS·JS 포함) |
| `data/` | 샘플 과목 데이터(`sample_python_subject.json`, `sample_algo_subject.json`, `sample_python_handcoding.json`, `cram_sheets.json`) |
| `notes/` | 샘플 요약 노트(`sample_python_notes.md`, `sample_algo_notes.md`) |
| `robots.txt` | 검색 로봇 허용 및 사이트맵 위치 |
| `sitemap.xml` | 검색 엔진용 사이트맵 |

## 기능

- 단원별 학습 경로와 문제 풀이(객관식·손 코딩), 해설과 힌트
- XP·연속 학습일·등급(리그) 시스템과 도전과제
- 요약 노트와 시험 직전 암기 카드
- 밝게·어둡게·민트·클래식 테마와 글자 크기 조절
- 학습 기록은 브라우저 저장소에 저장됩니다(서버 없음)

## 배포

`main` 브랜치에 푸시하면 GitHub Pages(`main` / 루트)로 그대로 배포됩니다. 별도 빌드 과정은 없습니다.

## 검색 등록

- Google Search Console: URL 접두어 속성 `https://2jygrey-png.github.io/questnote/`
- 사이트맵: https://2jygrey-png.github.io/questnote/sitemap.xml
