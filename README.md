<div align="center">

# SKULLIFT · 헤드풀

**단일 프로펠러 드론을 설계하고 모의시험으로 동작을 확인하는 프로젝트입니다.**

<kbd>진행 중</kbd>　<kbd>P12 설계 검토</kbd>　<kbd>실물 비행 미검증</kbd>

<a href="assets/headpool-p12.png"><img src="assets/headpool-p12.png" width="520" alt="헤드풀 P12 조립 렌더. 원형 가드 안의 단일 프로펠러와 하부 외장의 결합 모습"></a>

<sub>헤드풀 P12 조립 렌더 · 이미지를 누르면 원본 크기로 열립니다.</sub>

[진행 상황](#진행-상황) · [초기 콘셉트](#초기-콘셉트) · [프로젝트 문서](#프로젝트-문서) · [FAQ](#faq)

</div>

## 진행 상황

SKULLIFT는 헤드풀 프로젝트의 공개 저장소입니다. 현재 P12 조립 구조를 검토하고 있으며, 시뮬레이션에서 기체의 동작을 시험했습니다. 실물 비행은 아직 검증하지 않았습니다.

| 구분 | 상태 | 공개 범위 |
|---|---|---|
| 기체 설계 | P12 검토 중 | [조립 렌더 한 장](assets/headpool-p12.png) |
| 시뮬레이션 | 모의시험 진행 | 진행 상태 |
| 실물 비행 | 검증 전 | 실물 비행 결과 없음 |

## 초기 콘셉트

<img src="assets/skullift-concept.png" width="900" alt="회전 궤적과 해골 모티프를 조합한 SKULLIFT 콘셉트 이미지">

처음에 정한 해골과 회전 궤적 모티프입니다. 현재 검토 중인 조립 형상은 위의 P12 렌더에서 볼 수 있습니다.

## 프로젝트 문서

[프로젝트 Notion](https://app.notion.com/p/b0ea62bb32db83a1bca681d72c8530c8) · [초기 요구사항](docs/requirements.md) · [결정 기록](docs/decisions.md)

<details>
<summary><b>초기 기획 문서와 작업 순서</b></summary>

아래 자료는 저장소를 만들 때 작성한 기획 기록입니다. 당시 미정으로 표시된 항목은 위의 진행 상황과 작성 시점이 다릅니다.

```mermaid
flowchart LR
    A["1. 목표와 성공 기준"] --> B["2. 구조 비교와 기본 계산"]
    B --> C["3. CAD·제어·단품 시험"]
    C --> D["4. 통합 검증과 재사용 지식"]
```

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

</details>

## FAQ

<details><summary>조립 렌더만으로 기체가 비행하는지 알 수 있나요?</summary>

렌더는 설계한 부품의 배치를 보여줍니다. 모의시험과 실물 비행은 구분해서 기록합니다.

</details>

<details><summary>이 저장소에서 직접 시뮬레이션을 실행할 수 있나요?</summary>

현재 공개 자료는 프로젝트 소개와 초기 문서입니다. CAD 원본, 실행 코드와 모의시험 기록은 별도로 관리합니다.

</details>

<details><summary>혼자 진행하는데 검토와 PR을 사용하는가?</summary>

업무→개발→PR→검증→완료 흐름을 사용합니다. 본인 검토와 독립된 타인 검토는 구분합니다. Slack은 사용하지 않습니다.

</details>
