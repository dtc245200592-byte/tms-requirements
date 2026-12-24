# TMS — Hệ thống Quản lý Đào tạo (ICTU)



Kho yêu cầu cho dự án TMS, dùng GitHub Issues và Projects để quản lý NEED → FEAT → UC → SUPL.

## Thông tin dự án
- Môn học: Phân tích và Quản lý Yêu cầu (AMS331)
- Thời gian: 12 tháng; mô hình Hybrid
- Nhóm dự kiến: 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)

## Phân cấp yêu cầu
- **NEED**: issue mục tiêu nghiệp vụ, gắn milestone và nhãn NEED tương ứng.
- **FEAT**: issue nhãn `feature`, có ID FEAT và NEED cha trong mô tả.
- **UC**: issue nhãn `use-case`, có FEAT cha và NEED gốc trong task list; ghi acceptance criteria, luồng chính/ngoại lệ và điều kiện.
- **SUPL**: issue nhãn `non-functional`, ghi loại FURPS+ và liên kết UC/FEAT liên quan.
- Mỗi PR cần nhắc ít nhất một issue; dùng `Closes #N` khi PR hoàn tất issue.

## Templates
- [Feature Request (FEAT)](.github/ISSUE_TEMPLATE/feature-request.md)
- [User Story (UC)](.github/ISSUE_TEMPLATE/user-story.md)
- [Bug Report](.github/ISSUE_TEMPLATE/bug-report.md)
- [Change Request](.github/ISSUE_TEMPLATE/change-request.md)
- [Template chooser](../../issues/new/choose)

## Board và tiến độ
- [TMS Requirements — 5.3 Kanban](https://github.com/users/dtc245200592-byte/projects/1)
- Cột chuẩn: Backlog → In Analysis → Specified → In Development → In Review → Done.
- Milestones: Phase 1 — MVP, Phase 2 — Enhanced, Phase 3 — Advanced. Dùng milestone để gom phạm vi/baseline theo giai đoạn.

## Nhãn chuẩn cần dùng
- Loại: `feature`, `use-case`, `non-functional`, `bug`, `change-request`
- NEED: `NEED-01`, `NEED-02`, `NEED-03`
- Ưu tiên: `P0-Critical`, `P1-High`, `P2-Medium`, `P3-Low`
- Trạng thái phân tích: `needs-analysis`, `ready-for-dev`, `in-progress`, `blocked`
- FURPS+: `FURPS-F`, `FURPS-U`, `FURPS-R`, `FURPS-P`, `FURPS-S`

## Automation và traceability
- Project automation tự thêm issue có nhãn `use-case`; issue đóng được chuyển sang Done.
- Mỗi UC giữ task list có liên kết đến FEAT và NEED cha. Mỗi SUPL cần liên kết đến UC/FEAT áp dụng. Kiểm tra định kỳ bằng tìm kiếm Issues theo nhãn và kiểm tra các mục liên kết còn thiếu.
- Các cột board là trạng thái làm việc; chưa coi issue trong Backlog là đã phân tích hoặc hoàn tất.
