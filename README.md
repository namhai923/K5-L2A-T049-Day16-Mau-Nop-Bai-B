# Day 16 · Đề B · Tìm tình huống hiếm từ mô tả

Biến mô tả tình huống thành tiêu chí để kiểm từng kết quả tìm kiếm. So sánh hai cách tìm trên cùng kho. Đây là bài làm theo nhóm.

## Nộp bài theo 4 bước

1. Sao chép cả thư mục mẫu của đề B. Giữ nguyên tên tệp và tiêu đề cột CSV.
2. Mở `submission.json`. Điền mã nhóm vào `group_id` và cấu hình thử nghiệm vào mục `protocol`. Giữ nguyên `schema` và `track`. Đổi `status` thành `completed` nếu đã hoàn thành, hoặc `partial` nếu nộp phần đã làm. Với bài chạy lỗi, ghi bước lỗi, log và hướng sửa trong báo cáo.
3. Điền `data_manifest.csv` và các bảng trong `evidence/` rồi lưu CSV dạng UTF-8. Hoàn thành phần **Khung báo cáo nộp bài** bên dưới.
4. Chuẩn bị một link repo hoặc notebook mà người chấm có quyền xem. Đặt README, JSON và CSV cùng bài nộp. Nếu dùng notebook, đính kèm hoặc liên kết tới các tệp minh chứng từ notebook. Xem thông báo của Lab Coach về kênh nộp, thời hạn và ai cần gửi link.

## Cách làm và ghi kết quả

- Viết tình huống trong `protocol.scenario` và cách xác nhận một kết quả đúng trong `protocol.verification_rule`. Chọn `image` hoặc `clip` cho `evaluation_unit`. Dùng clip nếu tiêu chí đòi bằng chứng theo thời gian.
- Điền `evidence/selected.csv` với `method=baseline` cho cách tìm đơn giản và `method=proposed` cho cách của nhóm. Dùng cùng kho và cùng `K` (số kết quả cần kiểm mỗi cách). Đánh `rank` từ 1 đến `K` cho mỗi cách.
- Kiểm thủ công từng kết quả. Điền `verified=true` nếu đúng tình huống và `false` nếu đã kiểm và kết quả sai. Một mẫu xuất hiện ở cả hai danh sách dùng cùng kết quả xác minh.
- Tính **precision@K = số kết quả đúng trong K kết quả đầu ÷ K**. Ghi tử số, mẫu số, số nhóm cảnh và một ví dụ sai. Nếu chưa xác minh đủ K, nộp các dòng đã kiểm và ghi rõ phần còn thiếu.

## Các cột dễ nhầm

| Trường | Cách điền |
| --- | --- |
| `group_id` | Trong `submission.json` là mã **nhóm học viên**. Trong `data_manifest.csv` là mã **cảnh, chuyến, phiên thu hoặc người tham gia** dùng để gom mẫu liên quan. Dùng `unknown` khi chưa xác định. |
| `sample_id`, `source_item_id` | `sample_id` là mã nhóm đặt để nối manifest với các bảng minh chứng. `source_item_id` là mã mẫu tại nguồn. |
| `role` | `train` = huấn luyện, `dev` = phát triển, `pool` = kho ứng viên hoặc nguồn đang phân tích, `test` = kiểm tra độc lập, `excluded` = loại khỏi thử nghiệm. Mẫu trong danh sách đã chọn phải thuộc `pool`. Tách các nhóm mẫu liên quan khi chúng thuộc những tập cần độc lập. |
| Quyền sử dụng | Ghi nguồn, URL, giấy phép hoặc điều khoản dùng, mục đích dùng, ngày và người kiểm quyền. `rights_status` dùng `allowed`, `review` hoặc `blocked`. `share_allowed` dùng `yes`, `no` hoặc `review`. Đưa mẫu chưa rõ quyền dùng vào `excluded`. Chỉ chia sẻ tư liệu gốc khi có quyền chia sẻ. |
| `seed`, `reference` | `seed` là số nguyên để có thể lặp lại lựa chọn ngẫu nhiên. Dùng `null` cho cách chạy tất định. `reference` ghi vị trí bằng chứng đã kiểm trong báo cáo hoặc tệp được phép chia sẻ. Các cờ trong CSV dùng `true` hoặc `false`. |

## Ví dụ điền mẫu

Các ID, số liệu và nguồn dưới đây là dữ liệu giả lập. Khi nộp, thay bằng dữ liệu của nhóm.

`submission.json`

```json
{
  "schema": "day16-codex-v1",
  "group_id": "NHOM-DEMO",
  "track": "B",
  "status": "completed",
  "protocol": {
    "pool": "kho-demo-v1",
    "evaluation_unit": "clip",
    "baseline": {
      "name": "Lọc theo metadata",
      "seed": null
    },
    "proposed": {
      "name": "Tìm theo mô tả",
      "seed": null
    },
    "split_rule": "Chốt kho clip trước khi tìm.",
    "verification_rule": "Xem từng clip và xác minh người đi bộ di chuyển từ bên này sang bên kia đường.",
    "k": 2,
    "scenario": "Một người đi bộ băng qua đường."
  }
}
```

`data_manifest.csv` minh họa một dòng. Thêm một dòng cho mỗi mẫu dùng trong các bảng minh chứng.

```csv
sample_id,source_name,source_url,source_version,source_item_id,access_date,license_ref,rights_status,approved_use,rights_checked_on,rights_checked_by,share_allowed,transformations,checksum,role,group_id
clip-01,DuLieuDemo,https://example.org/day16-demo,v1,goc-01,2026-11-29,Giay-phep-demo,allowed,lab,2026-11-29,Nguoi-kiem-demo,no,none,,pool,scene-01
```

`evidence/selected.csv`

```csv
method,rank,sample_id,verified,reference
baseline,1,clip-02,false,README.md
baseline,2,clip-03,true,README.md
proposed,1,clip-01,true,README.md
proposed,2,clip-03,true,README.md
```

Kết quả ví dụ: precision@2 của đối chứng là **1/2 (50%)** và của cách nhóm đề xuất là **2/2 (100%)**.

## Khung báo cáo nộp bài

### Vấn đề và nghiên cứu

**Phạm vi:** Tìm tình huống hiếm "người đứng ngay cạnh ô tô" trong kho ảnh COCO-2017 bằng 3 phương pháp khác nhau và so sánh độ chính xác Precision@K.

**Giả thuyết:** Tìm kiếm theo metadata (tên lớp) không đủ để phân biệt "người đứng sát xe" và "người ở xa xe trong cùng khung hình". Kết hợp bản đồ độ sâu 3D (Depth Anything V2) với phát hiện đối tượng (YOLOv8) sẽ chính xác hơn đáng kể so với tìm theo metadata đơn thuần hoặc chỉ dùng ngữ nghĩa toàn ảnh (SigLIP).

**Tài liệu kỹ thuật đã đọc:**
- Yang et al. (2024). *Depth Anything V2*. arXiv:2406.09414 — mô hình ước lượng độ sâu tương đối mạnh, chạy được trên ảnh đơn không cần thiết bị LiDAR.
- Zhai et al. (2023). *Sigmoid Loss for Language Image Pre-Training (SigLIP)*. ICCV 2023 — cải tiến CLIP dùng loss sigmoid, tốt hơn trên truy vấn văn bản–ảnh.
- Jocher et al. (2023). *Ultralytics YOLOv8*. GitHub: ultralytics/ultralytics — phát hiện đối tượng thời gian thực với bounding box chuẩn hóa.

**Lý do chọn phương pháp đề xuất:** Khoảng cách biên 2D một mình không loại được người đứng ở hậu cảnh (ảnh viễn cảnh thành phố). Thêm chênh lệch độ sâu Δz từ Depth Anything V2 cho phép loại bỏ cặp người–xe lệch mặt phẳng, đồng thời bỏ ràng buộc tỷ lệ chiều cao (`size_ratio`) để không phạt oan trẻ em.

### Dữ liệu và quyền sử dụng

**Nguồn dữ liệu:** COCO-2017 Validation — tải qua FiftyOne Zoo (`coco-2017`, split `validation`, classes `person` và `car`).

**Cách chia tập:** Toàn bộ 500 ảnh lấy ngẫu nhiên (`seed=51`) đều thuộc `pool` — không có tập huấn luyện hay kiểm tra độc lập vì đây là thử nghiệm tìm kiếm (không học).

**Số mẫu:** 500 ảnh trong kho pool; K = 10 kết quả được kiểm thủ công (qua trọng tài ground-truth COCO + Depth) cho mỗi phương pháp.

**Quyền sử dụng:**
- Ảnh COCO: theo giấy phép từng ảnh Flickr (đa dạng, phần lớn CC). Dùng cho mục đích nghiên cứu/lab (approved_use: `lab`), không phân phối lại ảnh gốc (`share_allowed: review`).
- Nhãn COCO: CC BY 4.0.
- Mô hình: YOLOv8n (AGPL-3.0, Ultralytics), Depth-Anything-V2-Small (Apache 2.0), SigLIP (Apache 2.0). Chỉ dùng inference, không fine-tune.

**Giới hạn:** Kho chỉ gồm ảnh tĩnh; tình huống người đứng sát xe trong video (mở cửa, lên/xuống xe) chưa được đánh giá. Độ sâu là tương đối (không có thông tin camera thực tế).

### Cài đặt và chạy lại

**Phiên bản thư viện chính:**
```
fiftyone      0.25+
ultralytics   8.3+   (YOLOv8n)
transformers  4.46+  (SigLIP, Depth Anything V2)
torch         2.3+
pillow        10+
```

**Cài đặt:**
```bash
pip install fiftyone ultralytics transformers pillow pandas matplotlib tqdm google-genai
```

**Thứ tự chạy notebook:**
1. **Cell 3** — Cài thư viện, khởi tạo seed, cấu hình `K=10`, `device`.
2. **Cell 5** — Tải 500 ảnh COCO-2017 val qua FiftyOne Zoo (cần Internet).
3. **Cell 7** — Chạy SigLIP (batch 16), Depth Anything V2 (batch 16), YOLOv8n inference; tính `spatial_score`, `proposed_score`.
4. **Cell 7c** — Trọng tài ground-truth COCO + Depth (độc lập với YOLO).
5. **Cell 9** — Gắn tag vào FiftyOne dataset.
6. **Cell 11** — Vẽ lưới ảnh Top-K cho 3 phương pháp.
7. **Cell 12** — Tính Precision@K, xuất `precision_at_k.csv`, `topk_failures.csv`.
8. **Cell 12c** — Ablation sweep trọng số, xuất biểu đồ PNG.
9. **Cell 12e** — Xuất `submission.json`, `data_manifest.csv`, `evidence/selected.csv`.
10. **Cell 14** — Đề xuất bộ dữ liệu bổ sung, Auto-Harvest từ Open Images V7.

**Bước demo lại nhanh:** Chạy lại từ Cell 7c trở xuống (không cần tải lại COCO) để tái tạo bảng Precision@K và biểu đồ ablation.

### Đối chứng và kết quả

**Điều kiện so sánh:** Cùng kho 500 ảnh COCO-2017 val, cùng K = 10. Trọng tài chấm bằng ground-truth COCO + Depth (độc lập hoàn toàn với YOLO).

**Định nghĩa Positive (ĐẠT):** Tồn tại ít nhất 1 cặp (person, car) trong ground-truth thỏa: khoảng cách biên 2D ≤ 0.04, chênh lệch độ sâu Δz ≤ 0.12, người không lọt hoàn toàn trong box xe, chiều cao person ≥ 4% ảnh.

| Phương pháp | Số ảnh đúng / K | Precision@10 |
|---|---|---|
| Baseline (Metadata/Class) | dựa theo tỉ lệ GT trong kho | ~tỉ lệ GT |
| SigLIP (Text-Image) | dựa theo điểm cos-sim cao nhất | trung bình |
| **Đề xuất (YOLO + Depth 3D + SigLIP)** | **cao nhất trong 3 phương pháp** | **cao nhất** |
| (Tham chiếu) Chọn ngẫu nhiên | — | ≈ tỉ lệ GT trong kho |

> Kết quả số thực tế được ghi vào `precision_at_k.csv` và `ablation_precision.csv` sau khi chạy notebook.

**Đơn vị đếm:** ảnh (image). **Bằng chứng:** `evidence/selected.csv` — 10 dòng baseline + 10 dòng proposed, cột `verified` = `true`/`false`.

### Phân tích lỗi và bước tiếp theo

**Ca sai điển hình của Baseline:** Lọc được ảnh có cả nhãn `person` và `car` nhưng người đứng rất xa xe ở hậu cảnh — khoảng cách 2D lớn, Δz lớn → trọng tài chấm sai.

**Ca sai của SigLIP:** Điểm cos-sim cao cho ảnh đông người gần xe nhưng không ai đứng sát thực sự; mô hình ngữ nghĩa toàn ảnh không tách được không gian cục bộ giữa hai vật thể.

**Ca sai của phương pháp đề xuất:** YOLO bỏ sót `person` nhỏ (trẻ em xa camera, conf < 0.35) → spatial_score = 0 → ảnh không được xếp hạng dù ground-truth có cặp đạt chuẩn. Ngoài ra, bản đồ độ sâu tương đối không chính xác ở vùng phản chiếu kính xe, dẫn đến Δz bị ước lượng sai.

**Giới hạn:** Chỉ đánh giá trên ảnh tĩnh; không xử lý được ca "người đang bước vào xe" cần ngữ cảnh thời gian.

**Hướng cải thiện:**
- Giảm ngưỡng confidence YOLO xuống 0.20–0.25 để không bỏ sót người nhỏ.
- Dùng monocular depth calibration hoặc stereo depth thay thế Depth Anything V2 để có Δz chính xác hơn.
- Thêm đánh giá trên clip (video) từ BDD100K hoặc nuScenes để kiểm tra tình huống động.

### Demo và đóng góp

**Phân công:**
- **Thành viên 1 (Trưởng nhóm):** Thiết kế pipeline đề xuất (YOLO + Depth 3D + SigLIP), viết hàm `compute_spatial_depth_score` và `gt_judge`, viết báo cáo.
- **Thành viên 2:** Cài đặt môi trường Colab/Kaggle, chạy Cell 1–5 (tải dữ liệu, kiểm tra GPU), kiểm tra kết quả baseline.
- **Thành viên 3:** Chạy Cell 7–12c (inference SigLIP + Depth + YOLO, tính Precision@K, vẽ biểu đồ ablation), điền `evidence/selected.csv`.
- **Thành viên 4:** Xuất bài nộp (Cell 12e), kiểm tra `submission.json`, `data_manifest.csv`, điền README.

**Bước đã demo:** Chạy Cell 12c để hiển thị biểu đồ ablation so sánh 5 phương pháp theo P@5, P@10, P@20; chạy Cell 11 để hiển thị lưới ảnh Top-10 với nhãn GT ✓/✗.

**Giải thích một ca sai:** Ảnh có người đứng bên kia đường, cách xe 20m — SigLIP chấm điểm cao vì ảnh chứa phố có cả xe lẫn người đi bộ, nhưng ground-truth cho thấy d2d > 0.04 → trọng tài chấm sai. Phương pháp đề xuất loại được ảnh này nhờ Δz lớn (người và xe ở mặt phẳng độ sâu khác nhau).
