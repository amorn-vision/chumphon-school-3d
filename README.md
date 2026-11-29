# Chumphon school 3D viewer

3D อาคารเรียน 4 ชั้น ร.ร.เทศบาล 1 บ้านท่าตะเภา จ.ชุมพร — ชั้น 1–4 / หลังคา + เปิดปิดตำแหน่ง CCTV, Wi-Fi, Access Control, PA, Fire alarm, แอร์, โซลาร์ (ร่างจากแบบ DWG)

เพิ่มชั้น «นับคน (ข้อเสนอ)» — จุด fisheye ใหม่, ตัวเพิ่มในห้องใหญ่, และกล้องนับผ่านเส้นที่ทางเข้า/พักขั้นบันได

## Lighting & fans layer (29 Nov 2026)
- **ไลท์ติ้ง**: lights from sheets E-01/E-02/E-03 (fluorescent/long-tube fixtures with 1 or 2 tubes) plus S/SS switches. Each marker is rotated to match its fixture in the drawing.
- **พัดลม**: fans from sheets E-04/E-05. Floor 1 fans (canteen) sit on column lines, so they're shown as wall/column fans. Floors 2–4 are ceiling fans.
- The new types are drawn the same way as the other layers: one InstancedMesh per type per floor, rendered only on demand. The lights have no icons, to keep the page light.

## Socket & switch layers (29 Nov 2026)
- **ปลั๊กไฟ**: 233 receptacles from sheets E-04/E-05/E-06. 176 are labelled "2" and are probably duplex. 57 have no label: a row in the floor-1 canteen and hand-wash area. Mounting height is shown at about 0.30 m.
- **สวิตช์ไฟ**: S/SS switches from E-01..E-03, moved out of the lighting layer. Mounting height is shown at about 1.20 m.
- The lighting layer now shows fixtures only.

## Floor-finish layer (29 Nov 2026)
- **วัสดุปูพื้น** (off by default): one merged overlay per floor and finish type. Tap a room to see its name, finish and net area.
- Source: the "งานพื้น" notes list finishes F1–F7, but no plan carries a finish tag or hatch. Only stairs are coded (F4 granite treads, as the note describes them). All other rooms are marked "not specified".
- Net area = floor footprint minus walls and columns, split at door openings.

## Lift layer (29 Nov 2026)
- **ลิฟต์**: shaft (2.90×2.90 m outline on the architectural plans), 1.5 m pit, car 1.60×1.50×2.37 m, and doors on floors 1–4, all built once.
- Specs come from the lift vendor sheet (MRL passenger lift, 1000 kg / 13 persons, 60 m/min). That sheet says it serves floors 1 and 2 only, while the plans show a door on every floor. Flagged in the info card.
