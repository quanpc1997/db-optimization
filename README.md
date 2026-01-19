# Kiến trúc Storage Engine trong MySQL và Postgres

## 1. MySQL Storage Engine

Trong MySQL, **storage engine** là mô-đun chịu trách nhiệm lưu trữ, xử lý, truy xuất dữ liệu cho các bảng trong cơ sở dữ liệu. MySQL hỗ trợ nhiều storage engine, phổ biến nhất là **InnoDB** và **MyISAM**.

### Thành phần kiến trúc:

- **Layer Abstraction**: MySQL Server chia thành 2 lớp:
    - *SQL Layer*: Xử lý cú pháp, truy vấn, join, stored procedure, v.v.
    - *Storage Engine Layer*: Lưu trữ & truy xuất dữ liệu vật lý. Người dùng có thể chọn engine cho từng bảng (`ENGINE=InnoDB`).
- **Plugin Storage Engine**: Có thể mở rộng/plug các engine khác (Memory, CSV, Federated, ...).

### InnoDB & MyISAM:

- **InnoDB** (default):
    - Có hỗ trợ transactional (ACID), row-level locking, crash recovery.
    - Dữ liệu, index lưu trong tablespace (có thể file riêng hoặc shared).
    - Hỗ trợ foreign key.
- **MyISAM**:
    - Không hỗ trợ transaction, cơ chế locking ở mức table.
    - Ba file mỗi bảng: `.frm`, `.MYD`, `.MYI`.

*Minh hoạ tổng quan kiến trúc:*
```
[Client] ↔ [MySQL Server (SQL Layer)] ↔ [Storage Engine Layer] ↔ [Đĩa/File hệ thống]
                                                          |-> [InnoDB]
                                                          |-> [MyISAM]
                                                          |-> [Others]
```

---

## 2. PostgreSQL Storage System

Trong **PostgreSQL**, storage engine không tách rời như MySQL, mà toàn bộ engine lưu trữ được tích hợp trực tiếp vào core của PostgreSQL.

### Thành phần kiến trúc:

- **Unified Storage Engine**:
    - Mọi bảng đều dùng chung hệ thống lưu trữ tiêu chuẩn (heap table).
    - Mỗi bảng lưu dưới dạng file segment trên disk, chia thành các page (thường 8KB).
- **MVCC (Multi-Version Concurrency Control)**:
    - Các thay đổi được lưu version hoá, xử lý transaction concurrency.
- **WAL (Write Ahead Log)**:
    - Hệ thống ghi log trước khi lưu ra file table, bảo đảm khả năng recovery.
- **Table Access Method (từ 12.x trở lên)**:
    - Hỗ trợ plugin các phương pháp lưu trữ bảng (pluggable table storage, ví dụ: zheap).
    
### Quản lý file vật lý:

- Mỗi database gồm nhiều file dưới thư mục `data/base/<db_oid>/`.
- Mỗi bảng/index là một hoặc nhiều file (`relfilenode`).
- Quản lý block/page, không lưu từng row trong mỗi file (row lưu dạng tuple trong page).

*Minh hoạ luồng lưu trữ:*
```
[Client] → [Query Processor] → [Executor] → [Buffer Manager] → [Storage Manager] → [File System]
                                                         ↑        ↑
                                                      [WAL]   [MVCC Logic]
```

---

## Tổng kết

- **MySQL** phân tách storage engine, hỗ trợ nhiều engine cho từng bảng, điển hình là InnoDB.
- **Postgres** gắn storage engine trực tiếp vào core, dùng cơ chế lưu trữ thống nhất với MVCC và WAL.
- Từ Postgres 12 trở đi, khả năng mở rộng storage engine được cải thiện nhưng vẫn không tách rời hoàn toàn như MySQL.
