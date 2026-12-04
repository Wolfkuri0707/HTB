# Lời giải — Command Injections

### Q1: Try adding any of the injection operators after the ip in IP field. What did the error message say (in English)?

Web yêu cầu nhập `IP` để kiểm tra `IP` và xác nhận xem `IP` đấy có đang chạy không, thì ta ngầm hiểu khi ta nhập `IP` vào thì bên trong máy chủ sẽ chạy lệnh `ping -c <IP>` để kiểm tra `IP`  
Mà web này chỉ chấp nhận duy nhất `Input` là định dạng `IPv4`, ta sẽ cố tình nhập ký tự khác với định dạng `Input` web yêu cầu để lấy đáp án

![answer](./images/pic1.jpg)

Như ta thấy, web có báo lỗi ta nhập sai định dạng yêu cầu, và đó cũng là đáp án luôn !!!

> **Đáp án:** `Please match the requested format`

---

### Q2: Review the HTML source code of the page to find where the front-end input validation is happening. On which line number is it?

Ta sẽ `F12` để mở source code frontend lên để kiểm tra dòng nào là dòng xử lý `Input`

![frontend](./images/pic2.jpg)

Như ta thấy, nó ở dòng số `17`

> **Đáp án:** `17`

---

### Q3: Try using the remaining three injection operators (new-line, &, |), and see how each works and how the output differs. Which of them only shows the output of the injected command?

Do nếu nhập thẳng những ký tự `blacklist` này vào input của web thì nó sẽ báo lỗi chặn luôn, không cho chúng ta gửi gói tin đi, vậy nên ta phải dùng công cụ `Burp suite` để giải quyết vấn đề này  
Mình sẽ bật sẵn chết độ `Intercept on` rồi mình sẽ nhập địa chỉ `IP` hợp lệ vào web, khi gửi thì gói tin sẽ bị `Burp suite` bắt lại, mình sẽ chuyển gói tin này vào mục `Repeater` rồi bắt đầu thử nghiệm chèn các code vào:

![frontend](./images/chuyensangrepeater.jpg)

Ban đầu thử với toán tử `|` ta thấy trang web trả về `www-data`

![frontend](./images/pic4.jpg)

Thử với toán tử `&` trang web trả về dữ liệu như bình thường

![frontend](./images/pic5.jpg)

Thử với dấu `xuống dòng` thì trang web trả về `www-data`

![frontend](./images/pic6.jpg)

Như vậy có sự khác biệt ở cả 3 toán tử và nguyên nhân xảy ra nó 

> **Đáp án:** `|`

---

### Q4: Try all other injection operators to see if any of them is not blacklisted. Which of (new-line, &, |) is not blacklisted by the web application?

Để tìm xem toán tử nào không bị cấm ở trong web, mình vẫn sẽ dùng công cụ `Burp suite` để tiến hành thay đổi code và kiểm tra  
Lần này, mình sẽ dùng câu lệnh `ls`,  mình sẽ kết hợp các toán tử cùng với việc chèn lệnh này vào, nếu web có liệt kê ra được các files, folders thì tức là toán tử đấy hợp lệ  
Ban đầu, mình sẽ thử dùng toán tử dấu xuống dòng:

![frontend](./images/pic7.jpg)

Như vậy ta có thể thấy kết quả trả ra là 2 files: `index.php` và `style.css`, vậy là ta đã tìm được đáp án  
Thử nghiệm tiếp ở mấy toán tử kia sẽ trả về kết quả gì:  
Toán tử `&` 

![frontend](./images/pic8.jpg)

Trả kết quả về như bình thường  
Toán tử `|` bị chặn, báo lỗi:

![frontend](./images/pic9.jpg)

> **Đáp án:** `new-line`

---

### Q5: Use what you learned in this section to execute the command 'ls -la'. What is the size of the 'index.php' file?

Trong `URL Encode` các ký tự như `%0a` là dấu xuống dòng, `%09` phím tab, ta sẽ tra các số `URL Encode` này dựa theo bảng trên internet  
Ở bài này, mình thử dùng phím `Enter` xuống dòng bình thường trong `Burp suite` thì kết quả không trả về gì cả, thử nghĩ theo hướng khác, có thể là do sự xung đột cú pháp trong giao thức HTTP/URL, vậy nên mình sẽ thử tìm phím xuống dòng trong `URL Encode` và ký tự nó là `%0a`  
Kết hợp với đó, mình sẽ sử dụng biến `${IFS}` của môi trường linux  
Ngay cạnh Ip, mình sẽ chèn: `%0a{ls,-la}`
![frontend](./images/checksize.jpg)

Như vậy ta thấy file `index.php` nặng 1613 bytes

> **Đáp án:** `1613`

---

### Q6: Use what you learned in this section to find name of the user in the '/home' folder. What user did you find?

Ở đây mình sẽ chèm thêm `%0a{ls,-la}%09${PATH:0:1}home` ngay cạnh `IP` gốc  
`%0a` là phím xuống dòng theo trong `URL Encode`  
`{ls,-la}` là biến IFS trong môi trường linux  
`%09` là phím `tab`  
`${PATH:0:1}` dùng để thay thế cho dấu `/` 
`home` ở đây là đích đến, khi ghép tất cả lại thì máy chủ sẽ thực hiện lệnh `ls -la /home` 

![frontend](./images/pic10.jpg)

> **Đáp án:** `1nj3c70r`

---

### Q7: Use what you learned in this section find the content of flag.txt in the home folder of the user you previously found.

Để lấy được flag, mình sẽ thay lệnh `IP` gốc thành `ip=127.0.0.1%0ac’a’t%09${PATH:0:1}home${PATH:0:1}1nj3c70r${PATH:0:1}flag.txt`  
`%0a` đây là phím xuống dòng  
`c’a’t` khi ghép vào thì đây là từ `cat` trong linux thì từ này là xem nội dung của 1 file  
`%09` đây là phím Tab dùng trong biến môi trường `IFS`  
`${PATH:0:1}` chứa danh sách các thư mục hệ thống và luôn bắt đầu bằng thư mục gốc `/`  
`home...1nj3c70r...flag.txt` tên thư mục và tệp tin cần lấy

![frontend](./images/pic11.jpg)

> **Đáp án:** `HTB{b451c_f1l73r5_w0n7_570p_m3}`

---

### Q8: Find the output of the following command using one of the techniques you learned in this section: find /usr/share/ | grep root | grep mysql | tail -n 1

Đầu tiên mình sẽ thử chuyển chuỗi `find /usr/share/ | grep root | grep mysql | tail -n 1` sang mã `base64`, mình sẽ dùng công cụ `String to Base64 Converter` trên google

![frontend](./images/pic12.jpg)

Ta đã có mã `Base64` của chuỗi trên là: `ZmluZCAvdXNyL3NoYXJlLyB8IGdyZXAgcm9vdCB8IGdyZXAgbXlzcWwgfCB0YWlsIC1uIDEK`  
Tiếp đến, ở tab `Repeater` của Burp suite, mình sẽ chèn lệnh: `ip=127.0.0.1%0abash<<<$(base64%09-d<<<ZmluZCAvdXNyL3NoYXJlLyB8IGdyZXAgcm9vdCB8IGdyZXAgbXlzcWwgfCB0YWlsIC1uIDEK
)`  
ở đây, câu lệnh ban đầu sẽ giải mã các `URL encode` như dấu `%0a` thành phím xuống dòng và `%09` thành phím tab  
Tiếp đến, giải mã `Base64` ra như theo đề bài yêu cầu, toán tử `<<<` dùng để truyền lệnh vào bash rồi thực thi lấy đáp án

![frontend](./images/pic13.jpg)

> **Đáp án:** `/usr/share/mysql/debian_create_root_user.sql`

---

### Q9: What is the content of '/flag.txt'?

Đầu tiên, mình mở web ra thì nó sẽ ra giao diện bắt đăng nhập  

![frontend](./images/pic14.jpg)

Mình sẽ dùng tài khoản với mật khẩu đề bài cho để đăng nhập:  
`username: guest`  
`password: guest`

![frontend](./images/pic15.jpg)

Màn hình hiện ra giao diện khi đăng nhập, mình đã thử xem các file txt kia nhưng chúng đều không có gì cả 

![frontend](./images/pic16.jpg)

Click thử vào icon `copy to` của 1 file bất kỳ thì nó ra giao diện: 

![frontend](./images/pic17.jpg)

Như vậy là mình đã biết destination folder ở đâu, và mình cũng suy nghĩ rằng file `flag.txt` có thể sẽ nằm ở trong thư mục này, mình bật `Intercept on` trong `Burp suite` rồi bấm vào chữ `Move` trong giao diện trang web này rồi chuyển ở phần `Intercept` trong Burp suite sang phần `Repeater`

![frontend](./images/pic18.jpg)

Mình sẽ thử trèn các command vào dòng 1 ở phần `Get` 

![frontend](./images/pic19.jpg)

Mình đã thử các dấu `|` `||` `;` nhưng đều bị báo lỗi, sau đó mình thử các `URL encode` như `%3b` `%0a` và cũng bị báo lỗi là `Malicious request denied`  
Thử dùng `URL encode` `%26` thì lại thành công, mình test với lệnh `whoami` ngăn cách bởi dấu `'` và đã thành công: 

![frontend](./images/pic20.jpg)

Mình sẽ tận dụng thông tin mình vừa có và mình thử với lệnh `cat` với dấu `/` nhưng bị báo lỗi

![frontend](./images/pic21.jpg)

Thử thay bằng `${PATH:0:1}` thì ta đã thành công  
Câu lệnh đầy đủ của mình: `GET /index.php?to=tmp%26'c'at%09${PATH:0:1}flag.txt&from=51459716.txt&finish=1&move=1 HTTP/1.1`

![frontend](./images/pic22.jpg)

> **Đáp án:** `HTB{c0mm4nd3r_1nj3c70r}`





























