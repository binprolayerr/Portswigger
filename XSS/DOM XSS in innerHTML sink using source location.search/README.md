> This lab contains a DOM-based cross-site scripting vulnerability in the search blog functionality. It uses an `innerHTML` assignment, which changes the HTML contents of a `div` element, using data from `location.search`.
> 
> To solve this lab, perform a cross-site scripting attack that calls the `alert` function.

Ở bài này hướng tấn công của ta là lab xử lý dữ liệu search bằng `innerHTML` và in ra màn hình một thông báo. Đầu tiên ta cần xác định vị trí có thể là lỗ hỏng và xác định cách thức tấn công. Ta chèn một chuỗi `abcdef` vào search để xem server sẽ respone về như thế nào.

![](images/Pasted%20image%2020261128194113.png)

Ở đây ta thấy `abcdef` được in ra trong một thẻ html có id nên ta cùng phân tích script xem nó sẽ xử lý nhưu thế nào. Khi ta nhập một dữ liệu vào truy vấn sẽ được thực hiện GET và xuất hiện tham số search trên url và server bắt nội dung search thông qua hàm `location.search` để lấy giá trị về sau đó gán vào biến query và lệnh `innerHTML` sẽ chèn biến vào thẻ HTML có id là `searchMessage`. Ở đây thì ta đã thấy được hướng tấn công ta sẽ sử dụng lệnh html để thực hiện DOM vì `innerHTML` sẽ không xử lý các script thế nên ta sẽ tấn công DOM XSS như sau:

`<img src=1 onerror=alert(1)>`

![](images/Pasted%20image%2020261128194242.png)

Vậy là ta đã thành công với việc in ra thông báo trên màn hình. Với việc sử dụng innerHTML sẽ giúp server ngăn chặn được việc tấn công bằng vài thẻ script nhưng vẫn không triệt để an toàn khi hoàn toàn có thể thực hiện DOM XSS qua chính các thẻ HTML.
