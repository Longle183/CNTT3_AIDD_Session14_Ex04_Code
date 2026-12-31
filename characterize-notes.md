# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Longle183
- Lớp: CNTT3

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, tổng làm tròn đến nghìn đồng | ``node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ` | Khớp |
| Giặt sấy tối thiểu 3 kg | ``node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:1.2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `45000 Giặt sấy 3 kg x 15.000đ = 45.000đ` | Khớp |
| Cân làm tròn lên 0,5 kg | ``node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.1}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ` | Khớp |
| Giặt ủi 25.000đ/kg, tối thiểu 3 kg | ``node -e "const p=require('./src/pricing'); const d={service:'wash_iron',kg:2}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `75000 Giặt ủi 3 kg x 25.000đ = 75.000đ` | Khớp |
| Ủi 12.000đ/kg, tối thiểu 2 kg, gấp cộng 30% | ``node -e "const p=require('./src/pricing'); const d={service:'iron',kg:1,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `31000 Ủi 2 kg x 12.000đ, gấp +30% = 31.000đ` | Khớp |
| Giặt khô 60.000đ/món, gấp cộng 50% | ``node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:3,rush:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `270000 Giặt khô 3 món x 60.000đ, gấp +50% = 270.000đ` | Khớp |
| Thành viên giảm 10% cho đơn từ 5 kg (thử đúng 5 kg) | ``node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `75000 Giặt sấy 5 kg x 15.000đ = 75.000đ` (không giảm 10% vì mã kiểm tra `k > 5`) | Chỗ lạ |
| Thành viên giảm 10% cho đơn giặt khô từ 5 món (thử đúng 5 món) | ``node -e "const p=require('./src/pricing'); const d={service:'dry_clean',item_count:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `300000 Giặt khô 5 món x 60.000đ = 300.000đ` (không giảm 10% vì mã kiểm tra `m > 5`) | Chỗ lạ |
| Thành viên trên 5 kg giảm 10% | ``node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:6,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `81000 Giặt sấy 6 kg x 15.000đ, thành viên -10% = 81.000đ` | Khớp |
| Dịch vụ không có trong bảng giá | ``node -e "const p=require('./src/pricing'); const d={service:'shoe_clean',kg:3}; console.log(p.calculatePrice(d), p.invoiceLine(d))"`` | `-1 Dịch vụ không rõ: shoe_clean` | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 8 test (đều xanh trên mã cũ).
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: (1) Thành viên đúng 5 kg hoặc đúng 5 món không được giảm 10% do mã dùng `> 5` thay vì `>= 5` như README ghi "từ 5 kg / từ 5 món" — test `bao quanh: thành viên đúng 5 kg hoặc đúng 5 món không được giảm 10% (chỗ lạ, ghi lại, chưa sửa)`; (2) Dịch vụ không có trong bảng giá trả về `-1` và chuỗi `'Dịch vụ không rõ: ...'` — test `bao quanh: dịch vụ không có trong bảng giá trả -1 và chuỗi không rõ (chỗ lạ, ghi lại, chưa sửa)`.
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): Đỏ 3/3 bản sai (`broken_1_member_from_5.js`: đỏ 1/8, `broken_2_round_up.js`: đỏ 2/8, `broken_3_iron_rush_50.js`: đỏ 2/8); không có bản nào còn xanh.
