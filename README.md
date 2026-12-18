# ARTEL

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-29495A?style=flat-square&logo=electron&logoColor=white)

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring WebFlux](https://img.shields.io/badge/Spring%20WebFlux-327446?style=flat-square&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-528321?style=flat-square&logo=springsecurity&logoColor=white)
![R2DBC](https://img.shields.io/badge/R2DBC-27796B?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-17695B?style=flat-square)
![Anthropic](https://img.shields.io/badge/Anthropic-423733?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-222222?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-35495E?style=flat-square)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-D82C20?style=flat-square&logo=redis&logoColor=white)
![S3 API](https://img.shields.io/badge/S3%20API-3F772C?style=flat-square)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-196AC2?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-24292F?style=flat-square&logo=github&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-B32D27?style=flat-square&logo=jenkins&logoColor=white)
![NGINX Proxy Manager](https://img.shields.io/badge/NGINX%20Proxy%20Manager-B73057?style=flat-square&logo=nginxproxymanager&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## 프로젝트 개요

**ARTEL** — QA 에이전트가 Unity 게임을 플레이하고 케이스별 판정과 실행 기록을 남기는 테스트 도구

[ARTEL 서비스](https://artel.kr) · [실행 사례](#qa-example) · [시스템 구성](#architecture) · [운영 배포](#deployment) · [핵심 설계](#qa-implementation) · [Docker 설치](#setup)

### 핵심 특징

- **게임 조작** — Unity 상태와 화면을 읽고 클릭·키 입력으로 여러 장면에 걸친 테스트 수행
- **판정 검토** — Replay Studio에서 케이스별 녹화 구간과 실행 로그 대조
- **[결함 보고](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/reporting_tools.py#L193-L203)** — 테스트 실패 시 이슈 자동 생성. 추가 결함은 `report_issue`로 심각도·기대 동작·실제 동작·재현 순서 기록
- **Unity 연동** — Package Manager로 SDK 설치. 에디터와 개발 빌드에서 동작하며 출시 빌드에서는 제외

<a id="qa-example"></a>

## WordVenture QA 실행 사례

- **[WordVenture 테스트](https://github.com/project-artel/artel/blob/72e066aec6b700967e4bc389b313a6b23eafd2d2/README.md#L15-L19)** — 2026년 11월 4일, 타이틀 화면에서 에이전트가 실행 순서 선택
- **검증 대상** — 전투 중 설정 메뉴, 첫 클리어 보상, HP 소진 후 게임 오버 전환 등

| 실행 기록 | 테스트 케이스 | 통과 | 전체 실행 상태 |
| --- | --- | --- | --- |
| WordVenture QA run 12 | 16개 | 9개 | 실패 |

- **검토 예시** — Replay Studio에서 `TC-001` 선택 후 0:31–1:49 구간의 타이틀 화면과 조작 로그 대조

<a id="architecture"></a>

## 시스템 아키텍처

![콘솔에서 요청한 테스트를 Orchestration 서버가 QA Agent에 전달합니다. 에이전트는 서버를 통해 Unity SDK에 입력을 보내고 화면과 게임 상태를 조회합니다.](docs/architecture/artel-system.svg)

### QA 에이전트 구조

![LangChain 에이전트가 테스트 계획을 받아 도구를 호출하고 Orchestration 서버를 거쳐 Unity를 조작하며 화면을 관찰하는 구조](docs/architecture/artel-agent.svg)

[실행 계획](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L293-L302) · [에이전트 실행](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L837-L887) · [도구 구성](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/__init__.py#L47-L86) · [단계별 호출 제어](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/__init__.py#L108-L112) · [매크로 실행](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/macro_tools.py#L605-L659)

### 기술 스택과 저장소 구조

- **Git 서브모듈** — ARTEL 서비스와 Unity SDK를 저장소별로 관리

| 구성 요소 | 역할 |
| --- | --- |
| [artel-home](artel-home) | React 기반 테스트 케이스 관리, QA 실행, Replay Studio |
| [artel-orchestration-server](artel-orchestration-server) | QA 실행 관리, SDK와 QA agent 간 요청 중계 |
| [artel-agent-server](artel-agent-server) | Python과 FastAPI를 이용한 게임 상태 관찰, 다음 행동과 테스트 결과 판단 |
| [artel-sdk](artel-sdk) | Unity 상태 수집, 화면 캡처, 클릭과 키 입력 전달 |
| [artel-cli](artel-cli) | 터미널에서 QA 실행과 결과 조회 |

<a id="deployment"></a>

## 운영 배포 아키텍처

![Vercel이 웹 콘솔을 제공하고 Nginx Proxy Manager가 API와 WebSocket 요청을 Orchestration 서버로 전달하는 운영 배포 구성](docs/architecture/artel-deploy.svg)

- **[웹 콘솔](https://github.com/project-artel/artel-home/blob/d0bf59f5a4e862a05e67f08bc2304580b90c8a92/vercel.json#L1-L17)** — Vercel에서 `artel.kr`과 `/console`의 정적 파일 제공
- **[Nginx Proxy Manager](https://github.com/project-artel/artel-orchestration-server/blob/69fe2550e700832b1bdac1c1ba88ab3a90a92059/docs/deployment.md#L25-L56)** — API·로그인·WebSocket 요청을 Orchestration 서버의 8080 포트로 전달. 에이전트 전용 API는 Docker 내부망의 8081 포트에서만 처리
- **[Orchestration 배포](https://github.com/project-artel/artel-orchestration-server/blob/69fe2550e700832b1bdac1c1ba88ab3a90a92059/Jenkinsfile#L164-L186)** — Jenkins가 커밋과 Docker 이미지 ID를 함께 기록. [운영 승인 후](https://github.com/project-artel/artel-orchestration-server/blob/69fe2550e700832b1bdac1c1ba88ab3a90a92059/ci/Jenkinsfile.cd#L54-L94) 더 최신 빌드가 있는지 다시 확인하고 검증한 이미지 배포
- **[QA Agent 배포](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/Jenkinsfile#L49-L111)** — 테스트 통과 후 런타임 이미지를 빌드하고 Docker 내부망에 컨테이너 실행

<a id="qa-implementation"></a>

## 핵심 설계

<a id="qa-results"></a>

### 1. 연쇄 실패를 줄이기 위한 테스트 순서 선택

- **원인** — 고정 순서에서는 앞선 전투에 막히면 뒤의 테스트를 시작할 수 없어 미실행 항목까지 실패로 보고
- **[자유 순서 실행](https://github.com/project-artel/artel-agent-server/blob/c5593ba59695754eead2934af993d0bc80213487/app/agents/qa/runner.py#L268-L301)** — 에이전트가 각 테스트의 시작 조건을 보고 실행 순서와 조작 방법을 선택
- **[미도달 검사](https://github.com/project-artel/artel-agent-server/blob/c5593ba59695754eead2934af993d0bc80213487/app/agents/qa/tools/reporting_tools.py#L422-L450)** — 실패 보고 시 테스트 화면에 도달하지 못했을 가능성이 높으면 판정을 보류하고 케이스당 최대 두 번 재시도 요청

[실행 순서 비교 실험](https://github.com/project-artel/artel-agent-server/pull/229) · 같은 모델과 게임 빌드에서 21개 케이스를 방식별 5회 실행하고 케이스별 마지막 판정을 정답과 대조

| 측정 항목 | 고정 순서 `ORDERED` · 25단계 | 자유 순서 `FREE` · 21단계 |
| --- | ---: | ---: |
| 실행당 정답과 일치한 케이스 | 12.8개 | 15.2개 |
| 통과할 케이스를 실패로 보고한 횟수 | 26건 | 9건 |
| 미판정 | 0건 | 6건 |
| 평균 실행 시간 | 7분 2초 | 9분 27초 |

고정 순서에서 발생한 실패 오판 26건 중 18건이 첫 두 실행의 전투 구간에 집중됐고, 나머지 세 실행에서는 두 방식의 차이가 작았습니다.

### 2. 화면 이력 축약으로 LLM 입력 비용 절감

- **원인** — 조작할 때마다 반환된 화면 정보가 대화에 쌓여 다음 호출에도 반복 전송
- **[화면 이력 축약](https://github.com/project-artel/artel-agent-server/blob/5c4ece1df69c9202cbc292092b2f1e543b02cba9/app/agents/qa/context.py#L159-L183)** — 프롬프트 앞부분을 매번 바꾸지 않도록 화면이 8개를 넘을 때만 최신 화면만 남기고 이전 화면은 짧은 참조로 일괄 대체
- **[매크로 응답](https://github.com/project-artel/artel-agent-server/blob/5c4ece1df69c9202cbc292092b2f1e543b02cba9/app/agents/qa/tools/macro_tools.py#L108-L125)** — 중간 조작은 실행 내역만 기록하고 매크로가 멈추거나 끝날 때 화면을 한 번 첨부

[입력 비용 비교 실험](https://github.com/project-artel/artel-agent-server/pull/212) · 모델, 프롬프트, 게임 빌드를 고정하고 24단계 시나리오를 버전별로 로컬에서 3회 실행

| 측정 항목 | 기존 방식 `v16` | 화면 이력 축약 `v18` |
| --- | ---: | ---: |
| 호출당 평균 입력 토큰 | 94,257 | 35,543 |
| 입력 캐시 적중률 | 97.3~98.6% | 91.5~93.9% |
| 실행당 평균 비용 | $0.126 | $0.077 |
| 의도한 실패 5건 중 발견한 수 | 5건, 5건, 5건 | 3건, 5건, 5건 |

호출당 입력 토큰은 **62%**, 실행당 비용은 **39%** 줄었습니다. 이력을 축약한 직후에는 프롬프트 캐시를 재사용하지 못해 비용 감소 폭이 더 작았습니다.

### 3. 담당자가 수정한 판정을 다음 테스트에 반영

- **오판 사례** — 조합 영역이 열리지 않았는데도 버튼 클릭만으로 통과 판정
- **[검토 기록 반영](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L257-L284)** — 다음 실행의 검증 단계에 이전 빌드, 에이전트 판정, 담당자 수정 판정과 사유를 함께 전달
- **재판정** — 빌드가 바뀌면 이전 결함이 수정됐을 수 있어 현재 화면을 보고 판정

[판정 이력 전달 테스트](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/tests/test_qa_human_review.py#L11-L39)

```python
def test_ordered_plan_carries_the_review_on_the_verification_step() -> None:
    text = _plan(_scenario("ORDERED", [REVIEW]))
    assert HUMAN_REVIEW_RULE in text
    assert _items(text)[0]["human_review"] == [
        {"ai_said": "passed", "person_decided": "failed", "note": "클릭만 하고 영역이 안 열렸다", "build": "1.0"}
    ]
```

- **[판정 이력 관리](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L77-L95)** — 통신 재시도에는 같은 시도 ID를 사용하고, 같은 케이스를 다시 실행하면 새 ID를 발급해 이전 판정 보존

## 테스트 설계

- **[WordVenture 벤치마크](benchmarks/README.md)** — 케이스 35개, 시나리오 4개
- **평가 항목** — 의도적으로 달성할 수 없는 조건을 포함해 실제 수행 여부와 에이전트 판정의 정확도를 따로 집계

| 시나리오 | 확인할 동작 |
| --- | --- |
| 저장과 초기화 | 게임 상태의 저장·초기화 시점 |
| 상세 지시 | 단계별 힌트에 따라 평원 완료 |
| 중간 수준 지시 | 힌트 없이 평원과 바다에서 절차 재현 |
| 목표만 제시 | 에이전트가 순서를 정해 엔딩까지 진행 |

## 샘플 게임

| 게임 | 프로젝트 | 설명 |
| --- | --- | --- |
| ArcaneCasters | [Unity 클라이언트](samples/arcanecasters/arcanecasters-client) · [Lobby 서버](samples/arcanecasters/arcanecasters-lobby) · [Game 서버](samples/arcanecasters/arcanecasters-game) | 카드 기반 대전 게임 |
| Match 3 Unity | [Unity 프로젝트](https://github.com/project-artel/match3-unity) | 같은 종류의 타일을 맞추는 매치 3 퍼즐 |
| Survivors Roguelike Kit | [Unity 프로젝트](https://github.com/project-artel/survivors-roguelike-kit) | 생존형 로그라이크 게임 템플릿 |
| Living Dead FPS | [Unity 프로젝트](https://github.com/project-artel/living-dead-fps-3d-shooting-game) | 3D 좀비 FPS |
| WordVenture | [Unity 프로젝트](https://github.com/project-artel/word-venture) | 단어와 카드를 사용하는 턴제 전투 게임 |

<a id="setup"></a>

## 설치와 로컬 개발

### Docker로 셀프 호스팅

[Docker Compose 구성](deploy/docker-compose.yml) · [Caddy 라우팅](deploy/docker-compose.yml#L207-L229)

- **준비물** — Docker, Docker Compose 2.23.1 이상, OpenSSL, `curl` 또는 `wget`
- **실행** — 루트에서 [설치 스크립트](deploy/install.sh)로 별도 폴더에 설정 파일 생성 후 컨테이너 시작

```sh
ARTEL_DEPLOY_SOURCE_DIR="$PWD/deploy" sh deploy/install.sh --dir "$HOME/artel-local" --no-start
cd "$HOME/artel-local"
docker compose pull
docker compose up -d
docker compose ps
```

- **관리자 생성** — 외부 접속 허용 전 [로컬 콘솔](http://localhost:8088)에서 첫 계정 가입. 첫 가입자에게 관리자 권한 부여
- **모델 설정** — [관리자 설정](http://localhost:8088/admin/settings)에서 제공자 API 키 등록
- **보안** — 자동 생성된 비밀 키를 포함하는 `docker-compose.yml`은 별도 백업하고 커밋 금지. 포트 변경과 중지 방법은 [Docker 설치 안내](deploy/README.md) 참고

### Unity 연결과 소스 개발

- **게임 연결** — [Unity SDK 설치 안내](https://github.com/project-artel/artel-sdk#install)
- **소스 개발** — 루트에서 서브모듈 초기화 후 [개발 명령어 안내](DEV_TOOL.md) 참고

```sh
git submodule update --init --recursive
```
