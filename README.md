# ARTEL

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## 프로젝트 개요

**ARTEL**은 QA 에이전트가 Unity 게임을 플레이하고 테스트 케이스별 결과를 기록하는 도구입니다.<br>
테스트 담당자는 Replay Studio에서 판정이 나온 순간으로 이동해 당시의 화면과 로그를 확인할 수 있습니다.

[ARTEL 서비스](https://artel.kr) · [실행 사례](#qa-example) · [시스템 구성](#architecture) · [배포 아키텍처](#deployment) · [구현 코드](#qa-implementation) · [실험 결과](#qa-results) · [Docker 설치](#setup)

### 핵심 특징

- **게임 조작** — 에이전트가 게임 화면과 Unity 상태를 읽고 클릭과 키 입력을 보냅니다.<br>
  메뉴에서 새 게임을 시작해 전투 중 설정을 여는 동작처럼 여러 화면에 걸친 작업을 수행합니다.
- **케이스별 검토** — 타임라인에서 검증 구간을 선택하면 실행 로그와 해당 구간에 남아 있는 녹화를 함께 볼 수 있습니다.
- **결함 보고** — 테스트 중 발견한 문제에 심각도와 재현 순서를 기록합니다.
- **Unity 연동** — Unity Package Manager로 설치한 SDK는 에디터와 개발 빌드에서 동작하며 출시 빌드에는 포함되지 않습니다.

<a id="qa-example"></a>

## WordVenture QA 실행 사례

2026년 11월 4일에 진행한 [WordVenture 테스트](https://github.com/project-artel/artel/blob/72e066aec6b700967e4bc389b313a6b23eafd2d2/README.md#L15-L19)에서 에이전트가 타이틀 화면부터 시작해 테스트 순서를 정했습니다.<br>
전투 중 설정 메뉴, 스테이지 첫 클리어 보상, HP 소진 후 게임 오버 전환 등이 검증 대상이었습니다.

| 실행 기록 | 테스트 케이스 | 통과 | 전체 실행 상태 |
| --- | --- | --- | --- |
| WordVenture QA run 12 | 16개 | 9개 | 실패 |

**결과 검토** — Replay Studio에서 `TC-001`을 선택하면 0:31–1:49 구간으로 이동합니다.<br>
이 구간의 타이틀 화면 녹화와 실행 로그를 대조해 에이전트가 어떤 화면을 보고 행동했는지 확인할 수 있습니다.

<a id="architecture"></a>

## 시스템 아키텍처

```mermaid
sequenceDiagram
    participant C as Console
    participant O as Orchestration Server
    participant A as QA Agent Server
    participant U as Unity + ARTEL SDK
    C->>O: QA 실행 요청
    O->>A: 테스트 케이스 전달
    loop 테스트 진행
        A->>O: 화면 조회 또는 입력 요청
        O->>U: SDK 명령 전달
        U-->>O: 화면과 게임 상태
        O-->>A: 관찰 결과
    end
    A-->>O: 케이스별 판정
    O-->>C: 실행 결과와 검토 기록
```

### 기술 스택과 저장소 구조

이 저장소는 ARTEL 서비스와 Unity SDK를 Git 서브모듈로 관리합니다.

| 구성 요소 | 역할 |
| --- | --- |
| [artel-home](artel-home) | React 기반 테스트 케이스 관리, QA 실행, Replay Studio |
| [artel-orchestration-server](artel-orchestration-server) | QA 실행 관리, SDK와 QA agent 간 요청 중계 |
| [artel-agent-server](artel-agent-server) | Python과 FastAPI를 이용한 게임 상태 관찰, 다음 행동과 테스트 결과 판단 |
| [artel-sdk](artel-sdk) | Unity 상태 수집, 화면 캡처, 클릭과 키 입력 전달 |
| [artel-cli](artel-cli) | 터미널에서 QA 실행과 결과 조회 |

<a id="deployment"></a>

## 배포 아키텍처

[Docker Compose 구성](deploy/docker-compose.yml)은 한 대의 호스트에서 ARTEL을 직접 운영하는 환경을 기준으로 합니다.<br>
점선은 이미지 배포, 실선은 실행 중인 서비스 사이의 통신을 나타냅니다.

```mermaid
flowchart TB
    subgraph publish["이미지 빌드와 배포"]
        CI["GitHub Actions"] -.->|Docker 이미지 게시| GHCR["GitHub Container Registry"]
    end
    Browser["브라우저"] -->|HTTP 8088| Proxy
    subgraph host["자체 호스팅 · Docker Compose"]
        Proxy["Caddy"] -->|화면| Console["Console · 8080"]
        Proxy -->|API · OAuth · WebSocket| Orch["Orchestration · 8080"]
        Proxy -->|서명된 파일 요청| Storage["MinIO · 9000"]
        Orch -->|QA 실행 요청| Agent["Agent Server · 8000"]
        Agent -->|내부 API · 8081| Orch
        Orch --> DB["PostgreSQL · pgvector"]
        Orch --> Cache["Valkey"]
        Orch -->|화면 캡처 저장| Storage
    end
    GHCR -.->|Compose pull| host
```

### 이미지 버전과 실행 재현

기본 구성은 `ghcr.io/project-artel`의 `console:develop`, `orchestration:develop`, `agent:develop`을 내려받습니다.<br>
[Agent Server 빌드 워크플로](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/.github/workflows/publish-container.yml#L41-L71)는 브랜치 이름과 40자리 커밋 SHA로 같은 이미지에 두 태그를 붙입니다.<br>
과거 QA 실행에 사용한 에이전트를 다시 띄울 때는 실행 기록의 SHA로 빌드를 지정할 수 있습니다.

### 외부 요청과 내부 통신

브라우저는 콘솔 주소 하나로 접속합니다. [Caddy 라우팅 설정](deploy/docker-compose.yml#L207-L229)은 경로에 따라 요청을 전달합니다.

| 요청 경로 | 대상과 처리 방식 |
| --- | --- |
| `/api/*`, `/oauth2/*`, `/login/oauth2/*`, `/ws/*` | Orchestration 서버의 8080 포트로 전달합니다. 에이전트가 쓰는 내부 API 포트 8081은 외부에 공개하지 않습니다. |
| `/artel/*` | MinIO에 전달합니다. 서명 검증에 필요한 경로와 `Host` 헤더를 유지합니다. |
| 그 외 경로 | Console에서 사용자 화면과 관리자 화면을 제공합니다. |

<a id="qa-implementation"></a>

## QA 에이전트의 실행과 판정 기록

예를 들어 전투 중 조합 버튼을 누르면 조합 영역이 열려야 한다고 가정합니다.<br>
버튼을 눌렀다는 로그만으로는 통과 여부를 결정할 수 없습니다.<br>
에이전트는 입력 후 화면을 확인하고, 담당자는 당시의 기록을 보며 그 판정을 검토합니다.

아래 코드는 [Agent Server의 공개 버전 `5050e2d`](https://github.com/project-artel/artel-agent-server/tree/5050e2d011f507bee28a119216b75594f8cea8aa)에서 발췌했습니다.

### 1. LLM에 현재 화면과 테스트 조건 전달

[실행 계획을 만드는 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L293-L302)는 시나리오에서 시작 조건(`precondition`), 조작 방법(`test_step`), 기대 결과(`expected`)를 읽습니다.<br>
Unity에서 받은 화면 정보가 이미 있다면 [첫 메시지에 포함해](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L813-L814) 모델이 같은 화면을 다시 요청할 필요를 줄입니다.

```python
if channel.scene.pulse.seen or channel.scene.frames > 0:
    first_message += "\n\n## Current screen\n\n" + ToolContext(channel, state, arch).answer("", [])
```

[러너의 에이전트 생성과 실행](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L837-L887)에서 모델에 도구와 시스템 프롬프트를 연결하고 `agent.astream`으로 진행 상황을 받습니다.<br>
실행을 비교할 때는 다음 메타데이터로 같은 모델을 썼는지, 프롬프트나 코드가 달라졌는지 확인합니다.

```python
"metadata": {
    "qa_try_id": channel.qa_try_id,
    "model": config.model,
    "language": config.language.value,
    "prompt_version": config.prompt_version,
    "agent_arch": config.agent_arch,
    "agent_fingerprint": config.agent_fingerprint,
    "git_sha": config.git_sha,
},
```

### 2. 재시도와 재검증을 구분한 판정 저장

보고 직후 네트워크가 끊겨 응답을 받지 못하면 같은 판정이 두 번 기록될 수 있습니다.<br>
반대로 담당자가 같은 케이스를 다시 검증할 때는 이전 시도도 남아야 합니다.

| 상황 | 서버 동작 |
| --- | --- |
| 시작 요청에 대한 응답을 받지 못함 | [시작 요청](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L77-L86)에 쓴 UUID를 보관해 재시도에 사용합니다. |
| 판정 보고 도중 통신 오류 발생 | [같은 요청 내용으로 재전송](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L65-L75)합니다. 최초 전송을 포함해 최대 3회 시도합니다. |
| 보고 완료 후 같은 케이스를 재검증 | 새 시도에 별도 ID를 부여합니다. [검증 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/tests/test_qa_case_evaluation.py#L124-L144)는 두 시도의 기록을 보존하고 마지막 판정이 보류라면 실패로 집계하지 않는지 확인합니다. |

[판정 보고 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L88-L95)는 시도 ID에 판정과 사유, 확인 항목, 증거를 연결합니다.<br>
보고가 성공한 뒤 해당 케이스를 진행 중인 목록에서 제거합니다.

```python
attempt_id = self.attempts[case_id]
async with httpx.AsyncClient(timeout=15) as client:
    await self.post(client, f"case-attempts/{attempt_id}/report",
        {"verdict": verdict, "reason": reason, "thought": thought, "checks": checks, "evidence": evidence, "usedKnowledgeIds": citations or [],
         "usedCheats": used_cheats, "activeBehaviors": active_behaviors,
         "rejectedKnowledgeIdCount": rejected_knowledge_id_count})
self.attempts.pop(case_id, None)
```

### 3. 담당자 검토와 다음 실행의 재판정

[검토 기록 테스트](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/tests/test_qa_human_review.py#L11-L39)는 조합 버튼을 눌렀지만 조합 영역이 열리지 않은 상황을 다룹니다.<br>
에이전트가 통과로 보고한 결과를 담당자가 실패로 수정했다면 다음 실행 계획에 아래 정보가 포함됩니다.

```python
def test_ordered_plan_carries_the_review_on_the_verification_step() -> None:
    text = _plan(_scenario("ORDERED", [REVIEW]))
    assert HUMAN_REVIEW_RULE in text
    assert _items(text)[0]["human_review"] == [
        {"ai_said": "passed", "person_decided": "failed", "note": "클릭만 하고 영역이 안 열렸다", "build": "1.0"}
    ]
```

[검토 기록을 읽는 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L257-L284)는 검토 기능이 켜져 있고 해당 케이스에 기록이 있을 때만 이전 판정을 전달합니다.<br>
게임이 업데이트되면 같은 입력의 결과도 바뀔 수 있어 모델은 이전 오판 사유를 참고하고 이번 화면에서 기대 결과를 다시 확인합니다.

### 4. 판정 이후 게임 조작법 기록

플레이와 판정에 집중하다 보면 다른 테스트에서도 쓸 수 있는 조작법을 기록하지 않고 넘어갈 수 있습니다.<br>
`lite`와 `full` 모드에서는 [도구별 실행 단계](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/phase.py#L155-L165)를 구분합니다.<br>
판정 후 `UPDATE_MEMORY` 단계에서 새로 확인한 조작법을 `record_knowledge`로 남기거나, 기록할 내용이 없으면 `skip_memory_update`를 호출합니다.<br>
[단계 전환 규칙](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/phase.py#L288-L305)은 이 결정을 건너뛰지 못하게 합니다.

### 5. 발견한 결함을 재현 가능한 이슈로 등록

현업 QA 담당자에게 테스트 진행 순서와 결과물의 구성을 확인한 뒤, 담당자가 실패한 동작을 다시 따라 해 볼 수 있도록 **기대 결과, 실제 결과, 재현 순서**를 이슈에 함께 기록하도록 설계했습니다.

테스트 케이스 실패는 자동으로 이슈가 생성됩니다.<br>
실행 중 별도로 발견한 결함은 에이전트가 심각도를 판단해 `report_issue`로 보고합니다.<br>
[보고 전 검사](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/reporting_tools.py#L154-L191)에서 제목이 비었거나 허용된 심각도 값이 아니면 전송을 중단하고 수정할 내용을 에이전트에 돌려줍니다.

```python
await channel.emit(
    MessageType.ISSUE,
    IssuePayload(
        title=title,
        severity=checked,
        step=step,
        expected=expected,
        actual=actual,
        reproduction=reproduction,
    ),
)
```

[이슈 전송 · reporting_tools.py L193–203](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/reporting_tools.py#L193-L203)

이 검사는 입력 형식을 확인합니다. 실제 결함의 심각도를 적절하게 판단했는지는 담당자가 별도로 검토해야 합니다.

<a id="qa-results"></a>

## 실행 방식과 비용 비교

### 테스트 순서에 따른 연쇄 실패

전투를 통과하지 못하면 이후 화면에서 검증해야 하는 기능도 실패로 보고되는 문제가 있었습니다.<br>
[실행 순서 비교 실험](https://github.com/project-artel/artel-agent-server/pull/229)에서는 같은 모델과 게임 빌드에서 테스트 케이스 21개를 방식별로 5회 실행했습니다.<br>
고정 순서는 25단계, 자유 순서는 21단계로 구성하고 각 케이스의 마지막 판정을 정답과 비교했습니다.

| 측정 항목 | 고정 순서 `ORDERED` | 에이전트가 순서 선택 `FREE` |
| --- | ---: | ---: |
| 회당 정답과 일치한 케이스 | 12.8개 | 15.2개 |
| 통과해야 하는데 실패로 보고한 횟수 | 26건 | 9건 |
| 판정을 남기지 않은 횟수 | 0건 | 6건 |
| 평균 실행 시간 | 7분 2초 | 9분 27초 |

고정 순서에서 잘못 보고한 실패 26건 중 18건은 처음 두 실행의 전투 구간에 집중됐습니다.<br>
자유 순서에서는 오판이 줄었지만 미판정이 생겼고 평균 실행 시간은 2분 25초 늘었습니다.

### 반복되는 게임 상태와 LLM 호출 비용

긴 시나리오에서는 도구가 반환한 화면 정보가 대화에 쌓입니다.<br>
[입력 이력 정리 실험](https://github.com/project-artel/artel-agent-server/pull/212)에서는 최근 화면을 유지하면서 오래된 화면을 짧은 참조로 바꾸고, 매크로 실행 중에는 마지막에만 화면을 첨부했습니다.

같은 24단계 시나리오를 버전별로 3회 실행한 로컬 측정 결과입니다.

| 측정 항목 | 기존 방식 `v16` | 화면 이력 정리 `v18` |
| --- | ---: | ---: |
| 호출당 평균 입력 토큰 | 94,257 | 35,543 |
| 실행당 평균 비용 | $0.126 | $0.077 |
| 의도한 실패 5개를 찾아낸 수 | 5, 5, 5 | 3, 5, 5 |

평균 입력 토큰은 62%, 평균 비용은 39% 줄었습니다.<br>
다만 변경 후 한 실행에서 실패 두 개를 놓쳤습니다.<br>
비용과 함께 판정 결과를 비교해야 하는 이유입니다.

## 테스트 설계

[WordVenture 벤치마크](benchmarks/README.md)는 테스트 케이스 35개와 시나리오 4개로 구성됩니다. 위의 단일 실행 사례와는 검증 범위가 다릅니다.

| 시나리오 | 확인할 동작 |
| --- | --- |
| 저장과 초기화 | 게임 상태가 언제 저장되고 초기화되는지 관찰합니다. |
| 상세 지시 | 단계별 힌트를 따라 평원 스테이지를 완료하는지 확인합니다. |
| 중간 수준 지시 | 힌트 없이 평원과 바다에서 절차를 재현하는지 확인합니다. |
| 목표만 제시 | 에이전트가 직접 순서를 정해 엔딩까지 진행하는지 확인합니다. |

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

### Docker로 실행

Docker, Docker Compose 2.23.1 이상, OpenSSL과 `curl` 또는 `wget`이 필요합니다.<br>
저장소 루트의 셸에서 [설치 스크립트](deploy/install.sh)를 실행해 별도 폴더에 설정 파일을 만든 뒤 컨테이너를 시작합니다.

```sh
ARTEL_DEPLOY_SOURCE_DIR="$PWD/deploy" sh deploy/install.sh --dir "$HOME/artel-local" --no-start
cd "$HOME/artel-local"
docker compose pull
docker compose up -d
docker compose ps
```

[로컬 콘솔](http://localhost:8088)에서 **첫 가입 계정이 관리자**가 됩니다.<br>
외부 접속을 허용하기 전에 계정을 만들고 [관리자 설정](http://localhost:8088/admin/settings)에서 모델 제공자의 API 키를 등록하세요.

> 설치 폴더의 `docker-compose.yml`에는 자동 생성된 비밀 키가 들어 있습니다.<br>
> 저장소에 커밋하지 말고 별도로 백업하세요. 포트 변경과 중지 방법은 [Docker 설치 안내](deploy/README.md)를 참고하세요.

### Unity 연결과 소스 개발

[Unity SDK 설치 안내](https://github.com/project-artel/artel-sdk#install)에 따라 게임을 연결합니다.<br>
서비스 소스를 직접 수정하려면 저장소 루트에서 서브모듈을 초기화하고 [개발 명령어 안내](DEV_TOOL.md)를 확인하세요.

```sh
git submodule update --init --recursive
```
