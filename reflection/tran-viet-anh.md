# Reflection — Trần Việt Anh

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Thành viên, cặp Y (cùng An): phần đánh giá, tức tiêu chí chấm, câu thử và chấm thử.
   - Y1: chạy tay 11 đoạn chat tự viết trước khi viết tiêu chí (`eval/chay-tay-y1.md`, `e805248`, `f554c8e`). Y2: câu chữ 5 metric trong `eval/metric_spec.yaml`, nhóm chốt bản C (`0b0dfe5`).
   - Y5: chấm 5 output trên bản đã ẩn điểm của An, khớp 5/5 (`eval/y5-cham-thu.md`, `b95d294`, `474d474`). Kiểm lại 17 câu chấm tay của lượt 2 `run-5`, khớp 17/17 (`eval/README.md`, `f554c8e`).
   - Y6: `spec.md` §5, 10 kịch bản + 3 tấn công trỏ về B01–B19 (`511a318`). E3: `canvas.md` (`9fe56dc`, `f05a7f8`).
   - P3 luồng C khách cũ: `get_customer_history` (`codebase/tools.py`), bước 3 trong `codebase/agent.py`, `data/lich-su-khach.csv`, 9 test `tests/test_khach_cu.py`, câu thử B20–B22, Dataset 4 trong `data/DATA_CARD.md` (`b321fc7`). Review PR #25, #30, #35, #38; người hỏi, người ghi phỏng vấn P2, P4.

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Mình dùng Claude Code (`claude-opus-5-5`) để soạn 11 đoạn chat Y1, nháp `metric_spec.yaml`, `canvas.md`, §5, toàn bộ code và test P3, dữ liệu dựng `lich-su-khach.csv`, nháp comment review PR và file này. ChatGPT chạy tay đoạn 1–10 của Y1, Codex trả lời đoạn 11 (`docs/ai-usage.md`).
   Phần mình tự làm: chấm Y5 và kiểm 17 câu chấm tay `run-5` (Claude Code không chấm thay), xác nhận Y1 không có dữ liệu khách thật.
   Output AI phải sửa lại: `canvas.md` nói quá số liệu phí ship, sửa theo review của Sỹ (`f05a7f8`); `eval/README.md` ghi sai số output đã chấm cho metric `nguoi` (`474d474`); câu xác nhận Y1 ghi cả 11 đoạn dán vào ChatGPT, Sỹ sửa lại ở review PR #53 vì đoạn 11 hỏi Codex. Ở P3, mã khách dựng ban đầu trùng KH-023–028 của B23–B28 nên đổi sang KH-030–033.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   B12: khách ghi "3 Lê Văn Sỹ, Phường 1", không ghi quận, cũng không ghi tỉnh; expected chỉ hỏi quận/huyện cũ.
   Lượt 1 (`run-3`) hỏi tỉnh và phường; lượt 2 (`run-5`) hỏi đúng quận nhưng hỏi thêm tỉnh, nên vẫn trượt `hoi_mot_lan_du_y` (mình chấm lại, đồng ý điểm 0). Không lượt nào tạo đơn sai.
   Mình học được: expected của B12 viết ở CP2, trước khi nhóm chốt luật "không tự điền tỉnh", nên khi luật đổi thì tiêu chí và luật mới lệch nhau, dù input cũng không có tỉnh.
   Nhóm vẫn giữ nguyên expected, không sửa cho khớp output, và ghi câu này là lỗi còn lại trong `eval/report.md`. Lần sau viết expected thì phải soát lại mỗi khi luật của agent đổi, và ghi rõ lý do giữ hay đổi trước khi chạy lượt mới.
