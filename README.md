# ทดสอบเสียงพูดภาษาไทยด้วย AI

หน้าเว็บตัวอย่างเสียงภาษาไทย 5 คลิป สร้างด้วยโมเดลโอเพนซอร์ส **F5-TTS-THAI** แล้วจูนให้ใกล้เสียงคนจริงด้วยการแตกเสียงเป็นไซน์ 512 ตัว

**เปิดดู:** https://swongsuddee.github.io/thai-tts-demo/

**ผลการทดสอบ:** https://swongsuddee.github.io/thai-tts-demo/results.html

## เครดิต
- โมเดล: [VIZINTZOR/F5-TTS-THAI](https://huggingface.co/VIZINTZOR/F5-TTS-THAI) (checkpoint 1,000,000 steps), ไลเซนส์ที่หน้าโมเดลระบุ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) แต่เป็นการ fine-tune ต่อจาก [SWivid/F5-TTS](https://huggingface.co/SWivid/F5-TTS) ซึ่ง weights เป็น **CC BY-NC 4.0** จึงควรถือว่า**ห้ามใช้เชิงพาณิชย์**
- เสียงต้นแบบ: `sample/ref_audio.wav` จาก repo ของโมเดลข้างต้น
- สถาปัตยกรรม: [F5-TTS](https://github.com/SWivid/F5-TTS)

เสียงทั้งหมดในหน้านี้สร้างด้วย AI ไม่ใช่เสียงคนจริง
