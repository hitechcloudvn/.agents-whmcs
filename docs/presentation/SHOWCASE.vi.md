<p align="center"><img src="images/banner-vi.png" alt="WHMCS DevKit Agent"></p>

# Showcase: WHMCS DevKit Agent

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Tài liệu và mẫu Markdown giúp agent AI viết module WHMCS.

Tải về: [PowerPoint](agents-whmcs-vi.pptx) · [PDF](agents-whmcs-vi.pdf)

## Agent hay sai ở đâu khi không có tài liệu

| Trước đây | Với dự án này |
| --- | --- |
| Mỗi loại module trả kết quả theo một dạng khác nhau | Một bảng ghi rõ module server, registrar, addon trả về gì |
| Form quản trị viết thiếu kiểm tra CSRF | CLAUDE.md bắt buộc check_token ở mọi POST |
| Bảng của addon trùng với bảng của WHMCS | Mọi bảng addon đều có tiền tố mod_ |

## Các chủ đề có trong kho

<img src="images/features-vi.png" alt="Module cấp phát; Cổng thanh toán; Nhà đăng ký tên miền; Module addon; Kênh thông báo; Quy tắc bảo mật">

## Agent dùng kho này thế nào

<img src="images/flow-vi.png" alt="Chọn loại → Đọc quy tắc → Mở DevKit → Theo quy trình → Viết và kiểm thử">

## Trong repo có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| CLAUDE.md | Quy tắc kỹ thuật agent phải đọc trước khi viết mã |
| devkits/ | 376 thư mục chủ đề với mẫu module và ví dụ cấu hình |
| skills/ | 528 tài liệu hướng dẫn phát triển |
| workflows/ | 952 quy trình từng bước |
| docs/ | 556 trang tra cứu |
| LICENSE.md, COMMERCIAL-LICENSE.md | Điều khoản sử dụng; dùng thương mại cần văn bản cho phép |

## Bắt đầu trong vài phút

1. Clone repo cạnh mã module của bạn
2. Cho agent đọc CLAUDE.md
3. Yêu cầu một loại module cụ thể, ví dụ cổng thanh toán
4. Rà soát mã và thử trên WHMCS phát triển

```bash
git clone https://github.com/hitechcloudvn/.agents-whmcs.git
cd .agents-whmcs

less CLAUDE.md
less devkits/gateway-module/DEVKIT.md
less workflows/payment-gateway-module.md

# find everything about one topic
ls devkits skills workflows docs | grep vnpay
```

## Điều cần biết

- **Giấy phép phi thương mại.** Làm dịch vụ có thu tiền, bán lại hay SaaS đều cần văn bản cho phép
- **Chỉ có Markdown.** Mẫu là khối mã để chép ra; không có module nào cài được ngay
- **Phải tự kiểm thử.** Repo chưa có kiểm thử tự động nào chạy các mẫu trên WHMCS

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](agents-whmcs-vi.pdf)
