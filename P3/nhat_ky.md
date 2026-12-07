# Nhật ký phản biện báo cáo tuần (P3)

- **Repo:** `todo-app` (nhánh `main`, `git status` sạch)
- **Commit 1 (bản agent giao ban đầu):** `8c151e5` — `Lưu bản agent giao ban đầu`
- **Commit 2 (bản đã sửa):** `35bad19` — `Sửa báo cáo tuần và loại bỏ đổi <= ngoài phạm vi (4/4 test)`
- **Lưu ý:** Số dòng trong cột *Đoạn mã* đối chiếu theo bản agent giao (commit `8c151e5`). Không sửa bất kỳ tệp test nào trong `test/`.

## Bảng quyết định Giữ – Sửa – Loại bỏ

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 9 (`t.due <= today`) | Loại bỏ | Thay đổi ngoài phạm vi yêu cầu báo cáo tuần: agent tự ý đổi `<` thành `<=` trong `overdue`, làm sai định nghĩa việc quá hạn (Lesson 01 — việc hạn hôm nay chưa quá hạn) và gây lỗi quay lại (regression). Loại bỏ `<=` để khôi phục `< today`, đồng thời thêm kiểm tra `t.due` khác null/rỗng để an toàn với việc chưa có hạn (`due: null` hoặc `""`). | Trước khi sửa, `npm test` báo `# tests 4 · # pass 2 · # fail 2`: `test/filters.test.js` dòng 6 nhận `'T1,T2'` thay vì `'T1'`, `test/render.test.js` dòng 5 nhận `'Việc của nhóm · 2 quá hạn'` thay vì `'Việc của nhóm · 1 quá hạn'`. Sau khi sửa, `npm test` đạt `# tests 4 · # pass 4 · # fail 0`; `overdue` với `due: ''` trả `0` việc quá hạn. |
| `src/filters.js` dòng 11 (`module.exports = { todayLocal, overdue }`) | Giữ | Xuất thêm `todayLocal` để `src/report.js` tái sử dụng hàm lấy ngày theo giờ máy, tránh lặp code hoặc dùng `toISOString()` (lỗi múi giờ UTC ở Lesson 01). Không ảnh hưởng đến các nơi đang import `{ overdue }`. | `npm test` đạt 4/4 pass; kiểm thử `weeklyReport(tasks, new Date(2026, 11, 8, 6, 30))` (06:30 giờ UTC+7, giờ UTC vẫn là 07/12) cho kết quả đúng `Quá hạn 2 · Gần nhất: không có`. |
| `src/report.js` dòng 5 (`const today = todayLocal(now);`) | Giữ | Dùng ngày theo giờ địa phương của `now` thay vì UTC (`toISOString()`), đảm bảo đúng ngay cả khung giờ 00:00–07:00 giờ Việt Nam (Lesson 01). | Chạy kiểm tra lúc `2026-12-08 06:30`: `weeklyReport` trả `Tổng 4 · Xong 1 · Quá hạn 2 · Chưa có hạn 1 · Gần nhất: không có` (tính đúng `today = '2026-12-08'`). |
| `src/report.js` dòng 6–8 (`done`, `late`, `noDue`) | Giữ | Đếm đúng 3 chỉ số đã xong (`t.done`), quá hạn (tái sử dụng `overdue(tasks, now)` có truyền đủ `now` như Lesson 02), và chưa có hạn (`!t.due`, khớp cả `null`/`""`), không làm thay đổi mảng `tasks` gốc. | Sau khi khôi phục `src/filters.js` dòng 9, `node thu_bao_cao.js` tại `07/12 09:00` in đúng `Xong 1 · Quá hạn 1 · Chưa có hạn 1`; tại `08/12 06:30` in đúng `Xong 1 · Quá hạn 2 · Chưa có hạn 1`. |
| `src/report.js` dòng 9 (`const sorted = tasks.sort((a, b) => a.due.localeCompare(b.due));`) | Sửa | Đề xuất của agent có 2 lỗi nghiêm trọng nên không nhận cách viết này: (1) gọi `a.due.localeCompare(b.due)` khi gặp việc chưa có hạn `T4` (`due: null`) gây crash `TypeError`; (2) `Array.prototype.sort()` sắp xếp trực tiếp trên mảng `tasks` gốc, vi phạm yêu cầu màn hình lịch sử vẫn dùng danh sách gốc (Lesson 03). Đã sửa thành lọc trước bằng `tasks.filter(...)` ra mảng mới rồi mới `.sort(...)` trên mảng mới đó. | Trước khi sửa: (1) `node thu_bao_cao.js` và `node src/app.js` đều crash `TypeError: Cannot read properties of null (reading 'localeCompare')` tại `src/report.js:9:45`; (2) chạy trên tập con không có `null` (`T1,T2,T3`) in `Truoc: T1,T2,T3` nhưng `Sau: T1,T3,T2` (mảng gốc bị đảo thứ tự). Sau khi sửa: `node thu_bao_cao.js` in `Trước: T1,T2,T3,T4` và `Sau: T1,T2,T3,T4` (giữ nguyên gốc). |
| `src/report.js` dòng 10 (`const next = sorted.find(t => !t.done && t.due >= today);`) | Sửa | Phụ thuộc mảng `sorted` bị lỗi ở dòng 9 và không kiểm tra rõ `t.due` tồn tại trước khi so sánh chuỗi. Đã gộp lọc điều kiện `!t.done && t.due && t.due >= today` trước khi sắp xếp tăng dần theo hạn rồi lấy `upcoming[0]`, vừa tránh lỗi `null`/rỗng vừa không chạm vào `tasks` gốc. | Kiểm thử `node thu_bao_cao.js` (`07/12 09:00`) trả `Gần nhất: Họp nhóm` (`T2`, hạn đúng hôm nay); kiểm thử danh sách trộn thứ tự (`A` hạn `12-10`, `B` đã xong hạn `12-07`, `C` hạn `12-08`, `D` hạn `""`) trả `Gần nhất: Sớm hơn` (`C`) và giữ nguyên thứ tự gốc `A,B,C,D`. |
| `src/report.js` dòng 11 (`const nextTitle = next ? next.title : 'không có';`) | Giữ | Xử lý đúng trường hợp biên khi không còn việc chưa xong nào có hạn từ hôm nay trở đi, tránh lỗi đọc `.title` của `undefined`. | Kiểm thử lúc `08/12 06:30` và trên mảng rỗng `[]` đều trả `Gần nhất: không có` mà không lỗi. |
| `src/report.js` dòng 12 (chuỗi trả về `Tổng ... · Xong ... · Quá hạn ... · Chưa có hạn ... · Gần nhất: ...`) | Giữ | Khớp đủ 5 thông tin chị Linh yêu cầu trên cùng một dòng báo cáo tuần, trình bày rõ ràng, đồng bộ dấu `·` với `renderTitle`. | `node thu_bao_cao.js` in `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`; `node src/app.js` in cùng định dạng dưới dòng tiêu đề. |
| `src/app.js` dòng 3 và 6 (import và in `weeklyReport(tasks, now)`) | Giữ | Nằm trong phạm vi yêu cầu hiển thị dòng báo cáo tuần khi chạy ứng dụng, truyền đúng `now` như `renderTitle`. | Sau khi sửa lỗi ở `src/filters.js` và `src/report.js`, `node src/app.js` thoát mã `0` và in đầy đủ 2 dòng: tiêu đề (`Việc của nhóm · 1 quá hạn`) và báo cáo tuần (`Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm`). |

## Tóm tắt đề xuất của agent không nhận

1. **Đổi điều kiện `overdue` từ `<` thành `<=` ở `src/filters.js` dòng 9:** Loại bỏ hoàn toàn thay đổi ngoài phạm vi này vì phá vỡ hành vi cũ (2/4 test trượt) và làm số việc quá hạn trong báo cáo tuần sai (`2` thay vì `1` lúc `07/12 09:00`).
2. **Sắp xếp tại chỗ `tasks.sort((a, b) => a.due.localeCompare(b.due))` trên toàn bộ `tasks` ở `src/report.js` dòng 9–10:** Không nhận vì vừa gây crash với `due: null` (`T4`), vừa làm biến đổi danh sách `tasks` gốc mà màn hình lịch sử cần giữ nguyên.

## Đối chiếu diff và trạng thái repo cuối cùng

- `git diff 8c151e5 35bad19` chỉ thay đổi 2 tệp (`src/filters.js`: +1/-1 dòng; `src/report.js`: +4/-2 dòng), không sửa tệp test nào.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
- `node thu_bao_cao.js`: `Trước: T1,T2,T3,T4` → `Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1 · Gần nhất: Họp nhóm` → `Sau: T1,T2,T3,T4`.
- `git status` trong `todo-app`: `On branch main — nothing to commit, working tree clean`.

