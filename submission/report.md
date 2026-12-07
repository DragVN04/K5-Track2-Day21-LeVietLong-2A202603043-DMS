# Báo cáo QC Day 21 · Nhóm g01

Nhóm kiểm tra ba video c1–c3, mỗi clip 480 frame ở 30 fps, cùng 12 ảnh landmark. Cả hai lượt có đủ 1.440 hàng state, 12 box và 600 điểm. Có 1.432 frame quan sát được. Tám frame 118–125 của c2 được đánh dấu `outside`.

## Phân công

| Thành viên | Mã học viên | Nhiệm vụ |
|---|---|---|
| Lê Việt Long | 2A202603043 | Phụ trách c1 và gom ZIP nhóm. Dùng Codex hỗ trợ nhãn lượt đầu và tự gán lại video cùng ba ảnh tổng hợp c1. |
| Phạm Tiến Phát | 2A202603063 | Phụ trách c2. Gán state và landmark, xuất hai lượt. |
| Nguyễn Văn Quang | 2A202603200 | Phụ trách c3. Gán state và landmark, xuất hai lượt. |

## Kết quả trước và sau review

| Hạng mục | Before | After |
|---|---:|---:|
| Cờ tự động mức lỗi | 14 | 0 |
| Cờ tự động mức review | 3 | 6 |
| Blocker tự động | 0 | 0 |
| Frame có lỗi state đã xác nhận | 50/1.432 (3,49%) | 2/1.432 (0,14%) |
| Điểm landmark sai group đã xác nhận | 294/600 (49,00%) | 0/600 (0%) |
| Event đủ ngưỡng có biên sai theo video | 1/3 (33,33%) | 1/3 (33,33%) |

Mẫu số tính riêng cho từng tầng. Tỉ lệ state trên áp dụng cho các lỗi đã đối chiếu ở c3, gồm thuộc tính review và nhãn miệng. Tỉ lệ landmark đo quan hệ group với box. Mỗi điểm chỉ tính một lần khi cùng lỗi sinh cả `BAD_GROUP` và `MISSING_POINT_ID`. Tỉ lệ event dùng ba đoạn đủ ngưỡng, kiểm biên theo frame quan sát được. Phần che khuất và đoạn cuối clip chờ review được ghi riêng. Các tỉ lệ mô tả các tiêu chí đã kiểm trong bộ bài này.

## Ca khó và quyết định review

- **c1, nhắm mắt ở cuối clip.** Frame 468–479 có 12 frame và chạm biên cuối. Giữ event ở trạng thái `pending` theo guideline. Trên ảnh LaPa c1r, 7 điểm mí phía xa được ước lượng bằng mô hình chạy cục bộ và đánh dấu `occluded` với lý do `pose`. Nhóm cần xác nhận căn cứ ước lượng trên ảnh.
- **c2 và c3, gộp landmark.** Tám ảnh có skeleton nằm ngoài group của box ở lượt đầu. Đối chiếu `faces.csv` và `landmarks.csv` cho thấy cả 12 ảnh ở lượt sau có đủ 50 ID trong cùng group với box. Ảnh LaPa c2r cần kiểm lại mắt và lông mày sau kính râm để chọn `occluded` hoặc `outside` theo mức quan sát được.
- **c3, biên ngáp và che khuất.** Video có ngáp ở frame 282–311, đủ 30 frame. Bản sau đã sửa nhãn miệng ở 312–319, nhưng `mouth=yawn` và `yawn_event=true` vẫn bắt đầu từ 280. Lệch 2 frame nằm trong dung sai B3, còn biên chính xác theo guideline là 282. Bốn đoạn bị che vẫn dùng `false`. Cần đặt `yawn_event=unknown` ở 70–99 và 349–381, `eyes_closed_event=unknown` ở 164–177 và 217–246.

## Đối chiếu lượt tự gán lại c1

Lê Việt Long tự gán lại video và ba ảnh tổng hợp c1 trên task `-r2` để kiểm tra độ nhất quán. So với bản `after`, có 45/480 frame khác nhau ở ít nhất một trường được `compare` tính (9,38%) và 147/150 điểm landmark trong dung sai (98%). Lượt tự gán lại thiếu hai event nhắm mắt đủ ngưỡng và có F1 sự kiện bằng 0. Đoạn `pending` cuối clip được loại khỏi mẫu số sự kiện. Hai ZIP của lượt này được lưu trong thư mục làm việc `exports/self-check/`.

Đối chiếu video cho thấy frame 16 có hai mắt `half` và các frame 140–147 có hai mắt bất đối xứng. Hai đoạn nhắm mắt đủ ngưỡng ở 18–33 và 278–293. Đoạn cuối bắt đầu ở 468 và kết thúc ở biên clip. Ba sai khác landmark đều ở p13. Khi phóng vùng mũi, vị trí bản chính phù hợp với đầu dưới nét sống mũi. Các quyết định và mốc được ghi trong [review log](qc/review_log.csv).

## Quyết định và phần còn mở

**Hold** cho cả hai lượt vì nhóm chưa có bản gán độc lập c1 để đo đồng thuận. Ở bản `after`, còn 1/3 event có biên sai theo phép kiểm chính xác. Clip c3 vẫn cần chỉnh mốc bắt đầu ngáp và event ở bốn đoạn bị che, sau đó xuất lại ZIP state `after`. Các điểm visibility ở hai ảnh LaPa c1r và c2r vẫn cần xác nhận theo ảnh. [Tóm tắt QC](qc/qc_summary.json)
