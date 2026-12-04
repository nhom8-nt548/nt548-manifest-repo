# nt548-manifest-repo

Config Repo (GitOps) cua Nhom 8 – NT548. ArgoCD dong bo repo nay xuong cum GKE `nt548-cluster`.

| Thu muc | Noi dung | Phu trach |
| --- | --- | --- |
| `platform/namespaces/` | ResourceQuota, LimitRange cho `staging`, `prod` | An |
| `platform/gateway/` | Gateway `boutique-gw` (IP `boutique-ip`, TLS Cloudflare Origin) | An |
| `platform/kyverno/` | Chinh sach registry: Audit o staging, Enforce o prod (buoc 7.1) | An |
| `platform/monitoring/` | Helm values, dashboard, PrometheusRule | Dzu |
| `platform/aiops/` | AI Agent RCA | Hoang |
| `argocd/` | ArgoCD Application cho `platform/` | Nhat |
| `base/`, `components/`, `overlays/staging`, `overlays/prod` | Manifest Online Boutique (Kustomize) | Nhat |
| `docs/` | Hien trang he thong + nhat ky thay doi | Ca nhom |

Ten mien: `nhom8.hocmang.io.vn` (prod), `nhom8-staging.hocmang.io.vn` (staging).
Image ung dung: `asia-southeast1-docker.pkg.dev/project-d833ce9b-518c-4957-bad/boutique/<service>` (Jenkins build). Repo `app/` chi chua `ai-agent`.

Secret `cloudflare-origin-cert` (namespace `gateway-infra`) tao bang tay, KHONG nam trong repo.

**Doc truoc khi thay doi bat cu thu gi:** [`docs/HIEN-TRANG.md`](docs/HIEN-TRANG.md) va [`docs/NHAT-KY-THAY-DOI.md`](docs/NHAT-KY-THAY-DOI.md). Moi thay doi (ke ca ngoai Git) phai ghi vao nhat ky.
