# 풀싹 | AutoPress

**지역신문의 기사·사진·광고 영역을 기존 지면 양식에 맞춰 배치하고, 편집자가 초안을 검수해 최종본을 만들 수 있도록 돕는 AI 조판 도구입니다.**

현재 작업 중인 Repository

https://github.com/Jaiwooyu/designcraft

[설치 및 실행](#설치-및-실행-방법) · [첫 지면 만들기](#첫-지면-만들기) · [팀 소개](#팀-소개)

## 프로젝트 개요

### 풀고자 하는 사회 문제

풀뿌리 언론은 전국 단위 매체가 세밀하게 다루기 어려운 지역의 생활 정보와 주민의 목소리를 기록합니다. 풀뿌리 언론은 자칫 대형 언론에 묻힐 수 있는 지역의 작은 목소리까지 알릴 수 있는 거의 유일한 창구 중 하나입니다.하지만, 풀뿌리 언론과 같은 소규모 편집국에서는 제한된 인력으로 취재와 원고 작성, 자료 정리, 조판까지 맡습니다. 발행 때마다 기사, 사진, 광고를 정해진 지면에 맞춰 배치하다 보면 취재와 기사에 쓸 시간이 줄어듭니다.

옥천신문 편집국과의 인터뷰를 통하여 옥천 신문을 비롯한 풀뿌리 언론의 가장 큰 문제점은 인력 부족으로 확인하였습니다. 그 중에서도 가장 큰 병목은 자료 정리와 작성된 기사를 적절하게 배치하는 **조판 작업**이 가장 큰 병목으로 드러났습니다. 이 결과를 바탕으로 **KAIST 풀싹** 팀에서는 편집국에서 가장 큰 병목이자, 매주 반복되는 **조판 작업**을 우선 지원하기로 했습니다.

### 해결책과 특장점

풀싹은 오픈소스 조판 엔진 DesignCraft에 지역신문 편집 흐름을 더한 웹 편집실입니다.

| 특징 | 편집실에서 할 수 있는 일 |
| --- | --- |
| 기존 신문 양식 분석 및 재사용 | 여러 호의 IDML에서 실제 면 번호가 같은 지면끼리 비교해 지면 크기, 단 구성, 여백, 글꼴, 사진·광고 배치 사례를 면별 가이드에 기록합니다. 새 지면은 기준 사례에서 추출한 빈 IDML 템플릿으로 시작합니다. |
| 기사와 사진을 고려한 배치 | 편집국이 정한 기사 우선순위, 본문 글자 수, 사진이 지면에서 차지하는 크기를 기준으로 초안을 만듭니다. 편집 모델을 연결하면 자동 배치 계획을 요청할 수 있으며, 직접 작성한 배치 계획 JSON도 제출할 수 있습니다. |
| 원고 및 사진 관리 | TXT, DOCX, HWP 5.x, HWPX 원고와 JPG·PNG 사진을 ZIP으로 일괄 등록할 수 있습니다. 옥천신문 편집 작업자는 권한 설정 후 Synology NAS의 호수별 폴더에서 사진을 골라 원고에 연결할 수 있습니다. |
| PDF 검수와 최종본 채택 | 시도별 PDF에서 여백, 본문 넘침, 사진 배치, 글꼴 등을 확인하고 수정하거나 검수한 시도를 채택합니다. 최종 ZIP에는 IDML·PDF·PNG와 검수 기록이 포함됩니다. |
| 웹 게시용 자료 준비 | 채택한 지면에서 기사를 선택하고 웹에 사용할 사진의 순서를 정한 뒤, 기사 TXT와 원본 사진을 다운로드할 수 있습니다. |

같은 23면이라도 호마다 사진 크기나 광고 위치가 다를 수 있어, 공통 속성과 배치 변형을 가이드에 함께 보존합니다. 신문 전체에 적용할 편집 규칙과 면별 예외는 편집자가 작성합니다. 분석에서 관찰한 배치 사례는 가이드의 근거로 남습니다.

### 기대 효과

- 자료 준비와 초안 조판에 드는 반복 작업을 줄여 편집국이 취재와 기사 검토에 더 많은 시간을 쓸 수 있도록 돕습니다.
- 편집국의 지면 양식과 배치 기준을 다음 호에도 재사용할 수 있게 하고, 수정 이력과 최종본 채택 근거를 남깁니다.
- 인쇄 지면에 사용한 기사와 사진을 웹 게시용으로 다시 정리하는 부담을 줄입니다.


## 설치 및 실행 방법

### Docker로 실행

Git, Linux 컨테이너를 사용할 수 있는 Docker Engine 또는 Docker Desktop, Docker Compose 2.24.4 이상이 필요합니다.

```sh
git clone https://github.com/Jaiwooyu/designcraft.git
cd designcraft
docker compose config --quiet
docker compose up -d --build --wait
```

브라우저에서 [http://127.0.0.1:8080](http://127.0.0.1:8080)을 엽니다. 첫 실행에서는 의존성을 설치하고 Rust 렌더러를 빌드합니다. 한글 지면을 테스트할 때는 사용 권한이 있는 TTF·OTF 글꼴을 **편집실 → 공통 폰트 등록**에서 올립니다.

### 소스에서 실행

Docker 없이 실행할 때는 Rust/Cargo(로컬 확인본 기준 Rust 1.95 이상), Python 3.11 이상, `uv`, Poppler의 `pdftoppm`, Node.js 22.12 이상과 npm이 필요합니다. 다음은 Windows PowerShell 기준입니다.

저장소 루트에서 백엔드를 실행합니다.

```powershell
cargo build -p designcraft-cli -p idml-render
$env:UV_PROJECT_ENVIRONMENT = "$PWD/tmp/venvs/editorial-api"
$env:UV_CACHE_DIR = "$PWD/tmp/uv-cache"
uv sync --project backend --locked
$env:DESIGNCRAFT_CLI_BIN = "$PWD/target/debug/designcraft-cli.exe"
$env:IDML_RENDER_BIN = "$PWD/target/debug/idml-render.exe"
uv run --project backend --locked python -m render_api
```

별도 터미널을 열고 같은 저장소 루트에서 프론트엔드를 실행합니다.

```powershell
$env:npm_config_cache = "$PWD/tmp/npm-cache"
npm --prefix frontend ci
npm --prefix frontend run dev
```

브라우저에서 [편집실](http://127.0.0.1:5173/)을 엽니다. 백엔드 API 문서는 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)에서 확인할 수 있습니다. macOS·Linux에서는 실행 파일 경로에서 `.exe`를 빼고 환경 변수를 해당 셸 문법으로 설정합니다.

### 첫 지면 만들기

1. **편집실**에서 프로젝트를 만들고 기존 신문의 IDML 파일 또는 IDML이 포함된 InDesign 패키지 ZIP을 등록합니다. 참고 PDF는 지면 검토에 사용합니다.
2. **자료·템플릿**에서 사용할 면의 템플릿을 추출·등록하고 광고 자리를 확인합니다. **원고 보관함**에서 기사와 사진을 등록합니다.
3. **편집 규칙**에서 공통 규칙과 필요한 면별 예외를 입력합니다. **새 지면 만들기**에서 호수, 면, 사용할 원고·사진과 광고를 선택합니다.
4. **연결 설정 → 편집 모델**에서 OpenAI 또는 Anthropic API 키를 등록한 뒤 자동 편집을 시작합니다. 키 없이 사용하려면 **편집 자료 받기**에서 계획 스키마를 내려받아 배치 계획 JSON을 제출합니다.
5. 지면 초안을 PDF로 확인하고 검수 기록을 저장한 뒤 결과를 채택합니다. 최종 지면 ZIP이나 웹 게시용 기사·사진을 내려받습니다.

옥천신문 NAS를 사용하려면 HTTPS 배포 서버에서 작업자 접근 설정을 적용합니다. 작업자는 편집실에 로그인한 뒤 **원고 보관함 → 직접 입력 → 옥천신문 NAS에서 사진 가져오기**에서 사용 권한이 있는 NAS 계정으로 연결합니다. 서버 설정과 외부 폰트 연결 방법은 [배포 안내](https://github.com/Jaiwooyu/designcraft/blob/main/deploy/README.md)를 참고하세요.

## 연관 자료

- [풀싹 프로젝트 소스](https://github.com/Jaiwooyu/designcraft)
- [웹 편집실 개발 안내](https://github.com/Jaiwooyu/designcraft/blob/main/WEB.md) · [백엔드 API 안내](https://github.com/Jaiwooyu/designcraft/blob/main/backend/README.md)
- [DesignCraft 오픈소스 프로젝트](https://github.com/storytold/designcraft)
- [옥천신문 공식 사이트](https://www.okinews.com/)
- [테크포임팩트 캠퍼스 소개](https://www.kakaocorp.com/page/detail/10747)
- 최종 발표 자료 — 준비 중

## 팀 소개

테크포임팩트 **풀싹** 팀은 옥천신문 편집국과 함께 지역신문 조판 업무를 지원하는 도구를 개발했습니다.

| 팀원 | 역할 | 이메일 |
| --- | --- | --- |
| 이찬영 | 프로젝트 총괄·기획 | lcy020417@kaist.ac.kr |
| 권남윤 | UI·UX디자인·백엔드 | yuni0725@kaist.ac.kr |
| 김민석 | 기획·백엔드 | dbrlrhdwk@kaist.ac.kr |
| 김태정 | 기획·UI·UX 디자인 | taejung07@kaist.ac.kr |
| 유재우 | 프론트엔드·백엔드 | wodnjack@kaist.ac.kr |
| 정세준 | 프론트엔드·백엔드 | sejunisbest@kaist.ac.kr |

**카카오 멘토**
- **김경태(simon)** · kakao
- **손지훈(david)** · kakao mobility
- **서민주(summer)** · kakao
- **소병욱(tan)** · kakao healthcare

**펠로우**
- **황민호 옥천신문 대표** · 현장 문제 정의와 지면 초안 피드백.
