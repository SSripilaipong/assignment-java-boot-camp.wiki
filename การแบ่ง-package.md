![](https://github.com/SSripilaipong/assignment-java-boot-camp/blob/main/week1/img/packages.png)

# แนวคิด
มองว่าระบบมี 4 contexts หลัก คือ user, delivery, sales, และ payment

พยายามออกแบบโดยลด interaction ระหว่าง contexts ให้มากที่สุด เพื่อไม่ให้ภาษาปนกัน

แต่อาจจะยังทำได้ไม่ดีด้วยเวลาและกำลังคนที่จำกัด (1 คน)

มองภาพว่าถ้าจะทำระบบจริง แต่ละ context ควรจะถูกแยกออกมาเป็น microservice และ interact ต่อกันด้วย message เท่านั้น (asynchronous)

**ส่วนของ cart ที่อาจจะต้องเรียกข้อมูลจากหลาย ๆ แหล่งมา อาจพิจารณา pattern CQRS หรือไม่ก็ผลักงานบางอย่างไปที่ frontend**