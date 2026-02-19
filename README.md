# 🌙 Mini Project: Lua-Luau 🚀

Một dự án nhỏ nhằm khám phá sức mạnh của ngôn ngữ lập trình **Luau** — phiên bản phái sinh (derivative) nhanh, an toàn và có hệ thống kiểm tra kiểu dữ liệu (type-checking) của Lua.

---

## 📌 Tổng quan (Overview)

Dự án này được xây dựng để thực hiện [Tên chức năng chính của bạn, ví dụ: xử lý thuật toán/quản lý dữ liệu]. Mục tiêu chính là tận dụng khả năng **Static Typing** và **Performance Optimization** mà Luau cung cấp so với Lua thuần túy.

## ✨ Tính năng nổi bật (Features)

* **Type Safety:** Sử dụng hệ thống kiểm tra kiểu dữ liệu để giảm thiểu lỗi runtime.
* **High Performance:** Tận dụng interpreter được tối ưu hóa của Luau.
* **Modular Design:** Cấu trúc code theo dạng module dễ dàng mở rộng.
* **Linter Integration:** Tương thích tốt với `selene` hoặc `luau-lsp`.

## 🛠 Yêu cầu hệ thống (Prerequisites)

Để chạy dự án này, bạn cần cài đặt môi trường thực thi Luau:

* **Luau CLI:** [Hướng dẫn cài đặt](https://luau-lang.org/getting-started)
* Hoặc sử dụng trong môi trường **Roblox Studio**.
* **Rojo** (Nếu bạn muốn quản lý dự án theo cấu trúc file hệ thống).

## 🚀 Cài đặt & Sử dụng (Installation & Usage)

1.  **Clone repository:**
    ```bash
    git clone [https://github.com/username/mini-project-lua-luau.git](https://github.com/username/mini-project-lua-luau.git)
    cd mini-project-lua-luau
    ```

2.  **Chạy script chính:**
    ```bash
    luau main.luau
    ```

## 📂 Cấu trúc thư mục (Project Structure)

```text
├── src/
│   ├── modules/       # Các thư viện bổ trợ
│   ├── main.luau      # Điểm bắt đầu của ứng dụng
│   └── types.luau     # Định nghĩa các custom types
├── tests/             # Thư mục chứa các file unit test
└── README.md
