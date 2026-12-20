# ✦ BlockVerse SMP — Official Resource Pack (Java & Bedrock)

Gói **Resource Pack chính thức** của server **BlockVerse SMP** (`Paper 1.21.4`, hỗ trợ `Java 1.21.x–26.x` và `PE / Bedrock` qua `Geyser-Spigot`), cung cấp bộ **9 huy hiệu Rank pixel-art** và **8 icon UI tùy chỉnh** siêu nhẹ (~17 KB), tải trong chưa tới 1 giây.

![BlockVerse SMP — Rank & UI Pack V3](preview/showcase_v3.png)

---

## Tính năng chính

- **9 Huy hiệu Rank tạo hình riêng theo cấp bậc** (`MEMBER` → `OWNER`):
  - Chiều cao đồng nhất **`13px`** (`height: 9`, `ascent: 8` trên Java) — **không bị dính dòng chat**, không cắt viền trên điện thoại.
  - Phối màu tăng tương phản ban ngày (chữ trắng + bóng đổ đậm trên `VIP`, `VIP+`, `KING`, `MOD`, `ADMIN`, `OWNER`).
- **8 Icon UI Pixel-Art đồng bộ** cho Chat, Scoreboard, TAB và Menu:
  - `Xu`, `Tiền ($)`, `Claim`, `PvP`, và 4 biểu tượng `Tứ Cổ Hội` (`Điền Dã / Farm`, `Dung Lô`, `Tuần Đêm`, `Khảo Cổ`).
- **Hỗ trợ đồng thời Java & PE/Bedrock (`Geyser-Spigot`):**
  - **Java (`blockverse-ranks-java.zip`):** Hiển thị trọn vẹn huy hiệu ngang pixel-art (`35–55×13px`) ở Chat (`LPC`), Tablist/Scoreboard (`TAB`) và Nametag (`DisplayTags`).
  - **Bedrock (`blockverse-ranks-bedrock.mcpack`):** Dùng chung bộ mã Unicode `U+E001..U+E017` qua `font/glyph_E0.png` (`256×256`, lưới 16×16). Mỗi Rank có huy hiệu vuông `16×16` sắc nét riêng, **không bị kéo dãn hay hiển thị ô vuông lỗi font (`□`)**.

![Bedrock glyph_E0 Preview](preview/bedrock_glyph_e0_preview.png)

---

## Bảng mã ký tự Unicode (PUA `U+E001` – `U+E017`)

> **Lưu ý quan trọng:** Luôn đặt màu trắng (`&f` với legacy hoặc `<white>` với MiniMessage) ngay trước ký tự icon để Minecraft không phủ màu làm lệch màu gốc của ảnh PNG.

### 1. Huy hiệu Rank

| Nhóm LuckPerms | Hiển thị | Mã Unicode | Ký tự | File Java | Cỡ PNG |
|---|---|---|---|---|---|
| `default` | **MEMBER** | `U+E001` | `\uE001` | `ranks/member.png` | `50×13` |
| `vip` | **VIP** | `U+E002` | `\uE002` | `ranks/vip.png` | `35×13` |
| `vipplus` | **VIP+** | `U+E003` | `\uE003` | `ranks/vipplus.png` | `41×13` |
| `king` | **KING** | `U+E004` | `\uE004` | `ranks/king.png` | `45×13` |
| `helper` | **HELPER** | `U+E005` | `\uE005` | `ranks/helper.png` | `51×13` |
| `builder` | **BUILDER** | `U+E006` | `\uE006` | `ranks/builder.png` | `55×13` |
| `mod` | **MOD** | `U+E007` | `\uE007` | `ranks/mod.png` | `40×13` |
| `admin` | **ADMIN** | `U+E008` | `\uE008` | `ranks/admin.png` | `49×13` |
| `owner` | **OWNER** | `U+E009` | `\uE009` | `ranks/owner.png` | `53×13` |

### 2. Icon UI tùy chỉnh

| Tên icon | Mã Unicode | Ký tự | File Java | Cỡ PNG |
|---|---|---|---|---|
| **Xu (`⛃`)** | `U+E010` | `\uE010` | `icons/xu.png` | `11×9` |
| **Tiền (`$`)** | `U+E011` | `\uE011` | `icons/tien.png` | `11×9` |
| **Claim** | `U+E012` | `\uE012` | `icons/claim.png` | `11×9` |
| **PvP** | `U+E013` | `\uE013` | `icons/pvp.png` | `11×9` |
| **Hội Điền Dã (Farm)** | `U+E014` | `\uE014` | `icons/farm.png` | `11×9` |
| **Hội Dung Lô** | `U+E015` | `\uE015` | `icons/dunglo.png` | `11×9` |
| **Hội Tuần Đêm** | `U+E016` | `\uE016` | `icons/tuandem.png` | `11×9` |
| **Hội Khảo Cổ** | `U+E017` | `\uE017` | `icons/khaoco.png` | `11×9` |

---

## Cấu trúc thư mục

```text
blockverse-smp-resourcepack/
├── java/                                # Mã nguồn gói Java Edition
│   ├── pack.mcmeta                      # pack_format 46 (hỗ trợ 34–99: 1.21.x–26.x)
│   ├── pack.png                         # Icon server BlockVerse SMP
│   └── assets/minecraft/
│       ├── font/default.json            # Khai báo bitmap font U+E001..U+E017
│       └── textures/font/
│           ├── ranks/                   # 9 huy hiệu Rank (13px)
│           └── icons/                   # 8 icon UI (11×9px)
├── bedrock/                             # Mã nguồn gói Bedrock / Geyser
│   ├── manifest.json                    # Bedrock Resource Pack v2
│   ├── pack_icon.png                    # Icon server BlockVerse SMP
│   └── font/glyph_E0.png                # Bảng glyph 256×256 (ô 16×16)
├── dist/                                # File đóng gói sẵn để tải/release
│   ├── blockverse-ranks-java.zip        # ~17.6 KB
│   └── blockverse-ranks-bedrock.mcpack  # ~11.5 KB
├── preview/                             # Ảnh xem trước
│   ├── showcase_v3.png
│   └── bedrock_glyph_e0_preview.png
├── checksums.txt                        # Mã SHA-1 & SHA-256
└── README.md
```

---

## Hướng dẫn cài đặt trên Server

### 1. Java Edition (`server.properties`)
Tải URL trực tiếp từ mục **Releases** (`v1.0.0`) và điền cùng mã **SHA-1** (trong `checksums.txt`) vào `server.properties`:

```properties
require-resource-pack=true
resource-pack=https://github.com/KinSred/blockverse-smp-resourcepack/releases/download/v1.0.0/blockverse-ranks-java.zip
resource-pack-sha1=ac71baa6a85c186ea0fded1c9490e37b0c68ec7c
resource-pack-prompt={"text":"BlockVerse SMP sử dụng gói tài nguyên siêu nhẹ (~18 KB) để hiển thị huy hiệu Rank & Icon sắc nét. Bấm Đồng ý để vào chơi!","color":"gold"}
```

> Lưu ý: Thay đổi trong `server.properties` có hiệu lực sau khi **restart** server Paper.

### 2. PE / Bedrock (`Geyser-Spigot`)
1. Chép `dist/blockverse-ranks-bedrock.mcpack` vào thư mục `/plugins/Geyser-Spigot/packs/` trên server.
2. Chạy `geyser reload` (hoặc restart Paper cùng đợt áp dụng `server.properties`).

### 3. LuckPerms (đồng bộ `LPC`, `TAB`, `DisplayTags`)
- `prefix` (dùng cho `TAB` tablist & scoreboard): `&f<ký tự Unicode> ` (giữ nguyên độ ưu tiên `1 / 10 / 20 / 30 / 40 / 50 / 60 / 70 / 80`).
- `meta ntprefix` (dùng cho `LPC` chat & `DisplayTags` nametag): `<white><ký tự Unicode> </white>`.

---

## Quy trình cập nhật phiên bản mới

1. Chỉnh sửa PNG trong `java/` và `bedrock/font/glyph_E0.png`.
2. Đóng gói lại `dist/blockverse-ranks-java.zip` và `dist/blockverse-ranks-bedrock.mcpack`, tăng `version` trong `bedrock/manifest.json`.
3. Tạo GitHub Release mới (ví dụ `v1.0.1`) để đổi URL (tránh cache phía client Java), cập nhật URL + `resource-pack-sha1` mới vào `server.properties`.

---

## Lịch sử phiên bản

### `v1.0.0` (20/12/2026)
- Phát hành chính thức bộ **9 huy hiệu Rank** (chỉnh sửa theo chuẩn V3.1: `MOD` xanh chàm + khiên thép bạc, `OWNER` ấn sao hoàng gia 8 cánh riêng biệt, `BUILDER` búa thép thợ mộc, tăng tương phản ban ngày cho `VIP`/`VIP+`, chiều cao đồng nhất `13px`).
- Phát hành bộ **8 icon UI pixel-art** (`Xu`, `Tiền ($)`, `Claim`, `PvP`, `Hội Điền Dã`, `Hội Dung Lô`, `Hội Tuần Đêm`, `Hội Khảo Cổ`).
- Đóng gói đầy đủ cho cả **Java `1.21.4–26.x`** và **Bedrock / Geyser**.
