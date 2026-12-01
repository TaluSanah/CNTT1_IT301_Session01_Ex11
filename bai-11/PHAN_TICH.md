# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output




| Hàm                                     | Đầu vào (kiểu dữ liệu)                  | Trả về khi hợp lệ                                                   | Trả về / báo lỗi trong các bẫy                                                                                                                           |
| ---------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| discounted_price(price, percent)         | price (int), percent (int hoặc float)        | int (giá sau giảm, làm tròn xuống nghìn đồng, tối thiểu 1000) | Nếu percent sai quy định (ví dụ 95, số âm, ngoài ngưỡng mục 2.1) thì ném ValueError; nếu giá sau giảm thấp hơn 1000 thì giữ mức sàn 1000 |
| apply_discount_in_place(prices, percent) | prices (list[int]), percent (int hoặc float) | None (sửa trực tiếp giá trong prices)                               | prices là [] thì không đổi gì và trả về None; percent sai (ví dụ 95) thì ném ValueError, không sửa prices                                       |
| discounted_copy(prices, percent)         | prices (list[int]), percent (int hoặc float) | list[int] mới chứa giá sau giảm, prices giữ nguyên                | prices là [] trả về [] (vẫn kiểm tra percent trước); percent sai (ví dụ 95) thì ném ValueError                                                      |
| total_after_discount(prices, percent)    | prices (list[int]), percent (int hoặc float) | int (tổng tiền sau giảm, không tạo list)                           | prices là [] trả về 0; percent sai (ví dụ 95) thì ném ValueError                                                                                        |

## 2. Công thức làm tròn xuống đến nghìn đồng

raw = price \* (100 - percent) // 100

result = max(1000, (raw // 1000) \* 1000)


| Giá gốc | Giảm 15% | Sau làm tròn |
| --------- | --------- | -------------- |
| 259.000   | 220.150   | 220.000        |
| 99.000    | 84.150    | 84.000         |
| 1.500     | 1.275     | 1.000          |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Ban đầu:

* prices trỏ tới List A: [259000, 99000, 1490000, 1500]

Sau khi gọi discounted\_price(259000, 15):

* Không tạo list mới, trả về số 220000.
* prices vẫn trỏ tới List A: [259000, 99000, 1490000, 1500].

Sau khi gọi preview = discounted\_copy(prices, 15):

* Có 2 list độc lập trong bộ nhớ:
  * prices trỏ tới List A: [259000, 99000, 1490000, 1500] (không đổi).
  * preview trỏ tới List B: [220000, 84000, 1266000, 1000] (list mới).

Sau khi gọi total\_after\_discount(prices, 15):

* Không tạo list nào, trả về tổng 1571000.
* prices vẫn trỏ tới List A, preview vẫn trỏ tới List B.

Sau khi gọi apply\_discount\_in\_place(prices, 15):

* Không tạo list mới, hàm trả về None.
* prices vẫn trỏ tới List A, nhưng các phần tử bên trong List A bị ghi đè thành [220000, 84000, 1266000, 1000].
* preview vẫn trỏ tới List B độc lập.

## 4. Độ phức tạp




| Hàm                    | Thời gian | Bộ nhớ phụ |
| ----------------------- | ---------- | ------------- |
| discounted_price        | O(1)       | O(1)          |
| apply_discount_in_place | O(n)       | O(1)          |
| discounted_copy         | O(n)       | O(n)          |
| total_after_discount    | O(n)       | O(1)          |

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:

* Tạo list mới tốn thêm bộ nhớ phụ O(n) khi danh sách sản phẩm lớn, trong khi sửa tại chỗ chỉ tốn O(1).
* Nếu có biến hoặc thành phần khác trong chương trình đang giữ chung tham chiếu tới đối tượng list prices ban đầu, việc gán prices = discounted\_copy(prices, percent) chỉ đổi tên prices sang list mới chứ không cập nhật các tham chiếu cũ

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

Số lần kiểm tra percent:

* Nếu kiểm tra percent ngay đầu các hàm apply\_discount\_in\_place, discounted\_copy, total\_after\_discount (ví dụ tách hàm validate\_percent(percent) gọi 1 lần trước vòng lặp) thì chỉ kiểm tra đúng 1 lần cho mỗi lần gọi hàm, kể cả khi prices rỗng [].
* Nếu không kiểm tra trước mà chỉ để discounted\_price kiểm tra bên trong vòng lặp, hàm sẽ kiểm tra lặp lại n lần khi list có n phần tử, và sẽ bỏ sót lỗi percent = 95 khi prices là [].

List có bị giảm giá dở dang không:

* Nếu kiểm tra percent (và kiểm tra tính hợp lệ của dữ liệu đầu vào nếu có) trước khi sửa bất kỳ phần tử nào của prices, thì khi có ValueError (như percent = 95), apply\_discount\_in\_place dừng ngay lập tức và list prices giữ nguyên hoàn toàn, không bị giảm giá dở dang.
* Ngược lại, nếu vừa duyệt sửa prices[i] vừa kiểm tra điều kiện lỗi ở từng phần tử, một ngoại lệ xảy ra ở giữa danh sách sẽ khiến các phần tử 0..i-1 bị sửa còn phần tử từ i trở đi giữ giá cũ.
