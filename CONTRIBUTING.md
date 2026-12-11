# Hướng dẫn đóng góp (CONTRIBUTING)

Dự án **Small Business Owner** (SBO) – quản lý kho cho quán cà phê nhỏ.
Mọi thành viên làm theo quy ước dưới đây để GitHub và Jira liên kết tự động.

> **Quy tắc vàng:** luôn đưa Jira issue key (ví dụ `SBO-12`) vào tên branch, commit và PR.

---

## 1. Quy trình làm việc

1. Nhận issue trên Jira (chuyển sang **In Progress**).
2. Tạo branch từ `develop`.
3. Code, commit nhỏ và thường xuyên.
4. Push và mở Pull Request vào `develop`.
5. Có ít nhất **1 người review** và đồng ý.
6. **Squash merge**, xoá branch.
7. Cuối Sprint, leader merge `develop` → `main` để demo.

## 2. Branch

| Branch | Mục đích | Push trực tiếp? |
|---|---|---|
| `main` | Bản ổn định, dùng để demo | Không |
| `develop` | Tích hợp các tính năng | Không |
| `feature/SBO-<số>-<mô-tả>` | Làm tính năng mới | Có |
| `bugfix/SBO-<số>-<mô-tả>` | Sửa lỗi | Có |
| `chore/SBO-<số>-<mô-tả>` | Cấu hình, tài liệu, setup | Có |

Quy tắc đặt tên:
- Chữ thường, ngăn cách bằng dấu `-` (kebab-case).
- Mỗi issue một branch.

Ví dụ:
```
feature/SBO-12-inventory-list
bugfix/SBO-31-fix-search-empty-keyword
chore/SBO-40-update-readme
```

## 3. Commit

Định dạng (Conventional Commits + issue key):

```
<type>(SBO-<số>): <mô tả ngắn, thể mệnh lệnh, tiếng Anh>
```

| Type | Dùng khi |
|---|---|
| `feat` | Thêm tính năng |
| `fix` | Sửa lỗi |
| `docs` | Tài liệu |
| `refactor` | Sửa cấu trúc code, không đổi hành vi |
| `test` | Thêm/sửa test |
| `chore` | Cấu hình, thư viện, việc vặt |

Ví dụ:
```
feat(SBO-12): add inventory list API
fix(SBO-31): handle empty keyword in search
docs(SBO-40): update README setup steps
```

Lưu ý:
- Mỗi commit một việc, dòng đầu tối đa ~72 ký tự.
- Không commit file `.env`, `node_modules`, mật khẩu hay key.
- Tuỳ chọn (smart commit): `SBO-12 #time 2h #comment xong API`.

## 4. Pull Request

- Tiêu đề: `[SBO-12] Add inventory list API`
- Điền đầy đủ PR template (mô tả, cách test, ảnh chụp nếu có UI).
- PR nhỏ, tập trung một issue; nên dưới ~400 dòng thay đổi.
- Tự review diff trước khi nhờ người khác.
- Chỉ merge khi: đủ approve, không còn conflict, chạy local không lỗi.
- Dùng **Squash and merge**.

### Khi review
- Review trong vòng **24 giờ** làm việc.
- Góp ý cụ thể, lịch sự; phân biệt *bắt buộc sửa* và *gợi ý*.
- Người tạo PR tự sửa theo góp ý, không tự merge khi chưa có approve.

## 5. Trạng thái Jira tự động

| Sự kiện GitHub | Trạng thái Jira |
|---|---|
| Tạo branch có issue key | To Do → In Progress |
| Mở PR | In Progress → In Review |
| Merge PR | In Review → Done |

## 6. Quy ước code

- **Ngôn ngữ:** tên biến, hàm, file, commit viết bằng tiếng Anh.
- **Đặt tên:**
  - Biến/hàm: `camelCase`
  - Component React: `PascalCase` (file `InventoryList.jsx`)
  - Hằng số: `UPPER_SNAKE_CASE`
  - Bảng/cột database: `snake_case`
- **REST API:** danh từ số nhiều, ví dụ `GET /api/items`, `POST /api/items`.
- **Format:** dùng Prettier + ESLint; chạy trước khi commit.
- **Cấu hình:** biến môi trường đặt trong `.env`, cung cấp `.env.example`.

## 7. Definition of Done

Một story được coi là xong khi:
- [ ] Đáp ứng đủ Acceptance Criteria trên Jira
- [ ] Chạy được local, không lỗi console
- [ ] PR đã được review và merge vào `develop`
- [ ] Cập nhật README/tài liệu nếu có thay đổi cách chạy
- [ ] Issue Jira chuyển sang **Done**