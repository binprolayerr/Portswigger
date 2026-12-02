> This lab contains a DOM-based cross-site scripting vulnerability on the home page. It uses jQuery's `$()` selector function to auto-scroll to a given post, whose title is passed via the `location.hash` property.
> 
> To solve the lab, deliver an exploit to the victim that calls the `print()` function in their browser.

Ở bài này ta cần khai thác vào việc lab sử dụng `jQuery` để auto-scroll trong post từ nội dung `location.hash` lấy về. Đầu tiên ta cần xác định cách hoạt động của nó là như thế nào.

![](images/Pasted%20image%2020261128223336.png)

Ở đây ta có thể thấy hàm `jQuery` sẽ tìm nội dung khớp với nội dung nằm trong thẻ h2 của từng bài viết được lấy về sau dâu # của hàm `location.hash`. Từ đây ta thử tìm 1 bài.

![](images/Pasted%20image%2020261128223439.png)

Ngay lập tức nó sẽ auto-scroll đến đúng bài có thẻ h2 khớp với nội dung của ta tìm. Thế nên ta sẽ thử 1 script in trang trên trang của mình để xem nó sẽ hoạt động hay không.

`<img src=1 onerror=print()>`

![](images/Pasted%20image%2020261128224041.png)

Ta thấy nó hoàn toàn có thể hoạt động trên trang của chúng ta thế nên bây giờ ta sẽ tiến hành viết payload để gửi cho nạn nhân.

```javascript
<iframe src="https://vulnerable-website.com#" onload=src+="<img src=1 onerror=print()>">
</frame>
```

![](images/Pasted%20image%2020261128225000.png)
![](images/Pasted%20image%2020261128225016.png)

Sau đó ta xem thử kết quả sau khi gửi sẽ như thế nào. Thì mình thấy nó đã thành công nên mình gửi luôn cho nạn nhân.

![](images/Pasted%20image%2020261128225038.png)

Và như vậy là ta đã có thể thành công tấn công DOM XSS vào nạn nhân qua việc thực hiện một lệnh in trang trên chính trang của nạn nhân. Đây là một cuộc tấn công vô cùng nguy hiểm vì mình có thể thao túng thực hiện các hành động khác như ghi cookie in nội dung trang hay thậm chí là thay nạn nhân thực hiện những hành dộng dẫn đến việc thay đổi thông tin cá nhân và chiếm đoạt tài khoản.
