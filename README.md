<div align="center">

# 백선영 · Sonia Baik

### 데이터가 끝까지 맞는지 확인하는 데이터 엔지니어

Data engineer focused on data reliability, reconciliation and fraud detection.

[![Gmail](https://img.shields.io/badge/Gmail-1F2937?style=flat-square&logo=gmail&logoColor=white)](mailto:keykrusru@gmail.com)
![ADsP](https://img.shields.io/badge/ADsP-데이터분석_준전문가-1F2937?style=flat-square)

</div>

---

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/baikAnalyst/mlo-02-p3-team4_FDS"><img src="https://raw.githubusercontent.com/baikAnalyst/mlo-02-p3-team4_FDS/main/docs/architecture/aws_architecture.png" alt="AEGIS-FDS AWS 아키텍처"></a>

### [AEGIS-FDS](https://github.com/baikAnalyst/mlo-02-p3-team4_FDS)

**실시간 USDT 이상거래 탐지**

- AWS에서 메인넷 실거래를 25시간 43분 연속 수집
- 전송, MongoDB, ClickHouse의 494,458건이 일치

**내 역할** 아키텍처, 탐지 룰 정의, 수집기, 검증용 봇, AWS 배포와 장시간 시험

`Kafka` `Spark` `ClickHouse` `k3s` `AWS`

</td>
<td width="50%" valign="top">

<a href="https://github.com/baikAnalyst/fraudops-mlops"><img src="https://raw.githubusercontent.com/baikAnalyst/fraudops-mlops/main/frontend/docs/guides/readme-demo/dashboard.png" alt="FraudOps 운영 대시보드"></a>

### [FraudOps](https://github.com/baikAnalyst/fraudops-mlops)

**카드 결제 사기 탐지와 모델 운영**

- 결제 판정부터 추가 인증, 알림, 모델 교체까지 한 콘솔에서 추적
- 드리프트 표본이 부족하면 판정을 보류하도록 표시

**내 역할** 프론트엔드 설계와 구현, API 연동 시험

`React` `TypeScript` `Vite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/baikAnalyst/data-reliability-pipeline"><img src="https://raw.githubusercontent.com/baikAnalyst/data-reliability-pipeline/main/docs/images/webhook_incident_v4.png" alt="파이프라인 장애 알림"></a>

### [Data Reliability Pipeline](https://github.com/baikAnalyst/data-reliability-pipeline)

**공공데이터 19종 수집과 품질 검사**

- 원본 4,088,065행을 규칙 16개로 검사
- 제외한 78,468행마다 이유를 기록

**내 역할** 서비스 기획, 데이터 파이프라인 전체

`Python` `PostgreSQL` `PostGIS` `Selenium`

</td>
<td width="50%" valign="top">

<a href="https://github.com/baikAnalyst/emr-data-reconciliation"><img src="https://raw.githubusercontent.com/baikAnalyst/emr-data-reconciliation/develop/docs/assets/emr-data-pipeline.png" alt="외래 EMR 데이터 파이프라인"></a>

### [EMR Data Reconciliation](https://github.com/baikAnalyst/emr-data-reconciliation)

**외래 진료 데이터 정제와 수납 대사**

- 합성 EMR 1,152만 행을 정상, 격리, 제외로 분류
- 정제된 진료 496,863건의 청구와 수납 차이 0원

**내 역할** 수납 데이터 정제, 대사 검증, 분석용 뷰 설계

`MySQL` `SQL` `Pandas`

</td>
</tr>
</table>

## 기술

| 영역 | 사용한 기술 |
|---|---|
| 데이터 처리 | Python, SQL, Kafka, Spark, Pandas |
| 저장소 | PostgreSQL, PostGIS, MySQL, MongoDB, ClickHouse, Redis |
| 인프라 | Docker, k3s, AWS EC2, CloudFormation, Prometheus, Grafana |
| 화면 | React, TypeScript, Vite |

<div align="center">
<sub>관심사: 금융 시장 · 데이터 · 무에타이 🥊</sub>
</div>
