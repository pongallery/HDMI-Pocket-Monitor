# Repository ใหม่

ปลายทาง https://github.com/pongallery/HDMI-Pocket-Monitor ต้นทาง https://github.com/itsamachom/Canon-EOS-to-mobile

เติมซอร์ส/ทรัพยากรที่ขาดจาก 0.17.0 เก็บ downloads เฉพาะ 0.17.0 ลบชุดเก่า/ชุดแตกซ้ำจากต้นไม้ปัจจุบัน ไม่ rewrite ประวัติการอัปโหลดของผู้ใช้

APK/ZIP 0.17.0 เก็บ byte-for-byte จากต้นทาง พร้อม BUILD_INFO และ source ZIP ที่อ้างอิง commit ต้นทางโดยตั้งใจ ไม่อ้างว่าบิลด์จาก repository ใหม่ เครื่องมือตรวจใช้ tests/release-baseline.json แทนการเก็บ APK เก่า

Host tests/build/inspection/signer ผ่านบน checkout ใหม่ ใช้กุญแจเดิมเก็บแยกใน local build ไม่อยู่ Git ไม่ทดสอบ Android/กล้องจริงเพิ่ม รุ่นถัดไปต้องเพิ่ม versionName/versionCode และเปลี่ยน URL ในแอปกับ test ให้ตรงกัน เครดิตและลิงก์ต้นทางยังเก็บไว้
