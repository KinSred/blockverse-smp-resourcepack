# ✦ BlockVerse SMP — Official Resource Pack (Java & Bedrock)

Gói **Resource Pack chính thức** của server **BlockVerse SMP** (`Paper 1.21.4`, hỗ trợ `Java 1.21.x–26.x` và `PE / Bedrock` qua `Geyser-Spigot`), cung cấp:
- **9 huy hiệu Rank pixel-art** (`MEMBER` → `OWNER`)
- **TAB Header Logo Banner pixel-art** (`BLOCKVERSE SMP`)
- **19 icon UI & danh hiệu đặc biệt** (`Xu`, `Tiền`, `Claim`, `PvP`, `Tứ Cổ Hội`, `HUD`, `Tag đặc biệt`)
- **20 texture vật phẩm tùy chỉnh `16×16`** chuẩn Minecraft `1.21.4+` (`minecraft:items` `range_dispatch`)

Tổng dung lượng gói Java chỉ **~40 KB** (Bedrock **~12 KB**), tải xong trong chưa tới 1 giây.

![BlockVerse SMP — Resource Pack v1.1.0 Showcase](preview/showcase_v11.png)

---

## Tính năng chính

- **9 Huy hiệu Rank tạo hình riêng theo cấp bậc** (`MEMBER` → `OWNER`):
  - Chiều cao đồng nhất **`13px`** (`height: 9`, `ascent: 8` trên Java) — **không dính dòng chat**, không cắt viền trên điện thoại.
  - Phối màu tăng tương phản ban ngày (chữ trắng + bóng đổ đậm trên `VIP`, `VIP+`, `KING`, `MOD`, `ADMIN`, `OWNER`).
- **TAB Header Logo Banner (`U+E030`):**
  - Logo 3D nổi khối `BLOCKVERSE SMP` cỡ `216×56px` (`height: 36`, `ascent: 28` trên Java, tạo khối đổ bóng 3D cao thấp + khung `✦ SMP ✦` nổi phía dưới, nền trong suốt); trên Bedrock hiển thị huy hiệu vuông `16×16` sắc nét không bị kéo dãn.
- **19 Icon UI & Danh Hiệu Pixel-Art:**
  - **8 icon lõi (`U+E010–U+E017`):** `Xu`, `Tiền ($)`, `Claim`, `PvP`, và 4 biểu tượng `Tứ Cổ Hội` (`Điền Dã`, `Dung Lô`, `Tuần Đêm`, `Khảo Cổ`).
  - **8 icon HUD (`U+E018–U+E01F`):** `Đồng Hồ`, `Online`, `Ping`, `Tim`, `Đầu Lâu`, `Cúp Top`, `Mic Voice Chat`, `Hộp Quà`.
  - **3 mini-badge Danh Hiệu đặc biệt (`U+E020–U+E022`):** `Đồng Hành`, `Khai Quốc`, `Chiến Thần`.
- **20 Texture Vật Phẩm Custom `16×16` (`custom_model_data: 7701–7815`):**
  - Dùng chuẩn mới của Minecraft `1.21.4+` (`assets/minecraft/items/*.json` với `range_dispatch`), bảo toàn hoàn toàn các item vanilla (kể cả trạng thái quăng cần câu `fishing_rod/cast` và thổi sừng `goat_horn` `using_item`).
- **Hỗ trợ đồng thời Java & PE/Bedrock (`Geyser-Spigot`):**
  - **Java (`blockverse-ranks-java.zip`):** Đầy đủ 9 badge ngang, logo TAB, 19 icon UI và 20 texture vật phẩm.
  - **Bedrock (`blockverse-ranks-bedrock.mcpack`):** Dùng chung toàn bộ mã Unicode `U+E001..U+E030` qua `font/glyph_E0.png` (`256×256`, lưới 16×16) — không bị ô vuông lỗi font (`□`).

![BlockVerse SMP — Rank Badges V3.1](preview/showcase_v3.png)

---

## Bảng mã ký tự Unicode (PUA `U+E001` – `U+E030`)

> **Lưu ý quan trọng:** Luôn đặt màu trắng (`&f` với legacy/TAB/DecentHolograms/AuMenus/DeluxeTags hoặc `<white>` với MiniMessage) ngay trước ký tự icon để Minecraft không phủ màu làm lệch màu gốc của ảnh PNG.

### 1. Huy hiệu Rank (`U+E001` – `U+E009`)

| Nhóm LuckPerms | Hiển thị | Mã Unicode | Ký tự | File Java | Cỡ PNG |
|---|---|---|---|---|---|
| `default` | **MEMBER** | `U+E001` | `\uE001` | `ranks/member.png` | `50×13` |
| `vip` | **VIP** | `U+E002` | `\uE002` | `ranks/vip.png` | `35×13` |
| `vipplus` | **VIP+** | `U+E003` | `\uE003` | `ranks/vipplus.png` | `41×13` |
| `king` | **KING** | `U+E004` | `\uE004` | `ranks/king.png` | `45×13` |
| `queen` | **QUEEN** | `U+E00A` | `\uE00A` | `ranks/queen.png` | `51×13` |
| `helper` | **HELPER** | `U+E005` | `\uE005` | `ranks/helper.png` | `51×13` |
| `builder` | **BUILDER** | `U+E006` | `\uE006` | `ranks/builder.png` | `55×13` |
| `mod` | **MOD** | `U+E007` | `\uE007` | `ranks/mod.png` | `40×13` |
| `admin` | **ADMIN** | `U+E008` | `\uE008` | `ranks/admin.png` | `49×13` |
| `owner` | **OWNER** | `U+E009` | `\uE009` | `ranks/owner.png` | `53×13` |

### 2. Icon UI lõi & Tứ Cổ Hội (`U+E010` – `U+E017`)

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

### 3. Icon HUD, Danh Hiệu Đặc Biệt & TAB Banner (`U+E018` – `U+E030`)

| Tên icon | Mã Unicode | Ký tự | File Java | Cỡ PNG |
|---|---|---|---|---|
| **Đồng Hồ / Reset** | `U+E018` | `\uE018` | `icons/clock.png` | `11×9` |
| **Người Chơi Online** | `U+E019` | `\uE019` | `icons/online.png` | `11×9` |
| **Độ Trễ / Ping** | `U+E01A` | `\uE01A` | `icons/ping.png` | `11×9` |
| **Máu / Tim** | `U+E01B` | `\uE01B` | `icons/heart.png` | `11×9` |
| **Đầu Lâu / Tử Vong** | `U+E01C` | `\uE01C` | `icons/skull.png` | `11×9` |
| **Cúp Top BXH** | `U+E01D` | `\uE01D` | `icons/trophy.png` | `11×9` |
| **Mic / Voice Chat** | `U+E01E` | `\uE01E` | `icons/mic.png` | `11×9` |
| **Hộp Quà / Kits** | `U+E01F` | `\uE01F` | `icons/gift.png` | `11×9` |
| **Tag Đồng Hành** | `U+E020` | `\uE020` | `icons/tag_donghanh.png` | `11×9` |
| **Tag Khai Quốc** | `U+E021` | `\uE021` | `icons/tag_khaiquoc.png` | `11×9` |
| **Tag Chiến Thần** | `U+E022` | `\uE022` | `icons/tag_chienthan.png` | `11×9` |
| **TAB Logo Banner** | `U+E030` | `\uE030` | `banner/blockverse_logo.png` | `216×56` |

### 4. 20 Texture Vật Phẩm Custom (`custom_model_data`)

| CMD | Vật phẩm gốc (`minecraft:`) | Tên trong game | Model (`blockverse:item/...`) |
|---|---|---|---|
| `7701` | `paper` | Bùa Giữ Đồ | `bua_giu_do` |
| `7702` | `echo_shard` | Bùa Hộ Mệnh Toàn Diện | `bua_toan_dien` |
| `7703` | `prismarine_crystals` | Bùa Tịnh Tâm | `bua_giu_xp` |
| `7710` | `paper` | Phiếu Đổi Nguyên Liệu Cổ Hội | `phieu_co_hoi` |
| `7711` | `map` | Khế Ước Mở Đất | `phieu_claim_100` |
| `7801` | `glow_berries` | Đèn Đom Đóm (10 phút) | `cv_nv_1` |
| `7802` | `magma_cream` | Tro Kháng Hỏa (10 phút) | `cv_fr_1` |
| `7803` | `feather` | Lông Gió Nhẹ (10 phút) | `cv_sp_1` |
| `7804` | `nautilus_shell` | Bọt Hải Lưu (10 phút) | `cv_wb_1` |
| `7805` | `lantern` | Đèn Đom Đóm Vĩnh Cửu | `cv_nv_p` |
| `7806` | `blaze_rod` | Tim Lò Kháng Hỏa Vĩnh Cửu | `cv_fr_p` |
| `7807` | `breeze_rod` | Cánh Gió Nhẹ Vĩnh Cửu | `cv_sp_p` |
| `7808` | `heart_of_the_sea` | Ngọc Hải Lưu Vĩnh Cửu | `cv_wb_p` |
| `7809` | `paper` | Cuộn Về Sảnh | `tp_lobby_scroll` |
| `7810` | `shulker_shell` | Túi Quà Cổ Hội | `tui_qua_ch` |
| `7811` | `fishing_rod` | Cần Câu Kho Báu | `can_cau_kb` |
| `7812` | `experience_bottle` | Bình Kinh Nghiệm Nén | `binh_xp_250` |
| `7813` | `goat_horn` | Còi Hiệu Gọi Bạn | `coi_goi_ban` |
| `7814` | `firework_rocket` | Pháo Hoa Lễ Hội | `phao_le_hoi` |
| `7815` | `cookie` | Kẹo Mừng Tuổi SMP | `keo_smp` |

---

## Cấu trúc thư mục

```text
blockverse-smp-resourcepack/
├── java/                                # Mã nguồn gói Java Edition
│   ├── pack.mcmeta                      # pack_format 46 (hỗ trợ 34–99: 1.21.x–26.x)
│   ├── pack.png                         # Icon server BlockVerse SMP
│   └── assets/
│       ├── minecraft/
│       │   ├── font/default.json        # Khai báo bitmap font U+E001..U+E030
│       │   ├── items/*.json             # 18 định nghĩa 1.21.4 range_dispatch cho CMD 7701–7815
│       │   └── textures/font/
│       │       ├── ranks/               # 9 huy hiệu Rank (13px)
│       │       ├── icons/               # 19 icon UI & danh hiệu (11×9px)
│       │       └── banner/              # TAB Logo Banner (196×26px)
│       └── blockverse/
│           ├── models/item/*.json       # 20 item model
│           └── textures/item/*.png      # 20 texture vật phẩm 16×16
├── bedrock/                             # Mã nguồn gói Bedrock / Geyser
│   ├── manifest.json                    # Bedrock Resource Pack v1.1.0
│   ├── pack_icon.png                    # Icon server BlockVerse SMP
│   └── font/glyph_E0.png                # Bảng glyph 256×256 (ô 16×16 cho U+E001..U+E030)
├── dist/                                # File đóng gói sẵn để tải/release
│   ├── blockverse-ranks-java.zip        # ~40.5 KB
│   └── blockverse-ranks-bedrock.mcpack  # ~12.2 KB
├── preview/                             # Ảnh xem trước
│   ├── showcase_v11.png
│   ├── showcase_v3.png
│   └── bedrock_glyph_e0_preview.png
├── checksums.txt                        # Mã SHA-1 & SHA-256
└── README.md
```

---

## Hướng dẫn cài đặt trên Server

### 1. Java Edition (`server.properties`)
Tải URL trực tiếp từ mục **Releases** (`v1.1.0`) và điền cùng mã **SHA-1** (trong `checksums.txt`) vào `server.properties`:

```properties
require-resource-pack=true
resource-pack=https://github.com/KinSred/blockverse-smp-resourcepack/releases/download/v1.2.1/blockverse-ranks-java.zip
resource-pack-sha1=84d2fd048316860e42e4bd9a8c7a4426a5f6f941
resource-pack-id=b7e4c2a1-91f0-4a8e-8d12-6f4b0c9e1201
resource-pack-prompt={"text":"BlockVerse SMP sử dụng gói tài nguyên siêu nhẹ (~81 KB) để hiển thị huy hiệu Rank động lấp lánh, Logo 3D, Icon UI & 20 vật phẩm tùy chỉnh. Bấm Đồng ý để vào chơi!","color":"gold"}
```

> Lưu ý: Thay đổi trong `server.properties` có hiệu lực sau khi **restart** server Paper. Đổi `resource-pack-id` khi nâng cấp giúp client tự làm mới cache sạch sẽ.

### 2. PE / Bedrock (`Geyser-Spigot`)
1. Chép `dist/blockverse-ranks-bedrock.mcpack` vào thư mục `/plugins/Geyser-Spigot/packs/` trên server.
2. Chạy `geyser reload` (hoặc restart Paper cùng đợt áp dụng `server.properties`).

### 3. LuckPerms (đồng bộ `LPC`, `TAB`, `DisplayTags`)
- `prefix` (dùng cho `TAB` tablist & scoreboard): `&f<ký tự Unicode> ` (giữ nguyên độ ưu tiên `1 / 10 / 20 / 30 / 40 / 50 / 60 / 70 / 80`).
- `meta ntprefix` (dùng cho `LPC` chat & `DisplayTags` nametag): `<ký tự Unicode> `.

---

## Lịch sử phiên bản

### `v1.2.1` (21/12/2026)
- Thêm **48 khung hình hiệu ứng viền sáng lấp lánh chạy vòng quanh** (`U+E040–U+E06F`, 6 frame/hạng) cho 8 hạng cao cấp: **`VIP+`**, **`KING`**, **`QUEEN`**, **`HELPER`**, **`BUILDER`**, **`MOD`**, **`ADMIN`**, **`OWNER`** (đồng bộ cả Java & Bedrock `glyph_E0.png`).

### `v1.2.0` (21/12/2026)
- Thêm huy hiệu Rank **`QUEEN`** (`U+E00A`, `51×13px` Java + huy hiệu vuông `16×16` trên Bedrock `glyph_E0.png`) — đồng cấp với `KING`, tông hồng ruby viền vàng vương miện đính ngọc dành cho người chơi nữ.

### `v1.1.1` (21/12/2026)
- Nâng cấp **TAB Logo Banner (`U+E030`)** sang dạng **chữ 3D nổi khối cao thấp** (`216×56px`, `height: 36, ascent: 28`), bỏ khung hộp tối cũ để nổi trực tiếp với nền trong suốt và khung `✦ SMP ✦` nổi phía dưới.

### `v1.1.0` (21/12/2026)
- Thêm **TAB Header Logo Banner pixel-art** (`U+E030`, `196×26px` Java / `16×16` crest Bedrock).
- Thêm **8 icon HUD** (`U+E018–U+E01F`: đồng hồ, online, ping, tim, đầu lâu, cúp top, mic voice chat, hộp quà) và **3 mini-badge Danh Hiệu đặc biệt** (`U+E020–U+E022`: `Đồng Hành`, `Khai Quốc`, `Chiến Thần`).
- Thêm **20 texture vật phẩm custom `16×16`** cho toàn bộ Bùa Hộ Mệnh, Phiếu Cổ Hội, Khế Ước Đất, 8 Cổ Vật, Cuộn Về Sảnh, Túi Quà, Cần Câu Kho Báu, Bình EXP, Còi Hiệu, Pháo Hoa và Kẹo Mừng Tuổi (chuẩn `1.21.4+` `minecraft:items` `range_dispatch`).

### `v1.0.0` (20/12/2026)
- Phát hành bộ **9 huy hiệu Rank** chuẩn V3.1 và **8 icon UI lõi** cho cả **Java `1.21.4–26.x`** và **Bedrock / Geyser**.
