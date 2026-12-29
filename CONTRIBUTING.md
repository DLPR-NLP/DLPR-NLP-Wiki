# 기여 가이드

Git을 몰라도 웹에서 업로드만 하면 됩니다. 이 문서 하나만 보고 따라 하세요.

---

## 1. 가장 중요한 규칙: 공개 저장소 안전

이 저장소는 **Public**이고, 커밋 기록까지 모두 공개됩니다. 한 번 올리면 지워도 기록에 남습니다.

다음은 **절대 올리지 않습니다.**

- 회사 데이터, 사내 문서, 내부 시스템·서버 정보, 비공개 실험 결과
- API 키, 토큰, 비밀번호 (`.env` 파일 포함)
- 논문 원본 PDF (저작권 문제, arXiv 링크로 대신)

회사 데이터로 해 본 실험은 **코드만** 올리고, 결과는 공개 데이터로 다시 돌린 것만 올립니다.

## 2. 폴더 규칙: 내 폴더만 건드린다

```text
notes/<내 이름>/                       주제노트
notes/<내 이름>/img/                   노트에 쓰는 이미지
experiments/<내 이름>/<노트와 같은 이름>/  실험 코드
slides/                                본 발표 자료 (발표자 필수, 형식 자유)
```

- `<내 이름>`은 영문 소문자 이름이나 GitHub 아이디로 합니다. (예: `hong`)
- 다른 사람의 폴더는 수정하지 않습니다. 이렇게 하면 동시에 올려도 충돌이 나지 않습니다.
- 여러 사람이 같이 고치는 파일은 `README.md`의 발표 아카이브 표뿐입니다.

## 3. 파일명 규칙

| 종류 | 형식 | 예시 |
| :--- | :--- | :--- |
| 주제노트 | `notes/<이름>/YYYYMMDD_주제.md` | `notes/hong/20270117_graphrag-vs-vectorrag.md` |
| 실험 폴더 | `experiments/<이름>/YYYYMMDD_주제/` | `experiments/hong/20270117_graphrag-vs-vectorrag/` |
| 발표 자료 | `slides/YYYYMMDD_이름_주제.<확장자>` 또는 같은 이름의 폴더 | `slides/20270124_hong_graphrag.pdf`, `slides/20270124_hong_graphrag/index.html` |

- 날짜는 노트를 올리는 날(주제를 마친 날) 기준입니다.
- 파일명은 **영문 소문자, 숫자, 하이픈(-)**만 씁니다. 한글 파일명은 Git에서 깨져 보이는 경우가 많습니다. 본문은 한글로 씁니다.

## 4. 노트 하나의 흐름

| 시점 | 할 일 |
| :--- | :--- |
| 주제 시작 | [Issue](https://github.com/DLPR-NLP/DLPR-NLP-Wiki/issues/new/choose)에서 **주제 등록** 양식으로 등록 (담당자: 본인) |
| 진행 중 | 편한 곳에서 작성. 아직 올리지 않아도 됨 |
| 주제 끝 (위클리 미팅 전날까지) | [양식](./templates/topic-note.md)으로 쓴 노트와 코드를 업로드 |
| 위클리 미팅 후 | 노트 5번 섹션 "받은 질문 · 피드백" 채우기 |
| 마무리 | Issue에 노트 링크를 남기고 Close |
| 본 발표를 했다면 | 발표 자료를 `slides/`에 올리거나 링크하고, README 발표 아카이브 표에 한 줄 추가 |

- 본 발표자는 **발표 자료를 반드시 만듭니다.** 형식은 자유입니다 (PDF, PPT, HTML, Google Slides, Colab 시연 등). 자세한 내용은 [slides/README.md](./slides/README.md)를 참고하세요.
- 같은 주제를 이어서 더 다룰 때는 새 노트를 만들고, 이전 노트를 1번 섹션 "읽은 논문" 옆에 링크합니다.
- 노트는 같은 파일을 계속 고쳐도 됩니다. 이전 버전은 Git 기록에 남습니다.

## 5. 업로드 방법

### A. 웹에서 올리기 (추천)

1. 저장소에서 `notes/` 폴더로 들어갑니다.
2. **Add file → Upload files**를 누르고 md 파일과 이미지를 끌어다 놓습니다.
   - 내 폴더가 아직 없으면 **Add file → Create new file**에서 이름 칸에 `hong/20270117_주제.md`처럼 입력하면 폴더가 함께 만들어집니다.
3. 아래 커밋 메시지에 `note: 주제` 처럼 적고 **Commit directly to the main branch**를 선택해 저장합니다.
4. 수정할 때는 파일을 열고 연필 아이콘(Edit)을 누릅니다.

### B. Git으로 올리기 (코드가 많을 때)

```bash
git pull                                   # 올리기 전에 항상 먼저
git add notes/hong experiments/hong
git commit -m "note: graphrag-vs-vectorrag"
git push
```

### 커밋 메시지

| 앞말 | 쓰는 경우 |
| :--- | :--- |
| `note:` | 노트 추가 |
| `exp:` | 실험 코드 추가 |
| `update:` | 기존 노트 수정 (피드백 반영 등) |
| `slides:` | 발표 자료 추가 |

## 6. 실험 코드 규칙

실험 규모에 따라 세 가지로 나눕니다.

| 규모 | 보관 위치 | 노트에 적을 것 |
| :--- | :--- | :--- |
| 작은 코드 (노트북, 스크립트 몇 개) | `experiments/<이름>/<노트와 같은 이름>/` | 폴더 경로 |
| 논문 공식 코드를 수정 | 공식 저장소를 **DLPR-NLP 조직으로 fork** 후 브랜치(`이름/실험명`)에서 작업 | fork 링크 + 커밋 해시 |
| 큰 파일 (체크포인트, 데이터셋, 대량 출력) | Git에 올리지 않음. Hugging Face Hub나 외부 링크 | 링크 |

실험 폴더에는 최소한 다음을 둡니다.

```text
experiments/hong/20270117_graphrag-vs-vectorrag/
├── README.md          실행 방법, 사용한 모델·데이터·시드
├── requirements.txt   라이브러리 버전
├── .env.example       필요한 환경변수 이름만 (값은 비움)
└── run.ipynb 또는 *.py
```

- 파일 하나가 **10MB를 넘으면 Git에 올리지 않습니다.**
- 노트북은 출력이 너무 크면 지우고 올립니다. 결과는 노트 4번 표에 정리합니다.
- `.env`, 체크포인트(`.pt`, `.safetensors` 등)는 `.gitignore`로 막혀 있습니다.
