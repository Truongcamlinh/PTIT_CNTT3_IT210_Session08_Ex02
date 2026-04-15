Phần 1 – Phân tích
Việc lặp lại:
model.addAttribute("categories", ...)

→ vi phạm DRY (Don't Repeat Yourself)

Khi hệ thống mở rộng:
phải sửa nhiều nơi 
dễ lỗi không đồng bộ 
khó bảo trì 

Kết luận: cần tách danh sách categories dùng chung ra một chỗ.