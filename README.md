# neuvo — Brain Games & Training (Flutter)

Bản cài đặt theo **Brief thiết kế giao diện**, **Góp ý thiết kế UI v1** (phạm vi 3 trò cho bản ra mắt) và **canvas thiết kế UI v2** (hướng Chunky Pop).

## Chạy

```bash
flutter pub get
flutter run            # Android / iOS / web
flutter test           # logic trò chơi + quét tràn bố cục (overflow_sweep_test): ~120 màn/trạng thái × khung 360×640, 390×844, 430×932 × chữ 100%, 130%, 160% × bật/tắt chuyển động
flutter test test/shots --update-goldens   # xuất ảnh chụp màn hình để rà soát thị giác
```

## Cấu trúc

| Thư mục | Nội dung |
| --- | --- |
| `lib/theme/tokens.dart` | Design tokens từ trang 01 Tokens: màu theo vai trò, 5 bộ màu kỹ năng (main/deep/stage/soft/tint), thang chữ, lưới 4 pt, bo góc, "đế dày", easing FX |
| `lib/widgets/` | Component dùng chung: `Chunky`/`AppButton` (đế dày, nhấn lún 80 ms), `Mascot` (Nuvi 6 biểu cảm), `GameIcon`, `StageBackground` (họa tiết theo nhóm), `BrainMap`, `BottomNav`, `Confetti`, ảnh chia sẻ |
| `lib/games/` | Khung chơi chung (`GameHost`, `PlayScreen`: đồng hồ, điểm, hệ số ×2–×4, tạm dừng, thoát, hết giờ) + 3 bàn chơi + vòng chơi `GameFlow` (hướng dẫn → chơi thử → đếm ngược → chơi → lên cấp → kết quả 3 biến thể) |
| `lib/screens/` | Onboarding 4 bước + kiểm tra đầu vào, Trang chủ (người mới · đang dở · đã xong), Bài tập, Thư viện + Sắp ra mắt, Chi tiết trò, Tiến bộ (Tuần/Tháng khóa Pro/Tất cả, chưa đủ dữ liệu), Chi tiết kỹ năng, Thử thách chung, Pro (3 gói, thành công/khôi phục/lỗi), Cài đặt, Hồ sơ, màn hệ thống |
| `lib/state/` | `AppState` lưu bằng shared_preferences: hồ sơ, cài đặt, cấp độ, kỷ lục, lịch sử, chuỗi ngày, bài tập hôm nay, lượt miễn phí |
| `assets/fonts/` | Nunito 500–900 (OFL, kèm `OFL.txt`) |

## Quyết định tạm (chờ PM chốt) — `lib/state/app_state.dart › ProductConfig`

- Lượt chơi tự do miễn phí: **5/ngày** (thiết kế để `[N]`).
- Chạm sai ô trong Nhớ ô sáng: **mất lượt** (hiện ô bỏ lỡ bằng viền nét đứt); sai 2 lượt liên tiếp thì giảm 1 cấp.
- Giá gói Pro: giữ placeholder `[GIÁ]` như thiết kế.

## Chưa nối (đã chừa chỗ)

- Thanh toán thật (App Store / Google Play) — `PurchaseService` đang mô phỏng; bật lỗi/khôi phục trong Cài đặt › Dành cho kiểm thử.
- Đăng nhập Apple/Google/email, đồng bộ máy chủ.
- Thông báo đẩy (giờ nhắc đã lưu, chưa lên lịch).
- Âm thanh `sfx_*.ogg` (chưa có file có giấy phép; rung đã chạy theo 3 mức).
- Linh vật Rive (`Mascot` vẽ tĩnh, cùng API mood để thay bằng `.riv`).
- Đa ngôn ngữ: chuỗi đang là tiếng Việt viết trực tiếp; cần chuyển sang ARB cho EN/ES/PT/ID.
- Xuất ảnh chia sẻ ra file + share sheet hệ thống (hiện xem trước + sao chép nội dung).
