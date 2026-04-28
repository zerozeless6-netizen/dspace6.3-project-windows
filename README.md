# Dự án: Hệ Thống Thư Viện Số DSpace 6.3 (Windows Edition)

[![DSpace Version](https://img.shields.io/badge/DSpace-6.3-blue.svg)](https://dspace.lyrasis.org/)
[![Java Version](https://img.shields.io/badge/Java-8-orange.svg)]()
[![Tomcat Version](https://img.shields.io/badge/Tomcat-9.0-green.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-success.svg)]()

Repository này chứa mã nguồn cấu hình và bản phân phối của hệ thống Thư viện số được xây dựng dựa trên lõi **DSpace 6.3**. Dự án đã được tối ưu hóa, tùy biến giao diện và cấu hình chuyên biệt để vận hành trơn tru trên môi trường **Windows Server**.

## 📖 Giới thiệu chung

DSpace là nền tảng quản lý tài nguyên số mã nguồn mở hàng đầu. Trong dự án này, hệ thống được thiết lập nhằm mục đích lưu trữ, quản lý và phân phối hiệu quả các học liệu, tài liệu số, hình ảnh và đa phương tiện. 

Mã nguồn trong kho lưu trữ này (deployment folder) bảo lưu toàn bộ các tùy chỉnh về mặt giao diện người dùng (JSPUI) và các module mở rộng, giúp rút ngắn thời gian khi cần tái triển khai hệ thống mới.

## 🚀 Tính năng & Tùy biến nổi bật (Key Features)

So với mã nguồn DSpace nguyên bản, dự án này được tích hợp các cấu hình nâng cao:
- **Tùy biến Giao diện (JSPUI):** Re-design lại giao diện người dùng dựa trên framework Bootstrap. Tùy biến file CSS (`dspace-theme.css`) và chỉnh sửa bố cục HTML (Header, Navbar, Sidebar) nhằm mang lại trải nghiệm UX/UI thân thiện, phù hợp với bộ nhận diện của tổ chức.
- **Tích hợp Media Player:** Hỗ trợ xem trực tiếp các định dạng đa phương tiện (đặc biệt là MP4) ngay trên trình duyệt thông qua HTML5 Player tích hợp, thay vì chỉ cho phép tải về.
- **Tối ưu hóa Hệ thống:** Cấu hình mở rộng băng thông và dung lượng tải lên (Upload Max File Size) để đáp ứng các bộ dữ liệu và video dung lượng lớn.
- **Bảo mật:** Đã loại bỏ các tệp tin chứa thông tin nhạy cảm (Database Password, Email App Passwords) ra khỏi Version Control (`.gitignore`).

## 🛠️ Stack Công Nghệ

- **Core System:** DSpace 6.3
- **Frontend:** JSPUI (JavaServer Pages) / HTML5 / CSS / Bootstrap
- **Database:** PostgreSQL 9.6+
- **Web/Application Server:** Apache Tomcat 9.0
- **Search Engine:** Apache Solr (Tích hợp cùng DSpace)
- **Môi trường triển khai:** Windows

## 📂 Cấu trúc thư mục

Kho lưu trữ bao gồm cấu trúc thư mục thực thi với một số thành phần chính như sau:

```text
├── config/             # Tệp tin cấu hình môi trường (dspace.cfg, local.cfg yêu cầu cung cấp cục bộ)
├── webapps/            # Các ứng dụng Web được deploy qua Tomcat
│   ├── jspui/          # Thư mục chứa giao diện đã được tùy biến
│   ├── solr/           # Ứng dụng tìm kiếm Solr
│   └── xmlui/          # Giao diện XMLUI
├── assetstore/         # [Ignored] Kho chứa tệp tin vật lý số hóa (PDF, MP4,...)
├── log/                # [Ignored] Lịch sử hoạt động và log lỗi
└── lib/                # [Ignored] Các thư viện Java core (.jar)
