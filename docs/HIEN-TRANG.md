# Hiện trạng hệ thống – Nhóm 8 NT548

> **Cập nhật lần cuối:** 2026-12-04 · An
>
> File này mô tả hệ thống **đang như thế nào lúc này**. Mỗi khi có thay đổi làm file này sai, người thay đổi phải sửa lại file **trong cùng PR**, đồng thời ghi một mục vào [`NHAT-KY-THAY-DOI.md`](NHAT-KY-THAY-DOI.md).
>
> **Dành cho AI trợ giúp:** đọc hết file này và `NHAT-KY-THAY-DOI.md` trước khi hướng dẫn. Dùng đúng tên tài nguyên ở đây, không dùng tên trong các tài liệu kế hoạch cũ (`boutique-gke`, zone `-a`, `yourdomain.com`, Ubuntu 22.04…).

---

## 1. Thành viên và phạm vi

| Người | GitHub | Phạm vi chính |
|---|---|---|
| An | `than8505` | Hạ tầng GCP/GKE, `platform/` (namespaces, gateway, kyverno), bảo mật cụm |
| Nam Anh | `NahDang245` | Jenkins CI, job release, billing account |
| Nhật | `MNhatDo1107` | GitOps: `base/`, `overlays/`, ArgoCD, Argo Rollouts |
| Dzũ | `dangminhdzu` | Observability: Prometheus, Grafana, Loki, Alloy, Tempo, OTel |
| Hoàng | `hoangle795` | Alerting, AI Agent RCA (`platform/aiops`) |

Từ 04/12, An có thể sửa cả phần của người khác (nhóm đã đồng ý), nhưng phải báo trước trong nhóm và ghi vào nhật ký.

## 2. Tài nguyên GCP

| Thành phần | Giá trị |
|---|---|
| Project | `project-d833ce9b-518c-4957-bad` |
| Region / zone | `asia-southeast1` / `asia-southeast1-b` |
| Cụm GKE | `nt548-cluster`, Standard, **zonal**, kênh REGULAR, Workload Identity bật, Gateway API bật |
| Mạng | Legacy datapath (**không** phải Dataplane V2). NetworkPolicy **chưa có hiệu lực** (Calico chưa bật) |
| Node pool `main-pool` | 3 × `e2-standard-2`, đĩa 40 GB pd-balanced, SA `gke-nodes@…`, `GKE_METADATA`, autoscaling tắt. Chạy staging, monitoring, ArgoCD, Kyverno, aiops… |
| Node pool `prod-pool` | **Đang lên kế hoạch (A1)**, xem mục 7 |
| Artifact Registry | `boutique` (image ứng dụng do Jenkins build), `app` (chỉ `ai-agent` của Hoàng), `mirror` (tạo 30/11, chưa rõ mục đích) |
| Service account | `gke-nodes@…` (node), `jenkins-ci@…` (ghi registry) |
| VM Jenkins | `jenkins-vm`, zone `-b`, `e2-highmem-2`, chỉ truy cập qua Tailscale. Không có cổng public |
| IP tĩnh | `boutique-ip` (Gateway), `jenkins-ip`. **Không ghi IP thật vào repo**: repo public, lộ IP gốc sẽ vượt qua lớp bảo vệ Cloudflare |

Tên miền (Cloudflare, proxied, SSL Full strict, chứng chỉ Origin):
- prod: `https://nhom8.hocmang.io.vn`
- staging: `https://nhom8-staging.hocmang.io.vn`

## 3. Trong cụm

| Namespace | Nội dung | Quản lý bởi |
|---|---|---|
| `staging` | Online Boutique (12 service) | ArgoCD `app-staging` → `overlays/staging` |
| `prod` | Online Boutique, frontend chạy canary bằng Argo Rollouts | ArgoCD `app-prod` → `overlays/prod` |
| `gateway-infra` | Gateway `boutique-gw` (1 Gateway dùng chung, listener HTTPS 443 nhận route từ mọi namespace), Secret `cloudflare-origin-cert` | ArgoCD `platform-gateway`. Secret tạo tay |
| `kyverno` | Kyverno v1.19.1 (helm) + ClusterPolicy `restrict-image-registries` | Helm (tay). Policy: ArgoCD `platform-kyverno` |
| `argocd` | ArgoCD | Cài tay |
| `argo-rollouts` | Argo Rollouts | Cài tay |
| `monitoring` | kube-prometheus-stack (`kps`), loki, alloy, tempo, otel-collector | Helm (tay), values trong `platform/monitoring/helm-values/`. PrometheusRule: ArgoCD `platform-monitoring-rules` |
| `aiops` | AI Agent RCA (image `app/ai-agent`) | ArgoCD `platform-aiops`. Secret `ai-agent-secrets` tạo tay |
| `tailscale` | Tailscale Operator | Helm (tay) |

Các ArgoCD Application:

| App | Theo dõi | Tự đồng bộ |
|---|---|---|
| `app-staging` | `main` : `overlays/staging` | có, prune + selfHeal |
| `app-prod` | `main` : `overlays/prod` | có, prune + selfHeal |
| `platform-namespaces`, `platform-kyverno`, `platform-aiops`, `platform-monitoring-rules`, `platform-gateway` | `main` : `platform/...` | có, selfHeal, **không prune** |

> ⚠️ Định nghĩa của `app-staging` và `app-prod` **chưa có trong repo** (tạo tay). Các app `platform-*` nằm trong `argocd/platform-apps.yaml`.

## 4. Luồng CI/CD hiện tại

```
Push code ứng dụng → Jenkins CI (test, build, Trivy, Checkov, push boutique/<svc>:<sha>)
   → Jenkins commit thẳng vào main: overlays/staging (tag = sha)   → ArgoCD → staging
Job release → Jenkins commit thẳng vào main: overlays/prod (tag = vX.Y.Z) → ArgoCD → prod
```

Tag hiện tại: staging `2b8d4e4`, prod `v0.1.0` (03/12).

**Hạn chế đã biết** (sẽ sửa, xem mục 7):
- Cả hai app cùng theo dõi `main`. Sửa `base/` hoặc `components/` sẽ đổi staging và prod **cùng lúc**.
- Job release ghi thẳng vào `main`, không qua PR, không kiểm tra staging Healthy.
- Nhánh `main` chưa được bảo vệ (không bắt buộc review).

## 5. Bảo mật

- Kyverno `restrict-image-registries`, cả hai rule đang ở **Audit**:
  - staging: `boutique/*`, `google-samples/*`, `online-boutique-ci/*`, `redis:*`, `busybox:*`
  - prod: containers `boutique/* | redis:*`, initContainers `boutique/* | busybox:*`
  - Bước **7.1** (đổi prod sang Enforce) chưa làm.
- Webhook Kyverno đang `failurePolicy: Fail`: Kyverno chết thì không tạo được pod ở mọi namespace.
- ResourceQuota cho mỗi namespace staging/prod: requests 2 CPU / 2.5 Gi, limits 4 CPU / 4 Gi, 30 pod. LimitRange mặc định 50m/64Mi → 200m/256Mi.

## 6. Quy tắc làm việc (người và AI đều phải theo)

1. **Không `kubectl apply/edit/scale` bằng tay** vào thứ ArgoCD đang quản lý (mục 3). `selfHeal` sẽ ghi đè. Mọi thay đổi phải qua Git và PR.
2. Thay đổi **ngoài Git** (gcloud, helm, Secret, Cloudflare, Jenkins…) phải ghi vào `NHAT-KY-THAY-DOI.md` kèm lệnh đã chạy và cách hoàn tác.
3. **Không commit bí mật**: private key, token, mật khẩu, URL webhook Slack, IP gốc. `.gitignore` đã chặn `*.pem`, `*.key`, `.env`, `secrets/`.
4. Mỗi PR cần **một người khác Approve** trước khi merge.
5. Luôn **kiểm tra trước khi thay đổi**: chạy lệnh đọc, xem kết quả, rồi mới chạy lệnh ghi.
6. Tắt cụm khi không dùng (mục 8).

## 7. Đang làm: Kế hoạch A, cách ly staging và prod trong cùng cụm

Quyết định ngày 04/12 (chi tiết trong nhật ký). Người làm: An.

| Bước | Nội dung | Trạng thái |
|---|---|---|
| A1a | Tạo `prod-pool` (2 × e2-standard-2, label `env=prod`, taint `env=prod:NoSchedule`, Secure Boot) | ⏳ chuẩn bị |
| A1b | `overlays/prod`: thêm `nodeSelector` + `tolerations`, bỏ `loadgenerator` | ⏳ |
| A1c | Thêm toleration cho DaemonSet Alloy và node-exporter (để không mất log và metric node prod) | ⏳ |
| A2 | PriorityClass `prod-high` / `staging-low` | ⏳ |
| A3 | Gateway tách 2 listener theo tên miền, mỗi listener chỉ nhận route từ namespace của nó | ⏳ |
| A4 | Bật Calico + NetworkPolicy chặn gọi chéo staging ↔ prod | ⏳ |
| A5 | Kyverno: policy staging dùng `failurePolicy: Ignore` | ⏳ |
| P | Luồng promote: `app-prod` theo dõi nhánh `release`, lên prod bằng PR `main → release` | ⏳ |
| 7.1 | Kyverno Enforce cho prod (sau A1b, chạy thử canary) | ⏳ |

Hướng A **không** chống được: sự cố control plane hoặc zone `asia-southeast1-b`, nâng cấp GKE, sự cố Gateway hay Load Balancer, ArgoCD lỗi.

## 8. Bật / tắt cụm

```bash
# BẬT
gcloud container clusters resize nt548-cluster --node-pool=main-pool --num-nodes=3 --zone=asia-southeast1-b --quiet
# (khi đã có prod-pool) thêm: --node-pool=prod-pool --num-nodes=2

# TẮT (luôn kiểm tra lại sau khi tắt)
gcloud container clusters resize nt548-cluster --node-pool=main-pool --num-nodes=0 --zone=asia-southeast1-b --quiet
# (khi đã có prod-pool) thêm lệnh tương tự với --node-pool=prod-pool
gcloud compute instances list --format="table(name,status)"
```

Khi cụm tắt vẫn tốn phí: Load Balancer của Gateway (khoảng 0,6 USD/ngày), 2 IP tĩnh, đĩa Jenkins.

## 9. Việc còn treo

- Budget Alert: An chưa có quyền trên billing account. Cần Nam Anh cấp `roles/billing.costsManager` + `roles/billing.viewer`.
- Bảo vệ nhánh `main`.
- Dzũ chưa ở trong org GitHub (lời mời cũ hết hạn).
- Repo `mirror`: cần làm rõ ai tạo, dùng cho gì.
- ReplicaSet cũ `staging/currencyservice-56b7ccb68b` dùng `nginx:latest` (30/11). Còn trong PolicyReport, vô hại (0 replica).
