### Kịch bản client-server trước lúc bắt đầu chơi
STT|Client 1-4|Server|
|:----:|:-------------|:-----------|
-1||Server lắng nghe kết nối từ client|
-2|Client kết nối đến server||
-3||Server chờ các client đều đồng thuận để bắt đầu chơi|
-4|Client đồng thuận (gửi "ACCEPT\r\n")||
-5||"Server gửi tin nhắn bắt đầu chơi cho các client, kèm 13 quân bài" ("START <value1> <category1>... <value13> <category13>"|
0|Client nhận tín hiệu||
1|Chọn 3/13 quân bài gửi đến server "<value1> <category1>...<value3> <catecory3>"||
2||Server nhận 3 quân bài và phân phối lại cho client|
3|Client nhận 3 quân bài||
3.5|Client chờ cho đến khi nhận quyền đánh||
4||Chọn Client để trao quyền đánh|
5||Gửi client quyền đánh "GO"|
6|"Client nhận quyền đánh CHỌN 1 quân gửi đến Server" ("value1 category1")||
||Server nhận bài|
||Gửi bài đến 4 Client|
7||"Chọn client trao quyền đánh| quay lại bước [5] cho tới khi đủ 4 quân tới "ENDROUND" [8] và hết bài thì tới [10] "ENDMATCH"|
8|"Client nhận nước đi của đối thủ từ Server -> Quay lại bước 3.5 cho tới khi nhận được người thắng round thì tới 9 nếu nhận được người thắng game thì 10"|"Xác định người chơi ăn tính điểm và gửi về cho 4 Client"|
9|Quay về 0|Quay lại bước 5|
10|Nhận thông tin xếp hạng hiển thị|"Nếu tìm thấy player trên 100 điểm thì tới 11, không thì tạo round mới, Quay lại bước -5"|
11||Gửi 4 client thông tin xếp hạng "ENDGAME <playerhighestscore> <score> ... <playerlowestscore> <Score>|
