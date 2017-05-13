### Hướng dẫn biên dịch và cài đặt
Môi trường: JDK 1.8
### Kịch bản client-server trước lúc bắt đầu chơi
| STT  | Client 1-4    | Server      |
|:----:|:-------------|:-----------|
| 1    || Server lắng nghe kết nối từ client|
| 2    | Client kết nối đến server vào một group A ||
| 3    || Server đưa client vào group A nếu group A còn đủ chỗ|
| 4    || Server chờ các client trong group A đều đồng thuận để bắt đầu chơi|
| 4    | Client đồng thuận ||
| 5    ||Server gửi tin nhắn bắt đầu chơi cho các client, sỗ slot dư sẽ trở thành NPC do server vận hành|

### 