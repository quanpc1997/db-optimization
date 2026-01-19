# Tối ưu DB – Query chậm có soi được không?

👉 **Những thứ MySQL có sẵn để “soi” query**
🔥 3 công cụ quan trọng (từ dễ → nâng cao)
Slow Query Log:	Bắt query chậm
Performance Schema:	Thống kê chi tiết
EXPLAIN / EXPLAIN ANALYZE Mổ xẻ từng query

👉 Với local + DBeaver: bắt đầu từ Slow Query Log + EXPLAIN là đủ ăn tiền

---

## I. Công cụ MySQL để soi query

### Slow Query Log

```sql
SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
```
Nếu:

`slow_query_log` = OFF → chưa bật

`long_query_time` = 10 → chỉ log query > 10s (quá cao)

Bật:

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.5;
```

📌 0.5s là ngưỡng hợp lý để tối ưu API

👉 Nếu muốn bắt tất cả query
```sql
SET GLOBAL long_query_time = 0;
```
---

### Log ra TABLE (dễ dùng local)

```sql
SET GLOBAL log_output = 'TABLE';
SET GLOBAL slow_query_log = 'ON';
```

Xem:

```sql
SELECT *
FROM mysql.slow_log
ORDER BY start_time DESC;
```

### Query chạy nhiều nhất

```sql
SELECT
  DIGEST_TEXT,
  COUNT_STAR,
  AVG_TIMER_WAIT/1000000000 AS avg_ms
FROM performance_schema.events_statements_summary_by_digest
ORDER BY COUNT_STAR DESC
LIMIT 10;
```

---

### Query tốn thời gian nhất

```sql
SELECT
  DIGEST_TEXT,
  SUM_TIMER_WAIT/1000000000 AS total_ms
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;
```

### Tổng hợp queries đã execute.
```sql
SELECT
    sql_text,
    COUNT(*) AS times,
    AVG(query_time) AS avg_time,
    MAX(query_time) AS max_time
FROM mysql.slow_log
WHERE start_time >= '2026-01-19 08:00:00'
GROUP BY sql_text
ORDER BY avg_time DESC;
```

### Query theo khoảng bảng
```sql
SELECT * FROM mysql.slow_log WHERE sql_text LIKE '%user_notification%' AND start_time >= '2026-01-19 08:00:00';
```

### Query theo khoảng thời gian
```sql
SELECT *
FROM mysql.slow_log
WHERE start_time BETWEEN '2026-01-19 08:00:00'
                     AND '2026-01-19 09:00:00'
ORDER BY start_time DESC;

```

## . EXPLAIN / EXPLAIN ANALYZE

### EXPLAIN

```sql
EXPLAIN
SELECT *
FROM user_notification
WHERE user_id = ?
ORDER BY created_at DESC
LIMIT 20;
```

Quan tâm:

* type = ALL ❌
* key = NULL ❌
* rows quá lớn ❌

---

### EXPLAIN ANALYZE (MySQL 8+)

```sql
EXPLAIN ANALYZE
SELECT ...
```

👉 Thấy:

* thời gian thật
* step nào chậm
* index có dùng không

---

## XIII. Workflow tối ưu DB cho 1 API

```
1. Bật slow query log
2. Gọi API / load test
3. Lấy top slow query
4. EXPLAIN / ANALYZE
5. Thêm index / rewrite query
6. Repeat
```
