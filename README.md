*Initialized by Claude AI*
# TrustChain Zero Trust Access Lab

> **EN:** A lab environment that combines **Zero Trust access control** with **blockchain-anchored public evidence** (TrustChain), plus a Host-side **Monitoring + SIEM foundation** that is designed never to overload the Back-end. </br>
> **VI:** Môi trường lab kết hợp **kiểm soát truy cập Zero Trust** với **bằng chứng công khai lưu trên blockchain** (TrustChain), cùng nền tảng **Monitoring + SIEM** đặt tại Host, được thiết kế để không bao giờ làm quá tải Back-end.

---

## Table of Contents / Mục lục

1. [Overview / Tổng quan](#1-overview--tổng-quan)
2. [Lab Components / Thành phần lab](#2-lab-components--thành-phần-lab)
3. [Architecture / Kiến trúc](#3-architecture--kiến-trúc)
4. [Access Flow / Luồng truy cập](#4-access-flow--luồng-truy-cập)
5. [Technical Details / Chi tiết kỹ thuật](#5-technical-details--chi-tiết-kỹ-thuật)
6. [Host Extensions: Monitor and SIEM / Mở rộng Host: Monitor và SIEM](#6-host-extensions-monitor-and-siem--mở-rộng-host-monitor-và-siem)
7. [Back-end Protection Design / Thiết kế bảo vệ Back-end](#7-back-end-protection-design--thiết-kế-bảo-vệ-back-end)
8. [Test Scenarios / Kịch bản kiểm thử](#8-test-scenarios--kịch-bản-kiểm-thử)
9. [Roadmap / Lộ trình](#9-roadmap--lộ-trình)
10. [Risks and Notes / Rủi ro và lưu ý](#10-risks-and-notes--rủi-ro-và-lưu-ý)

---

## 1. Overview / Tổng quan

**EN:** The user sends an identity-verification request to a Host server. The Host applies Zero Trust principles and asks the blockchain to confirm the identity. The blockchain returns an access decision, and the evidence is stored on-chain. If allowed, the Host opens a gate between the user and the resource. Because every User-to-Back-end request passes through a Host, every request can leave verifiable evidence on the chain.

**VI:** Người dùng gửi yêu cầu xác thực danh tính đến Server Host. Host áp dụng nguyên tắc Zero Trust và nhờ blockchain xác nhận danh tính. Blockchain trả về quyết định truy cập và bằng chứng được lưu trên chain. Nếu được phép, Host mở cổng giữa người dùng và tài nguyên. Vì mọi yêu cầu từ User đến Back-end đều đi qua Host, mọi yêu cầu đều có thể để lại bằng chứng kiểm chứng được trên chain.

| Goal / Mục tiêu | Description / Mô tả |
|---|---|
| Never trust, always verify / Không tin tưởng mặc định | Every request is authenticated and authorized. / Mọi yêu cầu đều được xác thực và cấp quyền. |
| Tamper-proof evidence / Bằng chứng bất biến | Decisions are anchored on the blockchain. / Quyết định được neo trên blockchain. |
| Single entry point / Điểm vào duy nhất | The Back-end is reachable only through the Hosts. / Back-end chỉ truy cập được qua Host. |
| Observability / Khả năng quan sát | Host-level monitoring and SIEM foundation. / Nền tảng monitor và SIEM tại Host. |
| Back-end safety / An toàn cho Back-end | Monitoring never adds risky load to the Back-end. / Giám sát không tạo tải rủi ro lên Back-end. |

---

## 2. Lab Components / Thành phần lab

| # | Component / Thành phần | Qty / SL | Role (EN) | Vai trò (VI) |
|---|---|---|---|---|
| 1 | Blockchain VM | 1 VM (4 validator containers) | Identity confirmation, policy, evidence ledger | Xác nhận danh tính, chính sách, sổ bằng chứng |
| 2 | Front-end App (HTTPS) | 2 | User interface, sends authentication requests | Giao diện người dùng, gửi yêu cầu xác thực |
| 3 | Server Host | 2 | Gateway, API intake, monitoring, management, orchestration, SIEM collector | Gateway, nhận API, giám sát, quản lý, điều phối, thu thập SIEM |
| 4 | Back-end Server | 1 | Business logic, resources, database | Nghiệp vụ, tài nguyên, cơ sở dữ liệu |

---

## 3. Architecture / Kiến trúc

```
                 [ User / Người dùng ]
                          │ HTTPS
        ┌─────────────────┴─────────────────┐
        │  Front-end App 1   Front-end App 2 │   DMZ
        └─────────────────┬─────────────────┘
                          │ HTTPS + OIDC/JWT
        ┌─────────────────┴─────────────────┐
        │   Host 1  ◄───── sync ─────►  Host 2   │   CONTROL ZONE
        │ ┌─────────────────────────────────┐ │
        │ │ Gateway | AuthN | Policy (PEP)   │ │
        │ │ Token Mgr | Evidence Writer      │ │
        │ │ Orchestrator                     │ │
        │ │ ─ ─ ─ ─ Observability plane ─ ─ ─│ │
        │ │ Monitor | Log Shipper | SIEM Col.│ │  (isolated resources)
        │ └─────────────────────────────────┘ │
        └───────┬───────────────────┬─────────┘
          mTLS  │                   │ mTLS (Hosts only)
   ┌────────────┴───────┐   ┌───────┴──────────────┐
   │ Blockchain VM      │   │ Back-end Server       │
   │ 4 validators       │   │ API + PostgreSQL      │
   │ Smart contracts    │   │ + Redis (+ MinIO)     │
   └────────────────────┘   └──────────────────────┘
        BLOCKCHAIN ZONE            DATA ZONE

   Observability data (logs/metrics/events) flows OUT of the Host
   to the SIEM/Monitor stack (one-way, async). Nothing in the
   Back-end depends on it.
   Dữ liệu quan sát chảy RA khỏi Host đến SIEM/Monitor (một chiều,
   bất đồng bộ). Back-end không phụ thuộc vào nó.
```

| Zone / Vùng | Contents / Nội dung | Rule / Quy tắc |
|---|---|---|
| DMZ | Front-end Apps | Only HTTPS to Hosts. / Chỉ HTTPS đến Host. |
| Control | Hosts (+ observability plane) | Only entry to Blockchain and Back-end. / Điểm vào duy nhất đến Blockchain và Back-end. |
| Blockchain | Validators, contracts | Accepts only Hosts via mTLS. / Chỉ nhận Host qua mTLS. |
| Data | Back-end, DB | Accepts only Hosts; no direct user access. / Chỉ nhận Host; người dùng không truy cập trực tiếp. |

---

## 4. Access Flow / Luồng truy cập

| Step / Bước | EN | VI |
|---|---|---|
| 1 | User sends an authentication request (credential, device fingerprint, nonce, timestamp, signature) to the Host via the Front-end. | Người dùng gửi yêu cầu xác thực (credential, device fingerprint, nonce, timestamp, chữ ký) đến Host qua Front-end. |
| 2 | Host performs pre-checks (TLS, rate limit, anti-replay) and calls `verifyIdentity()` on the blockchain. | Host kiểm tra sơ bộ (TLS, rate limit, chống replay) và gọi `verifyIdentity()` trên blockchain. |
| 3 | Smart contract checks identity, role and policy, returns `ALLOW` or `DENY` with `policy_version`. | Smart contract kiểm tra danh tính, vai trò, chính sách, trả `ALLOW` hoặc `DENY` kèm `policy_version`. |
| 4 | The decision is recorded on-chain as evidence (hash + metadata). | Quyết định được ghi lên chain làm bằng chứng (hash + metadata). |
| 5 | On `ALLOW`, Host issues a short-lived, session-bound token and opens the route to the resource. | Nếu `ALLOW`, Host cấp token ngắn hạn gắn phiên và mở route đến tài nguyên. |
| 6 | Each later request is validated at the Host, forwarded to the Back-end, and logged as evidence in batches. | Mỗi request sau đó được kiểm tra tại Host, chuyển đến Back-end và ghi bằng chứng theo lô. |
| 7 | Token expiry or revocation closes the gate; the event is recorded. | Token hết hạn hoặc bị thu hồi thì đóng cổng; sự kiện được ghi lại. |

---

## 5. Technical Details / Chi tiết kỹ thuật

### 5.1 Blockchain

| Item / Mục | EN | VI |
|---|---|---|
| Type / Loại | Permissioned: Hyperledger Besu (QBFT) recommended; Hyperledger Fabric as alternative | Permissioned: khuyến nghị Hyperledger Besu (QBFT); thay thế là Hyperledger Fabric |
| VM | 4 vCPU, 8 GB RAM, 80 GB SSD, Ubuntu LTS, Docker Compose | 4 vCPU, 8 GB RAM, 80 GB SSD, Ubuntu LTS, Docker Compose |
| Contracts | `IdentityRegistry`, `PolicyContract`, `EvidenceLog`, `RevocationList` | `IdentityRegistry`, `PolicyContract`, `EvidenceLog`, `RevocationList` |
| Data rule / Quy tắc dữ liệu | Store only hashes and metadata on-chain; raw data stays off-chain | Chỉ lưu hash và metadata trên chain; dữ liệu thô để off-chain |

### 5.2 Front-end Apps

| EN | VI |
|---|---|
| SPA (React/Vue) served over HTTPS (Nginx + TLS). | SPA (React/Vue) chạy qua HTTPS (Nginx + TLS). |
| Login via OIDC/PKCE or challenge signing with a private key (DID/wallet). | Đăng nhập bằng OIDC/PKCE hoặc ký challenge bằng khóa riêng (DID/wallet). |
| Sends device posture for risk evaluation. | Gửi device posture để đánh giá rủi ro. |
| App 1 → Host 1, App 2 → Host 2 (or load-balanced). | App 1 → Host 1, App 2 → Host 2 (hoặc cân bằng tải). |

### 5.3 Host core functions

| Module | EN | VI |
|---|---|---|
| API Gateway | Nginx/Envoy/Kong: TLS termination, rate limit, basic WAF | Nginx/Envoy/Kong: kết thúc TLS, rate limit, WAF cơ bản |
| AuthN Service | OIDC/JWT, digital signatures, nonce + timestamp anti-replay | OIDC/JWT, chữ ký số, nonce + timestamp chống replay |
| Policy Engine (PEP/PDP) | OPA combined with on-chain decisions; short-TTL decision cache | OPA kết hợp quyết định từ chain; cache quyết định TTL ngắn |
| Token Manager | Short-lived tokens bound to device and resource; revocation | Token ngắn hạn gắn thiết bị và tài nguyên; thu hồi |
| Evidence Writer | Queue, batch, hash (SHA-256), sign, submit to chain with retry | Hàng đợi, gom lô, băm (SHA-256), ký, gửi lên chain, có retry |
| Orchestrator | Health checks, config management, Host-to-Host coordination (active-active or active-standby) | Health check, quản lý cấu hình, điều phối Host–Host (active-active hoặc active-standby) |

Suggested languages / Ngôn ngữ gợi ý: Go or Node.js (NestJS); Java Spring as an alternative.

### 5.4 Back-end and database

| Item / Mục | EN | VI |
|---|---|---|
| API | REST/gRPC; accepts only requests with a valid Host-issued token over mTLS | REST/gRPC; chỉ nhận request có token hợp lệ do Host cấp qua mTLS |
| Primary DB | **PostgreSQL**: users, resources, sessions, audit index; ACID, JSONB, Row-Level Security | **PostgreSQL**: người dùng, tài nguyên, phiên, chỉ mục audit; ACID, JSONB, Row-Level Security |
| Cache | **Redis**: decision cache, nonces, sessions, streams | **Redis**: cache quyết định, nonce, phiên, streams |
| Object store (optional) | MinIO for raw evidence, checked against on-chain hashes | MinIO cho bằng chứng thô, đối chiếu với hash trên chain |

### 5.5 Evidence record

```json
{
  "evidence_id": "uuid",
  "timestamp": "2026-12-21T10:00:00Z",
  "host_id": "host-1",
  "subject": "hash(DID)",
  "device": "hash(fingerprint)",
  "resource": "/api/orders",
  "action": "GET",
  "decision": "ALLOW",
  "policy_version": 7,
  "request_hash": "sha256(...)",
  "prev_hash": "sha256(previous record)",
  "signature": "signed by Host"
}
```

| EN | VI |
|---|---|
| Each Host keeps its own hash chain; the blockchain stores Merkle roots per batch. | Mỗi Host giữ hash chain riêng; blockchain lưu Merkle root theo lô. |
| Authentication/authorization decisions are written **synchronously**. | Quyết định xác thực/cấp quyền được ghi **đồng bộ**. |
| Ordinary request evidence is written **asynchronously in batches**. | Bằng chứng request thông thường được ghi **bất đồng bộ theo lô**. |

### 5.6 Cross-cutting security

| EN | VI |
|---|---|
| mTLS between all components; internal CA (e.g. step-ca). | mTLS giữa mọi thành phần; CA nội bộ (ví dụ step-ca). |
| Keys in HashiCorp Vault or SoftHSM. | Khóa lưu trong HashiCorp Vault hoặc SoftHSM. |
| Micro-segmentation with nftables/iptables. | Micro-segmentation bằng nftables/iptables. |
| **Fail-closed** when the blockchain is unreachable (new access denied; existing sessions limited by cached TTL). | **Fail-closed** khi không liên lạc được blockchain (từ chối truy cập mới; phiên cũ bị giới hạn theo TTL cache). |

---

## 6. Host Extensions: Monitor and SIEM / Mở rộng Host: Monitor và SIEM

**EN:** Each Host carries an additional **observability plane** that provides monitoring and a general-purpose SIEM foundation. At this stage it is intentionally high-level, to be developed later. It collects data **from the Host's own traffic and from the blockchain**, not by querying the Back-end heavily.

**VI:** Mỗi Host có thêm một **observability plane** gồm hệ thống monitor và nền tảng SIEM ở mức tổng quát. Ở giai đoạn này, thiết kế cố ý ở mức khái quát để phát triển sau. Dữ liệu được thu **từ lưu lượng của chính Host và từ blockchain**, không truy vấn dồn dập vào Back-end.

### 6.1 Monitoring

| Capability / Chức năng | EN | VI | Suggested tools / Công cụ gợi ý |
|---|---|---|---|
| Metrics | Latency, error rate, throughput, queue depth, chain-write lag | Độ trễ, tỉ lệ lỗi, thông lượng, độ dài hàng đợi, độ trễ ghi chain | Prometheus, Grafana |
| Logs | Gateway, AuthN, policy, evidence writer logs | Log gateway, AuthN, policy, evidence writer | Loki or OpenSearch, Fluent Bit/Vector |
| Health | Passive health from real traffic plus light active probes | Sức khỏe thụ động từ traffic thật và probe chủ động nhẹ | Prometheus blackbox (low frequency) |
| Alerts | Threshold and anomaly alerts | Cảnh báo theo ngưỡng và bất thường | Alertmanager |
| Dashboards | Host, chain, Back-end (derived) views | Dashboard Host, chain, Back-end (suy ra) | Grafana |

### 6.2 SIEM (general level / mức tổng quát)

| Layer / Tầng | EN | VI |
|---|---|---|
| Collection | Host access logs, auth decisions, token events, evidence-writer events, blockchain events, optional Back-end logs shipped passively | Log truy cập Host, quyết định xác thực, sự kiện token, sự kiện evidence-writer, sự kiện blockchain, log Back-end (tùy chọn, gửi thụ động) |
| Normalization | Common schema (e.g. ECS-like fields) | Schema chung (ví dụ trường dạng ECS) |
| Storage | Hot (recent) and cold (archive) tiers | Tầng nóng (gần đây) và tầng lạnh (lưu trữ) |
| Detection | Rule-based now (brute force, replay, impossible travel, privilege abuse, evidence mismatch); ML later | Hiện tại theo luật (brute force, replay, impossible travel, lạm quyền, lệch bằng chứng); ML về sau |
| Correlation | Cross-source (Host + chain + Back-end) | Tương quan đa nguồn (Host + chain + Back-end) |
| Response (future) | SOAR hooks: auto-revoke token or identity via `RevocationList`, tighten rate limits | Móc SOAR (tương lai): tự thu hồi token/danh tính qua `RevocationList`, siết rate limit |
| Candidate stacks | Wazuh, Elastic Security, OpenSearch Security Analytics | Wazuh, Elastic Security, OpenSearch Security Analytics |

### 6.3 Integrity cross-check / Đối chiếu toàn vẹn

| EN | VI |
|---|---|
| The SIEM periodically compares off-chain logs against on-chain Merkle roots to detect tampering. | SIEM định kỳ đối chiếu log off-chain với Merkle root trên chain để phát hiện sửa đổi. |
| A mismatch raises a high-severity alert. | Sai lệch sẽ phát cảnh báo mức cao. |

---

## 7. Back-end Protection Design / Thiết kế bảo vệ Back-end

**EN:** Monitoring and SIEM must **never** be able to bring the Back-end down. The following rules are mandatory design constraints.

**VI:** Monitor và SIEM **không bao giờ** được phép làm sập Back-end. Các quy tắc sau là ràng buộc thiết kế bắt buộc.

| # | Principle / Nguyên tắc | EN | VI |
|---|---|---|---|
| 1 | One-way dependency / Phụ thuộc một chiều | The Back-end never depends on the monitor/SIEM. If the observability plane fails, the access path keeps working. | Back-end không phụ thuộc monitor/SIEM. Observability plane lỗi thì đường truy cập vẫn chạy. |
| 2 | Passive first / Ưu tiên thụ động | Derive metrics from traffic already passing through the Host (status codes, latency). No extra calls to the Back-end. | Suy ra metric từ traffic đã đi qua Host (status code, độ trễ). Không gọi thêm đến Back-end. |
| 3 | Light, rate-limited probes / Probe nhẹ, giới hạn tần suất | Active health checks hit a dedicated lightweight endpoint at low, fixed frequency (e.g. every 10–30 s) with timeouts. | Health check chủ động gọi endpoint nhẹ riêng, tần suất thấp cố định (ví dụ 10–30 giây) và có timeout. |
| 4 | Circuit breaker / Ngắt mạch | When the Back-end is slow or erroring, the Host opens a circuit breaker and stops forwarding or probing for a cool-down period. | Khi Back-end chậm hoặc lỗi, Host mở circuit breaker, ngừng chuyển tiếp hoặc probe trong thời gian chờ. |
| 5 | Rate limiting and load shedding / Giới hạn tốc độ và xả tải | Per-user, per-resource and global limits at the Host; excess requests are rejected (HTTP 429/503) before reaching the Back-end. | Giới hạn theo người dùng, tài nguyên và toàn cục tại Host; request vượt mức bị từ chối (429/503) trước khi đến Back-end. |
| 6 | Bulkhead isolation / Cách ly tài nguyên | Observability components run in separate containers with CPU/memory limits (cgroups) and their own queues, so they cannot starve the gateway. | Thành phần observability chạy container riêng, giới hạn CPU/RAM (cgroups) và hàng đợi riêng, không làm cạn tài nguyên gateway. |
| 7 | Async buffering and backpressure / Đệm bất đồng bộ | Logs and evidence go through a bounded queue (Redis Streams/Kafka). When full, sample or drop low-priority telemetry; never block requests. | Log và bằng chứng đi qua hàng đợi có giới hạn (Redis Streams/Kafka). Khi đầy, lấy mẫu hoặc bỏ telemetry ưu tiên thấp; không chặn request. |
| 8 | No heavy agents on the Back-end / Không agent nặng trên Back-end | Prefer Host-side collection. If a Back-end agent is needed, use a lightweight exporter with resource caps and read-only access. | Ưu tiên thu thập phía Host. Nếu cần agent Back-end, dùng exporter nhẹ, có giới hạn tài nguyên, chỉ đọc. |
| 9 | Protected database / Bảo vệ CSDL | SIEM never queries the production DB directly. Use a read replica or exported audit tables if ever needed. | SIEM không truy vấn trực tiếp DB production. Nếu cần, dùng read replica hoặc bảng audit xuất ra. |
| 10 | Back-pressure to the Host only / Áp lực dồn về Host | Under overload, the Host degrades itself (shedding, smaller batches) instead of pushing load onward. | Khi quá tải, Host tự giảm tải (xả tải, giảm kích thước lô) thay vì đẩy tải tiếp. |
| 11 | Priority tiers / Phân tầng ưu tiên | Tier 1: access decisions and evidence. Tier 2: security events. Tier 3: verbose metrics/logs (first to be dropped). | Tầng 1: quyết định truy cập và bằng chứng. Tầng 2: sự kiện bảo mật. Tầng 3: metric/log chi tiết (bỏ đầu tiên). |

**Overload behavior / Hành vi khi quá tải**

```
Request ──► Host rate limiter ──► Circuit breaker ──► Back-end
               │ over limit            │ open
               ▼                       ▼
            429/503               fast-fail 503
   Telemetry ──► bounded queue ──► SIEM (drop/sample if full)
```

---

## 8. Test Scenarios / Kịch bản kiểm thử

| # | Scenario (EN) | Kịch bản (VI) | Expected / Kỳ vọng |
|---|---|---|---|
| 1 | Valid login | Đăng nhập hợp lệ | ALLOW, evidence on-chain |
| 2 | Wrong or revoked identity | Danh tính sai hoặc bị thu hồi | DENY, evidence still recorded |
| 3 | Replay and token theft | Replay và đánh cắp token | Blocked / Bị chặn |
| 4 | Direct access to Back-end, bypassing Host | Truy cập thẳng Back-end, bỏ qua Host | Blocked by firewall / Bị firewall chặn |
| 5 | Tamper with off-chain logs | Sửa log off-chain | SIEM detects hash mismatch / SIEM phát hiện lệch hash |
| 6 | Blockchain down | Blockchain ngừng hoạt động | Fail-closed behavior / Hành vi fail-closed |
| 7 | Request flood (DoS) | Tấn công tràn request | Host sheds load; Back-end stays healthy / Host xả tải; Back-end ổn định |
| 8 | Monitor/SIEM stack stopped or overloaded | Dừng hoặc làm quá tải stack Monitor/SIEM | Access path unaffected / Đường truy cập không bị ảnh hưởng |
| 9 | Slow Back-end | Back-end chậm | Circuit breaker opens, probes pause / Circuit breaker mở, probe tạm dừng |
| 10 | Performance benchmark | Đo hiệu năng | Latency, TPS, sync vs batch evidence |

---

## 9. Roadmap / Lộ trình

| Phase / Giai đoạn | EN | VI |
|---|---|---|
| 1 | Infrastructure: 5 VMs, segmented network, internal CA | Hạ tầng: 5 VM, mạng phân vùng, CA nội bộ |
| 2 | Blockchain: Besu/Fabric and smart contracts | Blockchain: Besu/Fabric và smart contract |
| 3 | Back-end and database | Back-end và cơ sở dữ liệu |
| 4 | Host core: gateway, AuthN, policy, token, evidence writer | Host lõi: gateway, AuthN, policy, token, evidence writer |
| 5 | Front-end Apps | Front-end Apps |
| 6 | Observability plane: Prometheus/Grafana, log shipping, protective controls (rate limit, circuit breaker, bulkhead) | Observability plane: Prometheus/Grafana, chuyển log, cơ chế bảo vệ (rate limit, circuit breaker, bulkhead) |
| 7 | SIEM foundation: collection, normalization, basic rules, integrity cross-check | Nền tảng SIEM: thu thập, chuẩn hóa, luật cơ bản, đối chiếu toàn vẹn |
| 8 | Testing and benchmarking | Kiểm thử và đo hiệu năng |
| Future / Tương lai | ML detection, SOAR auto-response, multi-organization chain | Phát hiện bằng ML, phản ứng tự động SOAR, chain nhiều tổ chức |

---

## 10. Risks and Notes / Rủi ro và lưu ý

| Risk / Rủi ro | Mitigation (EN) | Giải pháp (VI) |
|---|---|---|
| Chain latency (1–5 s per block) | Decision cache, batch evidence, async writes | Cache quyết định, gom lô bằng chứng, ghi bất đồng bộ |
| Privacy | Hashes only on-chain | Chỉ lưu hash trên chain |
| Host as bottleneck / single point | Two Hosts, load balancing, health-based failover | 2 Host, cân bằng tải, failover theo health |
| Observability load on the Host | Resource caps, sampling, priority tiers | Giới hạn tài nguyên, lấy mẫu, phân tầng ưu tiên |
| Single-VM chain is only a simulation | Use multiple independent nodes in production | Dùng nhiều node độc lập khi triển khai thật |

---

*Status / Trạng thái: design draft for lab implementation / bản thiết kế nháp cho triển khai lab.*
