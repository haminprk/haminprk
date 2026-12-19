<img src="./assets/header.svg" width="100%" alt="Hamin Park, Full-stack based DevOps Engineer" />

### 안녕하세요, 박하민입니다

- 2020년부터 프론트엔드와 백엔드를 직접 개발해 온 경험을 바탕으로, 개발과 운영 양쪽의 문제를 함께 푸는 **DevOps 엔지니어**입니다.
- Terraform으로 인프라를 관리해 왔고, Kubernetes 위의 서비스를 Helm과 ArgoCD로 배포하고 운영합니다. 장애가 나면 로그와 메트릭에서 시작해 애플리케이션 코드와 데이터베이스까지 내려가 원인을 찾습니다.
- 최근까지 가상자산 데이터 플랫폼 <b>DataMaxi+</b>를 Kubernetes로 옮겨 운영했고, Kaia 기반 오라클 <b>Orakl Network</b>의 노드와 가격 피드를 맡았습니다.

<br />

### 대표 성과

<table>
  <tr>
    <td align="center" width="33%">
      <h3>약 15개 서비스</h3>
      물리 서버 5대의 FreeBSD Jail에서<br />Kubernetes로 전환<br />
      <sub>DataMaxi+</sub>
    </td>
    <td align="center" width="33%">
      <h3>약 180초 → 60초</h3>
      CI 빌드 시간<br />약 66.7% 단축<br />
      <sub>DataMaxi+</sub>
    </td>
    <td align="center" width="33%">
      <h3>약 40%</h3>
      NATS Leaf Node 적용 후<br />노드 간 네트워크 트래픽 감소<br />
      <sub>DataMaxi+</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>약 51.1%</h3>
      KlaytnFinder AWS 인프라 비용 절감<br />MBX Finder는 약 40% 절감<br />
      <sub>KlaytnFinder / MBX Finder</sub>
    </td>
    <td align="center">
      <h3>약 235개</h3>
      운영을 넘겨받아 관리한<br />네트워크별 가격 피드<br />
      <sub>Orakl Network</sub>
    </td>
    <td align="center">
      <h3>최대 1시간 → 30초</h3>
      거래가 드문 DEX Pool의<br />가격 갱신 주기 단축<br />
      <sub>Orakl Network</sub>
    </td>
  </tr>
</table>

<br />

### 이런 일을 해 왔습니다

- **인프라를 코드로 관리합니다.** 넘겨받은 KlaytnFinder 인프라를 Terraform으로 다시 세우고 오픈소스로 공개했습니다.
- **GitOps로 배포합니다.** DataMaxi+에 Helm Chart와 ArgoCD 기반 Kubernetes 배포를 만들었고, Orakl Network도 같은 방식으로 운영했습니다.
- **CI/CD를 빠르게 만듭니다.** 테스트 단계를 나누고 Self-hosted Runner와 사내 빌드 캐시를 두어 DataMaxi+의 CI 빌드를 약 180초에서 60초로 줄였습니다.
- **운영 상태가 보이게 만듭니다.** Loki, Promtail, Grafana로 서비스별 리소스와 로그를 한곳에 모으고, Grafana 대시보드는 Jsonnet 코드로 관리했습니다.
- **클라우드를 옮기고 비용을 줄입니다.** 실제 사용량에 맞춰 인스턴스 사양과 AZ 구성을 조정해 KlaytnFinder AWS 인프라 비용을 약 51.1% 줄였고, 서비스를 AWS에서 GCP로 이전했습니다.
- **데이터 문제와 장애는 원인을 밝힐 때까지 파고듭니다.** ClickHouse 집계가 중복으로 쌓이던 이유를 Materialized View 동작에서 찾았고, 약 이틀간 멈춘 테스트넷 가격 피드는 온체인 기록과 서명을 대조해 키 교체 과정의 문제임을 확인했습니다.

<br />

### 기술 스택

| 분야 | 도구 |
| --- | --- |
| **Cloud / IaC** | <img src="https://skillicons.dev/icons?i=aws,gcp,terraform" height="36" alt="AWS, GCP, Terraform" /><br />EKS, GKE, Compute Engine, RDS, ElastiCache, S3, GCS, Cloud CDN, Vault |
| **Container / GitOps** | <img src="https://skillicons.dev/icons?i=kubernetes,docker" height="36" alt="Kubernetes, Docker" /><br />Helm, ArgoCD |
| **CI/CD** | <img src="https://skillicons.dev/icons?i=githubactions,git" height="36" alt="GitHub Actions, Git" /><br />Self-hosted Runner, GCP Artifact Registry |
| **Observability** | <img src="https://skillicons.dev/icons?i=grafana,prometheus" height="36" alt="Grafana, Prometheus" /><br />Loki, Promtail, Jsonnet |
| **Data / Messaging** | <img src="https://skillicons.dev/icons?i=postgres,mysql,redis" height="36" alt="PostgreSQL, MySQL, Redis" /><br />ClickHouse, NATS, Kafka, Spark, ZooKeeper, OpenSearch, Elasticsearch, EMR, Dataproc |
| **Server / Automation** | <img src="https://skillicons.dev/icons?i=ubuntu,nginx,bash" height="36" alt="Ubuntu, nginx, Bash" /><br />CentOS, systemd, PM2, Let's Encrypt, n8n, 1Password |
| **Backend** | <img src="https://skillicons.dev/icons?i=go,nodejs,nestjs,php,laravel,prisma" height="36" alt="Go, Node.js, NestJS, PHP, Laravel, Prisma" /><br />Kotlin, Spring Boot, TypeORM, Solidity, Foundry |
| **Frontend** | <img src="https://skillicons.dev/icons?i=nextjs,react,ts,svelte,styledcomponents,redux" height="36" alt="Next.js, React, TypeScript, Svelte, styled-components, Redux" /><br />TanStack Query, Recoil, Turborepo |

<br />

### 인프라 문제를 이렇게 풀었습니다

#### DataMaxi+

<sub>2024.04 ~ 2026.09 / Full-stack Project Manager / <a href="https://datamaxiplus.com">datamaxiplus.com</a></sub>

가상자산 거래소별 실시간 시세와 시장 데이터를 모아 거래소 간 가격 차이와 차익거래 정보를 보여 주는 플랫폼입니다.

- **물리 서버에서 손으로 하던 배포를 GitOps로 바꿨습니다.** FreeBSD Jail 기반 물리 서버 5대에서 약 15개 서비스가 돌았고, 배포는 Git Tag를 만든 뒤 서버에 접속해 직접 빌드하는 방식이었습니다. 서비스를 Kubernetes로 전환하고, GitHub Actions로 Go 애플리케이션을 Docker 이미지로 빌드해 GCP Artifact Registry에 올렸으며, 배포와 버전은 Helm Chart와 ArgoCD로 관리했습니다.
- **CI 빌드 시간을 약 180초에서 60초로 줄였습니다.** 반복되는 E2E 테스트 때문에 GitHub Actions 사용량과 빌드 시간이 함께 늘고 있었습니다. PR과 커밋에서는 단위 테스트와 Lint만, Merge 때는 E2E 테스트를 돌게 나눴고, 사내 물리 서버를 Self-hosted Runner로 붙였습니다. 원격 빌드 캐시를 내려받는 과정이 네트워크 병목이어서 사내에 빌드 캐시를 따로 두었습니다.
- **Kubernetes 노드 간 트래픽을 약 40% 줄였습니다.** 약 20개 거래소의 WebSocket 연결을 애플리케이션 하나가 받던 구조를 거래소별 Collector로 나누고 Replica를 늘리자, 노드 간 네트워크가 병목이 됐습니다. 실측해 보니 노드당 약 1Gbps가 한계였고, 노드 간 트래픽의 약 80%는 NATS가 Replica마다 중복으로 보내는 데이터였습니다. 노드마다 NATS Leaf Node를 두고 데이터를 노드 안에서 전달했습니다.
- **다시 돌려도 값이 같은 ClickHouse 집계 구조를 만들었습니다.** Backfill 데이터가 상위 시간 단위 캔들에 중복으로 더해졌는데, Materialized View가 INSERT 블록마다 값을 누적하는 것이 원인이었습니다. 누적 집계를 없애고 1분봉을 기준으로 상위 시간 단위 캔들을 계산하게 바꾼 뒤, 2023년 1월부터 약 2년 반 치 캔들을 다시 만들고 검증했습니다.
- **프록시 사용량을 약 40% 줄였습니다.** REST 중심의 캔들 수집은 심볼 수만큼 호출이 늘어 429 Rate Limit에 걸렸습니다. 캔들은 WebSocket 구독으로 받고, 빠진 구간만 REST로 채우도록 바꿨으며, 펀딩비, 청산, 미결제 약정 데이터에도 같은 방식을 썼습니다.
- **운영 상황을 한눈에 보고, 반복되는 확인 작업은 자동화했습니다.** Loki, Promtail, Grafana로 서비스별 CPU, 메모리, 로그를 모았고, Claude와 n8n을 연결해 로그와 운영 정보로 일일 보고서를 만들었습니다. 비정상 종료된 데이터 처리 Job을 감지해 재시작하는 운영 애플리케이션도 따로 두었습니다.

#### KlaytnFinder / MBX Finder / KaiaScan

<sub>2023.03 ~ 2025.02 / Full-stack Technical Project Manager, KlaytnFinder는 Project Owner / <a href="https://kaiascan.io">kaiascan.io</a>, <a href="https://github.com/klaytn/finder">klaytn/finder</a></sub>

블록체인 익스플로러 서비스입니다. KlaytnFinder에서는 인프라 구축부터 비용 최적화, 오픈소스화, 운영과 장애 대응까지 맡았습니다.

- **State가 어긋난 Terraform 인프라를 별도 VPC에 다시 세웠습니다.** 이전 운영사로부터 소스 코드와 일부 인프라 정보만 넘겨받았고, Terraform State는 실제 AWS 리소스와 맞지 않았습니다. 전체 아키텍처를 문서로 남긴 뒤, 리소스 의존 관계와 구축 순서에 맞춰 Terraform 코드와 저장소 구조를 고쳐 짜고 별도 VPC에 단계적으로 구축했습니다. 환경변수와 인증 정보는 코드에서 분리해 Vault로 런타임에 주입했습니다.
- **KlaytnFinder AWS 인프라 비용을 약 51.1%, MBX Finder 인프라 비용을 약 40% 줄였습니다.** CPU, 메모리, 온체인 트래픽, 데이터 처리량을 보고 RDS, EC2, EMR, ElastiCache 사양을 실제 사용량에 맞췄습니다. 3-AZ를 2-AZ로 줄이되 애플리케이션 계층의 AZ 분산은 유지했고, 쓰지 않는 RDS Reader와 유휴 리소스를 걷어 냈습니다.
- **AWS에서 GCP로, EKS에서 GKE로 이전했습니다.** Helm Chart를 GCP에 맞게 고치고, MSK, ZooKeeper, OpenSearch는 Compute Engine 위에 직접 올리고, S3와 CloudFront는 GCS와 Cloud CDN으로 바꿨습니다. OpenSearch 스냅샷을 복원하다 생긴 Elasticsearch 버전 호환성 문제는 배치 방식 재색인으로 풀었습니다. Spark 처리 환경은 Dataproc으로 옮기고, 메모리 자동 할당 때문에 생긴 OOM과 스트리밍 중단 문제를 개선했습니다.
- **운영사에 묶여 있던 프로젝트를 오픈소스로 공개했습니다.** 하드코딩된 설정과 인증 정보를 코드 밖으로 빼서 런타임에 설정하도록 하고, Terraform 저장소와 Helm Chart를 다듬어 외부 개발자도 직접 구축하고 운영할 수 있게 했습니다. MBX Finder에는 KlaytnFinder와 독립된 개발, 스테이징, 프로덕션 환경을 만들었습니다.
- **Kafka, Spark, Redis에 기대던 파이프라인을 Polling 구조로 바꿨습니다.** EN Node에서 Kafka, Spark, Redis를 거치는 Push 구조에서는 Redis 상태 기록 실패, Spark OOM, Kafka와 ZooKeeper 운영 부담이 이어졌습니다. ETL 서버가 EN Node를 직접 조회하는 방식으로 전환해 의존성과 운영 복잡도를 낮췄습니다.
- **하루 약 8천만 건의 트랜잭션이 몰린 장애를 복구했습니다.** 쓰기 병목으로 블록 처리가 밀리자 별도 데이터베이스를 세워 최신 데이터부터 처리했습니다. Kafka에 쌓인 데이터를 다시 처리하고, 기존 데이터베이스는 별도 스트리밍으로 복구했습니다.
- **KaiaScan에서는 Elasticsearch 의존성을 없앴습니다.** 검색 대부분이 정확히 일치하는 값을 찾는다는 점을 보고 PostgreSQL B-Tree 인덱스 검색으로 전환하고, Address Label 검색에는 별도 테이블과 GIN 인덱스를 썼습니다. 기존 샤딩 구조는 PostgreSQL RANGE 파티셔닝으로 바꿔 데이터베이스 리소스를 합쳤습니다.

#### Orakl Network

<sub>2023.01 ~ 2026.09 / Frontend/O&amp;M Engineer / <a href="https://orakl.network">orakl.network</a>, <a href="https://github.com/Bisonai/orakl">Bisonai/orakl</a></sub>

외부 거래소와 DEX에서 가격을 모아 집계한 뒤 스마트 컨트랙트에 제공하는 Kaia 기반 탈중앙 오라클입니다. Go 오라클 노드와 네트워크별 약 235개 가격 피드를 넘겨받아 Kubernetes, Helm, ArgoCD로 배포하고 운영했습니다. 온프레미스 Kaia RPC는 테스트넷 검증을 거쳐 매니지드 RPC로 이전했습니다.

- **테스트넷 가격 피드가 약 이틀간 멈춘 원인을 밝혔습니다.** 온체인 Whitelist 이력과 Proof 서명을 복원해 대조해 보니, 서명 키 교체 과정에서 노드가 Whitelist에서 이미 빠진 키로 서명하고 있었습니다. 키 관리 기준을 온체인 Whitelist에 맞췄고, 30초마다 온체인 상태와 노드의 키 상태를 동기화하는 Reconciliation을 넣어 테스트넷과 메인넷 노드 3곳에 배포했으며, 실제 메인넷 키 교체에서 정상 동작을 확인했습니다.
- **메모리 누수로 재시작을 반복하던 가격 API의 결함 7개를 찾아 고쳤습니다.** 가격 API 서비스 DAL의 결함들은 서로 얽혀 있었습니다. 무제한 Goroutine 생성, 타임아웃 없는 WebSocket Write, 동기화 문제처럼 장기 운영에 영향을 주는 문제도 손봤고, 없던 Prometheus 메트릭을 추가해 운영 상태와 리소스 사용량을 볼 수 있게 했습니다. Proof 검증이 실패할 때마다 온체인 RPC 조회가 반복되던 구조에는 호출 제한을 걸었습니다.
- **PostgreSQL 데드락을 하루 약 4건에서 2건으로 줄였습니다.** 짐작에 기대지 않고, 가설을 세우고 코드를 수정해 테스트 환경에 배포한 뒤 실제 발생 건수를 재는 과정을 되풀이하며 원인을 좁혔습니다. 트랜잭션이 락을 잡는 순서를 정렬해 이만큼 줄였고, 이어서 피드 설정 변경은 Tick 단위로 묶어 차례로 처리하도록 고치고, 종료할 때 진행 중인 작업을 기다리지 않던 Race Condition도 바로잡았습니다.
- **정상 동작하지 않던 KuCoin 가격 피드 134개를 복구했습니다.** KuCoin은 구독 프레임 하나에 넣을 수 있는 심볼 수를 넘겨 요청 전체가 거절되고 있어 나눠서 구독하도록 고쳤습니다. JSON 채널이 닫힌 MEXC는 Protobuf 채널로 이전했습니다.
- **DEX 가격 갱신 주기를 최대 1시간에서 30초로 줄였습니다.** 거래가 드문 DEX Pool은 가격이 최대 1시간까지 갱신되지 않아, Swap 이벤트 구독과 30초 주기 Heartbeat Polling을 함께 넣었습니다. Uniswap V4 Fetcher도 새로 만들어 Arbitrum과 Base를 지원했습니다.
- **Loki가 늦게 뜨던 원인을 찾고, 대시보드를 코드로 관리했습니다.** kubelet이 NFS 볼륨 전체에 재귀적으로 chown을 하던 것이 원인이어서 불필요한 초기 권한 변경을 없앴습니다. Grafana 대시보드는 Jsonnet으로 만들어 병렬로 렌더링하고, 렌더링이 실패하면 빌드도 실패하게 했습니다.
- **신규 가격 피드 등록을 n8n 워크플로로 자동화했습니다.** 거래소 메타데이터를 뽑는 단계부터 Feed와 FeedProxy 컨트랙트 3종을 배포하고, DAL과 노드를 재시작하고, API를 검증하는 단계까지 한 흐름으로 묶었습니다. 배포용 Private Key는 워크플로에 두지 않고 1Password에 보관해, n8n이 Service Account로 필요할 때만 꺼내 쓰게 했습니다.

2023년에는 Next.js 13과 TypeScript로 프로젝트 초기 환경을 잡고 공식 웹사이트 랜딩 페이지를 만들었으며, Prisma와 PostgreSQL로 계정 대시보드의 데이터 레이어를 개발했습니다.

<br />

### 그 밖의 경력

2020년부터 PHP, Laravel, Next.js, NestJS로 웹 서비스를 만들어 왔고, 서버와 배포도 직접 다뤘습니다.

| 프로젝트 | 역할 | 개발 | 인프라와 배포 |
| --- | --- | --- | --- |
| AW디자인 포트폴리오<br /><sub>2026.04 ~ 2026.05</sub> | DevOps Engineer | - | AWS EC2, RDS, S3, Ubuntu 22.04, nginx, Let's Encrypt, systemd, PM2, MySQL 8, Bash, ssh, rsync, GitHub Actions |
| 숙박 PMS 시스템<br /><sub>2025.10 ~ 2026.09</sub> | Full-stack Engineer | Next.js 14, Turborepo, NestJS 11, MySQL, Redis | Vercel에서 서버 한 대와 PM2 셀프호스팅으로 이전, GitHub Actions |
| 스테이시즌<br /><sub>2025.09 ~ 2026.09</sub> | Full-stack Engineer | PHP 7.4, MariaDB, NestJS 11, Playwright | Docker로 PHP-FPM과 nginx 구동, Certbot, 서버 한 대와 PM2, git pull 배포 |
| 체리쿡<br /><sub>2024.05 ~ 2024.09</sub> | Full-stack Engineer | Next.js 14, Drizzle ORM, PostgreSQL | Vercel, Vercel Blob에서 AWS S3로 이전, Docker, AWS ECR |
| MBX Market Place<br /><sub>2022.09 ~ 2023.03</sub> | Full-stack Technical Project Manager | Svelte, NestJS, PostgreSQL, Redis | AWS, EKS, Helm, ArgoCD |
| 찰진영어어학원 종합 정보시스템<br /><sub>2020.03 ~ 2022.06</sub> | Full-stack Engineer | PHP 7, MySQL, jQuery | CentOS 베어메탈 서버, nginx, Let's Encrypt, FTP 배포 |

<details>
<summary><b>전체 프로젝트 보기 (2020 ~ 2026)</b></summary>
<br />

| 기간 | 프로젝트 | 역할 |
| --- | --- | --- |
| 2026.04 ~ 2026.09 | 스테이컬렉션 | Full-stack Engineer |
| 2026.04 ~ 2026.05 | AW디자인 포트폴리오 | DevOps Engineer |
| 2025.12 ~ 2026.01 | 김프인포 | Frontend Engineer |
| 2025.10 ~ 2026.09 | 숙박 PMS 시스템 | Full-stack Engineer |
| 2025.09 ~ 2026.09 | 스테이시즌 | Full-stack Engineer |
| 2024.05 ~ 2024.09 | 체리쿡 | Full-stack Engineer |
| 2024.04 ~ 2026.09 | DataMaxi+ | Full-stack Project Manager |
| 2024.04 ~ 2024.05 | GP 바이오 | Full-stack Engineer |
| 2023.12 ~ 2024.02 | Faccto | Frontend Engineer |
| 2023.07 ~ 2023.10 | Hyperdrive | Full-stack Engineer |
| 2023.03 ~ 2025.02 | KlaytnFinder / MBX Finder / KaiaScan | Full-stack Technical Project Manager, KlaytnFinder는 Project Owner |
| 2023.01 ~ 2026.09 | Orakl Network | Frontend/O&M Engineer |
| 2022.12 ~ 2023.01 | Seoul Web3 Mint | Full-stack Engineer |
| 2022.12 | BAGC NFT 민팅 사이트 | Full-stack Engineer |
| 2022.09 ~ 2023.03 | MBX Market Place | Full-stack Technical Project Manager |
| 2022.06 ~ 2022.11 | 드래그마우스/플랭코 | Full-stack Engineer |
| 2022.03 ~ 2022.06 | Neverest Finance | Frontend Engineer |
| 2022.02 ~ 2022.03 | Cashloud | Full-stack Engineer |
| 2022.01 | Bisonai Design System | Frontend/Design System Engineer |
| 2021.11 ~ 2021.12 | 펫띵 스토어 | Frontend Engineer |
| 2021.10 ~ 2021.12 | 월간 펫띵 | Full-stack Engineer |
| 2020.11 ~ 2022.05 | 원어데이 | Full-stack Engineer |
| 2020.03 ~ 2022.06 | 찰진영어어학원 종합 정보시스템 | Full-stack Engineer |

</details>

<br />

### AI 활용

- AI 에이전트가 개발과 운영에 함께 참여하는 작업 환경을 만들어 썼습니다.
- Claude와 CodeRabbit에 코드 리뷰 1차 검토를 맡겼습니다.
- n8n으로 데이터 검증과 반복 작업을 자동화했습니다.

<br />

### 공개 저장소

| 저장소 | 내용 |
| --- | --- |
| [klaytn/finder](https://github.com/klaytn/finder) | KlaytnFinder 개요 |
| [klaytn/finder-infra](https://github.com/klaytn/finder-infra) | 인프라 |
| [klaytn/finder-helm-chart](https://github.com/klaytn/finder-helm-chart) | Helm Chart |
| [klaytn/finder-spark](https://github.com/klaytn/finder-spark) | 데이터 처리 |
| [klaytn/finder-api](https://github.com/klaytn/finder-api) | 백엔드 |
| [klaytn/finder-fe](https://github.com/klaytn/finder-fe) | 프론트엔드 |
| [Bisonai/orakl](https://github.com/Bisonai/orakl) | Orakl Network |
