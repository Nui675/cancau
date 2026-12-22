# 3D Model Specification: Low-Poly Fishing Rod (Cần Câu Cá Low-Poly)

## 1. Tổng quan & Miêu tả đối tượng (Subject Description)
- **Tên asset:** `low_poly_fishing_rod`
- **Phong cách:** Low-Poly cách điệu, đổ bóng phẳng (`flatShading: true`), hình khối góc cạnh sắc nét, không sử dụng texture ảnh (pure vertex/material colors).
- **Cấu trúc phân cấp (Hierarchy):** Gồm 1 nhóm gốc (`FishingRodGroup`) chứa các thành phần con:
  1. **Chuôi cần (Butt Cap):** Khối trụ vát góc ở đuôi tay cầm, màu nâu đen đậm.
  2. **Tay cầm chính (Handle Grip):** Khối trụ lục/bát giác màu gỗ nâu nhạt (cork/wood), phần giữa thu hẹp màu nâu sẫm hơn để làm **bệ gắn máy câu (Reel Seat)**.
  3. **Máy câu (Fishing Reel):** Gắn phía dưới bệ máy, gồm chân đế chữ T nối ra trục quay, ống cuộn dây (spool) hình trụ bát giác và **tay quay có núm gỗ nâu đậm** đặt lệch sang một bên (nhìn từ hướng `front view` tay quay nằm bên trái).
  4. **Thân cần (Rod Shaft):** Khối hình trụ thon dần (tapered cylinder) vươn chéo lên trên, màu xanh xám (slate blue-grey).
  5. **Khoen dẫn dây (Guides & Rings):** 3 khoen rỗng hình ngũ giác/đa giác mảnh gắn dọc theo mặt dưới thân cần (1 khoen lớn gần tay cầm, 1 khoen vừa ở khoảng 2/3 thân, 1 khoen nhỏ ở đầu cần).
  6. **Dây câu (Fishing Line):** Đoạn dây mảnh đi từ máy câu, luồn qua 3 khoen dẫn dây dọc theo thân cần, sau đó buông thẳng đứng (hoặc hơi nghiêng tự nhiên) xuống từ đầu cần.
  7. **Phao câu (Bobber/Float):** Hình cầu vát góc low-poly (8 cạnh) treo ở cuối dây câu, chia 2 nửa màu: nửa trên cam đất, nửa dưới trắng kem. Phía trên phao có 1 chóp trụ nhỏ nối vào dây câu.

## 2. Chống vỡ hình & Tối ưu lưới (Anti-Distortion & Topology Rules)
- **Định dạng đổ bóng:** Bắt buộc bật `flatShading: true` cho toàn bộ vật liệu (hoặc tách sharp edges) để giữ đúng nét vát cạnh Low-Poly, tránh hiện tượng bóng đổ bị lem/nhòe đen.
- **Mặt lưới & Pháp tuyến (Normals):**
  - Đảm bảo toàn bộ mặt đa giác hướng ra ngoài (`FrontSide`).
  - Không để xảy ra hiện tượng lật mặt (inverted normals) tại các chi tiết rỗng như **khoen dẫn dây**.
- **Độ dày tối thiểu:**
  - **Dây câu** và **khoen dẫn dây** không được làm mỏng đến mức biến mất khi render ở xa hoặc thu nhỏ (trong Three.js/Antigravity, nên dùng `CylinderGeometry` hoặc `TubeGeometry` bán kính tối thiểu `0.004 - 0.008` thay vì `LineBasicMaterial` 1px để đảm bảo hiển thị ổn định trên mọi màn hình).
- **Tránh xuyên lưới (No Clipping):**
  - Điểm đầu của dây câu phải nằm gọn trong tâm ống cuộn máy câu (`Reel Spool`).
  - Điểm bẻ góc của dây câu phải đi qua chính tâm của 3 khoen dẫn dây và đầu mút cần.
  - Phao câu phải nối liền mạch với đầu dưới của dây câu, không bị hở khoảng trống.

## 3. Tọa độ, Tỷ lệ & Điểm đặt (Transform, Pivot & Coordinates)
- **Hệ trục tọa độ:** Right-handed Y-up (`+Y` hướng lên trên, `+Z` hướng về phía trước/mặt trước, `+X` hướng sang phải).
- **Điểm gốc / Tâm xoay (Pivot Point):** Đặt tại vị trí **chính giữa tay cầm (bệ gắn máy câu)** tại tọa độ `(0, 0, 0)`. Điều này giúp khi gắn cần câu vào tay nhân vật ở góc nhìn thứ nhất (FPS) hoặc xoay vung cần câu sẽ chuẩn xác nhất.
- **Hướng đặt mặc định (Default Orientation):**
  - Khi ở trạng thái cầm sẵn sàng (`side view`), thân cần nghiêng một góc khoảng `25° – 30°` so với phương ngang, đầu cần hướng về phía `+Z` (hoặc `+X` tùy góc nhìn camera).
  - Đoạn dây câu thả phao luôn hướng thẳng xuống theo trục `-Y` (vuông góc mặt đất).
- **Kích thước tham chiếu (đơn vị: mét):**
  - Tổng chiều dài cần (từ chuôi đến đầu cần): `~2.4m – 2.8m`
  - Chiều dài tay cầm (kể cả chuôi và bệ máy): `~0.55m`
  - Đường kính tay cầm: `~0.045m`
  - Đường kính thân cần: gốc `~0.022m` -> thu nhỏ dần về đầu cần `~0.008m`
  - Chiều dài đoạn dây thả đứng (từ đầu cần xuống phao): `~1.0m – 1.2m`
  - Đường kính phao câu: `~0.08m – 0.10m`

## 4. Bảng mã màu chuẩn (Hex Color Palette)
Sử dụng `MeshStandardMaterial` với `roughness: 0.7 - 0.85` (để bề mặt lì, mộc, không bóng nhựa), `metalness: 0.0` (trừ máy câu và khoen cần có thể đặt `metalness: 0.4 - 0.6`).

| Bộ phận | Tên tiếng Anh | Mã màu (Hex) | Ghi chú vật liệu |
| :--- | :--- | :--- | :--- |
| Thân cần | Rod Shaft | `#4B6B82` | Xanh xám lì (`roughness: 0.75`) |
| Tay cầm chính | Handle Grip | `#A67C58` | Nâu gỗ sáng / bần (`roughness: 0.85`) |
| Chuôi cần & Bệ máy | Butt Cap / Reel Seat | `#3A2E26` | Nâu đen đậm (`roughness: 0.85`) |
| Máy câu | Fishing Reel | `#B2B4B6` | Xám bạc kim loại (`metalness: 0.5, roughness: 0.5`) |
| Khoen cần | Guides & Rings | `#D2D4D6` | Xám sáng kim loại (`metalness: 0.6, roughness: 0.4`) |
| Dây câu | Fishing Line | `#CCD0D4` | Xám trắng mảnh (`roughness: 0.6`) |
| Phao câu (nửa trên) | Float Top | `#C47F52` | Cam đất (`roughness: 0.7`) |
| Phao câu (nửa dưới) | Float Bottom | `#E2DDD6` | Trắng kem (`roughness: 0.7`) |

## 5. Khớp nối & Chuẩn bị cho hoạt ảnh (Rigging & Animation Hooks)
Để phục vụ cho game câu cá (chế độ góc nhìn thứ nhất), cần tách rời **2 nhóm node riêng biệt** để dễ điều khiển bằng code:
- `FishingLinePivot`: Đặt tại **đầu mút cần câu** (`RodTip`). Khi cần rung hoặc quăng câu, dây và phao sẽ đung đưa/kéo dài từ chính điểm này.
- `ReelCrankPivot`: Đặt tại **trục ngang của tay quay máy câu** để có thể xoay vòng (`rotation.x` hoặc `rotation.z`) khi người chơi thực hiện thao tác kéo dây/thu cần.
- `BobberNode`: Gắn ở cuối `FishingLine` để có thể áp dụng hiệu ứng nhấp nhô trên mặt nước hoặc chìm xuống khi cá cắn câu.