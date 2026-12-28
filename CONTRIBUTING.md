# Đóng góp

Cảm ơn bạn muốn góp sức. Sửa lỗi, cải thiện mẫu cũ hay thêm phong cách mới đều được. *English is welcome in issues and pull requests.*

## Báo lỗi

Mở issue và ghi: mẫu nào, trình duyệt và bề rộng màn hình, bạn làm gì, thấy gì. Kèm ảnh chụp màn hình nếu là lỗi hiển thị. Lỗi trên Safari, Firefox và điện thoại thật đặc biệt có ích, vì các mẫu mới chỉ được kiểm tra trên Chrome.

## Sửa một mẫu

Mỗi mẫu là một tệp trong [web/](web/). Sửa thẳng tệp đó, mở bằng trình duyệt để xem, rồi gửi pull request. Bản tiếng Anh và tiếng Hàn là hai tệp riêng cùng tên trong [web/en/](web/en/) và [web/ko/](web/ko/); sửa lỗi hiển thị, giá hay cách tính thì sửa cả ba. Mỗi pull request nên chỉ làm một việc.

## Thêm phong cách mới

Nên mở issue trước để thống nhất phong cách và ngành. Sau đó:

1. Tạo `web/<ten-phong-cach>.html`.
2. Thêm vào [index.html](index.html): ô ở đầu trang, mục trong danh sách `#muc`, phần `<section class="mau">`, và khối phong cách trong `<script id="prompt">`. Cách nhanh nhất là chép của một mẫu có sẵn rồi sửa.
3. Thêm bản dịch vào [ngon-ngu/en.js](ngon-ngu/en.js) và [ngon-ngu/ko.js](ngon-ngu/ko.js), nếu bạn viết được. Kèm theo là `web/en/<ten-phong-cach>.html` và `web/ko/<ten-phong-cach>.html`. Mẫu không có mục trong hai tệp dịch thì trang tự hiện bản tiếng Việt; đã có mục thì phải có đủ tệp mẫu.
4. Thêm vào [README.md](README.md), [PHONG-CACH.md](PHONG-CACH.md) và [PROMPTS.md](PROMPTS.md).

### Bản dịch của trang index

Tiếng Việt nằm trong `index.html`, bản dịch nằm trong `ngon-ngu/`. Sửa chữ tiếng Việt thì sửa luôn hai bản dịch. Mỗi mẫu có các trường:

| Trường | Nội dung |
|---|---|
| `n`, `cu`, `mo` | Ngành, công cụ trên trang, mô tả phong cách |
| `li`, `m` | Các dấu hiệu nhận biết; tên từng màu, đúng thứ tự trong `index.html` |
| `hop`, `luu`, `co` | Hợp với, cần lưu ý, trang có |
| `y`, `chu`, `k`, `bo`, `t` | Các dòng của prompt: ý tưởng, chữ, khối, bố cục, tránh |
| `han` | Chỉ ở bản tiếng Hàn: phông có chữ Hàn để ghép cùng |

### Quy ước cho một mẫu

- **Một tệp HTML**, CSS và JavaScript viết trong tệp, không cần build. Bên ngoài chỉ gọi Google Fonts; cần thư viện khác thì nêu lý do trong pull request.
- **Là website thật của một ngành cụ thể:** có điều hướng, giá, thông tin liên hệ, và ít nhất một công cụ có ích cho khách. Đừng dùng lại bố cục của mẫu khác.
- **Đúng phong cách:** nhận ra được ngay, có bảng màu và phông rõ ràng.
- **Hai bề rộng 390px và 1180px** đều đẹp, không cuộn ngang. Không đặt chiều cao khối theo `vh`, vì mẫu còn được xem trong khung của trang index.
- **Dễ dùng:** tương phản chữ từ 4,5:1 (chữ từ 24px là 3:1), dùng được bằng bàn phím, viền chọn rõ, tôn trọng `prefers-reduced-motion`.
- **Chữ hiện đủ.** Tiếng Việt: kiểm tra phông với các chữ như Ấ, Ộ, Ỹ, ặ. Tiếng Hàn: ghép thêm một phông có chữ Hàn, vì phần lớn phông Latin không có.
- **Có favicon** nhúng thẳng trong tệp dưới dạng `data:image/svg+xml`, để chép riêng một mẫu vẫn dùng được.
- **Báo chiều cao cho trang index:** giữ dòng này ngay trước `</script>` cuối, thay tên mẫu:

  ```js
  if (parent !== window) new ResizeObserver(() => parent.postMessage({ mau: 'web-<ten-phong-cach>', cao: document.body.offsetHeight }, '*')).observe(document.body);
  ```

### Nội dung

- Thương hiệu, địa chỉ, số điện thoại phải là hư cấu. Số điện thoại dùng dạng `090 000 00 xx`.
- Không bịa đánh giá của khách, giải thưởng hay chứng nhận.
- Chỉ dùng hình bạn tự làm hoặc có quyền chia sẻ theo giấy phép MIT. Không dùng logo, ảnh hay bản sao giao diện của thương hiệu thật.

## Trước khi gửi

- [ ] Đã xem ở 390px và 1180px, cả khi mở riêng lẫn trong index.html
- [ ] Console không có lỗi
- [ ] Đã bấm thử mọi mục điều hướng, công cụ và biểu mẫu
- [ ] Đã ghi nguồn của hình mới, nếu có

Khi gửi đóng góp, bạn đồng ý phát hành phần đó theo [giấy phép MIT](LICENSE).
