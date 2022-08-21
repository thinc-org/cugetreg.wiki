Wiki หน้านี้มีไว้เพื่อบันทึกหลักการต่างๆ ที่ใช้ในการออกแบบ UX/UI ของ CU Get Reg เวอร์ชั่นปัจจุบัน เพื่อช่วยรักษา consistency ในการออกแบบฟีเจอร์ใหม่ๆ ต่อไป รายละเอียดในไฟล์ [Figma](https://www.figma.com/file/yC4uoqnGAXQPPmysRu3Cjf/CU-Get-Reg?node-id=3306%3A19525) สามารถดูประกอบกับเนื้อหาใน Wiki นี้ได้

หลักการดีไซน์เพิ่มเติมสามารถศึกษาและอ้างอิงได้จาก [Material Design](https://material.io/design) ซึ่งเป็น Design System ที่ CU Get Reg ใช้อ้างอิงอยู่

ทั้งนี้ หลักการสามารถเปลี่ยนแปลงได้ตามเวลาและตามที่ทีมงานเห็นสมควร **ถ้ามีการเปลี่ยนแปลงอะไรอย่าลืมบันทึกรายละเอียดและเหตุผลเอาไว้ด้วยนะ**

# Table of Contents
- [การใช้สีเพื่อสื่อความหมาย](#การใช้สีเพื่อสื่อความหมาย)
  - [การใช้สีเพื่อ Color Code](#การใช้สีเพื่อ-color-code)
    - [หมวดวิชา GenEd](#หมวดวิชา-gened)
    - [วันในสัปดาห์](#วันในสัปดาห์)
    - [สีประจำวิชา](#สีประจำวิชา)
  - [การใช้สีเพื่อบอกข้อมูล](#การใช้สีเพื่อบอกข้อมูล)
    - [Error](#error)
    - [Info](#info)
    - [Success & Failure](#success-&-failure)
- [ส่วนประกอบของ Component ต่างๆ](#ส่วนประกอบของ-component-ต่างๆ)
- [ระบบ Grid และ Spacing](#ระบบ-grid-และ-spacing)
- [Clickability](#clickability)

# การใช้สีเพื่อสื่อความหมาย
CU Get Reg มีสี Accent/Highlight ทั้งหมด 9 สี ได้แก่
- Pink
- Red
- Orange
- Yellow (เป็นสี Secondary ด้วย)
- Green
- Teal
- Blue
- Indigo
- Purple

แต่ละสีมี 3 ระดับ คือ
- 300: Light Variant
- 500: Medium Variant
- 700: Dark Variant

ยกเว้นสี Yellow ที่มีการเลือกใช้ต่างออกไปเพื่อให้อ่านข้อความได้ ดังนี้
- 100: Light Variant
- 700: Medium Variant
- 900: Dark Variant

(อ้างอิงโค้ดสีจาก [Figma](https://www.figma.com/file/yC4uoqnGAXQPPmysRu3Cjf/CU-Get-Reg?node-id=3306%3A19525) เท่านั้น)

## การใช้สีเพื่อ Color Code
เป้าหมายของการ Color Code คือเพื่อให้กวาดตามองแล้วสามารถแยกแยะข้อมูลต่างๆ ได้รวดเร็วขึ้น

### หมวดวิชา GenEd
| หมวด | สี |
|----------|--------|
| วิทย์ (SC) | Yellow |
| สังคม (SO) | Green |
| มนุษย์ (HU) | Pink |
| สหฯ (IN) | Purple |

#### ตัวอย่างการใช้สี
- GenEd Chip ใช้ที่ Card ต่างๆ, Course Cart เป็นต้น
- ที่ `og:image` (ภาพที่ปรากฎเมื่อแชร์ลิงก์ทางข้อความและสื่อโซเชียล) ของหน้า Course Detail
- ในตารางเรียน วิชาที่เป็น GenEd จะมีสี default เป็นสีประจำหมวดนั้นๆ (ปัจจุบันผู้ใช้สามารถเปลี่ยนสีได้)

![Color As Communication - GenEd](https://user-images.githubusercontent.com/57129145/185791703-18c8f84c-e649-408d-996c-db7ca56923b4.png)

### วันในสัปดาห์
ใช้สีตามวันในสัปดาห์ของคนไทย
| หมวด | สี |
|----------|--------|
| จันทร์ | Yellow |
| อังคาร | Pink |
| พุธ | Green |
| พฤหัสบดี | Orange |
| ศุกร์ | Blue |
| เสาร์ | Purple |
| อาทิตย์ | Red |

#### ตัวอย่างการใช้สี
- Day Chip ใช้ที่ Card ต่างๆ
- ที่ `og:image` (ภาพที่ปรากฎเมื่อแชร์ลิงก์ทางข้อความและสื่อโซเชียล) ของหน้า Course Detail

![Color As Communication - Day of Week](https://user-images.githubusercontent.com/57129145/185791710-9b8ace0f-f6ae-4e80-a9d2-c8fcc0c18fa8.png)

### สีประจำวิชา
มี 9 สี ได้แก่สี Primary และ Highlight ทุกสียกเว้นสีแดง (ยกเว้นสีแดงไว้เพื่อไม่ให้สับสนกับ Error State) โดยเมื่อเลือกวิชาครั้งแรก ในกรณีที่ไม่ใช่ GenEd สีจะถูกสุ่มขึ้นจาก 9 สีดังกล่าว ในกรณี GenEd จะเป็นสีของหมวดนั้นๆ จากนั้นผู้ใช้จะสามารถเลือกสีใหม่ได้เอง

#### ตัวอย่างการใช้สี
- ในตารางเรียนและตารางสอบ

## การใช้สีเพื่อบอกข้อมูล
### Error
### Info
### Success & Failure

## การใช้สี Accent โดยที่ไม่ได้ต้องการสื่อความหมายใดเป็นพิเศษ
- บนเว็บไซต์ให้ใช้สี Secondary (Yellow) เป็นหลัก 
- ในสื่อกราฟิกอาจพิจารณาใช้สีอื่นๆ เพื่อความสดใส ให้ตัดสินใจเป็นกรณีไป

TODO image

# ส่วนประกอบของ Component ต่างๆ
## Card
## Chip
## Dialog
## Schedule

# ระบบ Grid และ Spacing

# Clickability
- บริเวณที่กดได้ (Touch target) ควรมีขนาดอย่างน้อย 48px x 48px เพื่อให้นิ้วสามารถกดได้บน Mobile
- ทุกสิ่งที่กดได้ควรจะต้องมี Hover state เสมอ