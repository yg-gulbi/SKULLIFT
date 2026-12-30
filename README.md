<div align="center">

# 💀 SKULLIFT

**Headpool에서 착안해, 나만의 모노콥터를 설계하는 프로젝트.**

<img src="assets/skullift-concept.png" width="900" alt="회전 궤적과 해골 모티프를 조합한 SKULLIFT 콘셉트 이미지">

<sub>프로젝트 콘셉트 이미지입니다. 기체 구조와 비행 방식은 아직 정해지지 않았습니다.</sub>

상태: 요구사항 정의 전 · 1인 개발 · 공개 GitHub 생성 대기

[시작](#quick-start) · [진행 흐름](#how-it-works) · [범위](#capabilities) · [검증](#engineering-evidence) · [문서](#reference) · [FAQ](#faq)

첫 행동: [프로젝트 Notion](https://app.notion.com/p/b0ea62bb32db83a1bca681d72c8530c8)에서 원하는 동작·사용 환경·성공 기준을 정합니다.

```text
요구사항 → 구조 비교 → 계산·설계 → 단계별 검증
```

</div>

## Quick Start

1. [프로젝트 Notion](https://app.notion.com/p/b0ea62bb32db83a1bca681d72c8530c8)을 엽니다.
2. [요구사항](docs/requirements.md)의 미정 항목을 함께 결정합니다.
3. 구조·계산이 확정된 뒤 CAD·펌웨어·시뮬레이션을 작성합니다. 현재 실행 프로그램과 부품 선정은 없습니다.

## How It Works

```mermaid
flowchart LR
    A["1. 목표와 성공 기준"] --> B["2. 구조 비교와 기본 계산"]
    B --> C["3. CAD·제어·단품 시험"]
    C --> D["4. 통합 검증과 재사용 지식"]
```

## Capabilities

| 대상 | 현재 내용 | 사용 조건 |
| --- | --- | --- |
| Notion | 기본 협업 페이지의 프로젝트 전용 복제본 | 미확인 회의 자동화 버튼은 설정 확인 후 사용 |
| 설계 기록 | 요구사항·구조·계산·결정·검증 틀 | 설계값은 함께 결정 |
| CAD·펌웨어·시뮬레이션·시험 | 작업 폴더만 준비 | 구현 없음 |
| GitHub·FigJam | 생성/복제 대기 상태 기록 | 브라우저 연결 필요 |

## Engineering Evidence

| 항목 | 확인 범위 |
| --- | --- |
| Notion | 독립 프로젝트 페이지와 주요 DB 관계 확인 |
| 기체 성능 | 측정값 없음. 시뮬레이션·실물 시험 미실시 |
| 코드 품질 | 실행 코드 없음. 설계·설정 문서만 존재 |

## Reference

| 경로 | 관리할 내용 |
| --- | --- |
| [docs/requirements.md](docs/requirements.md) | 목표·미정·성공 기준 |
| [docs/architecture.md](docs/architecture.md) | 기구·전원·센서·제어·인터페이스 |
| [docs/calculations.md](docs/calculations.md) | 계산·부품 선정 근거 |
| [docs/decisions.md](docs/decisions.md) | 결정과 변경 이유 |
| [docs/verification.md](docs/verification.md) | 실행 여부와 실제 결과 |
| [docs/references.md](docs/references.md) | 참조와 사용 범위 |
| [docs/troubleshooting/README.md](docs/troubleshooting/README.md) | 실제 문제 해결 기록 |
| cad/ · firmware/ · simulation/ · tests/ | 분야별 작업 공간 |
| project-bootstrap-state.json | 서비스 생성·연결 상태, 재개 지점 |

## FAQ

<details><summary>Headpool의 기구를 그대로 만드는가?</summary>

시각적 발상이며 독자 설계를 목표로 합니다. 외형·실제 비행 방식·완료 범위는 미정입니다. 기체 전체가 회전하는 구조와 단일 주로터 기체 중 어느 형태인지 아직 확정하지 않았습니다.

</details>

<details><summary>혼자 진행하는데 검토와 PR을 사용하는가?</summary>

업무→개발→PR→검증→완료 흐름을 사용합니다. 본인 검토와 독립된 타인 검토는 구분합니다. Slack은 사용하지 않습니다.

</details>
