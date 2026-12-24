# Trả lời bài C3 -- Biển thông báo của gian hàng hạt giống

## 1. Nội dung đã thực hiện

Đã chỉnh sửa hai bộ chọn trong `css/style.css` theo yêu cầu:

-   `.notice`: đặt chiều cao `12rem`, sử dụng Flexbox và căn giữa nội
    dung theo cả chiều ngang lẫn chiều dọc.
-   `.corner-note`: đặt chiều cao `6rem`, sử dụng Flexbox và đẩy dòng
    cập nhật về góc dưới bên phải.

Không sử dụng thuộc tính `position` để căn chỉnh.

## 2. Mã CSS cần có

``` css
.notice {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 12rem;
  padding: 1rem;
  border: 2px solid #3f6b2f;
  border-radius: 12px;
  background-color: #e3f1d6;
}

.corner-note {
  display: flex;
  justify-content: flex-end;
  align-items: flex-end;
  height: 6rem;
  margin: 1rem 0;
  padding: 0.75rem;
  border: 1px dashed #5c5c5c;
  background-color: #ffffff;
}
```

## 3. Giải thích

-   `display: flex` biến hộp thành vùng bố cục Flexbox.
-   `justify-content: center` căn giữa phần tử con theo trục chính
    (chiều ngang trong bố cục mặc định).
-   `align-items: center` căn giữa phần tử con theo trục phụ (chiều dọc
    trong bố cục mặc định).
-   `justify-content: flex-end` đẩy phần tử con về cuối trục chính, tức
    sát bên phải.
-   `align-items: flex-end` đẩy phần tử con về cuối trục phụ, tức sát
    phía dưới.
-   `height: 12rem` và `height: 6rem` tạo đủ chiều cao cho hai hộp để
    việc căn chỉnh có không gian thể hiện.

## 4. Tự kiểm

Theo đề bài, chạy lệnh sau trong thư mục `C3`:

``` bash
python kiem_tra.py
```

Ở màn hình rộng 390 px, đề yêu cầu `.notice` cao 192 px; đoạn thông báo
cao 128 px và có khoảng trống 14 px ở phía trên, phía dưới trong vùng
nội dung của khung.
