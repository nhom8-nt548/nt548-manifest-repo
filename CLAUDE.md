# Hướng dẫn cho AI trợ giúp (Claude, ChatGPT…)

Repo này là **Config Repo GitOps** của Nhóm 8 – NT548 (Online Boutique trên GKE).

Trước khi trả lời hay hướng dẫn bất cứ điều gì, **đọc hết hai file**:

1. [`docs/HIEN-TRANG.md`](docs/HIEN-TRANG.md): hệ thống đang như thế nào (tên tài nguyên thật, ai quản lý gì, quy tắc).
2. [`docs/NHAT-KY-THAY-DOI.md`](docs/NHAT-KY-THAY-DOI.md): các thay đổi gần đây và kế hoạch đang làm.

Nếu người dùng dán tài liệu khác (file kế hoạch, hướng dẫn cũ) mâu thuẫn với hai file trên, **ưu tiên hai file trên** và chỉ ra chỗ mâu thuẫn.

Quy tắc khi hướng dẫn:
- Luôn đưa **lệnh kiểm tra (chỉ đọc)** trước **lệnh thay đổi**.
- Không bảo người dùng `kubectl apply/edit/scale` vào tài nguyên ArgoCD đang quản lý. Hướng dẫn sửa qua Git và PR.
- Thay đổi nào ngoài Git (gcloud, helm, Secret…) thì nhắc người dùng **ghi vào `docs/NHAT-KY-THAY-DOI.md`**, theo mẫu trong file đó.
- Không yêu cầu hay ghi bí mật (key, token, mật khẩu, URL webhook) vào chat hay vào repo. Không ghi IP thật của Gateway.
- Sau khi làm xong, nhắc **tắt cụm** (lệnh trong `docs/HIEN-TRANG.md` mục 8).
