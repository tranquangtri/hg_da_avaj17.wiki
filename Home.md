### Hướng dẫn biên dịch và cài đặt
Môi trường: JDK 1.8
### Kịch bản client-server
| STT  | Client 1-4    | Server      |
|:----:|:-------------|:-----------|
| 1    || Server lắng nghe kết nối từ client|
| 2    | Client kết nối đến server vào một group A ||
| 3    || Server đưa client vào group A nếu group A còn đủ chỗ|
| 4    || Server chờ các client trong group A đều đồng thuận để bắt đầu chơi|
| 4    | Client đồng thuận ||
| 5    ||Server gửi tin nhắn bắt đầu chơi cho các client, sỗ slot dư sẽ trở thành NPC do server vận hành|
| 6    ||Server gửi số là bài ngẫu nhiên cho client, quy định client nào bắt đầu trước, client 1|
| 6    | Client 1 chọn quân bài và gửi ||
| 7    || Server nhận quân bài do Client 1 chọn và gửi các client còn lại, quy định client tiếp theo |
### 