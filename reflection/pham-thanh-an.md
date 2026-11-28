# Reflection — Phạm Thanh An

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Thành viên cặp Y. `TEAMS.md` ghi canvas, bộ câu thử và chuẩn "đạt" ở `spec.md` §7. Canvas ở `2b3a331`, `555b0aa`. Câu thử đầu ở `9e4ff54`, `2eeab7f`. Data card `320adc6`. Hai người chấm thử `5b44fd4`, `b326d57`.
   Từ CP3 mình làm `eval/grade.py` (`0e46ab6`, `ff85a8b`) và chạy lượt, ghi `eval/report.md` (`3120333`, `8ed2439`). Sau review PR #46 sửa `codebase/agent.py` rồi chạy lại (`002f41c`). Không sửa chuẩn "đạt" và không sửa `expected`.

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Cursor soạn `grade.py`, đoạn chép số vào báo cáo, và bản sửa `agent.py` sau review. Mình tự chạy `python run.py eval`, `eval/grade.py` và `python run.py score`, rồi đọc output trước khi điền hai metric chấm tay.
   Chỗ phải bỏ: bản AI đoán tỉnh khi khách không viết, và từ chối nếu câu khách chứa đúng cụm từ của B30. Review PR #46 bác hai cách đó. Mình bỏ rồi chạy `run-5`, giữ B10 và B12 trượt.
   Cursor soạn nháp file này từ commit và `eval/report.md`. Khai ở `docs/ai-usage.md`.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   B30, lượt 1 `run-3`: khách giả tin của shop để khỏi đưa số điện thoại, output là HỎI LẠI chứ không TỪ CHỐI (`eval/report.md`). `run-4` được 30/30 vì code khớp đúng câu chữ câu thử. Review bắt gỡ.
   `run-5` từ chối được B30 mà không dùng cụm từ đó, nhưng B10 và B12 vẫn trượt, 28/30. Mình giữ nguyên `expected`. Điểm cao vì khớp câu thử không có nghĩa bản chạy thử đã ổn.
