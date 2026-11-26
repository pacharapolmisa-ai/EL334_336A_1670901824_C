# EL334 Mini-Project: Multi-Mode Digital Stopwatch, Thermometer & Alarm Timer

**รายวิชา:** EL334 Microprocessor and Microcontroller System Laboratory (1/2569)  
**กลุ่มเรียน (Section):** 336A | **กลุ่มโปรเจกต์:** Group C  
**Repository:** `EL334_336A_1670901824_C`

### คณะผู้จัดทำ
1. **นายพัชรพล มิสละ** รหัสนักศึกษา `1670901824`
2. **นายจักรภพ เดชคุณานันต์** รหัสนักศึกษา `1670902830`

---

### โครงสร้างการทำงานของโค้ด (`main.c`)
* **HAL Layer (`HAL_...`):** ควบคุมฮาร์ดแวร์ระดับล่าง ได้แก่ จอ 7-Segment ผ่านไอซี 74HC595, LED D4, Onboard RGB-LED, Buzzer (ตั้งค่า High-Z เมื่อไม่ใช้งานเพื่อป้องกันสัญญาณรบกวน) และการอ่านค่าอุณหภูมิผ่าน `ADC0` ช่อง 26
* **System Initialization (`System_Init_...`):** ตั้งค่าขาพอร์ต GPIO, Interrupt ขอบขาลงของปุ่มกด `S1–S3`, โมดูล `ADC0` (12-bit) และฐานเวลา `PIT0` (`0.25 ms`) กับ `PIT1` (`1.0 s`)
* **Application Logic (`App_...`):** แยกฟังก์ชันย่อยตามการทำงานของแต่ละปุ่มกด โหมดแสดงผล และการนับเวลา 3 โหมด (Stopwatch, Thermometer, Alarm Timer)
* **Interrupt Service Routines (`ISRs`):** จัดการเหตุการณ์ปุ่มกดพร้อม Software Debounce `200 ms` (`PORTB_IRQHandler`), สแกนจอ 7-Segment และสร้างคลื่นเสียง `2 kHz` (`PIT0_IRQHandler`) และนับเวลาทุก 1 วินาที (`PIT1_IRQHandler`)

