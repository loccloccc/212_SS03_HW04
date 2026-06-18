# Đáp án lựa chọn: **C**

## Phân tích tại sao phương án C là đáp án đúng

Phương án C phản ánh chính xác quy trình **Iterative Prompting (Prompt lặp và tối ưu)** đã học trong Lesson 4.

### Quy trình Iterative Prompting

#### Bước 1: Đánh giá kết quả đầu ra (Evaluate)

AI trả về thuật toán:

```java
for (int i = 2; i < n; i++) {
    if (n % i == 0) {
        return false;
    }
}
```

Thuật toán này:

* Chạy đúng chức năng.
* Tìm được số nguyên tố chính xác.
* Nhưng hiệu năng chưa tốt.

Độ phức tạp:

```text
O(n)
```

Khi n rất lớn, số lần lặp rất nhiều.

---

#### Bước 2: Nhận diện điểm chưa tối ưu (Identify Issues)

Người dùng phân tích được:

```text
Không cần kiểm tra từ 2 đến n - 1.
Chỉ cần kiểm tra đến √n.
```

Ví dụ:

```text
n = 100
√100 = 10
```

Nếu không tìm thấy ước số nào từ 2 đến 10 thì chắc chắn không tồn tại ước số nào lớn hơn 10 cần kiểm tra.

Điểm chưa tối ưu được xác định rõ:

```text
Vòng lặp chạy đến n - 1 gây lãng phí tài nguyên.
```

---

#### Bước 3: Tinh chỉnh Prompt (Refine)

Người dùng tiếp tục trao đổi trong cùng phiên chat:

```text
Đoạn code hiện tại chạy từ 2 đến n-1 nên có độ phức tạp O(n).
Hãy tối ưu bằng cách chỉ kiểm tra đến căn bậc hai của n bằng Math.sqrt(n).
Giải thích sự khác biệt về độ phức tạp thuật toán.
```

AI sẽ sửa thành:

```java
public static boolean isPrime(int n) {

    if (n < 2) {
        return false;
    }

    for (int i = 2; i <= Math.sqrt(n); i++) {
        if (n % i == 0) {
            return false;
        }
    }

    return true;
}
```

Độ phức tạp giảm xuống:

```text
Từ O(n)
xuống O(√n)
```

Đây chính là bản chất của Iterative Prompting:

```text
Đánh giá
    ↓
Nhận diện điểm chưa tốt
    ↓
Bổ sung yêu cầu
    ↓
Nhận kết quả tốt hơn
```

---

## Tại sao phương án A không đúng?

### Phương án A

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

### Vấn đề

* Không tận dụng khả năng cải thiện đầu ra của AI.
* Không có vòng lặp phản hồi.
* Không thực hiện quy trình đánh giá và tinh chỉnh prompt.

Hệ quả:

```text
Không phải Iterative Prompting.
```

Đây đơn giản là:

```text
AI thất bại → bỏ dùng AI.
```

Trong khi mục tiêu của Iterative Prompting là cộng tác với AI để nâng cao chất lượng kết quả.

---

## Tại sao phương án B không đúng?

### Phương án B

> Mở chat mới và gửi lại prompt cũ nhưng đổi chữ hoa chữ thường.

### Vấn đề

Prompt mới không cung cấp thêm thông tin nào.

Ví dụ:

```text
Viết hàm kiểm tra số nguyên tố
```

đổi thành:

```text
VIẾT HÀM KIỂM TRA SỐ NGUYÊN TỐ
```

AI vẫn nhận cùng một yêu cầu.

Không có:

* Phân tích lỗi.
* Chỉ ra điểm chưa tối ưu.
* Bổ sung ràng buộc hiệu năng.

Hệ quả:

```text
Khả năng rất cao AI vẫn sinh ra cùng thuật toán O(n).
```

Đây là:

```text
Lặp lại yêu cầu
```

chứ không phải:

```text
Tinh chỉnh yêu cầu
```

---


