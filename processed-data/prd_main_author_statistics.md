# Thống kê PRD theo Main Author

## Bảng thống kê

| Main Author | Số lượng PRD đã tạo | PRD Completed | Tỷ lệ Completion (%) | Oldest PRD Created Time | Duration (tháng) | Avg Completed PRD/Month |
|-------------|--------------------|--------------|--------------------|------------------------|------------------|------------------------|
| **Vivian (phung.vu.kieu.khanh)** | 11 | 10 | 90.9% | December 19, 2024 10:03 PM | 8 | 1.25 |
| **Yuhei Tomita (Rich)** | 7 | 3 | 42.9% | December 12, 2024 2:27 PM | 8 | 0.38 |
| **Shinno** | 5 | 3 | 60.0% | May 7, 2025 12:23 PM | 3 | 1.0 |
| **Maylee (Le Thien Van)** | 5 | 3 | 60.0% | April 18, 2025 10:43 AM | 4 | 0.75 |
| **tae** | 4 | 2 | 50.0% | April 17, 2025 1:41 PM | 4 | 0.5 |
| **aokikentaro** | 4 | 1 | 25.0% | April 21, 2025 4:19 PM | 4 | 0.25 |
| **Aldo** | 3 | 1 | 33.3% | June 18, 2025 11:38 AM | 2 | 0.5 |
| **Mikity (sato.miki)** | 1 | 1 | 100.0% | November 25, 2024 8:00 AM | 8 | 0.12 |
| **Yuhei Tomita (Rich), Maylee (Le Thien Van)** | 1 | 1 | 100.0% | November 25, 2024 7:25 AM | 8 | 0.12 |
| **Maylee (Le Thien Van), sesha niranjan** | 1 | 1 | 100.0% | November 25, 2024 7:25 AM | 8 | 0.12 |
| **sesha niranjan, Shinno** | 1 | 1 | 100.0% | March 27, 2025 2:26 PM | 4 | 0.25 |

## Tóm tắt

### Định nghĩa PRD Completed
PRD được xem là **completed** khi Epic liên quan có status thuộc một trong các trạng thái sau:
- **Prepare PBI** - Chuẩn bị Product Backlog Item
- **Waiting for Develop** - Chờ phát triển
- **In Develop** - Đang phát triển
- **In Progress** - Đang tiến hành
- **Released** - Đã phát hành

### Thống kê tổng quan
- **Tổng số Main Author**: 11 người
- **Tổng số PRD**: 43 PRDs
- **Tổng PRD completed**: 27 PRDs
- **Tỷ lệ completion**: **62.8%**
- **Main Author có nhiều PRD nhất**: `Vivian (phung.vu.kieu.khanh)` với 11 PRDs
- **Main Author có tỷ lệ completion cao nhất**: `Mikity (sato.miki)` và các nhóm tác giả với 100%

## Phân tích

### Top 3 Main Author có nhiều PRD nhất:
1. **Vivian (phung.vu.kieu.khanh)**: 11 PRDs (25.6%) - 90.9% completion rate - 1.25 PRDs/tháng
2. **Yuhei Tomita (Rich)**: 7 PRDs (16.3%) - 42.9% completion rate - 0.38 PRDs/tháng
3. **Shinno**: 5 PRDs (11.6%) - 60.0% completion rate - 1.0 PRDs/tháng
3. **Maylee (Le Thien Van)**: 5 PRDs (11.6%) - 60.0% completion rate - 0.75 PRDs/tháng

### Top 3 Main Author có tỷ lệ completion cao nhất (≥2 PRDs):
1. **Vivian (phung.vu.kieu.khanh)**: 90.9% (10/11 PRDs) - 1.25 completed PRDs/tháng
2. **Shinno**: 60.0% (3/5 PRDs) - 1.0 completed PRDs/tháng
2. **Maylee (Le Thien Van)**: 60.0% (3/5 PRDs) - 0.75 completed PRDs/tháng

### Top 3 Main Author có hiệu suất cao nhất (Avg Completed PRD/Month):
1. **Vivian (phung.vu.kieu.khanh)**: 1.25 completed PRDs/tháng (10 completed trong 8 tháng)
2. **Shinno**: 1.0 completed PRDs/tháng (3 completed trong 3 tháng)
3. **Maylee (Le Thien Van)**: 0.75 completed PRDs/tháng (3 completed trong 4 tháng)

### Phân tích Epic Status trong PRD:
| Epic Status | Số lượng | Completed |
|-------------|----------|-----------|
| **Released** | 16 PRDs | ✅ |
| **Không có status** | 6 PRDs | ❌ |
| **In Develop** | 6 PRDs | ✅ |
| **User Issue Analysis** | 4 PRDs | ❌ |
| **Waiting for Develop** | 3 PRDs | ✅ |
| **Prepare PBI** | 2 PRDs | ✅ |
| **Merge another issue** | 2 PRDs | ❌ |
| **Released,Released** | 2 PRDs | ❌ |
| **PoC** | 1 PRDs | ❌ |
| **Ice Box** | 1 PRDs | ❌ |

### Key Insights:
- **Vivian** có hiệu suất xuất sắc với 90.9% completion rate và số lượng PRD cao nhất
- **Mikity** và các nhóm tác giả có 100% completion rate nhưng với số lượng PRD ít
- **aokikentaro** có tỷ lệ completion thấp nhất (25.0%) trong số các Main Author có ≥4 PRDs
- Có **6 PRDs không có Epic Status**, cần được review và cập nhật

### So sánh với Epic Statistics:
- **PRD completion rate (62.8%)** thấp hơn **Epic completion rate (67.0%)**
- **PRD** có nhiều trạng thái không rõ ràng hơn Epic
- **Vivian** xuất hiện mạnh trong cả hai thống kê với performance cao

---

*Báo cáo được tạo từ file: PRD 1437544c7d1580a4bc7bf257208aa60c_all.csv*  
*Ngày tạo báo cáo: $(date)*