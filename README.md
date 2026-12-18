# ARTEL

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## 프로젝트 개요

**ARTEL** — QA 에이전트가 Unity 게임을 플레이하고 케이스별 판정과 실행 기록을 남기는 테스트 도구

[ARTEL 서비스](https://artel.kr) · [실행 사례](#qa-example) · [시스템 구성](#architecture) · [셀프 호스팅 배포](#deployment) · [핵심 설계](#qa-implementation) · [실험 결과](#qa-results) · [Docker 설치](#setup)

### 핵심 특징

- **게임 조작** — Unity 상태와 화면을 읽고 클릭·키 입력으로 여러 장면에 걸친 테스트 수행
- **판정 검토** — Replay Studio에서 케이스별 녹화 구간과 실행 로그 대조
- **결함 보고** — 심각도, 기대 결과, 실제 동작과 재현 순서 기록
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

## 셀프 호스팅 배포 아키텍처

- **[Docker Compose 구성](deploy/docker-compose.yml)** — 한 대의 호스트에 서비스와 저장소 배치
- **점선** — 이미지 배포 · **실선** — 실행 중인 서비스 간 통신

![GitHub Actions가 GHCR에 올린 이미지를 Docker Compose로 실행합니다. Caddy가 요청을 분배하고 Nginx가 콘솔 정적 파일을 제공합니다. Orchestration 서버가 Agent와 저장소를 연결합니다.](docs/architecture/artel-deploy.svg)

### 이미지 버전과 실행 재현

- **기본 이미지** — `ghcr.io/project-artel`의 `console:develop`, `orchestration:develop`, `agent:develop`
- **[Agent Server 빌드 워크플로](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/.github/workflows/publish-container.yml#L41-L71)** — 동일 이미지에 브랜치 이름과 40자리 커밋 SHA 태그 부여
- **재현** — 실행 기록의 SHA로 당시 에이전트 빌드 지정

### 외부 요청과 내부 통신

[Caddy 라우팅 설정](deploy/docker-compose.yml#L207-L229)

| 요청 경로 | 대상과 처리 방식 |
| --- | --- |
| `/api/*`, `/oauth2/*`, `/login/oauth2/*`, `/ws/*` | Orchestration 8080 포트로 전달. 에이전트 전용 8081 포트는 외부 접근 차단 |
| `/artel/*` | 서명 검증을 위해 경로와 `Host` 헤더를 유지해 MinIO로 전달 |
| 그 외 경로 | [Nginx](https://github.com/project-artel/artel-home/blob/9e9d8cc71a303e371c4f304499bf861ed16380df/Dockerfile)가 artel-home의 사용자·관리자 화면 정적 파일 제공 |

<a id="qa-implementation"></a>

## 핵심 설계

### QA 에이전트 구조

![LangChain 에이전트가 테스트 계획을 받아 도구를 호출하고 Orchestration 서버를 거쳐 Unity를 조작하며 화면을 관찰하는 구조](docs/architecture/artel-agent.svg)

- **[도구 구성](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/__init__.py#L47-L86)** — 실행 설정에 따라 화면 캡처와 매크로 도구 추가
- **[호출 제어](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/__init__.py#L108-L112)** — 단계 제어 모드에서 [현재 단계에 허용된 도구](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/phase.py#L137-L165)만 실행

[Agent Server의 공개 버전 `5050e2d`](https://github.com/project-artel/artel-agent-server/tree/5050e2d011f507bee28a119216b75594f8cea8aa)

### 1. LLM에 현재 화면과 테스트 조건 전달

- **[실행 계획을 만드는 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L293-L302)** — 시작 조건(`precondition`), 조작 방법(`test_step`), 기대 결과(`expected`) 추출
- **초기 화면** — Unity가 전달한 화면을 [첫 메시지에 포함해](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L813-L814) 중복 조회 방지

```python
if channel.scene.pulse.seen or channel.scene.frames > 0:
    first_message += "\n\n## Current screen\n\n" + ToolContext(channel, state, arch).answer("", [])
```

- **[러너의 에이전트 생성과 실행](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L837-L887)** — 모델에 도구와 시스템 프롬프트를 연결하고 `agent.astream`으로 진행 상황 수신
- **실행 비교** — 모델, 프롬프트와 코드 버전을 메타데이터로 기록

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

| 상황 | 서버 동작 |
| --- | --- |
| [시작 요청](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L77-L86) 응답 유실 | 최초 요청의 UUID로 재시도해 중복 등록 방지 |
| [판정 보고](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L65-L75) 중 통신 오류 | 같은 시도 ID와 내용으로 최초 전송 포함 최대 3회 시도 |
| 같은 케이스 재검증 | 새 ID로 이전 기록 보존. 마지막 판정이 보류이면 실패 집계에서 제외 · [검증 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/tests/test_qa_case_evaluation.py#L124-L144) |

- **[판정 보고 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/qa/evaluation.py#L88-L95)** — 시도 ID에 판정, 사유, 확인 항목과 증거 연결
- **보고 성공** — 진행 중 목록에서 해당 케이스 제외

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

- **[검토 기록 테스트](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/tests/test_qa_human_review.py#L11-L39)** — 조합 영역이 열리지 않았는데도 에이전트가 통과로 보고한 사례
- **다음 실행** — 담당자가 실패로 수정한 판정과 근거를 실행 계획에 포함

```python
def test_ordered_plan_carries_the_review_on_the_verification_step() -> None:
    text = _plan(_scenario("ORDERED", [REVIEW]))
    assert HUMAN_REVIEW_RULE in text
    assert _items(text)[0]["human_review"] == [
        {"ai_said": "passed", "person_decided": "failed", "note": "클릭만 하고 영역이 안 열렸다", "build": "1.0"}
    ]
```

- **[검토 기록을 읽는 코드](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/runner.py#L257-L284)** — 검토 기능이 켜져 있고 해당 케이스에 기록이 있을 때만 이전 판정 전달
- **재판정** — 과거 오판 사유를 참고하되 현재 빌드의 화면에서 기대 결과를 다시 확인

### 4. 판정 이후 게임 조작법 기록

- **[도구별 실행 단계](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/phase.py#L155-L165)** — `lite`와 `full` 모드에서 테스트 판정과 조작법 기록을 별도 단계로 분리
- **[`UPDATE_MEMORY`](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/phase.py#L288-L305)** — `record_knowledge`로 새 조작법을 저장하거나 `skip_memory_update`로 건너뛴 뒤 다음 단계로 이동

- **매크로 재사용** — 반복 조작을 매크로로 묶고 [문법과 진입 함수 검사](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/developer_macro.py#L52-L87) 후 [`run_macro`로 실행](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/macro_tools.py#L605-L659)

### 5. 발견한 결함을 재현 가능한 이슈로 등록

- **QA 업무 반영** — 담당자의 테스트 순서와 보고서 양식에 맞춰 기대 결과, 실제 결과, 재현 순서를 이슈에 함께 기록
- **테스트 실패** — 해당 케이스의 이슈 자동 생성
- **추가 결함** — 에이전트가 심각도를 판단해 `report_issue`로 보고
- **[보고 전 검사](https://github.com/project-artel/artel-agent-server/blob/5050e2d011f507bee28a119216b75594f8cea8aa/app/agents/qa/tools/reporting_tools.py#L154-L191)** — 빈 제목이나 허용하지 않는 심각도 값은 전송 전 수정 요청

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

- **담당자 검토** — 입력 형식 검사와 별도로 실제 결함의 심각도 확인

<a id="qa-results"></a>

## 실행 방식과 비용 비교

### 테스트 순서에 따른 연쇄 실패

- **문제** — 앞선 전투에서 막히면 이후 화면의 기능까지 실패로 보고
- **[실행 순서 비교 실험](https://github.com/project-artel/artel-agent-server/pull/229)** — 같은 모델과 게임 빌드에서 케이스 21개를 방식별 5회 실행
- **평가 방식** — 고정 순서 25단계, 자유 순서 21단계. 케이스별 마지막 판정을 정답과 대조

| 측정 항목 | 고정 순서 `ORDERED` | 에이전트가 순서 선택 `FREE` |
| --- | ---: | ---: |
| 회당 정답과 일치한 케이스 | 12.8개 | 15.2개 |
| 통과해야 하는데 실패로 보고한 횟수 | 26건 | 9건 |
| 판정을 남기지 않은 횟수 | 0건 | 6건 |
| 평균 실행 시간 | 7분 2초 | 9분 27초 |

- **고정 순서** — 첫 두 실행의 전투 구간에서 실패 오판 18건 발생

### 반복되는 게임 상태와 LLM 호출 비용

- **문제** — 긴 시나리오에서 도구가 반환한 화면 정보가 대화 이력에 누적
- **[입력 이력 정리 실험](https://github.com/project-artel/artel-agent-server/pull/212)** — 최근 화면만 유지하고 과거 화면은 짧은 참조로 대체. 매크로는 마지막 화면만 첨부
- **측정 조건** — 동일한 24단계 시나리오를 버전별로 로컬에서 3회 실행

| 측정 항목 | 기존 방식 `v16` | 화면 이력 정리 `v18` |
| --- | ---: | ---: |
| 호출당 평균 입력 토큰 | 94,257 | 35,543 |
| 실행당 평균 비용 | $0.126 | $0.077 |
| 의도한 실패 5개를 찾아낸 수 | 5, 5, 5 | 3, 5, 5 |

- **평균 변화** — 호출당 입력 토큰 62%, 실행당 비용 39% 감소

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

### Docker로 실행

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
