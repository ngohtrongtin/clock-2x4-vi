# Đồng hồ Kronos 2×4 — bản Việt hoá

Mặt đồng hồ (watchface) dạng *awesome* cho điện thoại/đồng hồ Android, dựa trên thiết kế
**Kronos** của MonetCarlos, được Việt hoá.

## Nội dung

| Tệp | Mô tả |
| --- | --- |
| `manifest.xml` | Manifest mặt đồng hồ, đã dịch chú thích và thêm nhánh hiển thị tiếng Việt |
| `strings.xml` | Chuỗi tiếng Việt: `Đồng hồ`, `Lịch`, `Âm lịch`, `Nhuận`, thứ `T2…CN`, tháng `Th1…Th12` |

## Cài đặt

1. Đặt hai tệp `manifest.xml` và `strings.xml` vào cùng thư mục gói mặt đồng hồ.
2. Đặt ngôn ngữ hệ thống là **Tiếng Việt** để nhánh `vi` được kích hoạt
   (khóa `v02d86061e404205e46848f3d` = `vi` trong `strings.xml`).

## Hiển thị

- Thường: `Th12 | Âm lịch 15/5`
- Tháng nhuận: `Th12 | Âm lịch 15/5 nhuận`

Nhãn thứ dùng dạng ngắn `T2 … T7, CN`, tháng dùng `Th1 … Th12` để vừa cột 53 đơn vị
thiết kế mà không bị thu nhỏ chữ.

## Ghi chú kỹ thuật

- Biến `v89ff7645b27fa1c6c04a3da5` chọn chuỗi tiêu đề theo ngôn ngữ; nhánh `vi` dùng
  resource `@vb62f48b2452c09252cf37809` (`Âm lịch`) và đặt `nhuận` sau tháng.
- Nhánh `zh` (tháng/ngày âm lịch bằng chữ Hán) và `ar`/`ug` (chữ số Ả Rập, dấu RTL)
  được giữ nguyên, không ảnh hưởng tiếng Việt.
- Các nhãn lấy từ `strings.xml` qua resource `@v…`, không hard-code trong manifest.

## Bản quyền

Thiết kế gốc: Kronos — MonetCarlos. Phần Việt hoá: ngohtrongtin.
