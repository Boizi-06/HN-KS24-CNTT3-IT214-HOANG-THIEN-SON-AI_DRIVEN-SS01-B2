# Trả lời bài N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

| Thời điểm | Thay đổi đã thực hiện | Kết quả `npm test` |
|---|---|---|
| **Trước khi sửa** | Chưa sửa (`package.json` chạy `node --test test/*.spec.js`) | `tests 0`, `pass 0`, `fail 0` (exit code `0`) |
| **Sau lần sửa 1** | Sửa `scripts.test` trong `package.json` thành `node --test test/*.test.js` | `tests 4`, `pass 3`, `fail 1` (exit code `1`) |
| **Sau lần sửa 2** | Sửa `src/render.js`: đổi `overdue(tasks)` thành `overdue(tasks, now)` | `tests 4`, `pass 4`, `fail 0` (exit code `0`) |

Chi tiết từng bước:
- **Trước khi sửa:** `package.json` tìm mẫu `test/*.spec.js`, trong khi 3 tệp test của dự án (`test/filters.test.js`, `test/render.test.js`, `test/tasks.test.js`) đều kết thúc bằng `.test.js`. Vì không khớp tệp nào, runner chạy 0 test và báo `tests 0`, `pass 0`, `fail 0`.
- **Sau lần sửa 1 (`package.json`):** Runner chạy đủ 4 test và lập tức phát hiện 1 test lỗi ở `test/render.test.js` (`tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12`) với `TypeError: Cannot read properties of undefined (reading 'getFullYear')`, do `renderTitle` trong `src/render.js` gọi `overdue(tasks)` thiếu tham số `now`.
- **Sau lần sửa 2 (`src/render.js`):** Truyền đủ `overdue(tasks, now)`, cả 4/4 test đều qua (`tests 4`, `pass 4`, `fail 0`).

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- **Đúng về mặt câu chữ:** Khi chạy `npm test` lúc ban đầu, kết quả đúng là `fail 0` và lệnh kết thúc bình thường (exit code `0`), nên nói "không có test nào lỗi" không sai sự thật.
- **Nhưng vẫn không đủ để nhận:** Vì số test thực sự được chạy là **`tests 0`** (`0/4` test của dự án). Một lệnh test không chạy bất kỳ bài kiểm thử nào sẽ luôn cho `fail 0`, tạo cảm giác an toàn giả và bỏ lọt lỗi nghiêm trọng ngay trong `src/render.js` (thiếu `now` khiến hàm bị lỗi runtime). Vì vậy, khi kiểm tra kết quả, cần luôn kiểm tra **số test đã chạy (`tests`) và số test đạt (`pass`)** khớp với số test mong đợi của dự án trước khi xem số lỗi (`fail`).
