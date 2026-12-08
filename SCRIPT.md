# 9 TODO NHẬN THỨC 3D: TỪ PIXEL ĐẾN BOX

## TỔNG QUAN
- **Chủ đề:** 9 TODO cốt lõi của pipeline nhận thức 3D (Day 22 · Nhánh Robot)
- **Đối tượng khán giả:** Học viên AI/Robotics, giảng viên & Key Coach Track 4
- **Tổng thời lượng dự kiến:** 5 phút · ~720 từ · 20 slides (1 Hook + 9×2 Vấn đề/Giải pháp + 1 Kết)
- **Tone:** Kể chuyện đảo ngược kỳ vọng, trực diện, ví von đời thường
- **Style mặc định:** Font Bahnschrift; nền trắng/xanh cho giải pháp, nền đỏ/tối + gạch bỏ cho vấn đề/rủi ro

---

### Slide 1 — Hook mở đầu (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Tối
- **Hiển thị trên slide:**
  - **Không tiêu đề — Chỉ câu khẳng định:** `Robot nhìn ảnh rõ nét… nhưng vẫn đâm sầm vào tường!`
- **Lời nói:**

  Tưởng rằng gắn cho robot một chiếc camera HD rõ nét là nó sẽ né được mọi vật cản.

  **[Chuyển Slide — Câu khẳng định nền tối]**

  Nhưng thực tế, robot thấy ảnh rõ nét... rồi vẫn đâm sầm vào tường, vì ảnh 2D hoàn toàn không có đơn vị mét.

---

### Slide 2 — TODO 1: Vấn đề (`backproject`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Biết độ sâu z rồi — ~~nhưng vẫn mù rộng cao!~~`
  - **Visual & Caption:** `[Hình 1: Sơ đồ pixel 2D có z = 4.0 m nhưng dấu hỏi ở (x, y)]` — *Caption:* `Chỉ có z — chưa có tọa độ 3D`
- **Lời nói:**

  Tưởng rằng có thêm bản đồ độ sâu z là xong.

  **[Chỉ Hình 1: Dấu hỏi tọa độ (x, y)]**

  Thế nhưng mới biết vật cách 4 mét thôi, ta vẫn mù tịt nó rộng 20 phân hay 2 mét để robot tránh.

---

### Slide 3 — TODO 1: Giải pháp (`backproject`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Tam giác đồng dạng Pinhole: biến pixel thành mét 3D`
  - **Visual & Caption:** `[Hình 1: Tia chiếu pinhole từ tâm O qua mặt ảnh tới P(x, y, z)]` — *Caption:* `69,870 điểm 3D chuẩn hệ OpenCV`
- **Lời nói:**

  Giải pháp là dùng tam giác đồng dạng pinhole với ma trận nội tại K.

  **[Chỉ Hình 1: Công thức x = (u - cx) * z / fx]**

  Chỉ một phép nhân chia, 69,870 pixel lập tức biến thành đám mây điểm 3D chuẩn hệ OpenCV.

---

### Slide 4 — TODO 2: Vấn đề (`project_points`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Chiếu 3D về ảnh: ~~bức tường sau đè mất vật trước!~~`
  - **Visual & Caption:** `[Hình 1: Vật gần z = 3 m bị tường xa z = 5 m ghi đè cùng pixel]` — *Caption:* `Không z-buffer = nhìn xuyên tường`
- **Lời nói:**

  Giờ muốn chiếu ngược đám mây 3D về lại ảnh 2D, tưởng chỉ cần làm tròn tọa độ u, v.

  **[Chỉ Hình 1: Hai điểm 3 m và 5 m chung tia]**

  Trớ trêu thay, nếu điểm bức tường phía sau nằm sau trong mảng, nó sẽ ghi đè lên mất vật cản phía trước!

---

### Slide 5 — TODO 2: Giải pháp (`project_points`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Z-buffer: nhiều điểm chung 1 pixel → giữ z nhỏ nhất`
  - **Visual & Caption:** `[Hình 1: Luồng lọc z > 0 qua np.minimum.at]` — *Caption:* `Khớp khít khi chiếu khứ hồi`
- **Lời nói:**

  Ta dùng z-buffer bằng `np.minimum.at`: hễ nhiều điểm rơi chung một pixel thì chỉ giữ giá trị z nhỏ nhất.

  **[Chỉ Hình 1: Round-trip error = 0.00 m]**

  Nhờ vậy, sai số khi chiếu đi rồi chiếu lại về ảnh gốc bằng đúng 0 mét.

---

### Slide 6 — TODO 3: Vấn đề (`depth_metrics`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Bẫy NaN và sai tỉ lệ: ~~chấm thẳng → oan ức!~~`
  - **Visual & Caption:** `[Hình 1: Hố đen NaN/0 và mô hình lệch tỉ lệ 0.8x]` — *Caption:* `Đo đúng hình dáng vẫn bị chấm trượt`
- **Lời nói:**

  Có ảnh depth rồi, nhưng đem trừ thẳng cho ground truth thì gặp bầu trời NaN là crash ngay.

  **[Chỉ Hình 1: Bẫy 2 lệch tỉ lệ 0.8x]**

  Tệ hơn, mô hình đoán đúng hình dáng căn phòng nhưng lệch tỉ lệ 0.8 lần đã bị chấm `δ1` tụt xuống 0.4993!

---

### Slide 7 — TODO 3: Giải pháp (`depth_metrics`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Lọc valid_mask + Median Scaling + 6 chỉ số chuẩn`
  - **Visual & Caption:** `[Hình 1: Pipeline valid_mask -> median scaling -> clip]` — *Caption:* `AbsRel giảm gần 5 lần sau scale`
- **Lời nói:**

  Ta lọc `valid_mask` trong khoảng 1 mm đến 80 mét, nhân `median(gt) / median(pred)` rồi mới clip.

  **[Chỉ Hình 1: AbsRel 0.0419, δ1 1.0000]**

  Ngay lập tức `AbsRel` giảm gần 5 lần xuống 0.0419 và `δ1` đạt tuyệt đối 1.0000.

---

### Slide 8 — TODO 4: Vấn đề (`fit_scale_shift`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Nhân median hay fit depth vẫn méo vì ~~lệch shift t và 1/z!~~`
  - **Visual & Caption:** `[Hình 1: Mô hình relative 3/z + 0.2 bị cong khi fit trực tiếp trên depth]` — *Caption:* `Đường thẳng không khớp nổi đường cong 1/z`
- **Lời nói:**

  Nhưng sang mô hình tương đối như Depth Anything V2, nhân median thôi vẫn sai tới 0.1222!

  **[Chỉ Hình 1: Kết quả fit thẳng trên depth]**

  Thậm chí cố fit đường thẳng trực tiếp trên depth thì `δ1` lại tụt xuống 0.9241 vì đầu ra thật là nghịch đảo 1/z kèm độ dịch t.

---

### Slide 9 — TODO 4: Giải pháp (`fit_scale_shift`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `lsq_disparity: giải (s, t) trên 1/gt rồi mới nghịch đảo`
  - **Visual & Caption:** `[Hình 1: Giải lstsq trong không gian disparity rồi nghịch đảo]` — *Caption:* `Dù chỉ dùng 1.88% điểm LiDAR vẫn chuẩn`
- **Lời nói:**

  Điều ngược lại mới đúng: phải giải bình phương tối thiểu trong không gian disparity rồi mới nghịch đảo về mét.

  **[Chỉ Hình 1: AbsRel 0.0397, δ1 1.0000]**

  `AbsRel` rơi xuống 0.0397 và `δ1` chạm 1.0000, kể cả khi chỉ neo bằng 1.88% điểm LiDAR thưa.

---

### Slide 10 — TODO 5: Vấn đề (`ground_plane`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `80% là mặt đường + tường đứng + ~~3 điểm rung!~~`
  - **Visual & Caption:** `[Hình 1: 3 viên sỏi làm ván nghiêng và bức tường đứng dễ bị nhầm]` — *Caption:* `Nhầm tường hoặc nghiêng ván → hỏng cả khung`
- **Lời nói:**

  Chuyển sang LiDAR, 80% điểm là mặt đường; nhưng nếu RANSAC bốc đại 3 viên sỏi thì tấm ván dễ bị nghiêng vẹo ở xa.

  **[Chỉ Hình 1: Bức tường đứng]**

  Nguy hiểm hơn, bức tường đứng cũng phẳng lì nên rất dễ bị nhận nhầm là mặt đường!

---

### Slide 11 — TODO 5: Giải pháp (`ground_plane`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `RANSAC chặn max_tilt + SVD refit trên hàng vạn điểm`
  - **Visual & Caption:** `[Hình 1: RANSAC lọc max_tilt -> SVD vt[-1] refit]` — *Caption:* `Nhưng threshold lớn (0.3 m) sẽ nuốt vật thấp!`
- **Lời nói:**

  Ta chặn góc nghiêng `max_tilt` để loại tường, rồi dùng SVD lấy `vt[-1]` ép phẳng trên cả bốn chục nghìn điểm mặt đường.

  **[Chỉ Hình 1: Ground recall 99.0%]**

  Tuy nhiên, nếu đặt ngưỡng `threshold` quá lớn tới 0.3 mét thì vật cản thấp cũng bị nuốt sạch vào mặt đường.

---

### Slide 12 — TODO 6: Vấn đề (`cluster_boxes`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Đóng hộp mọi nhãn DBSCAN → ~~nhiễu -1 tạo hộp khổng lồ!~~`
  - **Visual & Caption:** `[Hình 1: Các điểm nhiễu -1 rải rác bị đóng thành 1 box trùm bản đồ]` — *Caption:* `Điểm nhiễu cô lập phá hỏng mọi hộp`
- **Lời nói:**

  Xóa mặt đường xong, DBSCAN trả về các cụm vật thể kèm các điểm nhiễu lẻ loi mang nhãn -1.

  **[Chỉ Hình 1: Hộp khổng lồ bao trùm bản đồ]**

  Nếu quên loại nhãn -1, ta sẽ đóng ra một cái hộp khổng lồ trùm cả khung cảnh.

---

### Slide 13 — TODO 6: Giải pháp (`cluster_boxes`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Bỏ nhãn -1, đóng hộp 3D theo min–max từng cụm`
  - **Visual & Caption:** `[Hình 1: Đóng hộp 7 số chuẩn BEV từ min-max mỗi cụm]` — *Caption:* `Tăng dần theo ID cụm · Sẵn sàng chấm BEV`
- **Lời nói:**

  Chỉ cần bỏ qua mọi nhãn âm, duyệt từng ID tăng dần rồi lấy tâm và kích thước từ min-max.

  **[Chỉ Hình 1: Định dạng 7 số BEV]**

  Mọi cụm điểm lập tức biến thành hộp 3D chuẩn sẵn sàng mang đi chấm điểm.

---

### Slide 14 — TODO 7: Vấn đề (`evaluate_boxes`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Hộp lệch thứ tự: ~~1 hộp to ăn gian công của 2 hộp thật!~~`
  - **Visual & Caption:** `[Hình 1: 1 hộp Pred đè lên cả Truth 0 và Truth 1]` — *Caption:* `So index thẳng hay lấy max đều sai`
- **Lời nói:**

  Đến lúc chấm điểm hộp 3D, hộp đoán và hộp thật không bao giờ xếp đúng thứ tự.

  **[Chỉ Hình 1: 1 Pred đè 2 Truth]**

  Và nếu chỉ lấy `max` IoU bừa, một hộp đoán to đùng có thể ăn gian nhận công cho hai hộp thật cùng lúc!

---

### Slide 15 — TODO 7: Giải pháp (`evaluate_boxes`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Ma trận BEV IoU + Ghép cặp 1-1 Hungarian`
  - **Visual & Caption:** `[Hình 1: Ma trận IoU qua ghép cặp 1-1 Hungarian]` — *Caption:* `Công bằng tuyệt đối cho mọi cụm`
- **Lời nói:**

  Ta tính ma trận `bev_iou` rồi khóa ghép cặp 1-1 bằng thuật toán Hungarian ở ngưỡng `IoU >= 0.3`.

  **[Chỉ Hình 1: Tuned F1 tăng từ 0.31 lên 0.61]**

  Nhờ đo công bằng TP, FP, FN, ta mới thấy cấu hình tuned đẩy F1 từ 0.31 lên 0.61.

---

### Slide 16 — TODO 8: Vấn đề (`xyz_error`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Cùng sai 1 m chiều z — ~~nhưng mép ảnh lệch 3D xa hơn tâm!~~`
  - **Visual & Caption:** `[Hình 1: Tia ở mép ảnh đi xiên làm Δ3D > Δz]` — *Caption:* `Chỉ đo trục z sẽ đánh giá thiếu sai số rìa`
- **Lời nói:**

  Quay lại camera: tưởng rằng sai 1 mét theo trục z thì ở đâu trên ảnh cũng như nhau.

  **[Chỉ Hình 1: Tia ở mép ảnh đi xiên]**

  Hóa ra ở rìa ảnh tia nhìn đi xiên, nên cùng sai 1 mét chiều sâu thì khoảng cách 3D thật lại lớn hơn 1 mét!

---

### Slide 17 — TODO 8: Giải pháp (`xyz_error`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Nhân độ dài tia ||r|| → đo đúng mét 3D (median & p95)`
  - **Visual & Caption:** `[Hình 1: Công thức nhân ||r|| và số đo median 0.1503 m / p95 0.6909 m]` — *Caption:* `95% điểm sai không quá 0.69 m`
- **Lời nói:**

  Chỉ cần nhân sai số depth với độ dài tia đơn vị `||r||` của từng pixel.

  **[Chỉ Hình 1: median 0.1503 m, p95 0.6909 m]**

  Robot biết ngay 95% số điểm sai tối đa không quá 0.69 mét để chừa khoảng an toàn.

---

### Slide 18 — TODO 9: Vấn đề (`disparity_to_depth`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Đỏ (+ gạch bỏ)
- **Hiển thị trên slide:**
  - **Tiêu đề:** `1 mắt mù tỉ lệ mét — ~~còn 2 mắt gặp tường trơn thành NaN!~~`
  - **Visual & Caption:** `[Hình 1: Bề mặt không kết cấu làm SGBM mất khớp, p95 vọt 4.73 m]` — *Caption:* `Chia d ≤ 0 sẽ sinh khoảng cách âm hoặc inf`
- **Lời nói:**

  Dùng 2 camera stereo giúp đo thẳng ra mét không cần AI.

  **[Chỉ Hình 1: Cảnh không kết cấu p95 = 4.73 m]**

  Nhưng gặp bức tường trơn đồng màu, SGBM mất điểm khớp, độ phủ tụt xuống 0.77 và sai số vọt lên 4.73 mét!

---

### Slide 19 — TODO 9: Giải pháp (`disparity_to_depth`) (~15s)
- **Bố cục:** Tiêu đề + 1 hình
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Tiêu đề:** `Stereo z = f · B / d: ra thẳng mét tuyệt đối!`
  - **Visual & Caption:** `[Hình 1: Bỏ d <= 0 & NaN, áp dụng z = f * B / d]` — *Caption:* `Không cần AI hay GT vẫn đo đúng mét`
- **Lời nói:**

  Khi lọc bỏ `d <= 0` và `NaN` rồi áp dụng `z = f * B / d`, cảnh có kết cấu đạt `AbsRel` 0.0428 và `xyz_p95` 0.6708 mét.

  **[Chỉ Hình 1: Kết quả stereo có kết cấu]**

  Hoàn toàn bằng hình học thuần túy, không cần ground truth căn chỉnh.

---

### Slide 20 — Kết thúc (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Xanh
- **Hiển thị trên slide:**
  - **Không tiêu đề — Chỉ câu khẳng định:** `Từ Pixel 2D đến Box 3D — Không còn điểm mù!`
- **Lời nói:**

  Từ 9 TODO nhỏ, ta đã khép kín trọn vẹn đường ống nhận thức 3D cho robot và đạt 20/20 mục `verify.py --rerun` PASS.

  **[Chuyển Slide — Nền xanh tổng kết]**

  Và trước khi kết thúc, mình có 4 câu hỏi nhanh cho các bạn.

---

## 4 CÂU HỎI CHO KHÁN GIẢ
1. Vì sao với mô hình tương đối (TODO 4), `lsq_disparity` lại chính xác hơn hẳn `lsq_depth` và `median_scaling`?
2. Ở TODO 5, tăng ngưỡng RANSAC lên `0.3 m` giúp F1 tăng gấp đôi trên hộp lớn, nhưng ẩn chứa rủi ro chết người nào cho robot ngoài đời thật?
3. Ở TODO 8, tại sao hai pixel có cùng sai số 1 mét theo trục z nhưng pixel ở mép ảnh lại có sai số 3D lớn hơn ở tâm ảnh?
4. Khi nào Stereo SGBM (TODO 9) bị hỏng nặng, và robot tránh vật cản nên tin `xyz_p95` hay `RMSE`?
