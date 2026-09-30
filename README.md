<img src="./assets/header.svg" width="100%" alt="Hamin Park — Frontend-leaning Full-stack Developer" />

### 안녕하세요, 박하민입니다 👋

- 블록 익스플로러, 거래소 실시간 데이터, NFT 마켓, 숙박 예약·PMS를 만들고 운영해 온 **프론트엔드 중심 풀스택 개발자**입니다.
- React·Next.js·TypeScript로 화면을 만들고, 화면에서 풀리지 않는 문제는 Go·NestJS·Kotlin 백엔드와 Kubernetes까지 내려가 직접 측정해서 풉니다.
- 레거시 서비스를 인수해 개발 기반부터 다시 세우는 일을 여러 번 했습니다.
- 최근에는 [Bisonai](https://github.com/Bisonai)에서 거래소 데이터 서비스 **DataMaxi+** 와 Kaia 오라클 **Orakl Network** 를 맡아 왔습니다.

<br />

### 🛠 Tech Stack

<table>
  <tr>
    <td align="center" width="96"><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nextjs,react,ts,svelte,styledcomponents,redux,figma&perline=10" height="40" alt="Frontend" /></td>
  </tr>
  <tr>
    <td align="center"><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=go,nestjs,kotlin,spring,php,laravel,prisma&perline=10" height="40" alt="Backend" /></td>
  </tr>
  <tr>
    <td align="center"><b>Data</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,mysql,redis,mongodb,elasticsearch,kafka,scala&perline=10" height="40" alt="Data" /></td>
  </tr>
  <tr>
    <td align="center"><b>Infra</b></td>
    <td><img src="https://skillicons.dev/icons?i=kubernetes,docker,aws,gcp,githubactions,grafana,prometheus,nginx,vercel&perline=10" height="40" alt="Infra" /></td>
  </tr>
</table>

<sub>그 밖에 ClickHouse · NATS · Helm · ArgoCD · Spark · Airflow · Turborepo · Style Dictionary</sub>

<br />

### 🚀 주요 프로젝트

<table>
  <tr>
    <th align="left" width="170">프로젝트</th>
    <th align="left">한 일</th>
    <th align="left" width="150">링크</th>
  </tr>
  <tr>
    <td><b>DataMaxi+</b><br /><sub>2024.04 ~ 2026.09</sub></td>
    <td>거래소 실시간 데이터 서비스. 17개 거래소·26개 WebSocket을 하나의 오더북 모델로 묶었고, Go 백엔드와 Kubernetes 인프라까지 맡아 프리미엄 데이터 쓰기 주기를 145초에서 약 8초로 줄였습니다.<br /><sub>Next.js · Go · ClickHouse · NATS · Kubernetes</sub></td>
    <td><a href="https://datamaxiplus.com">서비스</a><br /><a href="https://github.com/Bisonai/datamaxi-python">Python SDK</a> · <a href="https://github.com/Bisonai/datamaxi-rust">Rust SDK</a></td>
  </tr>
  <tr>
    <td><b>Orakl Network</b><br /><sub>2026.01 ~ 2026.09</sub></td>
    <td>Kaia 공식 오라클. 노드와 가격 피드 운영을 인수해 장애 원인을 입증하고 재발 방지 구조를 설계했으며, 134개 피드를 복구했습니다.<br /><sub>Go · PostgreSQL · Kubernetes · Helm · Grafana</sub></td>
    <td><a href="https://orakl.network">서비스</a><br /><a href="https://github.com/Bisonai/orakl">GitHub</a></td>
  </tr>
  <tr>
    <td><b>Kaiascan</b><br /><sub>2024.05 ~ 2026.05</sub></td>
    <td>Kaia 공식 블록 익스플로러. Klaytnfinder를 대체하는 프론트엔드를 Next.js 14 App Router로 다시 만들어 전환했고, 개발 일정 산정과 재단 보고를 맡았습니다.<br /><sub>Next.js · Kotlin · Spring Boot · PostgreSQL · GKE</sub></td>
    <td><a href="https://kaiascan.io">kaiascan.io</a></td>
  </tr>
  <tr>
    <td><b>숙박 예약 · PMS</b><br /><sub>2025.09 ~ 2026.09</sub></td>
    <td>레거시 PHP 숙박 예약 서비스를 인수해 운영하면서 캘린더 월 이동을 1.1초에서 0.18초로 줄였고, 같은 DB를 쓰는 PMS의 3개 앱을 Turborepo 모노레포로 구축했습니다.<br /><sub>Next.js · Turborepo · NestJS · PHP · MariaDB</sub></td>
    <td>-</td>
  </tr>
  <tr>
    <td><b>Klaytnfinder</b><br /><sub>2023.03 ~ 2024.08</sub></td>
    <td>Project Owner. 인계받은 Klaytn 블록 익스플로러를 운영하며 AWS 재구축으로 비용을 약 50% 줄였고, 애플리케이션을 GCP로 옮겼습니다.<br /><sub>Kotlin · Scala Spark · Kafka · MySQL</sub></td>
    <td><a href="https://github.com/klaytn/finder-fe">finder-fe</a><br /><a href="https://github.com/klaytn/finder-api">finder-api</a> · <a href="https://github.com/klaytn/finder-spark">finder-spark</a></td>
  </tr>
  <tr>
    <td><b>Hyperdrive</b><br /><sub>2023.07 ~ 2023.10</sub></td>
    <td>크로스체인 브릿지. 프론트엔드를 랜딩부터 만들고, 백엔드 인덱서와 지갑 주소별 실시간 SSE 스트림까지 개발했습니다.<br /><sub>Next.js · wagmi · NestJS · PostgreSQL</sub></td>
    <td>-</td>
  </tr>
  <tr>
    <td><b>MBX Market Place</b><br /><sub>2022.09 ~ 2023.04</sub></td>
    <td>인계받은 마켓 엔진으로 NFT 마켓을 2022년 11월 메인넷에 열었고, 운영 어드민을 주로 개발했습니다.<br /><sub>Svelte · NestJS · Next.js · PostgreSQL</sub></td>
    <td>-</td>
  </tr>
</table>

<details>
<summary><b>전체 프로젝트 보기 (2020 ~ 2026)</b></summary>
<br />

| 기간 | 프로젝트 | 역할 |
| --- | --- | --- |
| 2026.04 ~ 2026.09 | 스테이컬렉션 | 1인 개발·운영 |
| 2026.04 ~ 2026.05 | awpolio | 인프라·배포 |
| 2026.01 ~ 2026.09 | Orakl Network 노드 | 유지보수·운영 |
| 2025.12 ~ 2026.01 | 김프인포 | 프론트엔드 개발·배포 |
| 2025.10 ~ 2026.09 | 숙박 PMS 시스템 | 풀스택 |
| 2025.09 ~ 2026.09 | 스테이시즌 | 풀스택(레거시 인수·운영) |
| 2024.05 ~ 2026.05 | Kaiascan | 풀스택 |
| 2024.05 ~ 2024.09 | 체리쿡 | 풀스택 |
| 2024.04 ~ 2026.09 | DataMaxi+ | 풀스택 |
| 2024.04 ~ 2024.05 | GP 바이오 | 풀스택 |
| 2023.12 ~ 2024.02 | Faccto | 프론트엔드 주 담당 |
| 2023.07 ~ 2025.08 | MBX Finder | 풀스택 |
| 2023.07 ~ 2023.10 | Hyperdrive | 풀스택 |
| 2023.03 ~ 2024.08 | Klaytnfinder | Project Owner |
| 2023.01 ~ 2023.07 | Orakl Network 웹사이트 | 프론트엔드 |
| 2022.12 ~ 2023.01 | Seoul Web3 Mint | 풀스택 |
| 2022.12 | BAGC Mint | 프론트엔드·백엔드 |
| 2022.09 ~ 2023.04 | MBX Market Place | 풀스택 |
| 2022.06 ~ 2022.11 | 플랭코 | 풀스택 |
| 2022.03 ~ 2022.06 | Neverest Finance | 프론트엔드 |
| 2022.02 ~ 2022.05 | 원어데이 | 풀스택 유지보수 |
| 2022.02 ~ 2022.03 | Cashloud | 풀스택 |
| 2021.12 | Bisonai Design System | 프론트엔드 |
| 2021.11 ~ 2021.12 | 펫띵 스토어 | 프론트엔드 |
| 2021.10 ~ 2021.12 | 월간 펫띵 | 풀스택 |
| 2020.03 ~ 2022.06 | 찰진영어 | 1인 풀스택 |

</details>

<br />

### 📂 참여한 공개 저장소

| 저장소 | 설명 |
| --- | --- |
| [Bisonai/orakl](https://github.com/Bisonai/orakl) | Kaia 공식 오라클 노드 (Go) |
| [Bisonai/orakl-helm-charts](https://github.com/Bisonai/orakl-helm-charts) | Orakl Network 배포용 Helm 차트 |
| [Bisonai/datamaxi-python](https://github.com/Bisonai/datamaxi-python) · [datamaxi-rust](https://github.com/Bisonai/datamaxi-rust) | DataMaxi+ API 공식 SDK |
| [klaytn/finder-fe](https://github.com/klaytn/finder-fe) · [finder-api](https://github.com/klaytn/finder-api) · [finder-spark](https://github.com/klaytn/finder-spark) | Klaytnfinder 프론트엔드 · API · 데이터 파이프라인 |
