# 한국어 리뷰 분석·AutoML 리포트 도구 — jinyoung-toolkit

[![CI](https://github.com/zln02/jinyoung-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/zln02/jinyoung-toolkit/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/zln02/jinyoung-toolkit/graph/badge.svg)](https://codecov.io/gh/zln02/jinyoung-toolkit)
![Python](https://img.shields.io/badge/python-3.11-blue.svg)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED.svg?logo=docker)](./Dockerfile)

**한국어 리뷰에서 반복되는 표현을 찾거나, 표 데이터로 여러 예측 모델을 비교해 PDF로 정리합니다.** Streamlit 화면과 명령줄에서 같은 CSV를 사용할 수 있습니다.

[실행 방법](#quickstart) · [웹 화면 코드](app.py) · [환경변수](#환경변수) · [테스트](#테스트)

| 먼저 해볼 작업 | 예제 파일 | 확인할 결과 |
|---|---|---|
| 고객 의견에서 자주 나오는 표현 찾기 | [리뷰 예제 50건](tests/fixtures/sample_reviews_50.csv) | [긍정·중립·부정 분류와 키워드 추출](review_analyzer/analyzer.py), PDF 보고서 |
| 예측할 항목을 정하고 여러 모델 비교하기 | [표 예제 100행 × 10열](tests/fixtures/sample_tabular.csv) | [모델별 평가 결과](automl_reporter/runner.py), PDF 보고서와 선택한 모델 파일 |

두 예제에는 외부 API 키가 필요하지 않습니다. 예제의 목적은 입력부터 저장까지 확인하는 것입니다. 실제 리뷰의 분류 품질이나 새 데이터에 대한 예측 성능은 별도로 평가해야 합니다.

## Quickstart

[프로젝트 설정](pyproject.toml)은 Python 3.11 이상을 지정합니다. 새 환경에서는 [가상환경 설치 절차](#설치-가상환경-포함)와 한글 폰트 설정도 확인하세요.

```bash
git clone https://github.com/zln02/jinyoung-toolkit.git && cd jinyoung-toolkit
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

[로컬 화면](http://localhost:8501)에서 **리뷰 분석 샘플로 시작** 또는 **AutoML 샘플로 시작**을 선택하세요. 직접 CSV를 준비할 때는 아래 열 이름을 참고하세요.

| 작업 | 예제의 열 이름 | 처리 방식 |
|---|---|---|
| 리뷰 분석 | `content`, `rating` | 기본값은 평점을 먼저 확인하고 해석할 수 없을 때 본문 키워드로 분류합니다. |
| 표 데이터 분석 | `target` | 예측할 열을 지정합니다. 지정하지 않으면 비슷한 행을 묶는 군집화 모드로 실행합니다. |

명령줄에서 같은 예제를 실행하려면 설치 후 저장소 루트에서 다음을 사용하세요.

```bash
python -m review_analyzer analyze --input tests/fixtures/sample_reviews_50.csv --output output/reviews
python -m automl_reporter inspect --input tests/fixtures/sample_tabular.csv
python -m automl_reporter run --input tests/fixtures/sample_tabular.csv --target target --output output/tabular
```

[출력 파일](#5-출력-파일-요약)은 예제별로 `output/reviews/`와 `output/tabular/`에서 확인합니다. PDF나 모델 저장 단계에서 경고가 표시되면 해당 파일이 생성됐는지 확인하세요.

---

## 구성

| 도구 | 설명 |
|------|------|
| **리뷰 분석기** (`review_analyzer`) | CSV 또는 수집 자료 → 감성 분류 → 키워드 추출 → PDF와 결과 폴더 |
| **AutoML 리포트** (`automl_reporter`) | CSV → 모델 학습과 비교 → PDF와 모델 파일 저장 |

**주요 도구** · Python, Streamlit, scikit-learn, fpdf2, Plotly, kiwipiepy. [학습 코드](automl_reporter/runner.py)는 PyCaret을 사용할 수 없을 때 scikit-learn으로 실행합니다.

---

## 디렉토리 구조

```
jinyoung-toolkit/
├── app.py                          # Streamlit 메인 허브
├── review_analyzer/                # 리뷰 분석기
│   ├── __main__.py                # python -m 진입점
│   ├── app.py                     # Streamlit UI
│   ├── analyzer.py                # 분석 엔진
│   ├── cli.py                     # CLI
│   ├── preset_loader.py           # 프리셋 로더
│   ├── presets/                   # 크롤링 프리셋 (YAML)
│   │   ├── naver_shopping.yaml
│   │   ├── coupang_reviews.yaml
│   │   ├── google_play.yaml
│   │   └── custom_template.yaml
│   ├── crawler/                   # 웹 크롤러
│   │   ├── engine.py             # 크롤링 엔진
│   │   ├── drivers.py            # WebDriver 관리
│   │   └── rate_limiter.py       # 요청 속도 제한
│   └── tests/                     # 리뷰 분석기 테스트
├── automl_reporter/                # AutoML 리포트
│   ├── __main__.py                # python -m 진입점
│   ├── app.py                     # Streamlit UI
│   ├── runner.py                  # AutoML 파이프라인
│   ├── report_builder.py          # PDF 리포트 빌더
│   ├── feature_inspector.py       # 데이터 프로파일링
│   ├── visualizer.py              # 차트 시각화
│   ├── dl_option.py               # 딥러닝 옵션(AutoKeras)
│   ├── cli.py                     # CLI
│   └── tests/                     # AutoML 리포트 테스트
├── shared/                         # 공통 모듈
│   ├── config.py                  # 설정 관리
│   ├── korean_nlp.py              # 한국어 NLP (형태소, 불용어)
│   ├── ui_components.py           # Streamlit 컴포넌트
│   ├── report_generator.py        # PDF 엔진
│   ├── exporters.py               # CSV/Excel 내보내기
│   ├── delivery.py                # 납품 패키지
│   └── logger.py                  # 구조화 로깅
├── tests/                          # 통합 테스트
│   └── fixtures/                  # 테스트 데이터
├── scripts/                        # 실행 스크립트
│   ├── run_review_analyzer.sh
│   └── run_automl_reporter.sh
├── output/                         # 결과물 출력 디렉토리
├── .env.example                    # 환경변수 템플릿
├── .streamlit/config.toml          # Streamlit 설정
├── pyproject.toml                  # 프로젝트 메타데이터
├── requirements.txt
├── Procfile                        # Cloud Run 실행 명령
├── Dockerfile
└── docker-compose.yml
```

---

## 설치 (가상환경 포함)

저장소 루트에서 아래 명령으로 분석 환경을 분리할 수 있습니다. 패키지 버전은 [requirements.txt](requirements.txt)에 고정되어 있습니다. 설치 도중 버전 호환 오류가 나면 해당 패키지의 Python 버전 요구사항을 확인하세요.

```bash
# 1. 가상환경 생성 및 활성화
python -m venv .venv
source .venv/bin/activate

# 2. 의존성 설치 (requirements.txt는 전 항목 == 고정)
pip install -r requirements.txt

# 3. 환경변수 — 선택 기능을 쓸 때만 필요
cp .env.example .env
# 값을 채우지 않아도 샘플 데이터 흐름은 그대로 동작한다
```

한글 워드클라우드·PDF에는 한글 TrueType 폰트가 필요하다. 없으면 그래프의
한글이 □ 로 깨진다. Debian/Ubuntu 계열은 아래로 설치한다.
(Streamlit Community Cloud는 저장소의 `packages.txt` 를 읽어 자동 설치한다.)

```bash
sudo apt-get install fonts-nanum
```

PyCaret을 사용하려면 별도 설치가 필요하다.

```bash
pip install pycaret
```

---

## 환경변수

선택 기능을 쓸 때만 `.env.example`을 `.env`로 복사하고 필요한 항목을 채우세요. 기본값은 [설정 코드](shared/config.py)를 기준으로 적었습니다. 실제 키를 저장소나 보고서에 넣지 마세요.

| 변수 | 기본값 | 설명 |
|------|--------|------|
| `LOG_LEVEL` | `INFO` | 로그 레벨 (DEBUG, INFO, WARNING, ERROR) |
| `OUTPUT_DIR` | `./output` | 결과물 출력 경로 |
| `REPORT_AUTHOR` | `jinyoung-toolkit` | PDF 리포트 작성자명 |
| `CHROME_DRIVER_PATH` | `/usr/local/bin/chromedriver` | ChromeDriver 실행 경로 |
| `CRAWL_DELAY_SECONDS` | `1.5` | 크롤링 요청 간 대기 시간(초) |
| `MAX_RETRIES` | `3` | 크롤링 재시도 횟수 |
| `REQUEST_TIMEOUT` | `30` | HTTP 요청 타임아웃(초) |
| `ANTHROPIC_API_KEY` | — | `crawl --auto-infer`의 외부 모델 호출에 사용. URL이 전달되며 비용이 발생할 수 있습니다. |
| `SELECTOR_INFERENCE_MODEL` | `claude-haiku-4-5-20251001` | 수집할 위치를 추론하는 모델 |
| `PUBLIC_DATA_API_KEY` | — | 인증이 필요한 공공데이터 API용 키 |
| `OPENAI_API_KEY` | — | 선택 설정. 기본 리뷰 분석은 평점과 키워드를 사용합니다. |
| `SENTIMENT_MODEL` | `gpt-4o-mini` | LLM 감성분석 모델명 |
| `SENTIMENT_BATCH_SIZE` | `10` | LLM 배치 크기 |
| `RANDOM_SEED` | `42` | ML 랜덤 시드 |
| `TEST_SIZE` | `0.3` | 테스트셋 비율 |
| `GCP_PROJECT_ID` | — | Cloud Run 배포 시 GCP 프로젝트 ID |
| `GCP_REGION` | `asia-northeast3` | Cloud Run 리전 |

---

## 실행

### 1. Streamlit (웹 UI)

```bash
streamlit run app.py
```

브라우저에서 `http://localhost:8501` 접속 후 사이드바에서 도구를 선택한다.

### 2. CLI — 리뷰 분석기

```bash
python -m review_analyzer --help
```

[리뷰 분석 CLI](review_analyzer/cli.py)는 `list-presets`, `crawl`, `analyze`, `full`, `compare`를 제공합니다. CSV가 있으면 `analyze`만 실행해도 됩니다.

#### `list-presets` — 프리셋 목록 조회

```bash
python -m review_analyzer list-presets
```

목록의 이름을 `--preset`에 사용합니다. 실제 사용 가능 여부는 대상 사이트와 설치한 드라이버에 따라 달라집니다. `selenium`을 쓰는 경우 별도 설치가 필요합니다.

#### `crawl` — 크롤링 전용

| 옵션 | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|:----:|------|
| `--preset` | str | — | 조건부 | 프리셋 이름. `--auto-infer`를 사용할 때만 생략 가능 |
| `--urls` | str (복수) | — | O | 대상마다 `--urls` 옵션을 반복합니다. |
| `--output` | Path | `./output` | | 출력 디렉토리 |
| `--max-pages` | int | `100` | | 최대 페이지 수 |
| `--driver` | str | `httpx` | | 드라이버 (`httpx` / `selenium` / `api`) |

```bash
# 예시 URL은 수집이 허용된 실제 페이지로 바꿔 주세요.
python -m review_analyzer crawl \
  --preset naver_shopping \
  --urls "https://shopping.naver.com/..." \
  --max-pages 50 \
  --output ./output/naver

# 여러 URL 동시 크롤링
python -m review_analyzer crawl \
  --preset coupang_reviews \
  --urls "https://coupang.com/product/1" --urls "https://coupang.com/product/2" \
  --driver selenium
```

#### `analyze` — CSV 분석 전용

| 옵션 | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|:----:|------|
| `--input` | Path | — | O | 입력 CSV 파일 경로 |
| `--output` | Path | `./output` | | 출력 디렉토리 |
| `--text-column` | str | `content` | | 텍스트 컬럼명 |
| `--rating-column` | str | `rating` | | 평점 컬럼명 (없으면 `none`) |
| `--sentiment-mode` | str | `auto` | | `auto`, `rating`, `keyword` 중 선택 |
| `--report` / `--no-report` | bool | `True` | | PDF 리포트 생성 여부 |
| `--package` / `--no-package` | bool | `True` | | 원본·정제 자료와 분석 결과를 폴더에 함께 저장 |

```bash
# 기본 분석 (리포트 + 패키지 포함)
python -m review_analyzer analyze --input reviews.csv

# 커스텀 컬럼 지정, 리포트만 생성
python -m review_analyzer analyze \
  --input data.csv \
  --text-column "review_text" \
  --rating-column "score" \
  --no-package
```

기본 설정에서는 `output/report.pdf`와 `output/reviews/`가 저장 대상입니다. [결과 폴더](shared/delivery.py)에는 원본 CSV도 들어가므로 외부 공유 전에 파일과 개인정보를 확인하세요.

#### `full` — 크롤링 + 분석 일괄

| 옵션 | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|:----:|------|
| `--preset` | str | — | O | 프리셋 이름 |
| `--urls` | str (복수) | — | O | 크롤링 대상 URL |
| `--output` | Path | `./output` | | 출력 디렉토리 |

```bash
python -m review_analyzer full \
  --preset naver_shopping \
  --urls "https://shopping.naver.com/..." \
  --output ./output/full_run
```

#### `compare` — 제품별 리뷰 비교

같은 프리셋을 적용할 기준 제품과 비교 제품을 지정합니다. `--competitor-url`은 제품마다 한 번씩, 최대 세 번 지정합니다. 자세한 옵션은 `python -m review_analyzer compare --help`에서 확인하세요.

### 3. CLI — AutoML 리포트

```bash
python -m automl_reporter --help
```

2개 서브커맨드를 제공한다.

#### `inspect` — 데이터 프로파일링

| 옵션 | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|:----:|------|
| `--input` | Path | — | O | 입력 CSV 파일 경로 |

```bash
python -m automl_reporter inspect --input data.csv
```

[표 데이터 CLI](automl_reporter/cli.py)는 데이터 크기, 열별 자료형과 결측치 등 입력 상태를 확인하는 기능을 제공합니다.

#### `run` — AutoML 파이프라인

| 옵션 | 타입 | 기본값 | 필수 | 설명 |
|------|------|--------|:----:|------|
| `--input` | Path | — | O | 입력 CSV 파일 경로 |
| `--target` | str | `None` | | 타겟 컬럼명 (생략 시 군집화 모드) |
| `--output` | Path | `./output` | | 출력 디렉토리 |
| `--top-n` | int | `5` | | 비교할 상위 N개 모델 수 |
| `--task-type` | str | 자동 감지 | | 태스크 유형 강제 지정 |
| `--report` / `--no-report` | bool | `True` | | PDF 리포트 생성 여부 |

`--task-type` 허용값: `binary_classification`, `multiclass_classification`, `regression`, `clustering`

```bash
# 자동 감지 (타겟 컬럼 지정)
python -m automl_reporter run --input data.csv --target churn

# 상위 10개 모델 비교, 회귀 강제
python -m automl_reporter run \
  --input sales.csv \
  --target revenue \
  --top-n 10 \
  --task-type regression \
  --output ./output/sales

# 군집화 (타겟 없음)
python -m automl_reporter run --input customers.csv
```

실행 후 표시되는 요약에서 분석 유형, 선택한 모델명, 평가한 모델 수와 지표를 확인합니다. 평가값은 입력 데이터와 설정에 따라 달라집니다.

### 4. 쉘 스크립트

```bash
bash scripts/run_review_analyzer.sh
bash scripts/run_automl_reporter.sh
```

### 5. 출력 파일 요약

| 도구 | 출력물 | 설명 |
|------|--------|------|
| 리뷰 분석기 `analyze` | `report.pdf`와 입력 파일명에서 확장자를 뺀 이름의 폴더 | 원본, 정제 자료, 분석 결과, 보고서 |
| 리뷰 분석기 `compare` | `comparison_report.pdf` | 제품 간 비교 보고서 |
| AutoML `run` | `automl_report.pdf`, `best_model.pkl` | 모델 비교 보고서와 선택한 모델 |

---

## Docker 실행

[Dockerfile](Dockerfile)은 빌드 경로 전체를 복사합니다. 빌드 전 `.env`와 개인 데이터가 포함되지 않도록 [제외 목록](.dockerignore)을 확인하세요. [Compose 설정](docker-compose.yml)은 `output/`을 호스트와 공유합니다.
```bash
docker compose up --build
```

`http://localhost:8501` 에서 접속 가능하다.

---

## Streamlit Community Cloud 배포

Streamlit Community Cloud에서 사용할 저장소와 진입 파일은 아래와 같습니다.

| 항목 | 값 |
|---|---|
| Repository | `zln02/jinyoung-toolkit` |
| Branch | `master` |
| Main file path | `app.py` |
| Python version | 3.11 |

배포 시 Streamlit Cloud가 자동으로 읽는 파일:

- `requirements.txt` — 파이썬 의존성 (전 항목 `==` 고정)
- `packages.txt` — apt 패키지. 한글 폰트(`fonts-nanum`)를 설치해
  워드클라우드·PDF의 한글이 깨지지 않게 한다
- `.streamlit/config.toml` — 테마 설정

CSV 예제를 실행할 때 외부 서비스의 키는 필요하지 않습니다.
크롤링·LLM 셀렉터 추론까지 쓰려면 앱 설정의 Secrets에 `.env.example` 의 키를
같은 이름으로 넣으면 된다.

---

## Cloud Run 배포

```bash
gcloud builds submit --tag gcr.io/PROJECT_ID/jinyoung-toolkit
gcloud run deploy jinyoung-toolkit \
  --image gcr.io/PROJECT_ID/jinyoung-toolkit \
  --port 8501 \
  --allow-unauthenticated
```

`PROJECT_ID`를 배포할 프로젝트 ID로 바꾸세요. 예제의 `--allow-unauthenticated`는 로그인 없이 서비스를 이용할 수 있게 합니다. 공개 범위를 먼저 확인하세요.

---

## 테스트

```bash
pytest -v --cov
```

---

## 라이선스

MIT

---

## 2026-05-28 업데이트 (요약)

> 아래는 당시 변경 기록입니다. 현재 동작은 입력 데이터와 실행 환경에서 확인하세요.

### 리뷰 분석기 (`review_analyzer`)
- **감성 분석 개선**: `SentimentConfig` 도입 — `auto`(평점 우선, 실패 시 키워드 fallback) / `rating` / `keyword` 3모드 + 부정어 반전 처리. 평점이 `"만족도 : 100%"`처럼 비표준이라 모두 중립으로 떨어지던 버그 수정. UI에 "고급 설정"(분석 방식·평점 척도·긍부정 경계 슬라이더) 추가.
- **🔬 고급 분석 탭 신설** (`review_analyzer/advanced_analyzer.py` + `ui/advanced_tab.py`):
  - TF-IDF 기반 **KMeans 군집화** (silhouette로 k 자동 선택, 클러스터별 대표 키워드·대표 리뷰)
  - **LDA 토픽 모델링** (sklearn)
  - **PCA / t-SNE 2D 시각화** (plotly 산점도)
  - **통계 요약** (silhouette·길이 분포·평점×감성 교차표)
- **다중 키워드 검색 크롤**: 검색형 프리셋(예: `naver_blog`)에서 키워드를 줄바꿈/쉼표로 여러 개 입력 → 각각 크롤 후 `_keyword` 컬럼으로 합쳐 반환.
- **공공데이터 API 인프라**: `APIDriver`에 `query_params` + 쿼리 인증(`auth_param`) 지원, `config.public_data_api_key`(.env) 폴백, `presets/public_data_example.yaml` 템플릿 추가 → data.go.kr 같은 공공 API를 같은 프리셋 패턴으로 수집.

### AutoML 리포트 (`automl_reporter`)
- **업로드 오류 수정**: 한글 엑셀 CSV(cp949/euc-kr) 인코딩 폴백(`utf-8-sig→cp949→euc-kr→utf-8`), `runner`의 BOM 처리(`encoding="utf-8-sig"`)로 컬럼명 오염 KeyError 해결.
- **'📝 텍스트 피처 포함' UI 옵션 추가**: 수치 컬럼이 부족한 텍스트 위주 데이터(리뷰 등)에서 텍스트 컬럼을 TF-IDF로 변환해 모델 입력에 사용. 비수치 데이터 명시적 가드 + 친절한 에러 메시지.
- 텍스트 열을 포함한 분석 예제는 `samples/automl_text_demo.csv`를 참고하세요.

### 메인 허브 (`app.py`)
- **익명 이용 현황 집계** (`shared/visitor_stats.py`): IP·식별자 미저장. 세션 기반 SQLite 카운터로 누적/오늘 접속·분석 실행 횟수 + 최근 활동 시각을 사이드바와 홈 상단에 표시.

### 검증 문서
- `CRAWLING_AUDIT_REPORT.md`에 수집 기능을 점검한 항목이 있습니다.
- `SITE_VERIFICATION.md`에 프리셋별 확인 환경과 당시 제약이 정리돼 있습니다.

