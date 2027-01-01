# Hệ thống gonna: tài liệu tổng kết

Cập nhật Dec 31, 2026

Host `gonna` đã viết xong và chạy được ở chế độ lab, online và blockchain test trên máy thử. Nó chưa được deploy lên Render, chưa nối với `bdatlogistics` hay mạng Besu của `lidan`.

![Diagram: gonna là cổng duy nhất giữa front-end, back-end và chain (kiến trúc 4 repo)](images/chart-gonna.png)

+ fteslogistics · Front-end
+ gonna (highlighted) · Host: xác thực, phân quyền
+ bdatlogistics · Back-end: dữ liệu
+ lidan · Blockchain, PKI
+ Nét liền: hợp đồng đã cài ở gonna. Nét đứt: mới thử với bản thay thế, chưa nối repo thật.
+ fteslogistics → gonna: HTTPS
+ gonna ⇢ bdatlogistics: REST
+ gonna ⇢ lidan: JSON-RPC

## Ba chế độ chạy

| Chế độ | Cấu hình | Dùng khi | Đã kiểm chứng |
| --- | --- | --- | --- |
| Lab một tiến trình | `CHAIN_MODE=dev`, `BACKEND_MODE=memory` | phát triển, demo, VM lab | chạy thật qua TLS và Redis |
| Online | `GONNA_MODE=online` | Render free: front-end → Host → back-end, không blockchain | giả lập trên máy với back-end HTTPS |
| Blockchain test | `GONNA_MODE=chaintest` | Host + chain Anvil + test trong Docker network | 6 kịch bản đạt |

## Ba điều cần biết trước khi dùng

1. Ở chế độ online, phiên, sổ evidence, trạng thái thu hồi và luật đã tắt mất sau mỗi lần ngủ hoặc restart.
2. Host chưa ký được giao dịch cho Besu; chế độ test dùng Anvil và contract thử trong `gonna/chain/`.
3. Posture và MFA do client tự khai. Không dùng cho dữ liệu thật.

## Đọc gì tiếp

| Tab | Trả lời câu hỏi |
| --- | --- |
| Đã hoàn thành | Đã làm và đã kiểm chứng gì |
| Dự kiến | Còn thiếu gì, ai làm, cần quyết gì |
| Kết nối | Bốn repo trao đổi gì với nhau |
| Đặc tả fteslogistics, bdatlogistics, lidan | Mỗi bên phải cài gì |
| Triển khai | Chạy và deploy thế nào |
| Kiểm thử, Test case | Kiểm ra sao, kết quả gì |

# Đã hoàn thành

Tính đến 31/12/2026. Mọi mục dưới đây có trong `gonna.zip`; cột cuối nói đã kiểm đến đâu.

| Hạng mục | Nội dung | Kiểm chứng |
| --- | --- | --- |
| Đăng nhập, phiên | chữ ký ES256-RAW, JWT ES256, nonce và timestamp, gắn thiết bị, renew, logout | test tự động |
| Phân quyền | RBAC + ABAC v7, lọc dòng, che trường, deny-overrides | 47 ca conformance |
| Bảo vệ | rate limit, load shed, circuit breaker, fail-closed | test tự động; chưa chạy test tải |
| API nghiệp vụ | 5 loại tài nguyên, approve, dispatch, export; chặn lách duyệt đơn | test tự động |
| Quản trị | bật tắt luật, thu hồi người dùng, monitor | test tự động |
| Evidence | chuỗi hash, chữ ký, Merkle, đối chiếu toàn vẹn | test tự động |
| Lưu phiên | bộ nhớ hoặc Redis (cả TLS) | chạy thật với Redis |
| Chế độ online | khoá từ file, TLS do proxy, back-end REST, `render.yaml` | giả lập trên máy; chưa lên Render |
| Chế độ blockchain test | adapter JSON-RPC, 4 contract thử, deployer, compose | đạt trên Docker network với image dựng tại chỗ |
| Back-end mẫu | `cmd/mockbackend` cài đúng hợp đồng REST | dùng trong test tích hợp |
| CI/CD | workflow ci, release, deploy (runner tự host) | qua actionlint; chưa chạy trên GitHub |
| Giám sát | `/metrics`, Prometheus, 5 alert | chỉ kiểm cú pháp |
| Bộ mẫu cho 3 repo | `integration-kit.zip`: workflow, compose, cert, firewall | kiểm cú pháp; chưa chạy trong repo thật |

Host chỉ dùng thư viện chuẩn Go.

# Dự kiến thực hiện

Chưa mục nào dưới đây được làm. Thứ tự là đề xuất; chưa có hạn.

| # | Việc | Repo | Xong khi |
| --- | --- | --- | --- |
| 1 | Deploy thử Render, chạy `smoke.py` | gonna | ra `SMOKE OK` trên URL thật |
| 2 | Chạy CI trên GitHub | gonna | workflow `ci` xanh |
| 3 | Cài hợp đồng REST | bdatlogistics | BE-01 đến BE-06 đạt |
| 4 | Nối front-end thật ở chế độ `http` | fteslogistics | FE-01 đến FE-08 đạt |
| 5 | Viết contract, thêm `disabled()` | lidan | test tích hợp chạy với contract của lidan |
| 6 | Ký giao dịch cho Besu | gonna | test tích hợp chạy trên Besu |
| 7 | Lưu bền evidence và thu hồi ở chế độ online | gonna | restart không mất dữ liệu |
| 8 | Khoá trong Vault/SoftHSM, mTLS đi ra | gonna | không còn khoá PEM trên đĩa |
| 9 | Grafana, Alertmanager, SIEM, công cụ đối chiếu log | gonna/ops | alert gửi được ra ngoài |
| 10 | Test tải và benchmark | gonna | có số liệu TPS, độ trễ |

## Cần chủ dự án quyết

1. **Cách ký cho Besu:** viết ký secp256k1 trong Host, hoặc đặt một signer trung gian (ví dụ Web3Signer, chưa kiểm chứng).
2. **`PO-1001`:** đặc tả nói `u-mgr` duyệt được, nhưng `u-mgr` tạo đơn này nên luật phân tách nhiệm vụ từ chối. Host đang làm theo luật.
3. **Đổi `status` qua `PATCH`:** Host chặn đặt đơn thành `APPROVED`. Đặt vận đơn thành `IN_TRANSIT` vẫn được dù không có quyền `dispatch`, đúng theo đặc tả.

# Kết nối giữa gonna và ba repo

Không repo nào import code của repo khác. Chúng chỉ trao đổi giao thức, file và biến cấu hình.

| Kết nối | Giao thức | Xác thực | Trạng thái |
| --- | --- | --- | --- |
| fteslogistics → gonna | HTTPS, JSON | chữ ký đăng nhập, rồi Bearer token | gonna đã cài; chưa thử với front-end thật |
| gonna → bdatlogistics | REST/HTTPS | `X-Host-Key` + JWT người dùng | gonna đã cài; back-end thật chưa có |
| gonna → lidan | JSON-RPC | tài khoản do node giữ khoá | chạy với Anvil; Besu chưa được |
| lidan (PKI) → mọi máy | file cert | CA nội bộ | có script mẫu; chỉ cho VM lab |

## Trao đổi gì

| Từ → đến | Thứ trao đổi | Đặt vào |
| --- | --- | --- |
| gonna → fteslogistics | URL của Host | `VITE_HOST_URL` |
| fteslogistics → gonna | origin của front-end | `CORS_ALLOW_ORIGINS` |
| gonna → người dùng | khoá riêng `<user>.jwk.json` | nhập ở màn hình đăng nhập |
| bdatlogistics → gonna | URL back-end | `BACKEND_URL` |
| chung hai bên | khoá chia sẻ | `BACKEND_API_KEY` |
| gonna → bdatlogistics | khoá công khai ký token | `HOST_TOKEN_PUBKEY` (back-end mẫu) hoặc `TOKEN_PUBKEY` |
| lidan → gonna | địa chỉ contract | `CHAIN_DEPLOYMENTS`, `CHAIN_RPC` |

## Thứ tự nối

1. Front-end với Host, dùng `BACKEND_MODE=memory`.
2. Back-end thật, đổi sang `BACKEND_MODE=http`.
3. Contract của lidan trên Anvil.
4. Besu, sau khi Host ký được giao dịch.

# Đặc tả cho fteslogistics

Front-end chỉ gọi Host. Chi tiết đầy đủ nằm ở `API.md`, `openapi.yaml` và `gonna-host-spec.md`; tab này ghi phần phải làm để chạy với `gonna`.

## Cấu hình

- `VITE_API_MODE=http`, `VITE_HOST_URL=https://<host>` (không có `/` cuối). Giá trị được gắn vào lúc build.
- Origin của front-end phải nằm trong `CORS_ALLOW_ORIGINS` của Host.
- Static site cần rewrite mọi đường dẫn về `/index.html`; mẫu: `deploy/render/fteslogistics.render.yaml`.

## Đăng nhập và mỗi request

- `POST /auth/login` với `{userId, nonce, ts, fp, signature, posture}`.
- `signature` = ECDSA P-256 / SHA-256 của `userId|nonce|ts|fp`, raw r‖s 64 byte, hex thường.
- `nonce` = 24 ký tự hex, dùng một lần; `ts` = epoch ms, lệch tối đa 30 giây.
- Request sau đăng nhập gửi `Authorization`, `X-Nonce`, `X-Timestamp`, `X-Device-Fingerprint`, `X-Device-Posture`.
- Phiên 5 phút, gia hạn bằng `POST /auth/renew`, tối đa 30 phút. `renew` không cấp token mới.

## Phản hồi phải xử lý

| HTTP | `code` | Giao diện |
| --- | --- | --- |
| 401 | `TOKEN_INVALID`, `TOKEN_EXPIRED`, `REPLAY_DETECTED`, `STALE_TIMESTAMP` | đăng xuất |
| 403 | `POLICY_DENY` | hiện `decision.reasons` |
| 403 | `IDENTITY_REVOKED`, `TOKEN_BINDING_MISMATCH` | báo lỗi |
| 404 | `NOT_FOUND` | báo lỗi |
| 429 | `RATE_LIMITED` | không tự thử lại |
| 503 | `FAIL_CLOSED`, `CIRCUIT_OPEN`, `LOAD_SHED` | giải thích Host đang bảo vệ |

## Khác với mock

- Evidence ở chế độ online có `status: "local"` và không có `block`; đừng hiện như đã neo lên chain.
- `GET /api/monitor` có thêm khoá `chainMode`.
- Host bỏ qua `hourOverride` trừ khi bật `ALLOW_HOUR_OVERRIDE`.
- Trên Render free, request đầu sau khi Host ngủ có thể lỗi; nên có nút thử lại.

Khoá người dùng do lab cấp bằng `make keys`; front-end không tự tạo khoá.

# Đặc tả cho bdatlogistics

Back-end lưu dữ liệu và chỉ phục vụ Host. Host quyết định quyền, lọc dòng và che trường; back-end trả dòng đầy đủ. Hợp đồng REST này thay `proto/backend.proto` (gRPC). Mẫu chạy được: `gonna/cmd/mockbackend`.

## Xác thực

| Header | Kiểm tra |
| --- | --- |
| `X-Host-Key` | bằng `BACKEND_API_KEY`, so sánh thời gian hằng |
| `Authorization: Bearer <JWT>` | ES256, xác minh bằng khoá công khai của Host, kiểm `exp`; `sub` là người thực hiện |
| `X-Actor-Name` | tên hiển thị, percent-encoded |
| `X-Request-Id` | ghi log |

`GET /healthz` chỉ cần `X-Host-Key` và không chạm database. JWT có `iss` = `HOST_ID`; mỗi Host một khoá riêng.

## Endpoint

`{type}` là `shipment`, `order`, `inventory`, `vehicle` hoặc `supplier`.

| Method, path | Body | Trả về |
| --- | --- | --- |
| `GET /v1/{type}` |  | `{"rows":[...]}` |
| `GET /v1/{type}/{id}` |  | một dòng |
| `POST /v1/{type}` | dòng mới | dòng đã tạo, back-end sinh `id` (`SHP-`, `PO-`, `SKU-`, `VH-`, `SUP-`) |
| `PATCH /v1/{type}/{id}` | `status`, `qty`, `eta`, `driver` | dòng sau đổi |
| `DELETE /v1/{type}/{id}` |  | dòng đã xoá |
| `POST /v1/order/{id}/approve` |  | `status=APPROVED`, `approvedBy=sub` |
| `POST /v1/shipment/{id}/dispatch` |  | `status=IN_TRANSIT`, thêm `events` `{ts, text:"Dispatched by <tên>"}` |

Không có dòng thì trả `404`. Mã ngoài 2xx khác tính vào circuit breaker (mở sau 3 lỗi, nghỉ 8 giây). Không dùng redirect.

## Dữ liệu

| Loại | Trường |
| --- | --- |
| shipment | `id, orderId, origin, destination, warehouseId, partnerOrg, status, eta, hazmat, sensitivity, valueUSD, costUSD, createdBy, vehicleId, internalNotes, events` |
| order | `id, partnerOrg, warehouseId, items, status, valueUSD, createdBy, approvedBy, sensitivity, internalNotes` |
| inventory | `id, name, warehouseId, qty, reorderPoint, hazmat, sensitivity, partnerOrg` |
| vehicle | `id, type, partnerOrg, status, driver, warehouseId, hazmat, sensitivity` |
| supplier | `id, name, partnerOrg, rating, contractValueUSD, contact, sensitivity` |

⚠️ Luật từ chối không khớp khi thiếu thuộc tính. Luôn trả `sensitivity`, `partnerOrg`, `warehouseId`, `hazmat`, `valueUSD`, `createdBy` đúng kiểu (số là số, `hazmat` là boolean) ở các loại có trường đó.

## Vận hành

- Chế độ online: URL `https`, trả lời trong 10 giây (mặc định `BACKEND_TIMEOUT`).
- Database và seed do repo này tự quản. `gonna` không kết nối database.

# Đặc tả cho lidan

`lidan` cung cấp mạng chain, 4 contract và PKI. Chỉ hash và metadata lên chain. Bản tham chiếu đã chạy với `gonna`: `gonna/chain/GonnaHost.sol`.

## Contract

| Contract | Hàm Host gọi | Sự kiện |
| --- | --- | --- |
| IdentityRegistry | `register(string,bytes,uint8)`, `getIdentity(string) → (bytes,uint8,bool)` |  |
| RevocationList | `setRevoked(string,bool)`, `isRevoked(string) → bool` | `RevocationChanged(bytes32 indexed,bool,address)` |
| EvidenceLog | `anchorDecision(bytes32)`, `anchorBatch(bytes32,uint64,uint64,uint64)`, `getBatch(uint256) → (bytes32,uint64,address,uint64)` | `DecisionAnchored(bytes32 indexed,address,uint256)`, `BatchAnchored(uint256 indexed,bytes32,address)` |
| PolicyContract | `publish(uint32,bytes32,bytes32[])`, `current() → (uint32,bytes32)`, `disabled() → bytes32[]` | `PolicyPublished(uint32,bytes32,address)` |

## Quy tắc bắt buộc

- Khoá công khai dài 65 byte (`0x04‖X‖Y`, P-256), `alg=1`.
- Chỉ địa chỉ có `HOST_ROLE` được ghi; mỗi Host một địa chỉ.
- `anchorBatch` phát đúng một log; `topics[1]` là `batchId`.
- `publish` chỉ nhận version tăng; `current()` trả version 0 khi chưa publish.
- `disabled()` trả `keccak256` của id các luật đang tắt. Hàm này thêm ngoài phụ lục F.1; `IGonnaHost.sol` trong `integration-kit.zip` chưa có.

## File giao cho gonna

```json
{"chainId":"0x7a69","IdentityRegistry":"0x…","RevocationList":"0x…","EvidenceLog":"0x…","PolicyContract":"0x…"}
```

Ghi kèm việc đăng ký danh tính từ `registry.json` và cấp `HOST_ROLE`. Host tự mã hoá ABI, nên hiện không đọc gói `abi-vX.tgz`.

## Node RPC

Host đang dùng `eth_accounts`, `eth_sendTransaction`, `eth_call`, `eth_getLogs`, `web3_sha3`. Besu không giữ khoá để ký hộ, nên mạng QBFT theo GBUILD chưa nối được.

## PKI và firewall (VM lab)

step-ca cấp cert cho từng máy; RPC chỉ mở cho hai Host. Mẫu: `lidan/pki/` trong `integration-kit.zip`.

# Triển khai

Chọn một trong ba đường. Phần gRPC trong `claude/DEPLOY.md` đã được thay bằng REST.

## A. Render free (online)

1. Tạo khoá trên máy bạn:

```bash
make keys
openssl ecparam -name prime256v1 -genkey -noout -out keys/token.pem
openssl ecparam -name prime256v1 -genkey -noout -out keys/evidence.pem
openssl ec -in keys/token.pem -pubout -out keys/host-token-pub.pem
openssl rand -hex 32   # BACKEND_API_KEY
```

2. Render → New → Blueprint → repo `gonna` (đọc `render.yaml`).
3. Nhập `BACKEND_URL`, `BACKEND_API_KEY`, `CORS_ALLOW_ORIGINS`. Chưa có back-end thì đặt `BACKEND_MODE=memory`.
4. Thêm Secret Files `registry.json`, `token.pem`, `evidence.pem`, rồi Manual Deploy.
5. Kiểm: `python3 -I tests/e2e/smoke.py . https://<gonna>.onrender.com`.
6. Front-end: chép `deploy/render/fteslogistics.render.yaml` thành `render.yaml` của repo, đặt `VITE_HOST_URL`.

Gói free ngủ sau 15 phút không có request, thức mất khoảng 1 phút, và 750 giờ mỗi tháng dùng chung ([Render docs](https://render.com/docs/free), xem 30/12/2026). Không đưa `.jwk.json` lên Render.

## B. Blockchain test (Docker + Compose v2)

```bash
make chaintest        # dựng, test, dọn
make chaintest-up     # giữ chạy, Host ở http://127.0.0.1:8443
make chaintest-down
```

## C. VM lab

Thứ tự: PKI → blockchain → Host → giám sát → front-end → firewall. Back-end nối sau Host vì cần khoá công khai token. Các bước và bảng cổng nằm ở `claude/DEPLOY.md`.

- `deploy/compose.prod.yml` chạy chế độ lab (dữ liệu trong RAM).
- Nối back-end thật trên VM: dùng `GONNA_MODE=online` với `TLS_CERT`, `TLS_KEY`, `BACKEND_URL` https. Cấu hình này chưa thử trên VM.

## Biến cấu hình chính

| Biến | Ý nghĩa | Mặc định |
| --- | --- | --- |
| `GONNA_MODE` | `online`, `chaintest` hoặc trống | trống |
| `HOST_ID` | tên Host |  |
| `PORT` / `LISTEN_ADDR` | cổng nghe | 8443 |
| `TLS_CERT`, `TLS_KEY` / `TLS_TERMINATED_BY_PROXY` | TLS tại Host hoặc tại proxy |  |
| `IDENTITY_REGISTRY_FILE` | khoá công khai người dùng | `keys/registry.json` |
| `TOKEN_SIGNING_KEY`, `EVIDENCE_SIGNING_KEY` | khoá PEM | tự sinh, trừ online |
| `BACKEND_URL`, `BACKEND_API_KEY`, `BACKEND_TIMEOUT` | back-end | timeout 10s ở online, 800ms nơi khác |
| `CHAIN_RPC`, `CHAIN_DEPLOYMENTS`, `CHAIN_ACCOUNT_INDEX` | chain test |  |
| `REDIS_URL` | phiên, nonce dùng chung | bộ nhớ |
| `CORS_ALLOW_ORIGINS` | origin front-end |  |
| `POLICY_TZ` | múi giờ cho luật ngoài giờ |  |
| `METRICS_ADDR` | `/metrics` | `127.0.0.1:9090` |

## Rollback

Render: deploy lại commit cũ. VM: chạy workflow `deploy` với tag cũ. Migration database không tự lùi.

# Kế hoạch và kết quả kiểm thử

`make test` và test tích hợp chain đạt ngày 31/12/2026. Test tải, nối ba repo thật, Render và CI trên GitHub chưa chạy.

| Tầng | Phạm vi | Lệnh | Kết quả |
| --- | --- | --- | --- |
| Đơn vị, tích hợp trong tiến trình | engine, authn, store, gateway, back-end client | `make test` | đạt |
| Conformance | 47 ca chính sách + ca `certifications` rỗng | trong `make test` | đạt |
| Redis | store trên Redis thật | `TEST_REDIS_URL=redis://… make test` | đạt (26/12) |
| Smoke | đăng nhập, đọc, replay | `smoke.py` | đạt trên máy |
| Tích hợp chain | 6 kịch bản | `make chaintest` | đạt |
| Tải | xả request không đăng nhập | `k6 run tests/load/flood.js` | chưa chạy |
| Nghiệm thu với 3 repo | bảng FE, BE, CH ở tab Test case | thủ công | chưa chạy |

## Điều kiện nghiệm thu một bản phát hành

1. `make test` và `make chaintest` đạt.
2. `smoke.py` đạt trên môi trường vừa deploy.
3. Không có khoá riêng trong repo hay image.

## Chưa được kiểm

- Image Docker dựng từ image chính thức (môi trường thử không kéo được).
- `gofmt`, `vet` và test với Go 1.22; mới chạy bằng Go mới hơn.
- Phản hồi của Host chưa được đối chiếu tự động với `openapi.yaml`.

# Test case

Nhóm HOST và CH-T đã tự động và đạt. Nhóm FE, BE, CH và OPS chưa chạy. Người dùng mẫu theo §8 của `gonna-host-spec.md`.

## Host, tự động (`make test`)

| ID | Tình huống | Mong đợi |
| --- | --- | --- |
| HOST-01 | đăng nhập đúng khoá | 200, đủ 5 bước |
| HOST-02 | rủi ro phiên cao | 403 `POLICY_DENY` |
| HOST-03 | chữ ký sai / người lạ | 401 `BAD_SIGNATURE` / `UNKNOWN_IDENTITY` |
| HOST-04 | đăng nhập dồn dập | 429 `RATE_LIMITED` |
| HOST-05 | gửi lại nonce | 401 `REPLAY_DETECTED` |
| HOST-06 | token dùng từ thiết bị khác | 403 `TOKEN_BINDING_MISMATCH`, sau đó 401 |
| HOST-07 | renew, logout, gọi tiếp | 200, 200, 401 |
| HOST-08 | phiên hết hạn | 401 `TOKEN_EXPIRED` |
| HOST-09 | quá tải | 503 `LOAD_SHED` |
| HOST-10 | thiếu quyền hoặc luật ABAC chặn | 403 `POLICY_DENY` |
| HOST-11 | `PATCH`/`POST` đặt đơn `APPROVED` | 400 |
| HOST-12 | `valueUSD` là chuỗi | 400 |
| HOST-13 | tắt luật không tồn tại | 404 |
| HOST-14 | thu hồi người đang đăng nhập | 403 `IDENTITY_REVOKED`, sau đó 401 |
| HOST-15 | chain mất | 503 `FAIL_CLOSED` khi hết cache |
| HOST-16 | back-end lỗi liên tiếp | 503 `CIRCUIT_OPEN` |
| HOST-17 | đối chiếu evidence | phát hiện bản ghi bị sửa |

## Tích hợp chain (`make chaintest`)

| ID | Tình huống | Mong đợi |
| --- | --- | --- |
| CH-T1 | CORS, đọc qua back-end, replay | dữ liệu bị che đúng; 401 |
| CH-T2 | sửa tồn kho qua back-end | đọc lại thấy giá trị mới |
| CH-T3 | thu hồi qua Host | thấy trên chain; người đó bị chặn; khôi phục được |
| CH-T4 | thu hồi trực tiếp trên chain | Host từ chối đăng nhập |
| CH-T5 | tắt một luật | version trên chain khớp Host |
| CH-T6 | tạo evidence | được neo; đối chiếu không lỗi |

## Nghiệm thu fteslogistics

| ID | Bước | Mong đợi |
| --- | --- | --- |
| FE-01 | đăng nhập `u-mgr` | vào được, đồng hồ phiên khoảng 5 phút |
| FE-02 | `u-hcm` mở tồn kho | chỉ WH-HCM, báo số dòng bị ẩn |
| FE-03 | `u-disp` mở vận đơn | cột chi phí bị che |
| FE-04 | `u-carrier` mở vận đơn | chỉ VNEXPRESS |
| FE-05 | `u-fin` duyệt `PO-1001` | từ chối kèm lý do tiếng Việt và Anh |
| FE-06 | mạng `public`, xuất CSV | từ chối |
| FE-07 | mở trang Bằng chứng ở chế độ online | trạng thái `local` |
| FE-08 | chờ hết phiên | tự đăng xuất |

## Nghiệm thu bdatlogistics

| ID | Bước | Mong đợi |
| --- | --- | --- |
| BE-01 | thiếu hoặc sai `X-Host-Key` | 401 |
| BE-02 | JWT sai khoá hoặc hết hạn | 401 |
| BE-03 | list 5 loại | `{"rows":[...]}` đủ trường, đúng kiểu |
| BE-04 | tạo, sửa, xoá một dòng | trả đúng dòng; `id` do back-end sinh |
| BE-05 | approve và dispatch | `approvedBy` = `sub`; có thêm `events` |
| BE-06 | id không tồn tại | 404 |

## Nghiệm thu lidan

| ID | Bước | Mong đợi |
| --- | --- | --- |
| CH-01 | chạy bộ CH-T với contract của lidan | đạt cả 6 |
| CH-02 | địa chỉ không có `HOST_ROLE` ghi | revert |
| CH-03 | `publish` version không tăng | revert |
| CH-04 | RPC từ máy không phải Host (VM) | bị firewall chặn |

## Vận hành

| ID | Bước | Mong đợi |
| --- | --- | --- |
| OPS-01 | tắt Prometheus | đăng nhập và đọc vẫn chạy |
| OPS-02 | chạy `flood.js` | 429/503, Host vẫn sống |
| OPS-03 | restart Host trên Render | phải đăng nhập lại; luật trở về bật |
