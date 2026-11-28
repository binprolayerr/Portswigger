> This lab contains a DOM-based cross-site scripting vulnerability in the submit feedback page. It uses the jQuery library's `$` selector function to find an anchor element, and changes its `href` attribute using data from `location.search`.
> 
> To solve this lab, make the "back" link alert `document.cookie`.

Ở bài này nhiệm vụ của mình là cần làm sao để in ra thông báo về document.cookie khi ta gửi một feedback lên server. Đầu tiên ta cần xem vị trí lỗi ở đâu để xác định hướng khai thác.

![](images/Pasted%20image%2020261128200155.png)

Ở đây mình có thể thấy khi vào trang submit feedback thì trên thanh url lại có tham số returnPath vô cùng đáng nghi và mình thử đặt một chuỗi bất kỳ vào vị trí này để xem respone của server như nào.

![](images/Pasted%20image%2020261128200321.png)

Và khi mình search chuỗi vừa nhập thì ta có thể thấy được script xử lý chuỗi nhập vào này đó là nó sẽ được chèn vào href của thẻ có id `backLink` nghĩa là nó sẽ được chèn trực tiếp vào nút `Back` trên trang Submit Feedback. Vậy thì bây giờ ta sẽ tiến hành viết 1 script để có thể thực hiện DOM XSS qua link bằng việc dụ server chèn script vào tham số href của thẻ a. Ta sẽ viết script để in thông báo như sau:

`javasciprt:alert(document.cookie)`

![](images/Pasted%20image%2020261128201425.png)

Vậy là ta đã có thể hoàn thành được bài lab. Ta đã có thể tận dụng được việc thay đổi các thành phần của DOM qua hàm `attr()` của thư việc jQuery để thực hiện một cuộc tấn công XSS khi hàm này cho thấy rằng việc thay đổi mà không có cơ chế lọc hay chỉ chèn vào chứ không đổi thuộc tính của payload sẽ dẫn đến một cuộc tấn công vô cùng dễ dàng.
