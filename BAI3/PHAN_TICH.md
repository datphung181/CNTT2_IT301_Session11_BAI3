# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | `choice = "1"` (`str`) | Danh sách mẫu hiện có dạng `<stt>. <mẫu>` | Không có dữ liệu nhập thêm; luôn hiển thị đầy đủ các mẫu đang lưu |
| 2. Thêm mẫu in | `choice = "2"` (`str`), `raw_text` (`str`) | Thêm vào danh sách sau `clean()`, in `Đã thêm mẫu <số lượng>.` | **Bẫy 1 (`([)]`)**: `Lỗi: Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`<br>**Bẫy 2 (`Lời cảm ơn "hẹn gặp lại`)**: `Lỗi: Vị trí 12: dấu nháy kép chưa được đóng` (`"{" "}"` thêm thành công)<br>**Bẫy 3 (`a)(`)**: `Lỗi: Vị trí 2: dấu ')' không có dấu mở`<br>**Bẫy 4 (`{[(`)**: `Lỗi: Vị trí 3: dấu '(' chưa được đóng`<br>**Bẫy 5 (rỗng, toàn khoảng trắng, > 200 ký tự)**: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự` |
| 3. Kiểm tra một mẫu (menu phụ) | `choice = "3"` (`str`), `sub_choice` (`"1"` hoặc `"2"`), `raw_text` (`str`) | Cách 1: `Hợp lệ`<br>Cách 2: `Hợp lệ` | **Bẫy 1**: Cách 1 in `Không hợp lệ`; Cách 2 in `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2`<br>**Bẫy 2**: `"{" "}"` in `Hợp lệ`; nháy kép chưa đóng in `Vị trí <q>: dấu nháy kép chưa được đóng`<br>**Bẫy 3**: Cách 2 in `Vị trí 2: dấu ')' không có dấu mở`<br>**Bẫy 4**: Cách 2 in `Vị trí 3: dấu '(' chưa được đóng`<br>**Bẫy 5**: `sub_choice` khác `"1"`, `"2"` in `Lựa chọn không hợp lệ.` và quay lại menu chính; mẫu rỗng / > 200 ký tự in `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự` |
| 4. Thoát | `choice = "4"` (`str`) | `Đã lưu các mẫu in. Tạm biệt!` rồi kết thúc vòng lặp | — |
| Nhập menu chính sai | `choice` ngoài `"1".."4"` (`str`) | — | **Bẫy 5**: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và lặp lại menu |

## 2. Luồng chương trình

### Luồng chính (`main.py`)
1. Khởi tạo `templates = make_templates()`.
2. Lặp vô hạn:
   - Gọi `show_menu()` và đọc `choice`.
   - Nếu `choice == "1"`: duyệt `templates` theo chỉ số từ 1, in `<index>. <template>`.
   - Nếu `choice == "2"`: đọc `raw_text`, gọi `add_template(templates, raw_text)`. Nếu thành công in `Đã thêm mẫu <n>.`; nếu bắt `ValueError`, in `Lỗi: <error>`.
   - Nếu `choice == "3"`: in menu phụ, đọc `sub_choice`. Nếu khác `"1"` và `"2"` thì in `Lựa chọn không hợp lệ.` rồi quay lại bước 2. Ngược lại đọc `raw_text`, gọi `clean(raw_text)` (bắt `ValueError` -> in `Lỗi: <error>`), rồi gọi `is_balanced` (cách 1) hoặc `check_template` (cách 2) để in kết quả.
   - Nếu `choice == "4"`: in `Đã lưu các mẫu in. Tạm biệt!` và thoát vòng lặp.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

### Thuật toán `check_template(text)` (`mau_in.py`)
```text
stack <- LinkedStack()
quote_pos <- None
for pos, ch in enumerate(text, start=1):
    if ch == '"':
        quote_pos <- pos nếu quote_pos là None, ngược lại None
        tiếp tục vòng lặp
    if quote_pos is not None:
        tiếp tục vòng lặp   # bỏ qua mọi ngoặc nằm trong "..."
    if ch thuộc "([{":
        stack.push((ch, pos))
    elif ch thuộc ")]}":
        if stack.is_empty():
            trả về "Vị trí <pos>: dấu '<ch>' không có dấu mở"
        open_char, open_pos <- stack.pop()
        if open_char != PAIRS[ch]:
            trả về "Vị trí <pos>: dấu '<ch>' không khớp với '<open_char>' ở vị trí <open_pos>"
if quote_pos is not None:
    trả về "Vị trí <quote_pos>: dấu nháy kép chưa được đóng"
if not stack.is_empty():
    open_char, open_pos <- stack.pop()
    trả về "Vị trí <open_pos>: dấu '<open_char>' chưa được đóng"
trả về None
```

## 3. Chạy tay check_template

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `[('(', 6)]` | Đẩy `(` ở vị trí 6 vào ngăn xếp |
| `Giảm (10%]` | `]` (10) | `[]` (pop `('(', 6)`) | Dừng ngay: `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |
| `([)]` | `(` (1) | `[('(', 1)]` | Đẩy `(` ở vị trí 1 vào ngăn xếp |
| `([)]` | `[` (2) | `[('(', 1), ('[', 2)]` | Đẩy `[` ở vị trí 2 vào ngăn xếp |
| `([)]` | `)` (3) | `[('(', 1)]` (pop `('[', 2)`) | Dừng ngay: `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

## 4. Big-O, bộ nhớ

- **Vì sao chỉ đếm số ngoặc là không đủ**:
  - Đếm số lượng chỉ biết tổng số mở bằng tổng số đóng, không kiểm tra được **thứ tự lồng nhau** và **vị trí sai** (ví dụ `([)]` hay `)(` đều có số ngoặc mở bằng đóng nhưng sai cấu trúc).
  - Ngoài ra, đếm đơn thuần cũng không biết được cặp ngoặc nào vừa mở gần nhất để đối chiếu khi gặp ngoặc đóng (nguyên lý LIFO của ngăn xếp), và không xử lý đúng các ngoặc nằm trong cặp nháy kép `"..."`.
- **Độ phức tạp thời gian (Big-O)**:
  - Với độ dài chuỗi là $n$, `check_template` duyệt từng ký tự đúng một lần. Các thao tác `push`, `pop`, `is_empty` trên `LinkedStack` (thêm/xóa ở `head`) đều tốn $O(1)$. Do đó tổng thời gian chạy là **$O(n)$**.
- **Bộ nhớ phụ của ngăn xếp**:
  - Trong trường hợp tổng quát, ngăn xếp dùng bộ nhớ phụ **$O(n)$** (với chuỗi hợp lệ/nhập qua `clean`, độ dài tối đa 200 nên tối đa 200 nút).
  - Bộ nhớ ngăn xếp đạt mức **nhiều nhất** khi toàn bộ các ký tự (hoặc toàn bộ ký tự ngoài nháy kép) đều là ngoặc mở liên tiếp trước khi gặp ngoặc đóng nào, ví dụ `((((...(((` dài $n$ ký tự (lúc đó ngăn xếp chứa đúng $n$ phần tử cùng lúc).
