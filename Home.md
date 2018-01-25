
PHẦN 1: MATLAB
1.	Một số thao tác trong MATLAB
Trong MATLAB, thanh trình đơn thay đổi tùy theo cửa sổ mà ta lựa chọn. Tuy vậy các trình đơn File, Desktop, Window, Help có mặt hầu hết trong các thanh trình đơn. 

Trình đơn File:
•	New: tạo một đối tượng mới (biến, m-file, figure, model, GUI).
•	Open: mở một file theo định dạng của MATLAB (*.m, *.mat, *.mdl)
•	Import data…: nhập dữ liệu từ các file khác vào MATLAB.
•	Save workspace…: lưu các biến trong MATLAB vào file *.mat.
•	Set path: khai báo các đường dẫn của các thư mục chứa các m-file.
•	Preferences: thay đổi các định dạng về font, font size, color cũng như các tùy chọn cho Editor, Command Window v.v.
•	Page Setup: định dạng trang in.
•	Print: in.

Trình đơn Desktop:
•	Desktop layout: sắp xếp các cửa sổ trong giao diện.
•	Save layout: lưu cách sắp xếp cửa sổ.

Trình đơn Window dùng để kích họat (activate) cửa sổ.

Nút Start  cung cấp shortcut tới các công cụ trong MATLAB

1.1.	Biến

Tên của biến: 
•	có thể chứa tới 31 ký tự.
•	phân biệt chữ hoa và thường.
•	có thể chứa gạch thấp “_”
•	bắt đầu bằng chữ cái.

MATLAB không yêu cầu ta phải khai báo kích thước của biến. Để tạo một biến mới ta chỉ cần gỏ tên biến, dấu bằng và giá trị gán cho biến. Nếu biến đã tồn tại trong MATLAB, giá trị của nó sẽ được thay đổi. 
Ví dụ:
>> variable_1=25;

Nếu ta chỉ nhập tên biến, giá trị của biến sẽ hiển thị trong Command Window
Ví dụ:
>>variable_1
 	25
>>

Lưu ý rằng trong MATLAB nếu ta kết thúc câu lệnh bằng dấu “;” thì Command Window sẽ không hiển thị kết quả tính tóan ra màn hình.
Ví dụ:
>> variable_1;
>>

Để hiển thị các câu lệnh đã nhập trứơc vào Command Window ta có thể dùng phím Arrow.

Một số tên biến được dành riêng cho MATLAB:
•	pi: số pi.
•	i, j: số ảo.
•	inf: vô cùng.
•	NaN: không phải là số.

1.2.	Toán tử 
Các tóan tử cơ bản :
•	+ : cộng.
•	- : trừ.
•	* : nhân.
•	/ : chia.
•	\ :chia bên trái (dùng cho ma trận).
•	^ : lũy thừa.
•	‘: hóan vị.
•	( ) (dấu ngoặc): thứ tự ưu tiên tính tóan.

1.3.	Hàm
Chương trình MATLAB cung cấp một tập hợp rất lớn các hàm tóan học :
•	Hàm tóan sơ cấp (elemetary functions): như sin, cos, tan, atan, log, log10, exp, sqrt, round, ceil, floor, sum,min, max, mean, abs.
•	Hàm tóan chuyên dụng: như besselj (Bessel function of the first kind), bessely (Bessel function of the second kind), beta (Beta function),erf  (Error function),gamma (Gamma function),  primes (Generate list of prime numbers), cart2sph (Transform Cartesian to spherical coordinates) v.v.
•	Hàm chuyên dụng cho ma trận.

Lưu ý:
•	Để xem các danh sách các hàm mà MATLAB cung cấp ta dùng lệnh: help elfun, help specfun, help elmat.
•	Để biết cách sử dụng một hàm ta dùng lệnh help theo sau bởi tên của hàm.
Ví dụ:
>> help sine
1.4.	Biểu thức

Biểu thức trong MATLAB bao gồm biến, dấu “=”, các tóan tử và hàm
Ví dụ:
>> variable_2=sine(5)+(4+variable_1)*exp(2);
1.	Chế độ nhập xuất dữ liệu cho Command Window
Hàm format:

Hàm format kiểm sóat định dạng xuất ra màn hình của các giá trị. Hàm này chỉ kiểm sóat định dạng xuất ra mà không ảnh hưởng tới định dạng của dữ liệu được lưu trữ.

Ví dụ:
>> x = [4/3 1.2345e-6];
>> format short
1.3333    0.0000
>> format short e
1.3333e+000  1.2345e-006
>>format short g
1.3333  1.2345e-006
>>format long
1.33333333333333   0.00000123450000
>>format long e
1.333333333333333e+000    1.234500000000000e-006
>>format long g
1.33333333333333               1.2345e-006
>>format bank
1.33          0.00
>>format rat
   4/3          1/810045
>>format hex
    3ff5555555555555   3eb4b6231abfd271

Dùng chỉ mục Preferences/ Command Window để thay đổi định dạng của Command Window

Không xuất kết quả ra màn hình:
Dùng dầu “;” ở cuối câu lệnh để Command Window không xuất kết quả ra màn hình.

Câu lệnh quá dài
Nếu câu lệnh quá dài ta dùng dấu 3 chấm “…” để thông báo câu lệnh được tiếp tục ở dòng tiếp theo.
Ví dụ:
>>s = 1 -1/2 + 1/3 -1/4 + 1/5 - 1/6 + 1/7 ...
-1/8 + 1/9 - 1/10 + 1/11 - 1/12;
2.	Ma trận
Trong MATLAB ma trận là một array chứa các dữ liệu. Để nhập một ma trận vào MATLAB ta có thể dùng các cách sau:
•	Nhập trực tiếp vào Command Window.
•	Nhập từ các file dữ liệu.
•	Dùng các hàm trong MATLAB.

Nhập trực tiếp vào Command Window:

Ví dụ:
>> my_vector = [1 2 3]
my_vector = 
1	 2	3
>> my_matrix = [1 2 3; 4 5 6; 7 8 9]
my_matrix = 
1	2	3
4	5	6
7	8	9
>> my_matrix = [1 2 3
4 5 6
7 8 9]
my_matrix = 
1	2	3
4	5	6
7	8	9

Nhập từ các file dữ liệu:
Dùng menu File/ Import Data…để chọn file dữ liệu mà ta muốn nhập vào MATLAB.

Dùng các hàm trong MATLAB:
•	Hàm ones(r,c) tạo một ma trận có r hàng và c cột với các giá 1.
•	Hàm zeros(r,c) tạo một ma trận có r hàng và c cột với các giá 0.
•	Hàm eye(r) tạo một ma trận có r hàng và r cột với các giá 1 tại đường chéo và giá trị 0 tại các phần tử còn lại.
•	rand(r,c) tạo một ma trận có r hàng và c cột với các giá trị ngẫu nhiên từ 0 tới 1 theo phân bố uniform.
•	randn(r,c) tạo một ma trận có r hàng và c cột với các giá trị ngẫu nhiên theo phân bố Normal đơn vị.

2.1.	Chỉ số của ma trận

Để truy cập tới các giá trị trong ma trận ta dùng chỉ số.
Ví dụ:
>> A=[1 2 3; 4 5 6; 7 8 9];
>> A(1,2)
ans =
2
>>A(end,end)
9
2.2.	Toán tử (2 chấm)

Đây là một tóan tử đặc biệt của MATLAB.
Ví dụ:
>>1:5
ans =
     1     2     3     4     5
>>1:2:10
ans =
     1     3     5     7     9
>>10:-3:1
ans =
    10     7     4     1
>> A=[1 2 3; 4 5 6; 7 8 9];
>>A(2,1:3)
ans=
    4      5      6
2.3.	Thay đổi kích thước của ma trận

Concatenation- kết hợp các ma trận
Ví dụ:
>>a=[1 2 3];
>>b=[4 5 6];
>>ab=[a ; b]
ab=
      1    2     3
      4    5     6
>>ab=[a b]
ab=
      1    2     3     4    5     6

Xóa một hàng hay cột của ma trận
Ví dụ:
>>a=[ 1 2 3
4 5 6
7 8 9];
>> a(2,:)=[]
a =
     1     2     3
     7     8     9 	
>>a=[ 1 2 3
4 5 6
7 8 9];
>> a(:,2)=[]
a=
	1  3
	4  6
	7  9
>>>>a=[ 1 2 3
4 5 6
7 8 9];
>> a(1:2,:)=[]
a=
	7    8     9
2.4.	Các toán tử cho ma trận

•	A+B : cộng ma trận A và B (2 ma trận cùng kích thuớc)
•	A - B : trừ ma trận A và B (2 ma trận cùng kích thuớc)
•	A*B : nhân ma trận (số cột của A bằng số hàng của B)
•	A.*B : nhân từng phần tử của A và B (A, B cùng kích thước)
•	inv(A) : nghịch đảo A
•	B/A=  (A'\B')' hay xấp xỉ B*inv(A)
•	B./A: chia từng phần tử của B cho A (A, B cùng kích thước).
•	A\B: nếu A là ma trận vuông, A\B xấp xỉ inv(A)*B. Nếu A là  ma trận nxn và B là vector cột với n phần tử thì X = A\B là lời giải cho hệ đảng thức AX = B.
•	A.^B: lũy thừa từng phần tử của A với từng phần tử của B.

PHẦN 2: CÁC LỆNH TRONG MATLAB 
1. Lệnh
①	Lệnh clc
Hàm xóa màn hình dòng lệnh và đưa con trỏ về vị trí ban đầu của nó.
②	Lệnh clear
Xóa các dữ liệu có trong bộ nhớ và có các đối số sau
a.	all : Xóa tất cả các biến trong màn hình và workplace hiện tại
b.	functions : xóa tất cả các hàm trong workplace hiện tại
c.	variables : Xóa tất cả các biến trong workplace hiện tại
d.	regex : Xóa biến với các giá trị là một regex, ví dụ clear a* 
e.	global : Xóa tất cả dữ liệu trong global
f.	mex : Xóa tất cả các tập tin .mex ra khỏi bộ nhớ
③	Lệnh close : Đóng cửa sổ figure hiện tại, Và close cũng có các đối số sau :
a.	All : đóng tất cả cửa sổ figure
b.	Close(‘named’) : đóng cửa sổ figure có tên named
c.	Ngoài ra hàm close còn trả về trạng thái với 1 là đã đóng và 0 là trường hợp khác
④	Lệnh Imread :
Đọc hình ảnh từ file ảnh
a.	Filename : đường dẫn file ảnh
b.	imread(filename,fmt) : Nếu file ảnh không được tìm thấy , hàm sẽ đọc tiếp filename.fmt
⑤	Lệnh Dicomread : Đọc ảnh từ một file DICOM, đây là một định dạng ảnh được sử dụng trong y học

⑥	Lệnh Imshow : Hiển thị hình ảnh được đọc từ hàm imread hoặc từ dicomread hoặc là từ một matrix điểm ảnh
⑦	Lệnh Imwrite : Ghi một matrix thành file ảnh
⑧	Lệnh Imhist : hàm tính toán histogram và vẽ trên biểu đồ bằng hàm plot
2. Demo

 	Hàm imread va imshow

%Read image and split chanel
img = imread('test.png'); % Read image
figure, imshow(img), title('Original image')

 

 	Tách channel RGB của bức ảnh thành :
red = img(:,:,1); % Red channel
green = img(:,:,2); % Green channel
blue = img(:,:,3); % Blue channel
a = zeros(size(img, 1), size(img, 2));
just_red = cat(3, red, a, a);
just_green = cat(3, a, green, a);
just_blue = cat(3, a, a, blue);
back_to_original_img = cat(3, red, green, blue);
 
subplot(131);
imshow(just_red);
title('Red channel');
 
subplot(132);
imshow(just_green);
title('Green channel');
 
subplot(133);
imshow(just_blue);
title('Blue channel')



 

 	Hàm dicomread và hàm imshow kèm đó là sử dụng hàm log để tăng sang cho ảnh

%Doc anh y khoa
oo = dicomread('PATIENT_DICOM\image_0');
%Tinh min
minO = abs(min(min(oo)));
%nang gia tri bang ham log
newO = 0.09 * log(double(minO) + double(oo));
imhist(newO);
subplot(131);
imshow(oo);
title('Original Pic');
subplot(132);
imshow(newO);
title('Using log functions');
 


PHẨN 3 : HISTOGRAM

Nội dung:
1) Sử dụng các hàm của Matlab để:
- Cân bằng histogram của ảnh, ứng dụng với các ảnh CT và MRI đã gửi link download hôm trước. Xem hàm: imhist, histeq
- Đặt tả histogram mong muốn cho một ảnh và biến đổi ảnh để có histogram mong muốn như vậy:
* Xem lại lý thuyết về phương pháp này trong slide
* Sữ dụng hàm Matlab: imhistmatch
* Có thể phải xây dựng giao diện để cho phép người dùng kéo thả để đặt tả histogram => Xem doc của Matlab về lập trình với GUI, Google các ví dụ.

2) Viết lại cách cân bằng histogram và đặt tả histogram bằng Matlab như trong slide 30 của "Image Enhancement.pdf" (không dùng các hàm có sẵn histeq và imhistmatch mà tự viết lại theo slide)

3) Tập sử dụng các hàm liên quan đến correlation:
* imfilter
* fspecial
* xcorr2 
* filter2
a) Cơ bản: tự cho 2 ma trận im (ảnh) và H (cửa sổ) đủ nhỏ, mỗi cái với chừng 3-4 hàng và cột. Tự tính bằng tay và so sánh kết quả với chạy hàm matlab
b) Nâng cao: load ảnh các loại và cho các cửa sổ thu được từ hàm fpecial hay tự cho cửa sổ để xem kết quả.

