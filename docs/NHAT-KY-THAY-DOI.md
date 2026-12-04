# Nhật ký thay đổi hạ tầng – Nhóm 8 NT548

Ghi **mọi thay đổi** lên hệ thống: cả trong Git (PR) lẫn ngoài Git (gcloud, helm, kubectl, Cloudflare, Jenkins, GitHub settings). Mục **mới nhất ở trên cùng**. Không xóa hay sửa mục cũ. Nếu sai, thêm mục mới để đính chính.

Trạng thái tổng hợp của hệ thống nằm ở [`HIEN-TRANG.md`](HIEN-TRANG.md).

## Mẫu một mục

```markdown
### YYYY-MM-DD HH:MM · Tên · [Loại] Tiêu đề ngắn
- **Loại:** Git (PR #..) | GCP (gcloud) | Cụm (kubectl/helm) | Cloudflare | Jenkins | GitHub | Quyết định
- **Thay đổi:** làm gì, ở đâu
- **Lệnh / PR:** lệnh đã chạy hoặc link PR (KHÔNG dán bí mật)
- **Vì sao:**
- **Ảnh hưởng:** môi trường nào, có gián đoạn không, chi phí
- **Kiểm tra sau khi làm:** lệnh và kết quả
- **Hoàn tác:** cách quay lại
```

---

### 2026-12-04 17:00 · An · [Git] Tạo tài liệu hiện trạng và nhật ký thay đổi
- **Loại:** Git (PR)
- **Thay đổi:** thêm `docs/HIEN-TRANG.md`, `docs/NHAT-KY-THAY-DOI.md`, `CLAUDE.md`. Sửa `README.md`: đường dẫn image `app/` thành `boutique/`, bảng phụ trách.
- **Vì sao:** để cả nhóm và AI trợ giúp của từng người nắm đúng hiện trạng, tránh hướng dẫn theo tên cũ trong tài liệu kế hoạch.
- **Ảnh hưởng:** chỉ tài liệu, không đổi gì trên cụm.
- **Hoàn tác:** revert PR.

### 2026-12-04 16:51 · Cả nhóm · [Quyết định] Chọn hướng A: cách ly staging/prod trong cùng cụm
- **Loại:** Quyết định
- **Kiểm tra hiện trạng (04/12, An):**
  - Datapath Legacy, NetworkPolicy chưa bật, nên mọi NetworkPolicy (kể cả 7 cái ArgoCD tự cài) **không có hiệu lực**. Staging gọi được service của prod.
  - Chỉ 1 node pool `main-pool`. Ngày 03/12, `staging/productcatalogservice` và `prod/loadgenerator` bị `Pending` vì `Insufficient cpu`.
  - Không có PriorityClass cho ứng dụng.
  - 1 Gateway `boutique-gw` dùng chung, nhận route từ mọi namespace.
  - Webhook Kyverno `failurePolicy: Fail`.
- **Phương án bị loại:** B, cụm riêng cho prod (độc lập thật sự nhưng thêm khoảng 0,10 USD/giờ phí quản lý cụm, cộng tiền node, phải nhân đôi Gateway, ArgoCD destination, Kyverno, monitoring).
- **Kế hoạch:** A1 (prod-pool + taint) → A2 (PriorityClass) → A3 (Gateway 2 listener) → A4 (Calico + NetworkPolicy) → A5 (Kyverno failurePolicy), cùng luồng promote qua nhánh `release`. Chi tiết trong `HIEN-TRANG.md` mục 7.
- **Giới hạn đã chấp nhận:** không chống được sự cố control plane, zone, Gateway/LB, ArgoCD.
- **Người thực hiện:** An (nhóm đồng ý An làm cả phần `overlays/prod`, ArgoCD, helm values monitoring; báo nhóm trước khi sửa).

---

## Các mốc trước khi có nhật ký (tóm tắt)

| Ngày | Người | Thay đổi |
|---|---|---|
| 07/10 | An, Nam Anh | Tạo cụm `nt548-cluster`, `main-pool`, registry `app`, VM Jenkins |
| 11/10 | — | Tạo registry `boutique`. Tailscale Operator |
| 16/10 | An | Kyverno, Gateway `boutique-gw`, Cloudflare Origin cert, quota |
| 21/10 | An | Online Boutique v0.10.7 lên staging (`fe871be`) |
| 28–29/10 | Nam Anh, Jenkins | `.checkov.yaml`. Jenkins ghi tag `2b8d4e4` vào staging |
| 30/11 | Nhật | `overlays/prod`, Argo Rollouts canary frontend (#1–#3). Repo `mirror` được tạo. Có người thử `nginx:latest` cho `staging/currencyservice` |
| 01/12 | Dzũ | Stack monitoring (helm), tracing OTel cho 7 service, dashboard, PrometheusRule (#4–#8) |
| 02/12 | Hoàng | AI Agent RCA, Alertmanager → ai-agent → Slack (#9–#13) |
| 03/12 | An | PR #14: Kyverno cho phép `boutique/*`, vá thiếu kiểm tra initContainers ở prod. Vi phạm: staging 41→1, prod 46→0 |
| 03/12 | Nhật | PR #15: ArgoCD Application cho `platform/` |
| 03/12 | Jenkins | `prod: release v0.1.0` (ghi thẳng vào `main`) |
