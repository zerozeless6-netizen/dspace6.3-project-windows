# Đồ án: Triển Khai và Tùy Biến Hệ Thống Thư Viện Số DSpace 6.3

[![DSpace Version](https://img.shields.io/badge/DSpace-6.3-blue.svg)](https://dspace.lyrasis.org/)
[![Java Version](https://img.shields.io/badge/Java-8-orange.svg)]()
[![Tomcat Version](https://img.shields.io/badge/Tomcat-9.0-green.svg)]()

Đây là mã nguồn phục vụ cho đồ án xây dựng hệ thống thư viện số dựa trên nền tảng mã nguồn mở DSpace. Dự án đã được tinh chỉnh, cấu hình và tùy biến giao diện (JSPUI) để phù hợp với yêu cầu thực tế triển khai trên môi trường Windows Server.

## 📖 Giới thiệu

Hệ thống được xây dựng nhằm mục đích lưu trữ, quản lý và phân phối các tài nguyên số (luận văn, tài liệu, hình ảnh, video...). Mã nguồn trong kho lưu trữ này chứa phần đã được biên dịch và cấu hình lại (deployment folder), bao gồm các tùy chỉnh về mặt giao diện người dùng và chức năng để tối ưu hóa trải nghiệm.

## 🚀 Các tính năng và tùy biến nổi bật (Customizations)

So với mã nguồn DSpace 6.3 gốc, đồ án này đã được thực hiện các nâng cấp và tùy biến sau:
- **Tùy biến Giao diện (JSPUI):** Chỉnh sửa giao diện người dùng với Bootstrap, tùy biến CSS (`dspace-theme.css`), cấu trúc lại Layout (Header, Navbar, Sidebar) để phù hợp với bộ nhận diện thương hiệu của trường/thư viện.
- **Hỗ trợ Media:** Tích hợp HTML5 Video Player cho phép xem trực tiếp các file MP4 ngay trên trình duyệt mà không cần tải về.
- **Cấu hình hệ thống:** Tối ưu hóa dung lượng tải lên (Upload Max File Size) để hỗ trợ các tài liệu và video có dung lượng lớn.
- **Bảo mật:** Đã xử lý bóc tách các thông tin nhạy cảm (Mật khẩu Database, Email App Password) ra khỏi hệ thống quản lý phiên bản Git (`.gitignore`).

## 🛠️ Công nghệ sử dụng

- **Mã nguồn lõi:** DSpace 6.3
- **Giao diện:** JSPUI (JavaServer Pages) / HTML5 / CSS / Bootstrap
- **Cơ sở dữ liệu:** PostgreSQL 9.6+
- **Máy chủ Web (Web Server):** Apache Tomcat 9.0
- **Tìm kiếm & Indexing:** Apache Solr (Tích hợp sẵn cùng DSpace)
- **Môi trường chạy:** Windows 

## 📂 Cấu trúc thư mục dự án

Kho lưu trữ này lưu trữ cấu trúc thư mục chạy thực tế (không phải mã nguồn gốc), một số thư mục đáng chú ý bao gồm:

```text
├── config/             # Chứa các tệp tin cấu hình (dspace.cfg, local.cfg đã được ẩn)
├── webapps/            # Các ứng dụng web được triển khai lên Tomcat
│   ├── jspui/          # Giao diện JSPUI đã được tùy biến
│   ├── solr/           # Ứng dụng tìm kiếm Solr
│   └── xmlui/          # Giao diện XMLUI (Dự phòng)
├── assetstore/         # [Ignored] Thư mục chứa các tệp tin số (File PDF, MP4,...)
├── log/                # [Ignored] File log hệ thống
└── lib/                # [Ignored] Các thư viện Java (.jar)
