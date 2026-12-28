# Cách viết prompt để làm website theo phong cách

Dành cho người dùng AI (Claude, ChatGPT, v0 và các công cụ tương tự) để dựng website theo một phong cách trong bộ này.

## Làm nhanh

1. Mở [index.html](index.html), chọn phong cách, bấm **Xem prompt** rồi **Chép prompt**. Hộp prompt có nút chuyển sang tiếng Anh và tiếng Hàn.
2. Thay phần trong ngoặc vuông bằng thông tin thật của bạn.
3. Dán vào AI. Nếu công cụ cho đính kèm tệp, gửi kèm tệp mẫu trong [web/](web/) để AI thấy đúng chất liệu.
4. Xem kết quả trên điện thoại, rồi dùng các [câu sửa](#câu-sửa-khi-kết-quả-chưa-đúng) bên dưới.

Các prompt này chưa được thử với AI nào, nên hãy xem kỹ kết quả.

## Vì sao chỉ ghi tên phong cách là chưa đủ

Viết "làm website phong cách Neo-brutalism" thì AI phải tự đoán gần hết. Prompt tốt trả lời sẵn sáu câu hỏi:

| Phần | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| Doanh nghiệp thật | Trang này cho ai, bán gì, khách làm được gì? | Tên, ngành, công cụ, sản phẩm và giá nguyên văn |
| Ý tưởng | Người xem nên nhớ điều gì? | "Tấm thiệp mời dạ tiệc năm 1925" |
| Số đo | Màu, phông, viền, bóng, bo góc cụ thể? | `box-shadow: 6px 6px 0 #0b0b0b` thay cho "bóng đậm" |
| Bố cục | Đầu trang có gì, các phần xếp thế nào? | "Mỗi phần là một dải màu khác nhau" |
| Điều cần tránh | Chi tiết nào làm hỏng phong cách? | "Không gradient, không bo góc" |
| Yêu cầu chung | Thế nào là xong? | Rộng 390px không cuộn ngang, chữ đủ dấu |

Phần hay bị bỏ quên nhất là **số đo** và **điều cần tránh**.

## Khung prompt

Ghép ba phần theo thứ tự: phần đầu, một khối phong cách, yêu cầu chung.

**Phần đầu**, thay chữ trong ngoặc vuông:

```text
Tạo một website cho [TÊN DOANH NGHIỆP], [làm gì, ở đâu, khách là ai].
Khách vào trang để: [việc chính, ví dụ: đặt lịch, xin báo giá, mua hàng].
Công cụ trên trang: [ví dụ: tính giá theo số lượng, chọn ngày còn chỗ].
Hình chính của trang: [vật hoặc cảnh đặc trưng của ngành, ví dụ: khung lụa, chiếc ghế bành].
Các phần cần có: [ví dụ: dịch vụ và giá, cách làm việc, câu hỏi hay gặp, chính sách, liên hệ].
Địa chỉ, giờ mở cửa, số điện thoại: [điền vào đây].
Sản phẩm hoặc dịch vụ và giá, dùng đúng nguyên văn:
[dán danh sách, ghi rõ thứ nào đang hết hoặc kín lịch]
Không tự thêm giá, đánh giá của khách, giải thưởng, chứng nhận hay số liệu nào khác. Thiếu gì thì bỏ trống và báo cho tôi.
```

**Khối phong cách:** chọn một khối ở [mục dưới](#các-khối-phong-cách).

**Yêu cầu chung**, giữ nguyên cho mọi phong cách:

```text
YÊU CẦU CHUNG
- Một file HTML duy nhất, CSS và JavaScript viết ngay trong file. Từ bên ngoài chỉ gọi Google Fonts.
- Làm cho điện thoại rộng 390px trước. Bản máy tính 1180px phải xếp lại bố cục để dùng hết bề ngang, không chỉ kéo giãn. Trang không cuộn ngang.
- Tiếng Việt đủ dấu: chỉ dùng phông có bộ chữ Việt, tiêu đề để line-height từ 1,1 trở lên để dấu không bị cắt.
- Chữ đạt tương phản ít nhất 4,5:1 với nền, chữ từ 24px trở lên ít nhất 3:1. Không đặt giá lên ảnh.
- Hình trang trí không nằm dưới hoặc đè lên chữ, ở cả hai cỡ màn hình.
- Thứ đang hết hàng hoặc kín lịch vẫn hiện và có nhãn chữ. Làm nhạt vừa phải để chữ vẫn đạt 4,5:1, và không cho chọn.
- Có thanh điều hướng dùng được trên điện thoại. Mỗi phần có hình thức hợp với nội dung của nó, không lặp một lưới thẻ cho cả trang.
- Biểu mẫu có nhãn, báo lỗi cạnh ô nhập và báo khi xong. Công cụ tính phải ra kết quả đúng.
- Mọi nút và ô chọn dùng được bằng bàn phím và có viền rõ khi đang chọn. Tắt chuyển động khi máy bật prefers-reduced-motion.
- Không có ảnh thì tự vẽ bằng SVG hoặc CSS theo đúng phong cách, vẽ đúng sản phẩm hoặc nghề của doanh nghiệp và nổi rõ trên nền. Không dùng emoji, không chừa ô ảnh trống, không dùng ảnh hay logo của người khác.
- Trước khi trả lời, rà lại trang ở 390px và 1180px (chụp màn hình nếu có công cụ) rồi sửa chữ đè nhau, dấu bị cắt, chữ khó đọc.
```

Riêng Hand-drawn, cho phép gọi thêm rough.js từ jsDelivr.

## Câu sửa khi kết quả chưa đúng

Sửa từng việc một, chỉ rõ chỗ sai và kết quả mong muốn.

| Bạn thấy | Gửi câu này |
|---|---|
| Trang giống mọi trang khác | "Phong cách chưa rõ. Đọc lại phần Khối và phần Tránh, rồi sửa từng khối cho khớp số đo. Liệt kê những chỗ đã sửa." |
| Dấu tiếng Việt bị cắt hoặc sai phông | "Dấu ở tiêu đề bị cắt. Tăng line-height của tiêu đề lên ít nhất 1,15 và kiểm tra các chữ Ấ, Ộ, Ỹ, ặ. Nếu phông thiếu dấu thì thay bằng phông có bộ chữ Việt." |
| Chữ khó đọc | "Đo tương phản của mọi dòng chữ với nền ngay sau nó. Chỗ nào dưới 4,5:1 thì đổi màu chữ hoặc nền, giữ nguyên bảng màu." |
| Hình trang trí đè lên chữ | "Ở bề rộng 390px và 1180px, dời mọi hình trang trí ra khỏi vùng có chữ. Nếu không đủ chỗ thì thu nhỏ hoặc bỏ hình." |
| Bản máy tính bị trống một nửa | "Ở 1180px, xếp lại bố cục thành nhiều cột để dùng hết bề ngang, giữ nguyên bản điện thoại." |
| Phần nào cũng là lưới ba thẻ | "Đổi hình thức từng phần cho hợp nội dung: giá là bảng, quy trình là các bước, lịch là lịch." |
| AI tự bịa giá, đánh giá hoặc số liệu | "So lại với thông tin tôi đưa. Xóa mọi thứ không có trong đó và báo chỗ còn thiếu." |
| Công cụ tính sai | "Thử công cụ với [đầu vào], kết quả đúng phải là [kết quả]. Sửa công thức rồi thử lại." |

## Các khối phong cách

### Dùng được cho nhiều ngành

**Neo-brutalism.** Mẫu tham khảo: [Mực Lì](web/neo-brutalism.html)

```text
PHONG CÁCH: Neo-brutalism
Ý tưởng: Trang thô, to tiếng và vui, như tờ rơi in hai màu dán ngoài cột điện. Khối nào ra khối đó.
Màu: #0b0b0b chữ, viền, bóng; #ffd028 nền trang; #ff5a3c nhấn; #8bd3ff khối phụ; #ff9edb khối phụ; #ffffff nền bảng giá. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Archivo từ Google Fonts. Tiêu đề 900, font-stretch 125%, line-height 1,12, giãn chữ -0,02em. Chữ thường 500, cỡ 16px.
Khối: Viền 3px đặc màu #0b0b0b quanh mọi khối, góc vuông tuyệt đối. Bóng box-shadow: 6px 6px 0 #0b0b0b, không làm mờ. Các ô nằm cạnh nhau dùng chung một đường viền.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang đặt tiêu đề thật to trên nền vàng, bên dưới là một dải tranh chạy hết bề ngang vẽ công đoạn làm nghề. Ngay sau đó là công cụ tính giá hai ô, bên chọn bên xem hình và tổng tiền. Mỗi phần tiếp theo là một dải màu khác nhau có viền đen: bảng hàng kẻ ô, tác phẩm trên nền đen, các bước xếp bậc thang, hỏi đáp và biểu mẫu.
Tránh: gradient, bóng nhoè, bo góc, chữ xám, màu pastel nhạt.
```

**Mid-century Modern.** Mẫu tham khảo: [Chân Vát](web/mid-century-modern.html)

```text
PHONG CÁCH: Mid-century Modern
Ý tưởng: Áp phích du lịch thập niên 1950: ấm, lạc quan, hình khối cắt bằng kéo.
Màu: #f4e8cf nền kem; #17555a mảng lớn; #a4cdbf mảng phụ; #e4a92f nhấn vàng; #b5401b nhấn cam; #46291d chữ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Calistoga, line-height 1,2. Chữ thường Be Vietnam Pro 400, cỡ 16px. Riêng tên thương hiệu dùng Playball, chữ viết tay nối nét.
Khối: Mảng màu phẳng hình quả thận, boomerang, giọt nước và ngôi sao nhiều cánh mảnh, vẽ bằng SVG. Phủ hạt mực in bằng feTurbulence ở độ mờ khoảng 0,2, chế độ multiply. Bo góc 3px, không bóng đổ.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là một căn phòng vẽ phẳng, chữ treo trên mảng tường trống, sản phẩm chính đứng trên mảng vàng hình quả thận. Hàng hoá bày trên cùng một đường sàn, vẽ cùng tỉ lệ. Công cụ cho khách đổi chất liệu, màu, kích thước và thấy hình đổi theo. Các phần sau xen nền kem với một mảng xanh, một mảng vàng, có một thẻ hình tủ chân vát.
Tránh: màu tươi chói, gradient, đường thẳng cứng, hình khối đối xứng hoàn hảo.
```

**Art Deco.** Mẫu tham khảo: [Dạ Yến](web/art-deco.html)

```text
PHONG CÁCH: Art Deco
Ý tưởng: Tấm thiệp mời dạ tiệc năm 1925, dập nhũ vàng trên giấy xanh đêm.
Màu: #0d1424 nền đêm; #152039 nền phụ; #d9b45b vàng kim; #f3e2b3 vàng nhạt; #efe6d2 chữ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Big Shoulders Inline 600, tên thương hiệu cỡ 92 đến 230px, tô bằng gradient kim loại từ #fbf0c4 qua #d9b45b tới #a97a2c. Chữ thường Josefin Sans 400, cỡ 18px. Tiêu đề căn giữa.
Khối: Cả trang nằm trong một khung viền kép 2px và 1px, bốn góc giật bậc, làm bằng border-image SVG. Đường kẻ 1px vàng giữa các phần. Không bo góc, không bóng đổ.
Bố cục gợi ý, đổi cho hợp ngành: Mọi thứ đối xứng qua một trục giữa: tên thật to, lời hứa, nút bấm, rồi một công trình vẽ nét vàng với tia xoè. Thanh mục chia hai cánh, tên ở giữa. Dịch vụ trình bày bằng bản vẽ nét, lịch trình chạy dọc trục giữa, các lần thanh toán vẽ thành toà nhà cao thấp. Công cụ đặt chỗ nằm trong khung đôi, có lịch với ngày kín.
Tránh: bố cục lệch, màu ngoài xanh đêm và vàng, vàng tươi như màu chanh, nhiều hơn một kiểu hoa văn trong cùng một màn hình.
```

**Claymorphism.** Mẫu tham khảo: [Đất Nặn](web/claymorphism.html)

```text
PHONG CÁCH: Claymorphism
Ý tưởng: Bộ đồ chơi đất nặn trên bàn: phồng, mềm, ánh sáng dịu từ góc trên trái.
Màu: #cfe6ff nền trời; #d9cdff tím nhạt; #ffb5d2 hồng; #ffcfa8 đào; #ffe28f bơ; #aeecd3 bạc hà; #3a1f5c chữ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Baloo 2 từ Google Fonts, tiêu đề 800, chữ thường 500, cỡ 18px. Chữ luôn màu #3a1f5c, không dùng đen.
Khối: Mỗi khối có ba bóng: bóng ngoài mềm cùng tông 0 18px 26px -12px, bóng trong sáng ở góc trên trái inset 7px 8px 14px rgba(255,255,255,.75), bóng trong tối ở góc dưới phải inset -8px -10px 18px lấy màu khối pha tím. Bo góc 34px, nút tròn hẳn 999px. Khi bấm, bóng trong đảo chiều.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang chia đôi, chữ to bên trái, cảnh đồ chơi đất nặn trong khối bo 46px bên phải. Ngay dưới là một khối lớn chứa công cụ hỏi vài điều rồi trả lời bằng hình và số tiền. Dịch vụ bày như đồ chơi trên một kệ dài, lịch vẽ thành con vật nhiều đốt, giá trình bày như một phiếu thu.
Tránh: viền đen, góc nhọn, bóng xám, màu bão hoà mạnh, lồng thẻ trong thẻ.
```

**Swiss Style.** Mẫu tham khảo: [Trục](web/swiss-style.html)

```text
PHONG CÁCH: Swiss Style
Ý tưởng: Áp phích Zürich thập niên 1950: khách quan, chính xác, chỉ có chữ và lưới.
Màu: #ffffff nền; #0c0c0c chữ, đường kẻ; #e2231a nhấn duy nhất. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Inter Tight từ Google Fonts. Ba cỡ: 15px cho chữ thường, 27px đậm 700 cho tiêu đề, và một con số khổng lồ 62vw trên điện thoại. Dòng cách nhau đúng 20px. Bật tabular-nums cho giá. Căn trái, không căn giữa.
Khối: Đường kẻ 1px giữa các dòng, 4px đầu mỗi phần. Không bo góc, không bóng, không thẻ, không nền màu. Màu đỏ #e2231a chỉ xuất hiện ở một hình tròn và khi rê chuột.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là một câu rất to căn trái, dưới là một bản vẽ kỹ thuật tràn ngang của đúng thứ ngành đó làm ra. Màu đỏ chỉ mang một nghĩa trên mọi hình. Các phần sau là bảng và biểu đồ thanh đứng thẳng cột: tên phần ở cột 1 đến 3, nội dung ở cột 4 đến 12. Công cụ nhận số đo của khách rồi vẽ lại hình và ra diện tích, giá, thời gian.
Tránh: căn giữa, biểu tượng trang trí, thẻ bo góc, màu thứ hai, cỡ chữ thứ tư.
```

### Hợp thương hiệu có chuyện để kể

**Minimalism.** Mẫu tham khảo: [Mộc Men](web/minimalism.html)

```text
PHONG CÁCH: Minimalism
Ý tưởng: Một căn phòng trống có đúng một món đồ. Khoảng trắng phải có nghĩa, không chỉ để thoáng.
Màu: #ffffff nền; #1b1b1b chữ; #6a6a6a chữ phụ; #3c6a4b nhấn lá trà. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Hanken Grotesk từ Google Fonts. Tiêu đề 300, từ 42 đến 84px, giãn chữ -0,02em. Chữ thường 400, 17px, dòng cao 1,6. Chữ phụ #6a6a6a.
Khối: Không thẻ, không bóng, không nền màu, gần như không đường kẻ. Nút là một viền 1px, bo 2px.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang chỉ có một món đồ trên nền trắng, câu tiêu đề và một nút nằm dưới chân nó. Sản phẩm xếp một hàng theo đúng tỉ lệ thật. Quy trình thể hiện bằng một đường nét có số đo. Kết trang là công cụ giữ chỗ: danh sách buổi, sơ đồ chỗ bằng hình tròn và tổng tiền cỡ lớn.
Tránh: biểu tượng, ảnh thứ hai cùng màn hình, màu nhấn thứ hai, chữ xám nhạt hơn #6a6a6a, câu chữ quảng cáo.
```

**Editorial.** Mẫu tham khảo: [Mùa Nổi](web/editorial.html)

```text
PHONG CÁCH: Editorial
Ý tưởng: Bài chính của một số tạp chí in: đọc câu chuyện trước, giá và đặt chỗ đến sau.
Màu: #faf6ec nền giấy; #1c1914 chữ; #1f5a49 nhấn xanh đồng; #f2b51d nhấn vàng hoa. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Playfair Display 900, từ 47 đến 104px, line-height 1,12. Chữ đọc Newsreader 400, 18px, dòng cao 1,6. Đoạn dẫn in nghiêng 22px. Chữ đầu đoạn cao ba dòng, lùi hẳn vào khối chữ.
Khối: Đường kẻ 1px, riêng đầu mỗi phần lớn kẻ 5px. Cột báo cách nhau bằng vạch dọc 1px #bdb5a3. Không bo góc, không bóng.
Bố cục gợi ý, đổi cho hợp ngành: Măng-sét tên thương hiệu, dưới là một tranh hoặc ảnh lớn tràn mép có tít nằm trên mảnh giấy cắt vào góc. Tiếp theo là sapo nghiêng, cột thông tin nhanh và bài dẫn chia cột có chữ đầu đoạn. Công cụ chọn theo mùa hoặc theo tháng, đổi cả hình lẫn danh sách còn chỗ. Giá, chính sách và lịch trình trình bày như bảng và cột báo có vạch dọc.
Tránh: chữ trắng đặt thẳng lên ảnh, căn giữa cả đoạn dài, thẻ bo góc, biểu tượng.
```

**Hand-drawn.** Mẫu tham khảo: [Vở Nháp](web/hand-drawn.html)

```text
PHONG CÁCH: Hand-drawn
Ý tưởng: Một trang vở ô ly viết bút mực tím, còn nguyên nét khoanh và chữa bằng bút đỏ.
Màu: #fffdf3 giấy; #4b2a8c mực tím; #c0242c bút đỏ; #ffe66b bút dạ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Mansalva, 43px. Chữ thường Shantell Sans 500, 17px. Mỗi dòng chữ cao đúng một ô vở 32px để chữ nằm trên dòng kẻ.
Khối: Nền giấy ô ly vẽ bằng linear-gradient: ô lớn 32px, dòng nhỏ 8px, một lề đỏ bên trái. Hình và khung vẽ bằng rough.js với roughness khoảng 1,5. Gạch chân và tô bút dạ bằng rough-notation.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là câu hứa ngắn có gạch chân bút đỏ, bên cạnh là một tờ giấy thật của ngành đó đã được ghi chú tay. Công cụ là một bài thử ngắn: chọn đáp án, bút đỏ chấm ngay cạnh câu, cuối cùng gợi ý lớp hoặc gói hợp. Lịch, giá và quy trình viết như trong vở: khung vẽ tay, phép tính đặt dòng, trục số.
Tránh: đường thẳng hoàn hảo, bóng đổ, màu bệt lớn, nhiều hơn hai kiểu chữ viết tay.
```

### Hợp ngách có cá tính riêng

**Paper Cut-out.** Mẫu tham khảo: [Cánh Giấy](web/paper-cut-out.html)

```text
PHONG CÁCH: Paper Cut-out
Ý tưởng: Bức tranh cắt giấy treo ngày lễ, nhìn rõ từng lớp giấy chồng lên nhau.
Màu: #b3202a đỏ chính; #7d1019 đỏ sẫm, chữ; #e5533d san hô; #f2b33d vàng; #f7a6a0 hồng; #fff1d6 giấy kem; #2f6b46 lá. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Phudu 800, từ 47 đến 76px, line-height 1,14. Chữ thường Be Vietnam Pro 500, 17px.
Khối: Mọi hình là SVG tô phẳng, mép hơi lệch như cắt bằng kéo. Mỗi lớp có hai bóng drop-shadow: một sát 0 1px 1px, một xa 0 7px 7px, cùng màu đỏ sẫm chứ không phải đen. Phủ thớ giấy bằng feTurbulence, chế độ multiply.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là một cảnh nhiều lớp giấy chạy hết bề ngang, có một đồ vật nói ngay ngành của bạn ở giữa, chữ nằm trên vùng giấy trơn. Mỗi phần là một tờ giấy khác màu, mép trên cắt sóng hai lớp đè lên phần trước. Danh sách lựa chọn làm thành thẻ treo dây, hướng dẫn làm thành tờ gấp. Cho khách tự ghép sản phẩm bằng các mảnh giấy, tổng tiền ghi trên phiếu.
Tránh: viền nét quanh hình, gradient, bóng đen, hình 3D, mép thẳng hoàn hảo.
```

**Bento Grid.** Mẫu tham khảo: [Trọ Gọn](web/bento-grid.html)

```text
PHONG CÁCH: Bento Grid
Ý tưởng: Chiếc hộp nhiều ngăn nhìn từ trên xuống: ngăn nào cũng vừa khít, mở ra là thấy hết.
Màu: #e9ecef nền; #ffffff ô; #16181d chữ; #0d6f43 xanh lá; #ff7a3c cam; #ffd75e bơ; #bfe0ff xanh trời. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Onest từ Google Fonts. Tiêu đề 800, giãn chữ -0,035em, từ 35 đến 62px. Chữ thường 500, 16px. Con số quan trọng cao gấp ba chữ thường.
Khối: Nền #e9ecef, ô trắng hoặc một màu phẳng, bo 24px, khe 12px ở mọi nơi. Không viền, không bóng.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là một khay chia ngăn, mỗi ngăn là một phần thật của sản phẩm và bấm được. Chỉ phần tính năng dùng lưới bento 12 cột, trong mỗi ô có giao diện con thay cho biểu tượng. Các phần còn lại đổi nhịp: dải trắng cho công cụ tính, băng tối cho bảng giá, bảng thật cho phần chuyển dữ liệu, băng xanh chữ hai cột cho cam kết.
Tránh: mọi ô cùng cỡ, khe không đều, nhồi hai ý vào một ô, biểu tượng nhỏ kèm ba dòng chữ lặp lại ở mọi ô.
```

**Bauhaus.** Mẫu tham khảo: [khối](web/bauhaus.html)

```text
PHONG CÁCH: Bauhaus
Ý tưởng: Tờ áp phích triển lãm năm 1923. Hình tròn, vuông, tam giác mỗi hình mang một nghĩa.
Màu: #efe9dc nền giấy; #111111 chữ, thanh; #d62828 đỏ; #f2b705 vàng; #1d4e9e xanh. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: League Spartan từ Google Fonts, toàn bộ chữ thường, không viết hoa. Tên thương hiệu 900, cao từ 124px trên điện thoại. Chữ thường 400, 19px.
Khối: Tròn, vuông, tam giác tô phẳng đỏ #d62828, vàng #f2b705, xanh #1d4e9e. Thanh đen 10px chia phần, đường 3px chia dòng. Không bo góc, không bóng, không gradient.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang đặt tên thương hiệu thật lớn cạnh bảng ô vuông ghép từ ba khối cơ bản. Mỗi khối ứng với một nhóm dịch vụ và được nhắc lại ở mọi danh sách. Các phần là mảng màu phẳng đỏ, vàng, xanh, đen ngăn bằng thanh đen 10px, danh mục trình bày thành hàng kẻ thay cho thẻ. Công cụ chính là một bảng ô bấm chọn, kết quả hiện ngay bên dưới.
Tránh: màu thứ tư, hình trang trí không có nghĩa, chữ có chân, chữ in hoa.
```

**Memphis.** Mẫu tham khảo: [Tùng Tùng](web/memphis.html)

```text
PHONG CÁCH: Memphis
Ý tưởng: Bữa tiệc sinh nhật năm 1985: nhiều màu, nhiều họa tiết, không thứ gì thẳng hàng quá lâu.
Màu: #ff7abb hồng; #17c3b2 xanh ngọc; #ffd23f vàng; #ff6b4a san hô; #c3a6ff tím nhạt; #111111 viền, chữ; #ffffff nền chữ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Dela Gothic One, từ 50 đến 96px. Chữ thường Lexend 500, 17px, số và giá 700.
Khối: Bốn họa tiết SVG lặp: nét giun, chấm bi, zíc zắc, đá mài. Viền đen 5px. Hình tròn, tam giác, lò xo nằm lệch góc. Chữ luôn đặt trên mảng màu trơn hoặc nền trắng.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang nền vàng trơn, một bên là lời hứa trên ô chữ trắng, một bên là cảnh vẽ nét đen dày đầy họa tiết. Mỗi phần một màu nền, giữa hai phần là dải họa tiết 38px. Công cụ nằm trong một tờ trắng lớn trên nền nét giun, có cảnh vẽ đổi theo lựa chọn và một thanh lịch trình chia theo đúng số phút.
Tránh: chữ đè lên họa tiết, màu pastel nhạt, căn giữa mọi thứ, quá bốn họa tiết.
```

**Terminal.** Mẫu tham khảo: [trực đêm](web/terminal.html)

```text
PHONG CÁCH: Terminal
Ý tưởng: Màn hình máy tính lúc hai giờ sáng: việc gì cũng làm được bằng một dòng lệnh.
Màu: #120a00 nền; #ffb000 chữ hổ phách; #ffd98a chữ sáng; #c78a12 chữ mờ. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: VT323 từ Google Fonts, một cỡ duy nhất 21px trên điện thoại, 24px trên máy tính, dòng cao 26px. Không in đậm, không in nghiêng, không đổi cỡ.
Khối: Nền #120a00, chữ #ffb000 có quầng sáng nhẹ text-shadow 0 0 7px. Phân cấp bằng #ffd98a cho chữ sáng, #c78a12 cho chữ mờ, và đảo màu cho dòng đang chọn. Vệt quét ngang bằng repeating-linear-gradient 3px. Logo vẽ bằng ký tự khối.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang chia hai: bên trái là tên thương hiệu ghép từ ô vuông, lời hứa đảo màu và nút chính; bên phải là vật tiêu biểu của nghề vẽ bằng ký tự, ruột là dòng lệnh thật có nút bấm tương đương. Các phần sau mỗi phần mượn một dạng tệp quen của máy tính: bản diff cho phạm vi việc, dòng thời gian cho quy trình, bảng căn cột cho cam kết, tệp cấu hình có chú thích cho chính sách. Công cụ tính giá vẽ lại hình bằng ký tự theo số khách chọn và in ra hoá đơn từng dòng.
Tránh: màu thứ hai, bo góc, ảnh, cỡ chữ khác, hiệu ứng gõ chữ làm người đọc phải chờ.
```

**Retro OS.** Mẫu tham khảo: [Cứu Máy](web/retro-os.html)

```text
PHONG CÁCH: Retro OS
Ý tưởng: Màn hình máy tính năm 1995. Mỗi phần của trang là một cửa sổ.
Màu: #008080 nền màn hình; #c0c0c0 cửa sổ; #000080 thanh tiêu đề; #1f74bd thanh tiêu đề, đuôi; #808080 cạnh tối; #ffffff cạnh sáng. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tahoma, dự phòng Verdana rồi Arimo từ Google Fonts. Cỡ 15px, đậm 700 cho thanh tiêu đề.
Khối: Cửa sổ #c0c0c0. Cạnh nổi bằng bốn lớp inset box-shadow: ngoài cùng trắng ở trên trái và đen ở dưới phải, lớp trong #dfdfdf và #808080. Cạnh chìm thì đảo lại. Thanh tiêu đề gradient ngang từ #000080 tới #1f74bd. Biểu tượng SVG kiểu điểm ảnh, tắt khử răng cưa.
Bố cục gợi ý, đổi cho hợp ngành: Cột biểu tượng bên trái đứng yên khi cuộn, thanh tác vụ dính đáy có nút Bắt đầu mở menu đủ các phần. Mỗi phần là một cửa sổ dùng đúng loại phần mềm hợp nội dung: trình hướng dẫn từng bước cho tư vấn, bảng tính có thẻ cho giá, sổ ghi chép cho chính sách, thư mới cho biểu mẫu liên hệ. Trên máy tính đặt cửa sổ lệch nhau và chồng mép chừng 24px; trên điện thoại xếp dọc theo thứ tự đọc.
Tránh: logo và biểu tượng thật của Microsoft, bo góc, bóng nhoè, phông hiện đại.
```

**Pixel Art.** Mẫu tham khảo: [Lên Cấp](web/pixel-art.html)

```text
PHONG CÁCH: Pixel Art
Ý tưởng: Màn mở đầu của một trò chơi 16-bit, trong đó nơi làm việc là bối cảnh và chọn dịch vụ giống như nhặt đồ.
Màu: #1a1026 nền đêm; #2d1b45 khung; #b8476b hồng; #e8664a lửa; #f79b3e cam; #ffd65c vàng, tiêu đề; #fff3c4 chữ; #8fe07a xanh, chọn. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề và giá Tiny5, chữ thường Handjet 500, 23px. Đây là hai trong số ít phông pixel có đủ dấu tiếng Việt, không thay bằng Press Start 2P.
Khối: Cạnh điểm ảnh 4px cho cả trang: viền, khoảng cách, hình đều là bội số của 4. Khung hội thoại làm bằng bốn box-shadow lệch 4px để góc bị khuyết đúng một điểm ảnh. Hình có image-rendering: pixelated và shape-rendering: crispEdges.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là cảnh nơi làm việc bằng điểm ảnh có một nhân vật đang làm đúng nghề, dưới là khung hội thoại với lời hứa và menu có con trỏ tam giác. Công cụ chính là bảng tạo nhân vật: chọn xong nhân vật đổi hình, ra kế hoạch và giá, lựa chọn chưa hợp thì khoá kèm lý do. Các phần khác mượn màn hình trò chơi: quầy bán đồ cho giá, chọn nhân vật cho đội ngũ, kho đồ cho thiết bị, bảng gỗ cho nội quy, đường đi màn chơi cho quy trình. Chen một phần nền kem sáng để trang dài bớt tối.
Tránh: trộn nhiều cỡ điểm ảnh, bo góc, gradient mượt, xoay hình, phông thiếu dấu.
```

**Vaporwave.** Mẫu tham khảo: [Sóng Đêm](web/vaporwave.html)

```text
PHONG CÁCH: Vaporwave
Ý tưởng: Cuộn băng hình năm 1988 tua lại: hoàng hôn neon trên một mặt lưới vô tận.
Màu: #1c0b3f nền đêm; #2a1157 chữ trên nền sáng; #ff71ce hồng; #01cdfe xanh; #05ffa1 bạc hà; #b967ff tím; #fffb96 vàng nhạt. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Exo 2 nghiêng 900, tô gradient ánh kim. Chữ thường Space Mono 400, 16px. Có thể điểm vài chữ Nhật bằng DotGothic16.
Khối: Trời gradient từ #1c0b3f tới hồng cam, mặt trời kẻ sọc bằng mask, khe càng xuống càng dày. Mặt lưới phối cảnh bằng CSS perspective. Khung thông tin là cửa sổ máy tính cũ viền 3px, bóng cứng màu #01cdfe.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang đặt vật tiêu biểu của tiệm thật lớn trước mặt trời kẻ sọc trên mặt lưới, tên thương hiệu mạ crôm bên trái, lời giới thiệu và nút nằm trong một cửa sổ sáng. Kho hàng để trần trên nền tối, mỗi món một bìa vẽ riêng, có bộ lọc và món đã bán; giỏ, đặt chỗ, biểu mẫu nằm trong cửa sổ sáng để dễ đọc. Xen một phần nền sáng cho bảng giải thích, một phần nằm trong vật quen của nghề như cuộn băng.
Tránh: chữ neon trên nền neon, đặt giá lên cảnh nền, hiệu ứng nhấp nháy mạnh, chữ Nhật thay cho nội dung cần đọc.
```

### Cần làm hình riêng

**Glassmorphism.** Mẫu tham khảo: [Nắng Muộn](web/glassmorphism.html)

```text
PHONG CÁCH: Glassmorphism
Ý tưởng: Nhìn hoàng hôn qua những tấm kính mờ. Kính chỉ đẹp khi phía sau có màu để làm mờ.
Màu: #f8946c trời dưới; #e2497f hồng; #9c2cae tím; #411289 tím đêm; #4a1597 chữ trên nút trắng; #ffffff chữ, viền kính. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Manrope từ Google Fonts. Tiêu đề 800, giãn chữ -0,03em, từ 34 đến 58px. Chữ thường 500, 17px. Chữ trắng.
Khối: Tấm kính gồm backdrop-filter: blur(22px) saturate(165%), một lớp phủ tối rgba(52,8,92,.54) để chữ trắng đạt 4,5:1, viền 1px rgba(255,255,255,.42), vệt sáng ở góc trên trái, bo 28px. Phía sau luôn có gradient mạnh và vài quả cầu màu.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang là một cảnh nhiều màu tràn ngang, vật chính của ngành đứng bên phải, một tấm kính lớn bên trái chứa lời hứa, giá từ và nút chính. Ngay dưới là công cụ chọn ngày giờ trong một tấm kính, kết quả và sơ đồ chỗ ở nửa phải. Các phần sau xen kẽ tấm kính lớn (lịch trình, gói, chính sách) với đoạn chữ trần trên nền tím đậm, sau mỗi tấm kính có một hai quả cầu màu. Đổi lựa chọn chính thì màu cảnh đầu trang đổi theo.
Tránh: kính trên nền trơn, chữ trắng khi kính chưa đủ tối, giá đặt trên ảnh, lồng kính trong kính.
```

**Neumorphism.** Mẫu tham khảo: [Dịu](web/neumorphism.html)

```text
PHONG CÁCH: Neumorphism
Ý tưởng: Bộ loa bằng nhựa mờ một màu: chỉ có ánh sáng cho biết đâu là nút.
Màu: #e6eaf0 nền và mọi khối; #3a4353 chữ; #5a6476 chữ phụ; #276b55 nhấn; #bcc4d1 bóng tối; #ffffff bóng sáng. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Quicksand từ Google Fonts, tiêu đề 700, chữ thường 500, 17px. Chữ #3a4353, chữ phụ #5a6476.
Khối: Nền và mọi khối cùng màu #e6eaf0. Nổi: box-shadow: -7px -7px 15px #fff, 7px 7px 15px #bcc4d1. Chìm: cùng hai bóng đó nhưng inset. Bo góc 20 đến 28px. Nút quan trọng tô hẳn màu #276b55.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang chữ lớn bên trái, bên phải là một đĩa tròn nổi lớn có rãnh lõm, vật tượng trưng của ngành nằm giữa. Phần đặt lịch chia hai cột: các ô chọn nổi bên trái, phiếu tóm tắt nổi bên phải đi theo khi cuộn. Quy trình là một rãnh lõm có các hạt nổi, bảng giá nằm trong một khay lõm, một lời cam kết quan trọng thành nút tròn lớn bấm thử được.
Tránh: màu nền thứ hai, viền đen, chữ xám nhạt, nút chỉ phân biệt bằng bóng.
```

**Isometric.** Mẫu tham khảo: [Kho Xóm](web/isometric.html)

```text
PHONG CÁCH: Isometric
Ý tưởng: Nơi kinh doanh thu nhỏ như mô hình đồ chơi, nhìn vào là thấy bên trong có gì.
Màu: #c5e8de nền; #2a2350 chữ; #e2553d đỏ; #ffcf5c vàng, chọn; #d9483b khối đỏ; #3f7fd6 khối xanh dương; #3a9d6c khối xanh lá. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Lexend từ Google Fonts, tiêu đề 800, chữ thường 400, 17px. Chữ trên biển hiệu nghiêng theo mặt khối bằng transform: matrix(.866,.5,0,1,0,0).
Khối: Toàn bộ cảnh là SVG theo phép chiếu x = (a - b) × 0,866 và y = (a + b) × 0,5 - cao. Mỗi khối ba mặt: mặt trên pha 34% trắng, mặt trái giữ nguyên màu, mặt phải pha 24% màu chữ. Không gradient, không viền. Thẻ và nút cũng có hai mặt bên nghiêng 30 độ.
Bố cục gợi ý, đổi cho hợp ngành: Đầu trang chữ bên trái, bên phải là một tòa nhà hoặc khu làm việc isometric mở nóc cho thấy bên trong, mọi hình sinh từ một hàm vẽ khối dùng chung. Công cụ chính gồm danh sách món có nút cộng trừ và một khối tối bên cạnh vẽ lại kết quả ngay khi bấm. Bảng giá vẽ các cỡ cùng một tỉ lệ có người đứng cạnh, quy trình xếp thành bậc thang, giữa trang có một dải nền tối cho giờ mở cửa.
Tránh: phối cảnh có điểm tụ, trộn nhiều góc nhìn, bóng nhoè, ảnh chụp.
```

**Skeuomorphism.** Mẫu tham khảo: [Chỉ Sáp](web/skeuomorphism.html)

```text
PHONG CÁCH: Skeuomorphism
Ý tưởng: Nhìn thẳng xuống mặt bàn làm việc: đồ nghề thật nằm quanh tờ phiếu đặt hàng.
Màu: #4b2813 gỗ; #5b211a da; #f3e7ca giấy; #2b1a0e chữ trên giấy; #a5231a nút đỏ; #1d3f94 mực bút bi; #f8ecd0 chữ trên da. Ngoài bảng này chỉ dùng sắc đậm nhạt của chính các màu đó.
Chữ: Tiêu đề Bevan, tô gradient nhũ vàng như dập trên da. Chữ thường Rokkitt 500, 19px. Giá viết tay bằng Mansalva màu #1d3f94.
Khối: Mọi vật nhận ánh sáng từ góc trên trái: cạnh trên sáng 1px, cạnh dưới tối, bóng đổ xuống phải. Vân gỗ, da, giấy là ảnh lặp liền mép. Đường chỉ khâu bằng viền đứt 2px. Kim loại xước bằng repeating-linear-gradient, núm xoay bằng conic-gradient, ốc vít ở bốn góc.
Bố cục gợi ý, đổi cho hợp ngành: Cả trang là mặt bàn làm việc nhìn từ trên xuống, thanh điều hướng là một dụng cụ thật của nghề. Đầu trang gồm một tấm vật liệu ghi lời hứa và cụm đồ nghề bên cạnh. Công cụ đặt làm chia đôi: khay trưng món đồ đổi theo lựa chọn bên trái, phiếu giấy viết tay có dấu mộc ngày xong bên phải. Mỗi phần sau là một đồ vật khác: ngăn kéo hàng mẫu, sổ tay, phiếu bảo hành, tấm thép khắc giá, biển đồng địa chỉ.
Tránh: màu phẳng, biểu tượng nét mảnh, nhiều hướng sáng khác nhau, chữ đặt thẳng lên vân gỗ.
```
