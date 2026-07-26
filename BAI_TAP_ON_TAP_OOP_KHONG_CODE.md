# BÀI TẬP ÔN TẬP OOP

> Tài liệu chỉ giữ lại đề bài và ví dụ; đã loại bỏ phần mã nguồn lời giải.

## TÍNH ĐIỂM TRUNG BÌNH

Sau khi xem Olympic Tokyo 2020, Nam nhận thấy ở một số nội dung thi có chấm điểm thì điểm được tính cho vận động viên sẽ bỏ qua các giá trị điểm thấp nhất và cao nhất sau đó mới tính trung bình.

Nam mở rộng bài toán như sau: Có N giám khảo, mỗi giám khảo cho một giá trị điểm là một số thực trong đoạn từ 0 đến 10. Hãy loại bỏ các giá trị điểm bằng với điểm thấp nhất hoặc cao nhất, sau đó in ra điểm trung bình của các giá trị còn lại.

Dữ liệu vào của bài toán đảm bảo luôn có ít nhất 3 giá trị khác nhau trong các giá trị điểm ban đầu.

### Input - nhập từ bàn phím

Dòng đầu ghi số N là số giám khảo (không quá 100).

Dòng thứ 2 ghi N giá trị điểm, là các số thực trong đoạn [0,10] - đảm bảo luôn có ít nhất 3 giá trị khác nhau.

### Output

Ghi ra giá trị điểm trung bình sau khi đã loại bỏ các giá trị nhỏ nhất và lớn nhất. Kết quả được ghi với đúng 2 số phần thập phân.

### Ví dụ

| Input | Output |
|---|---|
| 6<br>6.75 8 9.2 7.25 7.75 6.75 | 7.67 |
|  |  |
|  |  |

## TỔNG VÀ TÍCH

Cho file văn bản DATA.in có không quá 5000 số nguyên dương, các số đều lớn hơn 0 và có không quá 50 chữ số. Hãy viết chương trình tính tổng và tích của các số trong file.

### Input

File văn bản DATA.in như mô tả.

### Output

Gồm hai dòng:

Dòng đầu ghi tổng của các số

Dòng thứ 2 ghi tích của các số

### Ví dụ

| DATA.in | Output |
|---|---|
| 1 2 3 4 5 6<br>1 2 3 | 27<br>4320 |

## TỔNG VÀ TÍCH SỐ KHÁC NHAU

Cho file văn bản DATA.in có không quá 5000 số nguyên dương, các số đều lớn hơn 0 và có không quá 50 chữ số. Hãy viết chương trình tính tổng và tích của các số khác nhau trong file. In kết quả ra màn hình.

### Input

File văn bản DATA.in như mô tả.

### Output

Gồm hai dòng:

Dòng đầu ghi tổng của các số khác nhau trong file

Dòng thứ 2 ghi tích của các số khác nhau trong file

### Ví dụ

| DATA.in | Output |
|---|---|
| 1 2 3 4 5 6<br>1 2 3 | 21<br>720 |

## LIỆT KÊ CÁC SỐ KHÁC NHAU

Cho file văn bản DATA.in có không quá 5000 số nguyên dương, các số đều lớn hơn 0 và có không quá 50 chữ số. Hãy viết chương trình liệt kê các số khác nhau trong file.

### Input

File văn bản DATA.in như mô tả.

### Output

Các số được liệt kê theo thứ tự từ nhỏ đến lớn, mỗi số trên một dòng.

### Ví dụ

| DATA.in | Output |
|---|---|
| 1 2 3 4 5 6<br>1 2 3 | 1<br>2<br>3<br>4<br>5<br>6 |

## CÁC SỐ KHÁC NHAU TRONG FILE NHỊ PHÂN

Cho file nhị phân DATA.in trong đó ghi một ArrayList<String> theo kiểu Object.

Mỗi String trong danh sách là một dòng văn bản có thể có cả các ký tự số hoặc chữ cái. Mỗi dãy liên tiếp các ký tự không chứa khoảng trống hoặc dấu xuống dòng được gọi là một từ.

Viết chương trình lọc ra các giá trị số int khác nhau trong tập từ của file và liệt kê ra màn hình theo thứ tự từ nhỏ đến lớn.

### Input

File nhị phân DATA.in như mô tả.

### Output

Ghi ra màn hình lần lượt các giá trị số int khác nhau tìm được theo thứ tự từ nhỏ đến lớn.

### Ví dụ

| DATA.in | Output |
|---|---|
| File nhị phân như mô tả.<br>Ví dụ các dòng văn bản trong dữ liệu có thể như sau:<br>Java Programming 5 has 371 pages.<br>More than 70 % … | 5<br>70<br>371 |

## SỐ KHÔNG GIẢM

Cho hai file nhị phân DATA1.in và DATA2.in, mỗi file ghi một danh sách các số nguyên dương ở dạng ArrayList<Integer> và ghi theo kiểu Object. Các giá trị số đảm bảo không quá 10000 và mỗi list không quá 100000 số.

Hãy lọc ra các số nguyên thoả mãn điều kiện không giảm (tức là có ít nhất 2 chữ số và các chữ số từ trái sang phải tạo thành dãy không giảm. Ví dụ: 99 ; 1234 ; 4588 …). Sau đó liệt kê các số không giảm xuất hiện trong cả hai file cùng với số lần xuất hiện ở từng file.

### Input

Hai file nhị phân DATA1.in và DATA2.in theo mô tả ở trên.

### Output

Ghi lần lượt các giá trị số không giảm xuất hiện trong cả hai file theo thứ tự từ nhỏ đến lớn, mỗi số trên một dòng kèm theo số lần xuất hiện trong file DATA1.in sau đó đến số lần xuất hiện trong DATA2.in

### Ví dụ

| Input | Output |
|---|---|
| Hai file nhị phân theo mô tả đề bài. | Liệt kê các số không giảm xuất hiện trong cả hai file và số lần trong DATA1.in và DATA2.in<br>Ví dụ:<br>12 7 5<br>199 8 17<br>3777 4 5 |

## SỐ NGUYÊN TỐ

Cho hai file nhị phân DATA1.in và DATA2.in, mỗi file ghi một danh sách các số nguyên dương ở dạng ArrayList<Integer> và ghi theo kiểu Object. Các giá trị số đảm bảo không quá 10000 và mỗi list không quá 100000 số.

Hãy liệt kê các số nguyên tố xuất hiện trong cả hai file cùng với số lần xuất hiện ở từng file.

### Input

Hai file nhị phân DATA1.in và DATA2.in theo mô tả ở trên.

### Output

Ghi lần lượt các số nguyên tố xuất hiện trong cả hai file theo thứ tự từ nhỏ đến lớn, mỗi số trên một dòng kèm theo số lần xuất hiện trong file DATA1.in sau đó đến số lần xuất hiện trong DATA2.in

### Ví dụ

| Input | Output |
|---|---|
| Hai file nhị phân theo mô tả đề bài. | Liệt kê các số nguyên tố xuất hiện trong cả hai file và số lần trong DATA1.in và DATA2.in<br>Ví dụ:<br>13 7 5<br>23 18 2<br>97 11 5 |

## GIÁ TRỊ NHỊ PHÂN

Cho file nhị phân DATA.in trong đó ghi một ArrayList<String> theo kiểu Object, với không quá 1000 String, mỗi String là một dãy chữ số độ dài không quá 100.

Với mỗi dãy chữ số trong danh sách, hãy tách ra các chữ số nhị phân (ký tự ‘0’ hoặc ‘1’) để tạo nên các biểu diễn dãy nhị phân. Sau đó tính giá trị thập phân ứng với dãy nhị phân đó. Dữ liệu vào đảm bảo dãy nhị phân dài không quá 63 ký tự, tức là giá trị thập phân tương ứng cũng không vượt quá kiểu long trong Java.

### Input – file nhị phân DATA.in

Gồm một ArrayList<String> với mỗi String là một dãy chữ số.

### Output

Ghi ra các giá trị nhị phân cho mỗi String trong danh sách và giá trị thập phân tương ứng.

### Ví dụ

| Input - file nhị phân DATA.in | Output |
|---|---|
| Gồm một ArrayList<String> với mỗi String là một dãy chữ số. Có thể ví dụ ở dạng ký tự như dưới đây:<br>5678321010286421<br>9999999000000000000000000 | 10101 21<br>000000000000000000 0 |

## TÍNH TỔNG SỐ LONG

Cho file dữ liệu dạng văn bản DATA.in có thể chứa cả số và ký tự.

Không có số nguyên âm nào ở trong file.

Hãy lọc ra các số nguyên vượt quá kiểu dữ liệu int nhưng vẫn trong giới hạn kiểu long trong file và tính tổng các số đó.

Chú ý: file dữ liệu có rất nhiều dòng với rất nhiều số và ký tự xen kẽ nhau. Chỉ tính tổng các số thỏa mãn điều kiện là số kiểu long nhưng không thoả mãn kiểu int.

### Input

File văn bản DATA.in có không quá 1000 dòng.

### Output

Ghi ra giá trị tổng các số thoả mãn điều kiện.

### Ví dụ

| DATA.in | Output |
|---|---|
| 12 3 4 5 6 7123243434354546Aaa 1 1 Bbb XXX yyy 5 5 dsfrgrt345646szdfse54544444444444444999999999999999999999999999 98765434569 | 167697755342446 |

## BẢNG ĐIỂM LẬP TRÌNH

Cổng lập trình trực tuyến của Học viện Công nghệ Bưu chính Viễn thông sẽ xếp hạng các sinh viên luyện tập lập trình để có cơ sở đánh giá kết quả môn học .

Mỗi sinh viên có họ tên, số bài làm đúng, tổng số lượt submit.

Hãy sắp xếp danh sách sinh viên theo tiêu chí sau:

Sinh viên có số bài làm đúng nhiều hơn được xếp trước, nếu có cùng số bài làm đúng thì ưu tiên sinh viên có số lượt submit ít hơn.

Sinh viên có cùng hạng, sắp xếp họ tên theo thứ tự từ điển.

### Input - file văn bản LUYENTAP.in

Dòng đầu tiên trong file ghi số sinh viên (không quá 100).

Thông tin về mỗi sinh viên được ghi trong 2 dòng:

Dòng thứ nhất là họ tên của sinh viên đã được chuẩn hóa (độ dài không quá 100)

Dòng thứ hai ghi 2 số nguyên dương là số bài làm đúng và tổng số lượt submit (các số không quá 109)

### Output

In ra danh sách sinh viên đã được sắp xếp, mỗi sinh viên ghi trên một dòng gồm 3 thông tin: họ tên, số bài làm đúng, tổng số lượt submit.

### Ví dụ

| Input - file văn bản LUYENTAP.in | Output: |
|---|---|
| 2Nguyen Van Nam168 600Tran Thi Ngoc168 600 | Nguyen Van Nam 168 600Tran Thi Ngoc 168 600 |

## DANH SÁCH LIÊN LẠC

Để chuẩn bị cho đăng ký đồ án tốt nghiệp, khoa CNTT thu thập thông tin các sinh viên qua google form. Thông tin cần thu thập bao gồm: mã sinh viên, họ tên, lớp, email, số điện thoại. Sau khi xuất file excel thì số điện thoại bị mất số 0 ở đầu.

Hãy bổ sung số 0 vào số điện thoại, sau đó sắp xếp danh sách theo lớp (thứ tự từ điển). Nếu cùng lớp thì sắp xếp theo mã sinh viên (thứ tự từ điển).

### Input – file DANHSACH.in

Không có số lượng sinh viên. Nhưng biết mỗi sinh viên ghi trên 5 dòng gồm:

Mã sinh viên

Họ tên

Lớp

Email

Số điện thoại (thiếu chữ số 0 ở đầu).

### Output

Ghi ra danh sách đã sắp xếp, mỗi sinh viên ghi trên một dòng với lần lượt các thông tin: mã sinh viên, họ tên, lớp, email, số điện thoại. Mỗi thông tin cách nhau một khoảng trống.

### Ví dụ

```text
Input – DANHSACH.in
B21DCCN123
Tran Van Toan
D21CQCN01-B
toantv@gmail.com
987654321
B21DCCN111
Ly Van Binh
D21CQCN01-B
binhlv@gmail.com
978652142
B21DCAT661
Hoang Tam Anh
D21CQAT01-B
anhht@gmail.com
966554321
Output
B21DCAT661 Hoang Tam Anh D21CQAT01-B anhht@gmail.com 0966554321
B21DCCN111 Ly Van Binh D21CQCN01-B binhlv@gmail.com 0978652142
B21DCCN123 Tran Van Toan D21CQCN01-B toantv@gmail.com 0987654321
```

## THỐNG KÊ LIÊN LẠC - J07084

Hết học kỳ nên rảnh rỗi, nhóm admin CODE PTIT thử thống kê xem trong học kỳ vừa qua sinh viên nào online liên tục lâu nhất trên hệ thống.

Thông tin về thời gian online dài nhất của cá nhân mỗi sinh viên được truy vấn từ CSDL sau đó mô tả với ba thông tin:

Họ và tên sinh viên: xâu ký tự Tiếng Việt không dấu, độ dài không quá 50

Thời gian bắt đầu: đúng định dạng: dd/mm/yyyy hh:mm:ss

Thời gian kết thúc: đúng định dạng: dd/mm/yyyy hh:mm:ss

Hãy tính thời gian online của từng sinh viên và sắp xếp theo thứ tự thời gian giảm dần (từ lâu nhất đến ít nhất). Nếu hai sinh viên có thời gian online bằng nhau thì sắp xếp theo họ tên (thứ tự từ điển).

### Input

File văn bản ONLINE.in

Dòng đầu ghi số sinh viên

Mỗi sinh viên ghi trên ba dòng lần lượt là họ tên (đã chuẩn hóa), thời gian bắt đầu, thời gian kết thúc.

### Output

Ghi ra danh sách sắp xếp theo thời gian online giảm dần.

Mỗi dòng ghi họ tên và thời lượng online (tính theo phút)

### Ví dụ

| Input – ONLINE.in | Output |
|---|---|
| 3<br>Do Viet Anh<br>11/12/2021 16:35:00<br>11/12/2021 17:35:00<br>Le Tuan Anh<br>11/12/2021 16:45:00<br>11/12/2021 18:15:00<br>Nguyen Tuan Anh<br>11/12/2021 17:00:00<br>11/12/2021 19:15:00 | Nguyen Tuan Anh 135<br>Le Tuan Anh 90<br>Do Viet Anh 60 |

## TÍNH TIỀN - J05012

Cửa hàng điện máy – điện lạnh cần lập hóa đơn tính tiền cho khách hàng. Mỗi mặt hàng sẽ có đơn giá và một số tiền được gọi là chiết khấu trên tổng hóa đơn. Số tiền phải thanh toán sẽ bằng đơn giá * số lượng sau đó trừ đi tiền chiết khấu.

Hãy tính tiền cho từng hóa đơn và sắp xếp theo số tiền giảm dần.

### Input

Dòng đầu ghi số lượng hóa đơn. Không quá 20.

Mỗi thông tin hóa đơn gồm 5 dòng:

Mã mặt hàng (xâu ký tự độ dài không quá 10, không có khoảng trống)

Tên mặt hàng (xâu ký tự độ dài không quá 100, có thể có khoảng trống)

Số lượng mua (không quá 50)

Đơn giá (số nguyên dương có thể đến 10 chữ số)

Tiền chiết khấu của hóa đơn (có thể đến 9 chữ số).

### Output

Ghi ra danh sách hóa đơn đã sắp xếp, trong đó mỗi dòng gồm đầy đủ 6 thông tin: mã mặt hàng, tên mặt hàng, số lượng mua, đơn giá, chiết khấu và tổng tiền. Mỗi thông tin cách nhau một khoảng trống.

### Ví dụ

| Input | Output |
|---|---|
| 3<br>ML01<br>May lanh SANYO<br>12<br>4000000<br>2400000<br>ML02<br>May lanh HITACHI<br>4<br>2550000000<br>0<br>ML03<br>May lanh NATIONAL<br>5<br>3000000<br>150000 | ML02 May lanh HITACHI 4 2550000000 0 10200000000<br>ML01 May lanh SANYO 12 4000000 2400000 45600000<br>ML03 May lanh NATIONAL 5 3000000 150000 14850000 |

## TẶNG HOA

Trên hệ thống phim của một website có các thông tin bộ phim bao gồm Mã phim, Tên phim, Ngày khởi chiếu, Số tập phim, Thể loại. Mã phim được đánh số tự động từ P001, P002 và tự động tăng dần. Thể loại phim bao gồm thông tin Mã thể loại và Tên thể loại. Mã thể loại được đanh số tự động tăng dần từ TL001, TL002

Cho danh sách các phim trên hệ thống, hãy thực hiện sắp xếp danh sách các bộ phim theo thứ tự ưu tiên ngày khởi chiếu tăng dần, tên phim sắp xếp theo thứ tự từ điển, số tập phim giảm dần.

### Input:

Dòng đầu tiên cho 2 số N, M lần lượt là số lượng thể loại và số lượng bộ phim.

N dòng tiếp theo là thông tin tên thể loại. Mã thể loại tự động sinh theo thứ tự nhập vào

M dòng còn lại mỗi dòng là thông tin phim bao gồm Mã thể loại, ngày khởi chiếu (dd/mm/yyyy) tên phim và số tập phim (số nguyên tối đa 10000).

### Output:

Danh sách phim đã sắp xếp như mẫu, mỗi phim trên một dòng

Ví dụ:

| Input | Output |
|---|---|
| 2 3<br>Hai huoc<br>Tinh cam<br>TL001<br>25/11/2021<br>Phim so 1<br>10<br>TL001<br>04/12/2021<br>Phim so 2<br>15<br>TL002<br>25/11/2021<br>Phim so 3<br>5 | P001 Hai huoc 25/11/2021 Phim so 1 10P003 Tinh cam 25/11/2021 Phim so 3 5P002 Hai huoc 04/12/2021 Phim so 2 15 |

## HƯỚNG DẪN ĐỒ ÁN TỐT NGHIỆP - PROBLEM 34

Với danh sách liên lạc của sinh viên đã có trong Bài 3, văn phòng Khoa CNTT1 lập danh sách hướng dẫn đồ án tốt nghiệp. Trong đó mỗi giảng viên sẽ cho biết số sinh viên mình hướng dẫn, sau đó lần lượt là mã sinh viên rồi đến tên đồ án.

Hãy lập danh sách các đồ án tốt nghiệp trong đó ghi rõ mã sinh viên, tên sinh viên, tên giảng viên, tên đồ án tốt nghiệp, số điện thoại liên lạc.

### Input – 2 file văn bản

File DANHSACH.in

Không có số lượng sinh viên. Nhưng biết mỗi sinh viên ghi trên 5 dòng gồm:

Mã sinh viên

Họ tên

Lớp

Email

Số điện thoại (thiếu chữ số 0 ở đầu).

File HUONGDAN.in

Dòng đầu ghi số giảng viên tham gia hướng dẫn. Với mỗi giảng viên:

Dòng đầu ghi tên giảng viên, sau đó đến 1 số nguyên N (ở cuối dòng) cho biết số đồ án hướng dẫn (trong phạm vi từ 1 đến 7).

Tiếp theo là N dòng, mỗi dòng ghi mã sinh viên, sau đó đến tên đồ án (tên có thể dài đến 200 ký tự).

### Output

Ghi ra danh sách các đồ án đã sắp xếp theo mã sinh viên (thứ tự từ điển). Các thông tin cần liệt kê gồm:

Mã sinh viên

Tên sinh viên

Tên giảng viên hướng dẫn

Tên đồ án

Số điện thoại

Các thông tin cách nhau 1 khoảng trống.

### Ví dụ

```text
Input – DANHSACH.in
B21DCCN123
Tran Van Toan
D21CQCN01-B
toantv@gmail.com
987654321
B21DCCN111
Ly Van Binh
D21CQCN01-B
binhlv@gmail.com
978652142
B21DCAT661
Hoang Tam Anh
D21CQAT01-B
anhht@gmail.com
966554321
Input – HUONGDAN.in
2
Tran Van Nam 2
B21DCCN111 Phat trien ung dung TMDT
B21DCAT661 Xay dung ung dung quan ly ban hang
Duong Tuan Anh 1
B21DCCN123 Xay dung game nhap vai voi Unity 3D
Output – in ra màn hình
B21DCAT661 Hoang Tam Anh Tran Van Nam Xay dung ung dung quan ly ban hang 0966554321
B21DCCN111 Ly Van Binh Tran Van Nam Phat trien ung dung TMDT 0978652142
B21DCCN123 Tran Van Toan Duong Tuan Anh Xay dung game nhap vai voi Unity 3D 0987654321
```

## TÍNH TỔNG SỐ GIỜ DẠY HỌC - J07028

Ở các trường đại học, tiền lương của giảng viên được tính toán dựa trên số giờ chuẩn giảng dạy trực tiếp.

Môn học có mã môn và tên môn

Thông tin của mỗi giảng viên gồm mã giảng viên, tên giảng viên.

Khi tham gia giảng dạy, giảng viên sẽ được ghi nhận số giờ chuẩn cho từng môn.

Giả sử với mỗi môn học thì một giảng viên chỉ giảng dạy nhiều nhất 1 lớp học phần nhưng vẫn có thể dạy nhiều môn học khác nhau.

Viết chương trình lập bảng tính toán giờ chuẩn cho từng giảng viên.

### Input – 3 file văn bản

File MONHOC.in

Dòng đầu ghi số môn học. Mỗi môn học viết trên một dòng gồm mã môn, sau đó đến khoảng trống rồi đến tên môn.

File GIANGVIEN.in

Dòng đầu ghi số giảng viên. Mỗi giảng viên viết trên một dòng gồm mã giảng viên và tên giảng viên.

File GIOCHUAN.in

Dòng đầu ghi số lớp học phần. Mỗi lớp học phần sẽ ghi trên một dòng gồm mã giảng viên, mã môn sau đó đến giờ chuẩn (dạng số thực).

### Output

Ghi ra danh sách giảng viên theo thứ tự nhập và tổng giờ chuẩn tính được. Thông tin cần liệt kê chỉ bao gồm tên giảng viên và tổng số giờ chuẩn (viết chính xác đến 2 số phần thập phân).

### Ví dụ

| Input – 3 file văn bản | Output |
|---|---|
| MONHOC.in<br>2<br>INT1155 Tin hoc co so 2<br>INT1306 Cau truc du lieu va giai thuat<br>GIANGVIEN.in<br>2<br>GV01 Nguyen Van An<br>GV02 Hoang Binh Minh<br>GIOCHUAN.in<br>2<br>GV01 INT1155 113.2<br>GV02 INT1306 126.72 | Nguyen Van An 113.20<br>Hoang Binh Minh 126.72 |

## BÁO CÁO THỰC TẬP – Problem 59

Bộ môn Công nghệ Phần mềm tổ chức báo cáo thực tập cho sinh viên năm cuối. Ngày báo cáo đã được xác định trước, các sinh viên sẽ được báo cáo vào các khung giờ khác nhau.

Danh sách đề tài thực tập đã được lưu trong file văn bản BAITAP.in trong đó:

Dòng đầu tiên ghi số sinh viên

Với mỗi sinh viên, thông tin về đề tài thực tập gồm 3 dòng lần lượt là:

Mã sinh viên: dạng xâu ký tự, không quá 10 ký tự

Họ và tên: không quá 30 ký tự

Tên đề tài: không quá 200 ký tự

Lịch báo cáo được thể hiện trong file văn bản BAOCAO.in trong đó mỗi sinh viên sẽ ghi trên 2 dòng:

Mã sinh viên

Thời gian báo cáo theo định dạng hh:mm trong đó hh ghi giá trị giờ (định dạng 24h); mm là giá trị phút. Ví dụ: 08:40

Hãy in ra màn hình thứ tự báo cáo, mỗi dòng ghi đủ các thông tin: mã sinh viên, họ tên, tên đề tài và thời gian báo cáo (trong đó thay thế dấu : thành chữ h cho dễ theo dõi. Ví dụ: 08:40 sẽ viết thành 08h40). Các thông tin cách nhau một khoảng trống.

### Test ví dụ

```text
BAITAP.in
2
B19DCCN123
Tran Van An
Tim hieu dien toan dam may
B19DCCN987
Hoang Van Binh
Xay dung game nhap vai
BAOCAO.in
B19DCCN123
08:45
B19DCCN987
07:30
Output
B19DCCN987 Hoang Van Binh Xay dung game nhap vai 07h30
B19DCCN123 Tran Van An Tim hieu dien toan dam may 08h45
```

## ĐỒNG PHỤC - JP118 - PROBLEM 33

Khoá D21 quyết định may đồng phục cho tất cả các thành viên. Ban tổ chức đã có sẵn danh sách sinh viên trong file văn bản SINHVIEN.in trong đó:

Dòng đầu ghi số sinh viên

Mỗi sinh viên sẽ ghi trên 6 dòng lần lượt là:

Mã sinh viên: dạng xâu ký tự, độ dài không quá 10

Họ tên: dạng xâu ký tự, độ dài không quá 50

Lớp: xâu ký tự, độ dài không quá 30

Email: độ dài không quá 50

Số điện thoại: độ dài không quá 10

Giới tính: xâu ký tự với chỉ một trong hai giá trị: “Nam” hoặc “Nu”

Ban tổ chức thu thập đăng ký của các thành viên vào file văn bản DANGKY.in, mỗi người chỉ cần nhập 2 thông tin ghi trên một dòng:

Mã sinh viên

Size áo: một trong các lựa chọn: S, M, L, XL và XXL

Sau khi đủ thông tin của tất cả thành viên, ban tổ chức lọc thông tin dưới dạng các truy vấn trong file văn bản TRUYVAN.in trong đó:

Dòng đầu tiên ghi số truy vấn

Mỗi truy vấn ghi trên một dòng gồm 2 thông tin: Giới tính và size áo, cách nhau một khoảng trống.

Yêu cầu: với mỗi truy vấn, hãy in ra màn hình danh sách các sinh viên có giới tính và size áo tương ứng, sắp xếp theo thứ tự từ điển của mã sinh viên. Danh sách gồm:

Dòng tiêu đề theo mẫu:

DANH SACH SINH VIEN {gioi tinh} DANG KY SIZE {size}

Sau đó là các thông tin được viết trên một dòng, mỗi thông tin cách nhau một khoảng trống.

Mã sinh viên

Họ tên

Lớp

Email

Số điện thoại

### Test ví dụ

```text
SINHVIEN.in
2
B21DCCN111
Hoang Van An
D21CQCN01-B
hoangvanan@gmail.com
0912999888
Nam
B21DCAT999
Tran Van Binh
D21CQAT01-B
chinh31503@gmail.com
838831503
Nam
DANGKY.in
B21DCCN111 L
B21DCAT999 XL
TRUYVAN.in
1
Nam L
Output
DANH SACH SINH VIEN NAM DANG KY SIZE L
B21DCCN111 Hoang Van An D21CQCN01-B hoangvanan@gmail.com 0912999888
```

## D21E01 – CẶP DẤU NGOẶC KÉP

Cho một biểu thức đúng với các phép toán và các dấu ngoặc đơn.

Hãy kiểm tra xem biểu thức trên có cặp dấu ngoặc kép nào hay không.

Một cặp dấu ngoặc kép được hiểu là khi có một biểu thức con được bao quanh bởi 2 cặp dấu ngoặc.

Ví dụ: biểu thức ((a+b)+((c+d))) có 2 cặp ngoặc bao quanh biểu thức c+d

biểu thức ((a+b)+(c+d)) thì không tồn tại cặp dấu ngoặc kép

### Input

Dòng đầu ghi số bộ test (không quá 100).

Mỗi bộ test là một biểu thức viết trên một dòng, độ dài không quá 1000.

### Output

Ghi ra Yes nếu biểu thức có cặp dấu ngoặc kép.

Ghi ra No nếu ngược lại.

### Ví dụ

| Input | Output |
|---|---|
| 3<br>((a+b)+((c+d)))<br>(((a+(b)))+(c+d))<br>((a+b)+(c+d)) | Yes<br>Yes<br>No |

## D21E02 – BIẾN ĐỔI SỐ TỰ NHIÊN

Cho số tự nhiên N (N<10^9) và hai phép biến đổi (a), (b) dưới đây.

Thao tác (a):Trừ N đi 1 (N=N-1). Ví dụ N=17, thao tác (a) biến đổi N = N-1 =16.

Thao tác (b): N = max(u,v) nếu u*v =N (u>1, v>1). Ví dụ N=16, thao tác (b) có thể biến đổi N = max(2, 8)=8 hoặc N=max(4, 4)=4.

Chỉ được phép sử dụng hai thao tác (a) hoặc (b), hãy biến đổi N thành 1 sao số các thao tác (a), (b) được thực hiện ít nhất. Ví dụ với N=17, số các phép (a), (b) nhỏ nhất biến đổi N thành 1 là 4 bước như sau:

Thao tác (a): N = N-1 = 17-1 = 16

Thao tác (b): 16 = max(4,4) = 4

Thao tác (b): 4 = max(2,2) = 2

Thao tác (a): 2 = 2-1 = 1

### Input:

Dòng đầu tiên ghi lại số tự nhiên T là số lượng Test;

T dòng kế tiếp mỗi dòng ghi lại một bộ Test. Mỗi test là một số N.

### Output:

Đưa ra kết quả mỗi test theo từng dòng.

Ví dụ:

| Input | Output |
|---|---|
| 3<br>17<br>50<br>100 | 4<br>5<br>5 |

## D21E03 – SỐ BƯỚC DI CHUYỂN ÍT NHẤT

Cho ma trận A kích thước N*M.

Hãy tìm số bước đi ít nhất để di chuyển từ vị trí A[1][1] đến vị trí A[N][M].

Biết rằng mỗi bước từ vị trí (i, j) ta có thể di chuyển theo một trong ba hướng:

Hướng xuống dưới với số ô di chuyển là hiệu hai giá trị A[i][j] và A[i+1][j]

Hướng sang phải với số ô di chuyển là hiệu hai giá trị A[i][j] và A[i][j+1]

Hướng chéo xuống với số ô di chuyển là hiệu của hai giá trị A[i][j] và A[i+1][j+1]

### Input:

Dòng đầu tiên đưa vào số lượng test T.

Dòng tiếp theo đưa vào các bộ test. Mỗi bộ test gồm hai phần: phần thứ nhất là hai số N, M; phần thứ hai là các phần tử của ma trận A[][]; các số được viết cách nhau một vài khoảng trống.

T, N, M, A[i][j] thỏa mãn ràng buộc: 1≤T≤100; 1≤ N, M, A[i][j]≤103.

### Output:

Đưa ra kết quả mỗi test theo từng dòng.

Nếu không tìm được đường đi ghi ra -1

Ví dụ:

| Input | Output |
|---|---|
| 2<br>3 3<br>2 1 2<br>1 2 4<br>1 3 2<br>3 3<br>1 1 2<br>1 1 1<br>2 1 2 | 3 |

## D21E04 – HẬU TỐ

Biểu thức dưới dạng hậu tố là phép biểu diễn biểu thức trong đó phép toán được đặt sau hai toán hạng. Ví dụ AB+CD-* (tương ứng với biểu thức trung tố (A+B)*(C-D).

Hãy viết chương trình tính toán giá trị của biểu thức hậu tố.

### Input:

Dòng đầu tiên là số lượng bộ test T (T ≤ 20).

Mỗi test bắt đầu bởi số nguyên N (N ≤ 1000), là số lượng toán tử và toán hạng.

Dòng tiếp theo là biểu thức hậu tố với N toán tử và toán hạng. Các toán hạng và toán tử cách nhau bởi một dấu cách.

Các toán hạng có thể có nhiều chữ số, có thể là số âm. Phép chia thực hiện trên số nguyên. Input đảm bảo kết quả phép toán có giá trị tuyệt đối không vượt quá 10^18.

### Output:

Với mỗi test, in ra giá trị biểu thức tìm được.

Ví dụ:

| Input: | Output |
|---|---|
| 3<br>7<br>2 3 1 * + 9 –<br>7<br>8 7 5 * + 9 –<br>3<br>-10 -4 + | -4<br>34<br>-14 |

## D21E05 – ĐÁNH DẤU SẢN PHẨM LỖI

Sau khi qua công đoạn đóng gói, các sản phẩm của công ty X sẽ được đưa qua máy phát hiện lỗi. Các sản phẩm lỗi sẽ được trả lại và thứ tự của sản phẩm đó sẽ được ghi vào file log.

Dựa trên file log của hệ thống, hãy liệt kê danh sách chi tiết các sản phẩm bị lỗi và các sản phẩm tốt.

### Input - nhập từ bàn phím

Dòng đầu ghi 2 số N, M lần lượt là tổng số sản phẩm và số sản phẩm bị lỗi,

2 ≤ N ≤ 100000; 1 ≤ M ≤ min(N,1000).

Tiếp theo là M giá trị số, ghi rõ thứ tự các sản phẩm lỗi theo thứ tự tăng dần. Các giá trị này đảm bảo trong phạm vi từ 1 đến N.

### Output - in ra màn hình

Ghi 2 dòng:

Dòng 1 là các dòng hoặc đoạn liên tiếp các sản phẩm bị lỗi theo thứ tự tăng dần

Dòng 2 là các sản phẩm đơn hoặc đoạn liên tiếp các sản phẩm đã viết chính xác theo thứ tự tăng dần

Chú ý: sử dụng dấu gạch ngang để biểu thị đoạn liên tiếp. Xem ví dụ để hiểu rõ hơn cách ghi kết quả.

### Ví dụ

```text
Input 1
100 102 3 5 10 11 12 25 26 88 89
Output 1
Errors: 2-3, 5, 10-12, 25-26 and 88-89Correct: 1, 4, 6-9, 13-24, 27-87 and 90-100
Input 2
40 181 3 4 6 7 8 9 12 13 14 20 25 26 27 28 30 38 40
Output 2
Errors: 1, 3-4, 6-9, 12-14, 20, 25-28, 30, 38 and 40Correct: 2, 5, 10-11, 15-19, 21-24, 29, 31-37 and 39
```

Tạo lớp TuyenXeBuyt như hình dưới:

Mỗi Tuyến xe buýt có các thuộc tính: Mã, họ tên tài xế, số hiệu tuyến, số lượt đi được. Trong đó mã bắt đầu với hai ký tự "HN", sau đó đến số hiệu tuyến rồi đến một giá trị số tự động tăng có 2 chữ số (ví dụ số hiệu chuyến là 2 – HN201).

Tính doanh thu: số lượt đi được x 300000.

toString(): mã, họ tên, số hiệu, số lượt và doanh thu (cách nhau 1 dấu cách)

### Input: dòng đầu ghi số tuyến xe buýt, mỗi tuyến ghi trên 3 dòng gồm: họ tên, số hiệu tuyến, số lượt đi được.

### Output: viết ra danh sách các tuyến xe buýt

Giới hạn bộ nhớ: 300000 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

}

Tạo lớp PTGT, interface IPTGT, lớp Oto như hình dưới:

Mã của ô tô gồm: bắt đầu là 1 ký tự đầu tiên của hãng (viết hoa), rồi đến số tự tăng có 3 chữ số (ví dụ hãng xe Yaris thì mã là: Y001), sMa là thuộc tính static gán ban đầu là 1.

getNamLanBanh(): trả về năm của ngày lăn bánh, ví dụ 10/09/2022 thì trả về 2022.

Giá bán của ô tô được tính như sau: giá gốc + 10% thuế (nếu lăn bánh năm 2023,2024), giảm 10% (giá gốc) (nếu lăn bánh 2020-2022), giảm 20% (nếu trước 2020).

toString(): mã, hãng, năm lăn bánh, số chỗ, giá bán (làm tròn bằng Math.round()).

### Input: nhập vào 2 ô tô, thông tin mỗi ô tô gồm: hãng, số chỗ, ngày lăn bánh (tháng/ngày/năm), giá

### Output: viết ra thông tin 2 ô tô đó

### input, output

yaris409/20/20207800camry701/18/202212500, Y001 yaris 2020 4 7020C002 camry 2022 7 11250

Giới hạn thời gian: 2s

Giới hạn bộ nhớ: 65536 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

Tạo lớp PTGiaoThong, QLPT như hình dưới:

Mã của PTGiaoThong gồm: bắt đầu là 1 ký tự đầu tiên của hãng (viết hoa), rồi đến số tự tăng có 3 chữ số (ví dụ hãng xe Yaris thì mã là: Y001), sMa là thuộc tính static gán ban đầu là 1.

getNamLanBanh(): trả về năm của ngày lăn bánh, ví dụ 10/09/2022 thì trả về 2022.

### Input: nhập vào 4 phương tiện giao thông, gồm hãng, ngày lăn bánh (tháng/ngày/năm), giá

### Output: viết ra trung bình tiền của từng năm (gợi ý dùng Map)

### input, Output

yaris01/02/20203000camry02/10/20204000ranger01/23/20221000Hyundai09/15/20221500, 2020:3500.02022:1250.0

Giới hạn thời gian: 2s

Giới hạn bộ nhớ: 65536 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

Thông tin giảng viên gồm: mã, họ và tên, hệ số lương, hệ số khuyến khích (A,B,C), giờ nghiên cứu khoa học. Trong đó mã thì bắt đầu PM sau đó tự tăng với 3 chữ số. Hệ số khuyến khích gồm A là 1.5, B là 1.2 còn C là 1. Giờ nghiên cứu khoa học >=500 thì không bị trừ lương, nếu 0-100 giảm 15%, 101-350 giảm 10% còn 351-499 giảm 5%.

Lương lĩnh = hệ số lương x hệ số KK x 3000 (có bị giảm hay không là do giờ nghiên cứu khoa học).

Nhập vào danh sách giảng viên, sau đó nhập vào mã của giảng viên cần xoá. Nếu tìm thấy thì xoá và viết ra ‘xoa thanh cong’ Nếu không tìm thấy thì viết ra ‘khong tim thay’

### Input

Dòng đầu ghi số giảng viên. Mỗi giảng viên ghi trên 4 dòng gồm họ và tên, hệ số lương, hệ số KK, số giờ nghiên cứu khoa học. Dòng cuối cùng mã của giảng viên cần xoá

### Output

Xoá thành công, thì viết ra Lương của người đó (Dùng Math.round() để làm tròn) và ‘xoa thanh cong’, không tìm thấy thì viết ra ‘khong tim thay’

Ví dụ:

Tạo lớp Sach, interface ISach và lớp SachGiaoKhoa như hình dưới

Trong đó mã: lấy các ký tự đầu tiên của nhà XB (viết in hoa), sau đó đến 3 số tự động tăng. Ví dụ nhà xuất bản ‘giao duc’ – GD001

Giá bán của sách giáo khoa: giảm 20% cho cấp 1 (lớp 1 đến lớp 5), 10% cho cấp 2 (lớp 6 đến lớp 9),

toString(): mã, tên, nhà XB, lớp, giá bán (dùng Math.round())

### Input: nhập vào thông tin 2 sách giáo khoa, gồm: tên, nhà xuất bản, giá, lớp

### Output: viết ra thông tin 2 sách giáo khoa đó

### input, output

tin hocgiao duc110004ngu vangiao duc190006, GD001 tin hoc giao duc 4 8800GD002 ngu van giao duc 6 17100

Giới hạn thời gian: 1s

Giới hạn bộ nhớ: 500000 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

Viết chương trình tính tích hai ma trận A cỡ n x m và ma trận B cỡ m x p.

Với 1 < n,m,p < 50. Các giá trị trong ma trận đều nguyên dương và không vượt quá 1000.

### Input

Dòng đầu ghi 3 số n,m,p

n dòng tiếp theo ghi ma trận A

m dòng tiếp theo ghi ma trận B

### Output

Ghi ra ma trận tích

### Ví dụ

### Input

### Output

3 4 3

1 2 3 4

4 2 3 1

2 4 1 3

1 1 1

2 2 2

3 3 3

4 4 4

30 30 30

21 21 21

25 25 25

Chú ý: Cần viết lớp Matrix để phù hợp với hàm main có sẵn

Giới hạn thời gian: 1s

Giới hạn bộ nhớ: 500000 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

public static void main(String[] args) {

Scanner in = new Scanner(System.in);

int n = in.nextInt(), m = in.nextInt(), p = in.nextInt();

Matrix A = new Matrix(in,n,m);

Matrix B = new Matrix(in,m,p);

Matrix C = A.mul(B);

System.out.println(C);

}

Tạo lớp SachHoc, lớp QLSach như hình dưới:

Trong đó mã: lấy các ký tự đầu tiên của nhà XB (viết in hoa), sau đó đến 3 số tự động tăng. Ví dụ nhà xuất bản ‘giao duc’ – GD001

getNhaXB() trả về tên của nhà XB đã được chuẩn hóa (mỗi từ cách nhau 1 dấu cách, chỉ viết hoa ký tự đầu tiên). Ví dụ: nhà xuất bản ‘giaO Duc ’ – ‘Giao duc’

toString(): mã, tên, nhà xuất bản và giá (dùng Math.round() làm tròn) (mỗi thuộc tính cách nhau 1 dấu cách)

maxGiaTheoNXB(): gợi ý dùng Map

### input: nhập vào 4 quyển sách, trong đó thông tin mỗi quyển sách gồm: tên sách, nhà xuất bản, giá

### output: viết ra các nhà xuất bản và đầu sách có giá cao nhất

Giới hạn thời gian: 1s

Giới hạn bộ nhớ: 500000 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:

Tạo lớp Sach, interface ISach và lớp SachGiaoKhoa như hình dưới

Trong đó mã: lấy các ký tự đầu tiên của nhà XB (viết in hoa), sau đó đến 3 số tự động tăng. Ví dụ nhà xuất bản ‘giao duc’ – GD001

Giá bán của sách giáo khoa: giảm 20% cho cấp 1 (lớp 1 đến lớp 5), 10% cho cấp 2 (lớp 6 đến lớp 9),

toString(): mã, tên, nhà XB, lớp, giá bán (dùng Math.round())

### Input: nhập vào thông tin 2 sách giáo khoa, gồm: tên, nhà xuất bản, giá, lớp

### Output: viết ra thông tin 2 sách giáo khoa đó

| input | output |
|---|---|
| tin hoc<br>giao duc<br>11000<br>4<br>ngu van<br>giao duc<br>19000<br>6 | GD001 tin hoc giao duc 4 8800<br>GD002 ngu van giao duc 6 17100 |

Giới hạn thời gian: 1s

Giới hạn bộ nhớ: 500000 Kb

Bài tập này yêu cầu sử dụng hàm main cho sẵn như sau:
