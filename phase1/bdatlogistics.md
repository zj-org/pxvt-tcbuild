# bdatlogistics: Tài liệu hệ thống

Dec 31, 2026 · @LE TRONG NGHIA

## Tổng quan

bdatlogistics (trong `GBUILD.md` là `trustchain-backend`) là Back-end dữ liệu logistics, chỉ để Host gọi. Bản dev đã build và chạy trên Render; chưa ghép với phía nào.

| Phía | Repo trong GBUILD | Vai trò | Trạng thái ghép nối |
| --- | --- | --- | --- |
| bdatlogistics | `trustchain-backend` | Dữ liệu: shipment, order, inventory, vehicle, supplier | Đang làm (tài liệu này) |
| fteslogistics | `trustchain-frontend` | Giao diện người dùng, chỉ gọi Host | Chưa ghép |
| gonna | `trustchain-host` | Đăng nhập, RBAC/ABAC, token, evidence | Chưa ghép |
| lidan | `trustchain-blockchain` (giả định) | Besu và smart contract | Chưa ghép |

## Trạng thái

- Có: API dữ liệu, PostgreSQL với Row-Level Security, xác minh token ES256, CI/CD, giả lập Host (`cmd/devhost`).
- Chưa xác nhận: test Go, workflow CI, và lệnh gọi trả `200` trên Render.
- Chưa có: blockchain, Redis, gRPC, API users.

## Câu hỏi còn mở

- lidan có đúng là phía blockchain không? Không tài liệu gốc nào nêu tên này.
- `gonna-host-spec-appendix.md` (mục G) chưa được cung cấp, nên công thức risk và claim token đang là giả định.
- Ai cung cấp thuộc tính người dùng cho gonna: registry/blockchain hay Back-end?

# Đã hoàn thành

Đây là những gì đã có trong repo bdatlogistics. Cột “Đã kiểm tra” ghi đúng mức đã được xác nhận.

| Hạng mục | Vị trí | Đã kiểm tra |
| --- | --- | --- |
| API dữ liệu 5 loại resource, duyệt đơn, điều phối, export | `cmd/backend`, `internal/api` | Build và chạy được trên Render (trả `403` khi thiếu khóa) |
| Xác minh token ES256 offline | `internal/auth` | Có test Go, chưa xác nhận kết quả |
| Policy engine RBAC/ABAC v7 | `internal/policy` | Bản mô phỏng Python khớp 47/47; test Go chưa xác nhận |
| Giả lập Host theo API.md (đăng nhập, phân quyền, che dữ liệu, evidence) | `cmd/devhost` | Chưa xác nhận |
| PostgreSQL, migration, Row-Level Security | `internal/store`, `migrations` | Chưa xác nhận |
| OpenAPI cho Host | `api/openapi.yaml` | Đúng cú pháp YAML |
| Workflow CI, Release, Deploy | `.github/workflows` | Đúng cú pháp YAML, chưa xác nhận lần chạy |
| Chế độ chạy sau proxy với `X-Host-Key` | `cmd/backend` | Đã thấy chặn request thiếu khóa trên Render |
| Script tạo token thử | `scripts/mint_token.py` | Đã chạy, chữ ký xác minh được |

## Giả định đã đưa vào mã

- riskScore = 5, cộng thiết bị không quản lý 30, chưa mã hóa 20, chưa vá 20, mạng public 25, không MFA 25; tối đa 100.
- Giờ tính theo UTC+7. Phiên 5 phút, gia hạn tối đa 30 phút.
- Claim token: `sub`, `fp`, `jti`, `iat`, `exp`.
- Chi phí, giá trị đơn, xe và nhà cung cấp trong seed là dữ liệu thử.

## Điểm cần biết về policy v7

Luật ghi ngoài giờ áp cả cho việc tạo phiên. Người không on-call không đăng nhập được từ 22:00 đến 06:00.

# Dự kiến thực hiện

Những việc dưới đây chưa làm. Thứ tự là đề xuất, chưa chốt lịch hay người phụ trách.

| Thứ tự | Việc | Phía | Lý do |
| --- | --- | --- | --- |
| 1 | Chạy `go test ./...` và sửa lỗi | bdatlogistics | Chưa có kết quả test nào được xác nhận |
| 2 | Deploy `cmd/devhost` và khai báo public key người dùng | bdatlogistics, fteslogistics | Có demo đăng nhập đến dữ liệu |
| 3 | Chốt claim token, công thức risk, nguồn thuộc tính người dùng | bdatlogistics, gonna | Chặn việc ghép Host |
| 4 | Viết `trustchain-host` | gonna | Thay `devhost` |
| 5 | Dựng Besu và 4 contract | lidan | Identity, policy, evidence, thu hồi |
| 6 | Nối gonna với blockchain, fail-closed | gonna, lidan | Đúng mô hình Zero Trust |
| 7 | API users nếu Back-end giữ danh tính | bdatlogistics | Tùy quyết định ở việc 3 |
| 8 | mTLS trên máy chủ riêng | bdatlogistics, gonna | Render không hỗ trợ mô hình này |
| 9 | Redis, proto/gRPC, circuit breaker, load shedding | bdatlogistics, gonna | Có trong GBUILD |
| 10 | Observability và kịch bản k6 | toàn hệ thống | Theo GBUILD mục 9 và 11 |

# Kiến trúc

Sơ đồ là kiến trúc đích theo `GBUILD.md`. Hiện chỉ bdatlogistics và PostgreSQL đã được dựng.

![Diagram: Mọi truy cập đi qua Host, Back-end chỉ nghe Host (kiến trúc đích · 5 thành phần)](images/chart-bdatlogistics.png)

+ fteslogistics · Giao diện React
+ gonna (Host) · Xác thực, policy, evidence
+ bdatlogistics (highlighted) · API dữ liệu (đã có)
+ lidan (Blockchain) · Besu, 4 contract
+ PostgreSQL · Row-Level Security
+ fteslogistics → gonna (Host): HTTPS theo API.md
+ gonna (Host) → bdatlogistics: mTLS và token ES256
+ gonna (Host) → lidan (Blockchain): RPC, ABI
+ bdatlogistics → PostgreSQL: SQL

## Khác biệt ở bản dev trên Render

TLS kết thúc ở proxy của Render nên không có mTLS. Host chứng minh danh tính bằng header `X-Host-Key` cùng với token.

## Thành phần trong repo

| Thư mục | Trách nhiệm |
| --- | --- |
| `cmd/backend` | API dữ liệu cho Host, xác minh token offline |
| `cmd/devhost` | Giả lập Host cho lab |
| `internal/api` | Endpoint, envelope, kiểm tra dữ liệu vào, chuyển trạng thái |
| `internal/policy` | Đánh giá RBAC/ABAC |
| `internal/auth` | Chữ ký đăng nhập và token ES256 |
| `internal/store` | Bộ nhớ hoặc PostgreSQL |

## Ranh giới bảo mật

- `cmd/backend` trả dữ liệu đầy đủ, không xét RBAC/ABAC và không che trường.
- Row-Level Security chỉ chặn theo tổ chức đối tác và kho.
- Posture thiết bị do client tự khai, chưa được ký.

# Kết nối

bdatlogistics chỉ có một đầu nối trực tiếp: gonna. fteslogistics và lidan đi qua gonna.

| Kết nối | Giao thức | Xác thực | bdatlogistics cần | Phía kia cần | Trạng thái |
| --- | --- | --- | --- | --- | --- |
| fteslogistics → gonna | HTTPS, `API.md` | Chữ ký ECDSA khi đăng nhập, sau đó Bearer token | Không | URL của gonna | Chưa ghép |
| gonna → bdatlogistics (server riêng) | HTTPS, OpenAPI | mTLS và token | CA, public key của gonna, `HOST_NAMES` | Client cert, token | Chưa ghép |
| gonna → bdatlogistics (Render) | HTTPS | `X-Host-Key` và token | `HOST_SHARED_SECRET`, public key | Khóa chung, token | Chưa ghép |
| gonna → lidan | RPC HTTPS, ABI | Theo lidan | Không | `abi-vX.Y.Z.tgz`, địa chỉ contract | Chưa ghép |

## Demo tạm khi chưa có gonna

fteslogistics trỏ `VITE_HOST_URL` tới `cmd/devhost`. devhost cần `config/user-keys.json` và `CORS_ORIGIN` đúng địa chỉ front-end. Dữ liệu và evidence mất khi restart.

# Đặc tả fteslogistics

Giao diện chỉ gọi gonna theo `API.md`, không gọi Back-end hay blockchain.

## Đăng nhập

- `POST /auth/login` với `{userId, nonce, ts, fp, signature, posture}`.
- `signature` là ECDSA P-256 SHA-256 của `userId|nonce|ts|fp`, dạng r||s 64 byte, viết hex.
- `nonce` dài 16 đến 128 ký tự, dùng một lần; `ts` lệch tối đa 60 giây.
- Public key của từng người dùng phải được đăng ký phía Host trước.

## Header cho mọi request sau đăng nhập

`Authorization`, `X-Nonce`, `X-Timestamp`, `X-Device-Fingerprint`, `X-Device-Posture` (JSON mã hóa base64).

## Endpoint

| Nhóm | Endpoint |
| --- | --- |
| Phiên | `POST /auth/logout`, `POST /auth/renew` |
| Dữ liệu | `GET, POST /api/{type}`; `GET, PATCH, DELETE /api/{type}/{id}` |
| Nghiệp vụ | `POST /api/order/{id}/approve`, `POST /api/shipment/{id}/dispatch`, `GET /api/shipment/export` |
| Quản trị | `/api/evidence`, `/api/evidence/verify`, `/api/policy`, `/api/users`, `/api/monitor` |

`type` là shipment, order, inventory, vehicle hoặc supplier.

## Xử lý lỗi

| Status và code | Giao diện làm gì |
| --- | --- |
| 401 `TOKEN_INVALID`, `TOKEN_EXPIRED`, `REPLAY_DETECTED`, `STALE_TIMESTAMP`, `UNKNOWN_IDENTITY` | Đăng xuất, đăng nhập lại |
| 403 `POLICY_DENY` | Hiện `decision.reasons` |
| 403 `IDENTITY_REVOKED`, `TOKEN_BINDING_MISMATCH` | Báo lỗi, kết thúc phiên |
| 403 `FIELD_MASKED` | Không cho sửa trường bị che |
| 409 `INVALID_STATE` | Báo trạng thái không cho phép thao tác |
| 429 `RATE_LIMITED`, 503 | Giải thích, không tự thử lại |

Trường bị che trả về `null` kèm `_masked`. `hidden` là số dòng bị lọc.

# Đặc tả gonna (Host)

gonna là nơi duy nhất quyết định quyền. Có thể dùng `cmd/devhost` làm bản tham chiếu hành vi.

## Chức năng bắt buộc

- Toàn bộ `API.md` cho fteslogistics.
- Xác minh chữ ký đăng nhập; đạt `signature-vectors.json`.
- Đánh giá `policy-bundle-v7.json`; đạt 47 ca trong `conformance.json`.
- Cấp token ngắn hạn (`TOKEN_TTL=5m`), thu hồi được.
- Fail-closed khi mất kết nối blockchain; rate limit, circuit breaker, load shedding.
- Ghi evidence theo lô; quyết định cấp quyền ghi đồng bộ.
- Publish public key ký token và schema evidence.

## Hợp đồng token với Back-end

JWT `ES256`, chữ ký r||s. Claim `sub` và `exp` là bắt buộc; `fp`, `jti`, `iat` đi kèm. `sub` phải có trong bảng `users` của Back-end.

## Gọi Back-end

- Gửi `Authorization: Bearer <token>`; trên Render thêm `X-Host-Key`.
- Sinh client từ `api/openapi.yaml`, pin bằng `BACKEND_PROTO_VERSION`. File này chưa mô tả `X-Host-Key`.

## Việc Host phải làm vì Back-end không làm

| Thao tác | Trách nhiệm |
| --- | --- |
| List, export | Lọc từng dòng, đếm `hidden`, che `maskFields` |
| Read | Lấy dòng, xét policy, che rồi trả |
| Create | Điền `warehouseId`, `partnerOrg`, `sensitivity` rồi xét policy |
| Update | Xét dòng hiện tại và dòng sau sửa, chặn ghi trường bị che |
| Delete, approve, dispatch | Đọc dòng hiện tại và xét policy trước khi gửi |

## Cần chốt với bdatlogistics

Công thức risk, nguồn thuộc tính người dùng, và cách xử lý dữ liệu đổi giữa lúc đọc và lúc ghi.

# Đặc tả lidan (Blockchain)

Tài liệu này giả định lidan là phía `trustchain-blockchain`. lidan chỉ giao tiếp với gonna.

## Yêu cầu theo GBUILD

- Mạng Besu QBFT 4 validator.
- Bốn contract: IdentityRegistry, PolicyContract, EvidenceLog, RevocationList.
- Hardhat để compile, test và deploy.
- Phát hành `abi-vX.Y.Z.tgz` và `deployments-lab.json` (địa chỉ contract, chain ID).
- RPC chỉ cho Host truy cập, dùng cert từ CA nội bộ.

## Giao diện contract đề xuất

GBUILD không định nghĩa hàm. Bảng này là đề xuất để lidan và gonna thống nhất.

| Contract | Hàm ghi | Hàm đọc |
| --- | --- | --- |
| IdentityRegistry | `register(userHash, publicKey)` | `getKey(userHash)` |
| RevocationList | `setRevoked(userHash, revoked)` | `isRevoked(userHash)` |
| PolicyContract | `publish(version, bundleHash)` | `current()` |
| EvidenceLog | `anchor(batchId, merkleRoot, count)` | `getBatch(batchId)` |

Không ghi dữ liệu cá nhân hay dữ liệu logistics lên chain, chỉ ghi hash.

# Deployment

Môi trường đang dùng là dev trên Render, chỉ với dữ liệu thử. Database Free hết hạn sau 30 ngày, tức khoảng cuối tháng 1/2027.

| Môi trường | Cách deploy | Bảo mật đường gọi | Trạng thái |
| --- | --- | --- | --- |
| Dev, Render | Push nhánh `dev`, Render build Dockerfile | `X-Host-Key` và token | Đã chạy |
| Lab, máy chủ riêng hoặc WSL | `docker compose` (`docs/DEPLOY.md`) | mTLS và token | Hướng dẫn đã viết, chưa hoàn tất |

## Render

1. Tạo PostgreSQL. Nạp `migrations/001_init.up.sql`, `deploy/seed-lab.sql`, rồi tạo user `app` thuộc `app_user`.
2. Tạo Web Service: nhánh `dev`, Language Docker, Health Check Path `/healthz`, Auto-Deploy sau khi CI đạt.
3. Đặt biến môi trường và Secret File như bảng dưới.

| Biến | Giá trị |
| --- | --- |
| `BEHIND_PROXY` | `1` |
| `HOST_SHARED_SECRET` | Chuỗi ngẫu nhiên từ 32 ký tự |
| `TOKEN_PUBKEY` | `/etc/secrets/host-token-pub.pem` |
| `DATABASE_URL` | Internal URL với user `app` |

## CI/CD

| Workflow | Khi nào chạy |
| --- | --- |
| CI | Pull request, push `main` hoặc `dev` |
| Release | Tag `vX.Y.Z`: đẩy image và OpenAPI |
| Deploy | Chạy tay, cần self-hosted runner `backend` |

## Sự cố thường gặp

| Triệu chứng | Xử lý |
| --- | --- |
| `301` hoặc `403` ở `/healthz` | Bỏ dấu `/` cuối URL |
| `403 forbidden` | So lại `X-Host-Key` |
| `401 TOKEN_INVALID` hoặc `TOKEN_EXPIRED` | Kiểm tra public key, tạo token mới |
| `500` | Xem Logs, kiểm tra `DATABASE_URL` |
| Request đầu chậm | Service Free vừa thức dậy |

# Test

Chưa có kết quả nào của `go test` được xác nhận. Đây là việc cần làm trước tiên.

## Lệnh chạy

```bash
make deps
go vet -tags postgres ./...
go test ./... -race
```

## Các lớp kiểm thử

| Lớp | Nội dung | Vị trí | Kết quả hiện có |
| --- | --- | --- | --- |
| Policy conformance | 47 ca RBAC/ABAC | `internal/policy` | Mô phỏng Python đạt 47/47 |
| Chữ ký | 7 vector ECDSA | `internal/auth` | Vector đúng khi kiểm bằng Python |
| Luồng Host | Đăng nhập, replay, che dữ liệu, duyệt | `internal/api` | Chưa xác nhận |
| PostgreSQL và RLS | Migration, cô lập đối tác | `scripts/check_rls.sql` trong CI | Chưa xác nhận |
| Smoke test | Health, list, tạo đơn, `401` | `.github/workflows/ci.yml` | Chưa xác nhận |
| Thủ công trên Render | Gọi qua `curl` | tab Test case | Chặn thiếu khóa: đã thấy |

## Tiêu chí đạt

CI xanh trên nhánh `dev`, và các ca R01 đến R08 cho đúng kết quả trên Render.

## Chưa có test

Tải và DoS, blockchain down, circuit breaker, phát hiện sửa log. Các kịch bản này thuộc `trustchain-tests` (GBUILD mục 11).

# Test case

Các ca R dành cho bản Render, H cho `devhost`, I cho kịch bản tích hợp sau này. Mọi ca R từ R03 dùng token của `u-mgr` và `X-Host-Key` đúng.

## Back-end trên Render

| ID | Thao tác | Kết quả mong đợi |
| --- | --- | --- |
| R01 | `GET /healthz` | `204` |
| R02 | `GET /api/shipment` không có `X-Host-Key` | `403` |
| R03 | `GET /api/shipment` không có token | `401 TOKEN_INVALID` |
| R04 | `GET /api/shipment` | `200`, có `SHP-2401` |
| R05 | `POST /api/order` với `warehouseId`, `valueUSD` số | `201` |
| R06 | `POST /api/order` với `valueUSD` dạng chuỗi | `400` |
| R07 | Duyệt `PO-1002` lần đầu, khi đang chờ duyệt | `200` |
| R08 | Duyệt `PO-1002` lần hai | `409 INVALID_STATE` |
| R09 | `GET /api/shipment/SHP-9999` | `404` |

## Giả lập Host

| ID | Thao tác | Kết quả mong đợi |
| --- | --- | --- |
| H01 | Đăng nhập hợp lệ | `200`, có token |
| H02 | Gửi lại đúng body đăng nhập | `401 REPLAY_DETECTED` |
| H03 | `u-disp` xem shipment | `costUSD` bị che |
| H04 | `u-mgr` duyệt `PO-1001` do mình tạo | `403` |
| H05 | PATCH đơn thành `APPROVED` | `409` |
| H06 | Carrier sửa `valueUSD` | `403` |
| H07 | `u-disp` xem `/api/users` | `403` |

## Policy conformance

| Nhóm | Ca |
| --- | --- |
| Phạm vi kho và đối tác | C01–C03, C16, C17, C42, C43 |
| Clearance, thiết bị, risk | C04–C06, C18, C26, C27, C34, C40, C46 |
| HAZMAT | C07–C09 |
| Duyệt và phân tách nhiệm vụ | C10–C12, C32, C33, C38 |
| Ngoài giờ | C13–C15, C28–C31, C35 |
| Mạng, MFA, bật tắt luật | C19, C20, C25, C45 |
| Che trường | C21–C23 |
| RBAC và thứ tự kết quả | C24, C36, C37, C39, C41, C44, C47 |

## Tích hợp toàn hệ thống (chưa chạy được)

| ID | Kịch bản | Kỳ vọng |
| --- | --- | --- |
| I01 | Đăng nhập hợp lệ | ALLOW, evidence on-chain |
| I02 | Danh tính sai hoặc bị thu hồi | DENY, vẫn ghi evidence |
| I03 | Replay, đánh cắp token | Bị chặn |
| I04 | Truy cập thẳng Back-end | Bị chặn |
| I05 | Sửa log off-chain | SIEM phát hiện |
| I06 | Blockchain down | Fail-closed |
| I07 | DoS | Host xả tải, Back-end ổn định |
| I08 | Monitor/SIEM dừng | Truy cập không ảnh hưởng |
| I09 | Back-end chậm | Circuit breaker mở |
