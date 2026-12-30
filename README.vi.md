<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="WHMCS DevKit Agent: Tài liệu và mẫu Markdown giúp agent AI viết module WHMCS"></p>

# WHMCS DevKit Agent

[English](README.md) · **Tiếng Việt**

Kho kiến thức để viết module WHMCS cùng agent lập trình AI. `CLAUDE.md` đặt quy tắc và chữ ký hàm; DevKit, skill, quy trình và trang tra cứu nói về module cấp phát, cổng thanh toán, nhà đăng ký tên miền, addon và kênh thông báo. Đây là dự án độc lập, không liên kết với WHMCS, dùng giấy phép phi thương mại.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/agents-whmcs-vi.pptx), [PDF](docs/presentation/agents-whmcs-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Các chủ đề có trong kho: Module cấp phát; Cổng thanh toán; Nhà đăng ký tên miền; Module addon; Kênh thông báo; Quy tắc bảo mật"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Chọn loại → Đọc quy tắc → Mở DevKit → Theo quy trình → Viết và kiểm thử"></p>

## Bắt đầu từ loại module

| Module | DevKit | Quy trình | Skill |
|---|---|---|---|
| Cấp phát máy chủ, VPS, cloud | [`provisioning-module`](devkits/provisioning-module/DEVKIT.md) | [`server-provisioning-module.md`](workflows/server-provisioning-module.md) | [`whmcs-server-builder`](skills/whmcs-server-builder) |
| Cổng thanh toán | [`gateway-module`](devkits/gateway-module/DEVKIT.md) | [`payment-gateway-module.md`](workflows/payment-gateway-module.md) | [`whmcs-gateway-builder`](skills/whmcs-gateway-builder) |
| Nhà đăng ký tên miền | [`registrar-module`](devkits/registrar-module/DEVKIT.md) | [`registrar-module.md`](workflows/registrar-module.md) | [`whmcs-registrar-builder`](skills/whmcs-registrar-builder) |
| Addon cho trang quản trị và trang khách | [`addon-module`](devkits/addon-module/DEVKIT.md) | [`addon-module.md`](workflows/addon-module.md) | [`whmcs-addon-builder`](skills/whmcs-addon-builder) |
| Kênh thông báo | [`notification-module`](devkits/notification-module/DEVKIT.md) | [`notification-provider.md`](workflows/notification-provider.md) | [`whmcs-notification-builder`](skills/whmcs-notification-builder) |

Đọc [CLAUDE.md](CLAUDE.md) trước: tệp này có chữ ký hàm, giá trị trả về, quy tắc bảo mật và mẫu truy vấn cơ sở
dữ liệu dùng chung cho mọi loại module. Sau đó mở DevKit, quy trình và skill ở dòng tương ứng.

## Trong repo có gì

Tất cả là Markdown. Mã PHP, Smarty và SQL nằm trong khối mã để chép ra, không có sẵn tệp `.php`.

| Thư mục | Nội dung |
|---|---|
| [`devkits/`](devkits) | 376 thư mục chủ đề, gồm mẫu module và ví dụ cấu hình |
| [`skills/`](skills) | 528 tài liệu hướng dẫn: 474 thư mục skill và 54 tệp đơn |
| [`workflows/`](workflows) | 952 quy trình từng bước |
| [`docs/`](docs) | 556 trang tra cứu, trong đó có hook, hàm và bảng dữ liệu |

Các chủ đề sát với Việt Nam: [`whmcs-vnpay-gateway`](devkits/whmcs-vnpay-gateway),
[`whmcs-momo-gateway`](devkits/whmcs-momo-gateway),
[`whmcs-vietnamese-payment-builder`](skills/whmcs-vietnamese-payment-builder) và
[`whmcs-einvoice-integration`](skills/whmcs-einvoice-integration).

## Giá trị trả về cần nhớ

| Loại module | Thành công | Lỗi |
|---|---|---|
| Server | `'success'` | chuỗi mô tả lỗi |
| Registrar | `['success' => true]` | `['error' => 'nội dung lỗi']` |
| Addon | `['status' => 'success']` | `['status' => 'error']` |
| Notification | không trả về gì | ném `Exception` |

## Câu lệnh dùng với agent

`Tạo module WHMCS`, `Bổ sung chức năng`, `Module mới`, `Debug module`, `Validate module`.

## Quy tắc cho agent

1. Chỉ tham chiếu tệp trong repo này, không nhắc tới thư mục bên ngoài.
2. Đọc `CLAUDE.md` trước khi viết mã.
3. Làm việc dựa trên skill, quy trình, tài liệu và DevKit.
4. Module server trả chuỗi lỗi, registrar trả mảng, kênh thông báo ném exception.

## Giấy phép

Giấy phép **phi thương mại** có điều kiện. Không được dùng cho mục đích thương mại, bán lại, làm SaaS hoặc
dịch vụ, phân phối lại, cấp phép lại, đưa lên marketplace hay khai thác kinh doanh khi chưa có văn bản cho phép.
Xem [LICENSE.md](LICENSE.md), [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md), [NOTICE](NOTICE),
[SUPPORT.md](SUPPORT.md) và [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

**Nhãn hiệu.** WHMCS cùng các tên, nhãn hiệu, logo liên quan thuộc về chủ sở hữu tương ứng, gồm WHMCS Limited
hoặc bên có quyền. Dự án này độc lập, không liên kết, không được WHMCS xác nhận, tài trợ hay chứng nhận, và
không có quan hệ chính thức với WHMCS trừ khi có thoả thuận riêng bằng văn bản. Nhãn hiệu của bên thứ ba thuộc
về chủ sở hữu của nhãn hiệu đó.

## Chủ sở hữu

| | |
|---|---|
| Pháp nhân | CÔNG TY CỔ PHẦN GIẢI PHÁP CÔNG NGHỆ VÀ PHẦN MỀM PHỔ TUỆ |
| Tên tiếng Anh | Pho Tue SoftWare And Technology Solutions Joint Stock Company |
| Mã số thuế | 0318222903 |
| Số D-U-N-S | 557339920 |
| Địa chỉ | 128 Đường Bình Mỹ, Xã Bình Mỹ, Thành phố Hồ Chí Minh |

## Tài liệu dự án

[Giấy phép](LICENSE.md) · [Giấy phép thương mại](COMMERCIAL-LICENSE.md) · [Thông báo pháp lý](NOTICE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
