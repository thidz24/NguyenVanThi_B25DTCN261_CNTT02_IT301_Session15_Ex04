# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì?

| Hàm | Vị trí bộ đếm hiện tại | Thực ra đang đếm | Vì sao sai? |
|---|---|---|---|
| selection_sort_dem | Sau vòng for j | Số lượt vòng ngoài, tương ứng số lần chọn vị trí nhỏ nhất và đổi chỗ | Mỗi lượt vòng trong có nhiều phép so sánh, nhưng bộ đếm chỉ tăng một lần. Với n phần tử, mã cũ trả n - 1 thay vì n(n - 1)/2. |
| bubble_sort_dem | Bên trong if a[j] > a[j + 1] | Số lần đổi chỗ | Các phép so sánh không đổi chỗ không được đếm. |
| insertion_sort_dem | Bên trong thân while sau khi a[j] > key đúng | Số lần dịch phần tử sang phải | Lần so sánh làm vòng dịch dừng lại không được đếm; điều kiện j >= 0 cũng không phải phép so sánh hai phần tử dữ liệu. |

Theo đặc tả, bộ đếm phải tăng ngay trước phép so sánh dữ liệu:

- Selection: ngay trước a[j] < a[min_index].
- Bubble: ngay trước a[j] > a[j + 1].
- Insertion: tách vòng while để tăng bộ đếm trước a[j] > key, kể cả lần so sánh sai làm vòng dừng.

## 2. Selection sort trên list đã xếp

Xét list [12, 18, 25, 31, 40], có n = 5.

| Lượt i | Các chỉ số j được duyệt | Số phép so sánh |
|---:|---|---:|
| 0 | 1, 2, 3, 4 | 4 |
| 1 | 2, 3, 4 | 3 |
| 2 | 3, 4 | 2 |
| 3 | 4 | 1 |
| Tổng |  | 10 |

Selection sort luôn so sánh (n - 1) + (n - 2) + ... + 1 = n(n - 1)/2 lần, không phụ thuộc list ban đầu đã xếp hay chưa. Với n = 5, kết quả đúng là 10, còn mã hiện tại chỉ báo 4 vì đếm số lượt vòng ngoài.

## 3. Bubble sort trên list gần xếp xong

Dữ liệu ban đầu: [12, 25, 18, 31, 40].

### Lượt 1

| Cặp được so sánh | Kết quả |
|---|---|
| 12 và 25 | Không đổi chỗ |
| 25 và 18 | Đổi chỗ |
| 25 và 31 | Không đổi chỗ |
| 31 và 40 | Không đổi chỗ |

Sau lượt 1: [12, 18, 25, 31, 40]. Có 4 phép so sánh và 1 lần đổi chỗ.

### Lượt 2

| Cặp được so sánh | Kết quả |
|---|---|
| 12 và 18 | Không đổi chỗ |
| 18 và 25 | Không đổi chỗ |
| 25 và 31 | Không đổi chỗ |

Có 3 phép so sánh, không đổi chỗ nên cờ swapped là False và thuật toán dừng sớm.

Tổng số phép so sánh thật là 7. Mã hiện tại chỉ báo 1 vì chỉ tăng bộ đếm khi có đổi chỗ. Sau khi sửa, bộ đếm phải đặt trước câu lệnh if để cả phép so sánh không đổi chỗ đều được tính.

## 4. Insertion sort trên list gần xếp xong

Dữ liệu ban đầu: [12, 25, 18, 31, 40].

| Lượt | key | Các phép so sánh dữ liệu | Lý do dừng vòng dịch | Số phép so sánh |
|---:|---:|---|---|---:|
| 1 | 25 | 12 > 25 sai | Điều kiện dữ liệu sai | 1 |
| 2 | 18 | 25 > 18 đúng, 12 > 18 sai | Lần so sánh 12 > 18 sai | 2 |
| 3 | 31 | 25 > 31 sai | Điều kiện dữ liệu sai | 1 |
| 4 | 40 | 31 > 40 sai | Điều kiện dữ liệu sai | 1 |
| Tổng |  |  |  | 5 |

Mã hiện tại chỉ báo 1 vì chỉ đếm lần so sánh đúng làm phát sinh dịch phần tử. Các lần so sánh sai làm vòng dừng vẫn là phép so sánh hai phần tử và phải được đếm.

Cách sửa là tách điều kiện vòng lặp:

1. Trong khi j >= 0, tăng bộ đếm.
2. Nếu a[j] <= key thì dừng vòng dịch.
3. Nếu chưa dừng, dịch a[j] sang phải rồi giảm j.

Điều kiện j >= 0 không được tính vào số phép so sánh dữ liệu.

## 5. Vì sao dòng xếp ngược của Bubble và Insertion trùng số đúng?

Với list xếp ngược, mọi phép so sánh của Bubble đều đúng điều kiện a[j] > a[j + 1], nên lần nào so sánh cũng đổi chỗ. Vì vậy số lần đổi chỗ tình cờ bằng số phép so sánh.

Với Insertion sort trên list xếp ngược, mọi lần so sánh dữ liệu trong quá trình dịch đều đúng; không có lần so sánh sai để làm vòng dừng khi j >= 0. Do đó số lần dịch tình cờ bằng số phép so sánh dữ liệu.

Đây chỉ là sự trùng hợp của dữ liệu xếp ngược. Với list đã xếp, không có đổi chỗ hoặc dịch nhưng vẫn phải thực hiện phép so sánh để biết dữ liệu đã đúng thứ tự.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Đã xếp | 10 | 4 | 4 |
| Gần xếp xong | 10 | 7 | 5 |
| Xáo trộn | 10 | 9 | 8 |
| Xếp ngược | 10 | 10 | 10 |

Lựa chọn theo loại dữ liệu:

- Đã xếp: Bubble có cờ dừng sớm hoặc Insertion đều phù hợp vì chỉ cần n - 1 phép so sánh.
- Gần xếp xong: Insertion phù hợp nhất vì tận dụng tốt các phần tử gần đúng vị trí.
- Xáo trộn: Insertion có ít phép so sánh hơn Bubble trong bộ dữ liệu thử.
- Xếp ngược: Cả ba có cùng số phép so sánh bậc hai; theo riêng số phép so sánh thì không có thuật toán nào thắng. Selection có thể được cân nhắc nếu muốn hạn chế số lần ghi/đổi chỗ.

## 7. Nếu đếm thêm điều kiện j >= 0

Điều kiện j >= 0 là điều kiện điều khiển vòng lặp, không phải so sánh hai phần tử dữ liệu. Nếu vẫn muốn đếm nó, cần tách thành bộ đếm riêng hoặc quy ước cộng một lần cho mỗi lần kiểm tra, gồm cả lần kiểm tra sai cuối cùng.

Với Insertion sort:

- List đã xếp, n = 5: có 4 phép so sánh dữ liệu và 8 lần kiểm tra j >= 0, tổng cộng 12 nếu gộp hai loại.
- List xếp ngược, n = 5: có 10 phép so sánh dữ liệu và 8 lần kiểm tra j >= 0, tổng cộng 18.

Công thức tổng quát:

- Đã xếp: (n - 1) + 2(n - 1) = 3(n - 1).
- Xếp ngược: n(n - 1)/2 + 2(n - 1).

Việc cộng j >= 0 không đổi bậc độ phức tạp. Dữ liệu đã xếp vẫn O(n), nên tăng gấp đôi n thì số đếm xấp xỉ gấp đôi. Dữ liệu xếp ngược vẫn O(n²), nên khi n lớn, tăng gấp đôi n thì số đếm xấp xỉ gấp bốn. Với kích thước nhỏ, tỉ lệ chính xác có thể khác do phần cộng tuyến tính.

## 8. Bộ dữ liệu thử và số đếm mong đợi

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| List rỗng [] | 0 | 0 | 0 |
| Một phần tử [7] | 0 | 0 | 0 |
| 100 phần tử đã xếp, list(range(100)) | 4.950 | 99 | 99 |
| 100 phần tử xếp ngược, list(range(100, 0, -1)) | 4.950 | 4.950 | 4.950 |

Giải thích:

- Selection với 100 phần tử luôn có 100 x 99 / 2 = 4.950 phép so sánh.
- Bubble có cờ dừng sớm cần 99 phép so sánh khi list đã xếp.
- Insertion cần 99 phép so sánh khi list đã xếp.
- Với list xếp ngược, Bubble và Insertion đều cần 4.950 phép so sánh; Selection cũng luôn có cùng con số.

## 9. Kết luận

Bộ đếm phải đặt ngay trước phép so sánh hai phần tử dữ liệu, không đặt trong nhánh đổi chỗ hoặc dịch phần tử. Selection sort có số phép so sánh cố định theo n; Bubble sort có lợi thế khi dữ liệu đã xếp nhờ cờ dừng sớm; Insertion sort phù hợp nhất với dữ liệu gần xếp xong. Việc đếm thêm điều kiện j >= 0 chỉ làm thay đổi hằng số và số đếm cụ thể, không làm thay đổi bậc độ phức tạp.

