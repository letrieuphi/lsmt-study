# LSMT Studio — Ứng dụng Ôn thi Lịch sử Mỹ thuật

Ứng dụng học và ôn thi **Lịch sử Mỹ thuật** theo đúng giới hạn 10 thời kỳ trọng tâm (từ Nghệ thuật Nguyên thủy đến Nghệ thuật Sắp đặt), gồm:

- **Đề cương 10 chương đầy đủ** + **8 bảng so sánh các mốc dễ nhầm** + **bảng chốt nhớ 1 dòng**.
- **50 thẻ lật (Flashcards)** kèm thuật toán lặp lại ngắt quãng (4 mức: Quên / Khó / Nhớ / Rất thuộc) & phím tắt bàn phím (`Space`, `1-4`, `F`, `N`).
- **200 câu trắc nghiệm** (đủ cả Bộ 1 & Bộ 2) luôn **trộn ngẫu nhiên đáp án A/B/C/D** để học hiểu bản chất thay vì nhớ máy móc đáp án A trong PDF.
- **Chế độ Thi thử bấm giờ** (25 / 50 / 100 câu) có bảng chấm điểm chi tiết theo từng chương.
- **Ghép cặp tốc độ (Speed Match)** rèn phản xạ Tác giả – Tác phẩm – Thời kỳ.
- **Gắn cờ (Flag)** và **Sổ tay ghi chú cá nhân** tự động lưu tiến độ, hỗ trợ xuất/nhập file `.json`.

## Cách đưa lên GitHub Pages (cho tài khoản `letrieuphi`)

1. Tạo một repository mới trên GitHub (ví dụ: `lsmt-study` tại `https://github.com/letrieuphi`).
2. Upload toàn bộ nội dung thư mục `web/` (gồm `index.html` và `.nojekyll`) lên nhánh `main` (hoặc chạy lệnh Git bên dưới).
3. Vào **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
4. Sau khoảng 30 giây, mở trực tiếp trên điện thoại hoặc máy tính tại:
   `https://letrieuphi.github.io/lsmt-study/`

```bash
git init
git add .
git commit -m "Initial LSMT Studio web app"
git branch -M main
git remote add origin https://github.com/letrieuphi/lsmt-study.git
git push -u origin main
```
