# Mạch đo dòng, áp

## A. Tìm hiểu chung
### 1. Yêu cầu

- Tạo ra một thiết bị có tác dụng đo dòng, đo áp, dung lượng tích luỹ (đã nạp được bao nhiêu) và hiển thị qua wifi

### 2. Nội dung đã tìm hiểu được
- Cách đo dòng
- Cách đo áp
- Chuyển ADC thành áp

## B. Tìm hiểu chi tiết
### 1. Tổng quát linh kiện sử dụng
- Nguồn, R_shunt, IC INA226, MCU ESP32 có wifi 


![alt text](image-1.png)

pin diagram của IC INA226


### 2. Đo điện áp đầu vào VCC
- Sử dụng cầu phân áp để lấy đầu vào cho bộ ADC của MCU, từ đó tính ra VCC bằng công thức V_ADC = Vcc * (R2)/(R1+R2)

![alt text](image.png)

- Nếu sử dụng IC INA226 thì chỉ cần kết nối trực tiếp Vcc với Vbus của IC INA226


### 3. Đo dòng điện 

- Dòng điện được đo bằng cách sử dụng một điện trở có giá trị nhỏ mắc trên đường dương của nguồn kí hiện là R_sh, sử dụng IC INA226 để đo điện áp chênh lệch trước và sau điện trở, từ đó lấy được sụt áp V_sh, xử dụng định luật ohm để tính ra I = V_sh/R_sh


![alt text](image-2.png)



### 4. Dung tích đã nạp 

- Sau khi có được dòng điện I, dung tích đã nạp được kể từ lúc kết nối thiết bị được tính bằng công thức: mAh_mới = mAh_cũ + (I * t/(60*60))
- Giải thích: xem đã nạp được nhiêu bằng cách lấy dòng qua dây / 1sec nhân với thời gian lấy mẫu, vì đơn vị là mAh nên sẽ chia cho số giây trong 1 giờ là 60*60