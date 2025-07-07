
# 🧭 Git Workflow Strategy (GitFlow Model)

> **Mục tiêu:** Giúp tổ chức phát triển phần mềm theo quy trình có kiểm soát, rõ ràng, và phù hợp với CI/CD, testing, production release.

---

## 🔀 Sơ đồ tổng quan

![GitFlow Diagram](../blob/main/docs/assets/gitflow-diagram.png)

*(Chèn hình của bạn vào đây, hoặc upload qua tab `Wiki > Images` nếu cần)*

---

## 🌱 Các loại branch chính

| Branch      | Mục đích                                                                 |
|-------------|--------------------------------------------------------------------------|
| `main` / `master` | Chứa mã **sẵn sàng triển khai production**. Chỉ nhận merge từ `release` hoặc `hotfix`. |
| `develop`   | Nhánh chính để tích hợp và test các tính năng trước khi release.        |
| `feature/*` | Dùng để phát triển **tính năng mới**. Tách ra từ `develop`.              |
| `release/*` | Chuẩn bị cho một bản phát hành: fix bug nhỏ, cập nhật version…          |
| `hotfix/*`  | Dùng để sửa lỗi khẩn cấp trên production. Tách từ `main`.               |

---

## 🔁 Quy trình làm việc

### 📌 1. Bắt đầu tính năng mới
```bash
git checkout develop
git checkout -b feature/login-page
```
→ Sau khi làm xong:
```bash
git checkout develop
git merge feature/login-page
git branch -d feature/login-page
```

---

### 📌 2. Chuẩn bị phát hành (release)
```bash
git checkout develop
git checkout -b release/v1.0.0
```
→ Trong nhánh này, bạn:
- Fix bug nhẹ
- Cập nhật version, tài liệu
- Không thêm tính năng mới

Khi sẵn sàng release:
```bash
git checkout main
git merge release/v1.0.0
git tag v1.0.0

git checkout develop
git merge release/v1.0.0
git branch -d release/v1.0.0
```

---

### 📌 3. Sửa lỗi khẩn cấp (hotfix)
```bash
git checkout main
git checkout -b hotfix/fix-login-bug
```
→ Sau khi sửa xong:
```bash
git commit -am "Fix login bug"
git checkout main
git merge hotfix/fix-login-bug
git tag v1.0.1

git checkout develop
git merge hotfix/fix-login-bug
git branch -d hotfix/fix-login-bug
```

---

## ✅ Quy ước đặt tên branch

| Loại        | Định dạng tên gợi ý                |
|-------------|------------------------------------|
| Feature     | `feature/[ten-tinh-nang]`          |
| Release     | `release/v[version]`               |
| Hotfix      | `hotfix/[ten-loi]`                 |

Ví dụ:
- `feature/register-form`
- `release/v2.0.0`
- `hotfix/fix-payment-fail`

---

## 🔍 Mẹo và lưu ý

- Không commit trực tiếp vào `main` hoặc `develop`.
- Luôn mở **pull request (PR)** và review trước khi merge.
- Có thể dùng `rebase` nếu muốn giữ lịch sử commit sạch.
- Tag phiên bản production bằng `git tag vX.X.X`.
- Tự động hóa bằng CI/CD để build/test/lint sau mỗi merge.

---

## 📚 Tham khảo

- [GitFlow original article (nvie.com)](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow vs GitFlow (Atlassian)](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
