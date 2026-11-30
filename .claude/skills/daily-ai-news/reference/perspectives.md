# Perspectives — 2026-11-30

## 1. Gartner: AI สร้างงานสุทธิ +1.7 ล้านตำแหน่งภายในปี 2030

**อาจารย์ (มหาวิทยาลัย):** ตัวเลข net +1.7M ฟังดูน่ายินดี แต่สิ่งที่นักเรียนต้องเห็นคือการเปลี่ยนตัวของสองกลุ่ม — งาน 8.9M ที่หายไปไม่ใช่กลุ่มเดียวกับ 10.6M ที่เกิดใหม่ การเปลี่ยนผ่านจึงต้องการ reskilling ขนาดใหญ่ ไม่ใช่ความสบายใจ
**ผู้เชี่ยวชาญด้าน AI:** Gartner พยากรณ์แบบ net number มักซ่อน variance รายอุตสาหกรรมที่สูงมาก งาน routine clerical/support จะถูกตัดก่อน ขณะที่ AI-adjacent roles (data engineering, model ops, RAG platform) โตเร็ว ตัวเลขรวมจึงไม่บอกว่าใครได้ใครเสีย
**โปรแกรมเมอร์มืออาชีพ:** สำหรับโปรแกรมเมอร์ ตัวเลขนี้แปลเป็นแรงกดดันให้ย้ายขึ้นไปทำงาน higher-leverage — review/architect/agent orchestration — เพราะ coding ระดับ CRUD จะถูกบีบมาร์จิ้นด้วย coding agents ที่เพิ่งออกมารัวๆ ในเดือนนี้

## 2. Meta เปิด Muse ใน Instagram DM

**อาจารย์ (มหาวิทยาลัย):** กรณีศึกษาที่ดีของการเอา AI agent ไปวางใน consumer surface ที่มีผู้ใช้หลักร้อยล้าน — คำถามเชิงจริยธรรมคือ consent จะ granular ขนาดไหน เมื่อ DM เป็น private space ของผู้ใช้
**ผู้เชี่ยวชาญด้าน AI:** scope กว้าง (จองร้าน สรุปวิดีโอ อ่าน link จากโพสต์) แต่ยังจำกัดในไม่กี่ประเทศ (SG, JP ในเอเชีย) หมายความว่า Meta ยังทดสอบ guardrails กับ data-protection regime หลายประเภทก่อนปล่อยทั่วโลก การไทยยังไม่มีคือสัญญาณว่า compliance review ยังไม่ผ่าน
**โปรแกรมเมอร์มืออาชีพ:** API/connector ที่ให้ผู้ใช้เรียก agent จาก messaging surface ที่คนใช้ทุกวันเป็นรูปแบบที่คู่แข่ง (WhatsApp, LINE, Telegram) จะต้องตามภายในไตรมาสหน้า นักพัฒนาควรเริ่มคิด UX สำหรับ agent-in-chat แทนที่จะเป็น agent-in-browser

## 3. Microsoft Perception: โครงสร้างความปลอดภัยยุค Agent

**อาจารย์ (มหาวิทยาลัย):** การแบ่งทีมเป็น Red/Blue/Green สื่อว่าโมเดลความปลอดภัยเดิม (Red vs Blue) ไม่พอสำหรับ agent ที่ตัดสินใจเอง — ต้องเพิ่ม Green (ทีมออกแบบ policy/alignment) เป็นเสาที่สาม เหมาะใช้สอนหัวข้อ AI safety governance
**ผู้เชี่ยวชาญด้าน AI:** คำว่า "ยุค Agent" มีความเสี่ยงที่ไม่เหมือน non-agent LLM: prompt injection, tool misuse, data exfiltration ข้าม tenant Microsoft กำลัง productize สิ่งที่ Anthropic/Google ยังเก็บไว้ในทีมวิจัย — เป็น bet ว่า CISO จะยอมจ่ายเพื่อซื้อ guardrail
**โปรแกรมเมอร์มืออาชีพ:** ถ้าทีมใช้ Microsoft 365 Copilot หรือ Azure AI อยู่แล้ว การเปิด GA ของ Perception แปลว่ามีตัวเลือก audit log + threat detection สำหรับ agentic workflow แบบ out-of-box แทนการเขียน custom guardrail บน OpenTelemetry

## 4. Granola + Claude ถูกใช้แอบอัดคู่เดต

**อาจารย์ (มหาวิทยาลัย):** ตัวอย่างชัดเจนของ dual-use — ตัวเครื่องมือออกแบบมาเพื่อ meeting notes แต่ผู้ใช้เอาไปใช้แอบบันทึกคู่เดต พร้อม prompt Claude ให้ทำ "post-date intelligence report" ควรยกเป็น case ในวิชา computing ethics
**ผู้เชี่ยวชาญด้าน AI:** นี่คือปัญหา downstream misuse ที่ model provider จัดการยาก — ตัว transcript ไม่ผิด ตัว LLM analysis ไม่ผิด แต่ consent ของอีกฝ่ายผิด LLM safety filter จับ pattern นี้ยากมากเพราะดูเหมือน legitimate meeting summary
**โปรแกรมเมอร์มืออาชีพ:** สำหรับผู้สร้าง transcription app สัญญาณชัดว่าควรเพิ่ม consent flow ชัดเจน + notification ให้ผู้ที่ถูกบันทึกรู้ มิฉะนั้นจะโดนกฎหมาย two-party consent (เช่น ในแคลิฟอร์เนีย) ตามทันไม่ช้าก็เร็ว

## 5. Uber + Nuro เริ่มวิ่ง Lucid Gravity ไร้คนขับ ชนสนาม Waymo

**อาจารย์ (มหาวิทยาลัย):** การเข้ามาของผู้เล่นที่สามในตลาด robotaxi เปลี่ยนโจทย์การสอน economics ของ autonomous vehicle — ไม่ใช่ winner-takes-all แล้ว เป็นการแข่งขันในพื้นที่เฉพาะเมืองและกลยุทธ์ fleet
**ผู้เชี่ยวชาญด้าน AI:** Uber+Nuro ใช้โมเดลคนละแบบจาก Waymo — Uber คือ ride-hailing network, Nuro คือ autonomy stack ที่ชำนาญ delivery การขยายไป passenger service กับ Lucid Gravity (รถ premium EV) เป็นการทดสอบว่า autonomy ที่ฝึกบน low-speed delivery ย้ายมา city-speed passenger ได้ดีแค่ไหน
**โปรแกรมเมอร์มืออาชีพ:** สำหรับทีม ML/robotics การที่ "a couple dozen" ขยายเป็น "hundreds" ปีหน้า คือสัญญาณว่า simulation→real gap ของ Nuro ยอมรับได้แล้ว อย่างไรก็ตาม edge case density เพิ่มเมื่อ fleet โตขึ้น — ทีม validation/safety engineering ควรเตรียมเครื่องมือ regression test สำหรับ driving policy
