# BlockVerse SMP — Báo Cáo & Đề Xuất Nâng Cấp 2D / 3D Item Khu C (Bậc IV → V → VI)

> **Phiên bản Resource Pack hiện tại:** `v1.8.1` (`pack_format: 46`, Minecraft Java **1.21.4**, `752` entry, `~394 KB`)
> **Mục tiêu tài liệu:** Cung cấp **dữ liệu đo lường thật + hình ảnh đối chiếu + tiêu chuẩn kỹ thuật** để AI Agent hoặc Pixel/3D Artist nâng cấp thẩm mỹ cho toàn bộ trang bị **Khu C (`Bậc IV`, `Bậc V`, `Bậc VI Hư Không`)** mà **không phá vỡ** cấu trúc plugin (`Shopkeepers`, `ConditionalEvents`, `BlockVerseTools`, `BlockVerseRefine`).

---

## 1. Hình Ảnh Đối Chiếu (Contact Sheets)

### 1.1 Đối chiếu 2D Icon & Thông Số 3D (13 họ vũ khí/công cụ: Bậc IV vs V vs VI)
![Tier IV vs V vs VI 2D Comparison](./sheet_01_tier4_vs_5_vs_6_2d.png)

### 1.2 Đối chiếu 5 Bộ Giáp & Texture Mặc Trên Người (`humanoid` / `humanoid_leggings`)
![Armor Sets Tier IV V VI](./sheet_02_armor_sets_4_5_6.png)

### 1.3 Nguyên Liệu Sự Kiện Bậc VI, Font Badge `T1–T6` & 3D UV Atlases
![Materials, Tier Glyphs and 3D Atlases](./sheet_03_materials_and_3d_atlases.png)

---

## 2. Bảng Đo Lường Kỹ Thuật (`metrics.json` — Trích Xuất Tự Động)

| Họ trang bị | Bậc IV (`2D` / `3D`) | Bậc V (`2D` / `3D`) | Bậc VI (`2D` / `3D`) | Số model biến thể (mỗi bậc V/VI) |
| :--- | :--- | :--- | :--- | :--- |
| `kiem_loi` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `33e` (`8` xoay) | `64×64` • `33e` (`8` xoay) *(recolor)* | `1` (`_3d`) |
| `kiem_huyet` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `31e` (`18` xoay) | `64×64` • `31e` (`18` xoay) *(recolor)* | `1` (`_3d`) |
| `dai_dao` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `32e` (`12` xoay) | `64×64` • `32e` (`12` xoay) *(recolor)* | `1` (`_3d`) |
| `cung_loi` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `50e` (`36` xoay) | `64×64` • `50e` (`36` xoay) *(recolor)* | `7` (`idle` + `pulling_0/1/2` 2D/3D) |
| `no_hoa` | **`32×32` • `16e` (`3` xoay)** | **`32×32` • `16e` (`3` xoay)** | **`32×32` • `16e` (`3` xoay)** | `11` (`idle` + `pulling` + `arrow` + `firework`) |
| `chuy_bao` | **`32×32` • `14e` (`0` xoay)** | **`32×32` • `14e` (`0` xoay)** | **`32×32` • `14e` (`0` xoay)** | `1` (`_3d`) |
| `dinh_ba` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `36e` (`14` xoay) | `64×64` • `36e` (`14` xoay) *(recolor)* | `2` (`_3d` + `_throwing`) |
| `khien` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `37e` (`14` xoay) | `64×64` • `37e` (`14` xoay) *(recolor)* | `3` (`_3d` + `_blocking` 2D/3D) |
| `cup_mo` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `29e` (`10` xoay) | `64×64` • `29e` (`10` xoay) *(recolor)* | `1` (`_3d`) |
| `cup_silk` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `28e` (`11` xoay) | `64×64` • `28e` (`11` xoay) *(recolor)* | `1` (`_3d`) |
| `liem` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `29e` (`16` xoay) | `64×64` • `29e` (`16` xoay) *(recolor)* | `1` (`_3d`) |
| `riu_lam` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `31e` (`8` xoay) | `64×64` • `31e` (`8` xoay) *(recolor)* | `1` (`_3d`) |
| `can_cau` | `16×64 (4f)` / **Chưa có 3D** | `64×64` • `34e` (`10` xoay) | `64×64` • `34e` (`10` xoay) *(recolor)* | `3` (`_3d` + `_cast` 2D/3D) |
| **5 Bộ Giáp** | `3` bộ (`giap_dd/dl/td_4`) | `vuong_giap_ky_nguyen` | `long_giap_hu_khong` *(recolor)* | `2` texture `64×32`/bộ |

---

## 3. Phân Tích Các Điểm Yếu & Đề Xuất Nâng Cấp Theo Độ Ưu Tiên

### 🔴 P0 — Lỗi nhỏ & Hạng mục lệch chuẩn rõ rệt (nên làm trước!)
1. **Pixel rác góc trên-trái `(1,1)` trên 3 nguyên liệu Bậc VI (`sheet_03`):**
   - `manh_hu_khong.png`, `vay_rong.png`, `loi_tinh_khong.png` có 1 chấm vuông màu xanh ngọc ở góc trên-trái trên khung `16×16`. Cần xóa sạch + làm **6–8 frame animation** mượt hơn (`frametime: 3–4`).
2. **Nâng cấp `tier_6.png` (`8×8`, `U+E0B0`, `sheet_03`):**
   - Hiện `tier_5.png` có hình **vương miện sừng đỏ-vàng** rất uy lực, trong khi `tier_6.png` chỉ là **viên ngọc tròn tím-xanh** (trông ngang hàng `tier_3.png`).
   - **Đề xuất:** Vẽ lại `tier_6.png` thành **vương miện rồng Hư Không có 2 sừng tím + lõi sao cyan** (`8×8`, giữ nguyên `U+E0B0`, `ascent: 7, height: 8`).
3. **Remaster `no_hoa_5/6` & `chuy_bao_5/6` từ `32×32` swatch → `64×64` Master 3D (`sheet_03`):**
   - Hiện `no_hoa` chỉ `16` element (`3` xoay) & `chuy_bao` chỉ `14` element (`0` xoay), texture chỉ gồm **6–8 ô màu phẳng** — kém xa độ sắc nét của `cung_loi_5` (`50e/64×64`), `dinh_ba_5` (`36e/64×64`), `khien_5` (`37e/64×64`).
   - **Đề xuất:** Sculpt lại **`no_hoa_5/6`** (`30–40e`, `64×64`, cánh nỏ cong góc cạnh, dây cung phát sáng, giữ đủ biến thể `pulling_0/1/2`, `arrow`, `firework`) và **`chuy_bao_5/6`** (`28–36e`, `64×64`, lõi năng lượng bát giác/pha lê xoay góc `45°`, cán có rãnh kim loại + vòng aura).

### 🟡 P1 — Tách biệt hình dáng (Silhouette) Bậc VI khỏi Bậc V (Không chỉ recolor!)
Hiện tại **100% 13 vũ khí/công cụ Bậc VI** và **bộ `Long Giáp Hư Không`** đều đang dùng **chung silhouette & geometry** với Bậc V (xem `sheet_01` & `sheet_02`). Đề xuất làm lại để nhìn phát nhận ra **đẳng cấp Boss Rồng Hắc Ám / The End**:
1. **Giáp `long_giap_hu_khong` (`sheet_02`):**
   - **2D Icon:** Mũ thêm **2 sừng Rồng cong ngược + lõi trán chữ V**, Áo ngực mở rộng **giáp vai (pauldron) cánh rồng + lõi End Crystal ở ngực**, Quần/Giày có viền móng vuốt cyan.
   - **Worn Texture (`64×32`):** Chỉnh riêng lớp **`hat` layer** (sừng/vương miện nổi 3D trên đầu) & **lớp ngực/lưng** (cánh mini trang trí trên `body overlay`) — vẫn dùng đúng UV vanilla `64×32` nên hoạt động 100% không cần mod!
2. **Nhóm 3 vũ khí chủ lực (`cup_mo_6`, `cup_silk_6`, `kiem_loi_6`):**
   - **`cup_mo_6`:** Thêm **mảnh tinh thể tím lơ lửng** ở 2 đầu mũi cúp + lõi mắt rồng ở khớp cán (`34–40e`).
   - **`cup_silk_6`:** Dáng lưỡi cúp thanh mảnh dạng **lưỡi liềm tinh quang** + vòng hào quang `3×3` nhỏ quanh đầu cúp (`32–38e`).
   - **`kiem_loi_6`:** Chữ thập tay cầm (crossguard) tạo hình **cánh rồng mở rộng** + khe năng lượng cyan chạy dọc thân lưỡi kiếm (`38–44e`).
3. **Các vũ khí Bậc VI còn lại (`kiem_huyet_6`, `dai_dao_6`, `cung_loi_6`, `dinh_ba_6`, `khien_6`, `liem_6`, `riu_lam_6`, `can_cau_6`):**
   - Thêm chi tiết **sừng/mảnh pha lê lơ lửng (`floating shards`)**, rãnh phát sáng (`emissive-style` độ tương phản cao `#E0F2FE` trên nền `#0B0718`), và nâng **`frames: 4 → 6–8`** cho strip 2D `16×96`/`16×128` mượt hơn.

### 🟢 P2 — Phủ 3D nhẹ cho 11 món Bậc IV còn lại (hoặc giữ 2D sắc nét)
- Hiện **`11/13` món Bậc IV** chưa có model 3D (`kiem_loi_4`, `kiem_huyet_4`, `dai_dao_4`, `cung_loi_4`, `dinh_ba_4`, `khien_4`, `cup_mo_4`, `cup_silk_4`, `liem_4`, `riu_lam_4`, `can_cau_4`).
- **Đề xuất tiết kiệm công & giữ phân cấp thị giác:** Giữ Bậc IV là **2D cầm tay đẹp + nâng độ sắc nét viền outline** (hoặc chỉ làm **3D đơn giản `14–18e`, `32×32`**), để **Master 3D (`28–50e`, `64×64`)** thực sự là "đặc quyền thị giác" khi lên **Bậc V & Bậc VI**!

---

## 4. Quy Chuẩn Kỹ Thuật Bắt Buộc Khi Agent Chỉnh Sửa

1. **KHÔNG đổi tên `item_model` hay `smp_id`:** Mọi plugin (`Shopkeepers #9/#10/#16`, `BlockVerseRefine` `ItemMeta#getItemModel()`, `BlockVerseTools`, `ConditionalEvents`) khóa cứng theo namespace `blockverse:<id>` (ví dụ `blockverse:cup_mo_6`, `blockverse:long_giap_mu`, `blockverse:long_giap_hu_khong`).
2. **Giữ chuẩn `display_context` MC Java 1.21.4:** Trong `assets/blockverse/items/*.json`, giữ `"when": ["gui", "fixed", "ground"]` trỏ model 2D phẳng, và `"fallback"` trỏ model 3D (`_3d`, `_3d_idle`, `_3d_pulling_*`, `_3d_blocking`, `_3d_cast`).
3. **Toán học `case BOW` (MC 1.21.4):** `ItemInHandRenderer` tự nhân `rotY(-45°)` cho tay phải — tham chiếu transform đã được PO duyệt của `cung_loi_5_3d_pulling_{0,1,2}.json`: `rotation: [20, 6, 6]`, `translation: [4, 1, -4.5]`, `scale: [0.6, 0.6, 0.6]`. Giữ `firstperson_lefthand` giống `firstperson_righthand`.
4. **Hợp lệ `.mcmeta` & kích thước ảnh:** Mọi PNG động phải có chiều cao là bội số của chiều rộng (`16×64`, `16×96`, `16×128`) kèm `.png.mcmeta`.
5. **Giữ nguyên `default.json` không trùng codepoint:** `U+E070..E074` (`tier_1..5`), `U+E0B0` (`tier_6`), tổng hiện tại `161` glyph duy nhất.
6. **Bắt buộc duyệt contact sheet bằng mắt** + kiểm tra `errors=0, warnings=0` + đóng gói **POSIX ZIP** (`/` không `\`) + diff SHA-256 trước khi tạo GitHub Release mới (ví dụ `v1.9.0`) & cập nhật `server.properties`.

---

## 5. Prompt Mẫu Giao Cho Agent Thực Thi Tiếp Theo

```text
Đọc docs/tier456_audit/README.md và metrics.json trong repo KinSred/blockverse-smp-resourcepack,
xem 3 ảnh contact sheet trong cùng thư mục. Thực hiện nâng cấp theo thứ tự:
1) P0: xóa pixel rác góc (1,1) trên manh_hu_khong/vay_rong/loi_tinh_khong, vẽ lại tier_6.png (U+E0B0)
   dạng vương miện Rồng Hư Không, và remaster no_hoa_5/6 + chuy_bao_5/6 lên 64x64 Master 3D (28-40 elements).
2) P1: tách silhouette 2D/3D cho long_giap_hu_khong (mũ sừng + vai cánh), cup_mo_6, cup_silk_6, kiem_loi_6
   (giữ nguyên mọi tên file, item_model, display_context và transform bow đã duyệt).
3) Xuất contact sheet trước/sau để tôi duyệt trước khi đóng gói ZIP POSIX và phát hành v1.9.0.
```
