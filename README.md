# 1CJDCourse-Theory — code lý thuyết khóa 1C:Enterprise

Cấu hình 1C:Enterprise dùng trong phần **lý thuyết** của khóa 24 bài và bài Extensions. Repo dành cho người học muốn xem trọn cấu hình đằng sau các ví dụ trong bài giảng.

Repo **không chứa các nhánh lời giải bài thực hành**. Lý thuyết và thực hành dùng chung một bài toán bán hàng, nên một số object như `SalesInvoice` hay `GoodsInWarehouses` xuất hiện ở cả hai. Phần thực hành bạn tự làm, có thể hỏi gia sư AI của khóa để được gợi ý.

## Cách dùng

Mỗi nhánh là trạng thái cấu hình sau khi học xong phần lý thuyết của bài đó, xuất bằng *Dump configuration to files*.

```bash
# Xem một bài
git clone -b lesson/11-theory https://github.com/vuongviet2x/1CJDCourse-Theory

# Xem Bài 12 thêm và sửa gì so với Bài 11
git diff origin/lesson/11-theory origin/lesson/12-theory
```

Muốn chạy thử: tạo infobase trống → mở Designer → *Configuration → Load configuration from files* → chọn thư mục `cf/` → cập nhật database (F7). Chỉ nạp vào infobase trống, vì lệnh này thay toàn bộ cấu hình.

Module nằm trong `cf/<Loại>/<Tên object>/Ext/*.bsl`, module của form nằm trong `cf/<Loại>/<Tên object>/Forms/<Tên form>/Ext/Form/Module.bsl`.

## Danh sách nhánh

| Bài | Nhánh | Chủ đề |
|---|---|---|
| 2 | [`lesson/02-theory`](../../tree/lesson/02-theory) | Metadata, primitive types |
| 3 | [`lesson/03-theory`](../../tree/lesson/03-theory) | Catalog, Enumeration, Document |
| 4 | [`lesson/04-theory`](../../tree/lesson/04-theory) | Hierarchy, Owner, predefined data, đánh số |
| 5–6 | [`lesson/05-theory`](../../tree/lesson/05-theory) | Ngôn ngữ 1C, collections |
| 7 | [`lesson/07-theory`](../../tree/lesson/07-theory) | Client–server, các loại module |
| 8 | [`lesson/08-theory`](../../tree/lesson/08-theory) | Debugging |
| 9, 10 | [`lesson/10-theory`](../../tree/lesson/10-theory) | Subsystem, form (Bài 9) và query language (Bài 10) |
| 11 | [`lesson/11-theory`](../../tree/lesson/11-theory) | Accumulation register, posting |
| 12 | [`lesson/12-theory`](../../tree/lesson/12-theory) | Kiểm tra dữ liệu, information register, transaction |
| 13 | [`lesson/13-theory`](../../tree/lesson/13-theory) | Constant, document journal, chart of characteristic types |
| 14 | [`lesson/14-theory`](../../tree/lesson/14-theory) | Common module, command |
| 15 | [`lesson/15-theory`](../../tree/lesson/15-theory) | Functional option, toàn vẹn tham chiếu |
| 16 | [`lesson/16-theory`](../../tree/lesson/16-theory) | Thứ tự event, event subscription |
| 17 | [`lesson/17-theory`](../../tree/lesson/17-theory) | Print form, báo cáo theo template |
| 18 | [`lesson/18-theory`](../../tree/lesson/18-theory) | Báo cáo với Data composition system |
| 19 | [`lesson/19-theory`](../../tree/lesson/19-theory) | Data processor, nạp Excel |
| 20 | [`lesson/20-theory`](../../tree/lesson/20-theory) | Role, quyền truy cập |
| 24 | [`lesson/24-theory`](../../tree/lesson/24-theory) | Kế toán |
| Extensions | [`lesson/extensions-theory`](../../tree/lesson/extensions-theory) | Configuration extensions, làm trên SSL Demo |

Bài 1 không có code. Bài 21–23 làm trên Standard Subsystems Library và không có trong repo này vì cấu hình rất lớn.

## Lưu ý khi đọc code

Đây là code để học từng cơ chế, được giữ khớp với bài giảng, nên có chỗ đã đơn giản hóa. Riêng ở Bài 11, ví dụ posting của `SalesInvoice` ghi `Receipt` vào sổ kho; bán hàng đúng phải ghi `Expense`.

Góp ý, báo lỗi: Phạm Viết Quý, 1C Vietnam.
