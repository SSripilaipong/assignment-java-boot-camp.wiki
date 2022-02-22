# แนวคิด
[หลังจากที่เขียน acceptance test](https://github.com/SSripilaipong/assignment-java-boot-camp/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%97%E0%B8%B3-Behavior-Driven-Development-%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-acceptance-test) ขึ้นมาแล้ว ก็จะทำการเขียน unit test ของแต่ส่วน โดยจะเขียน unit test แค่ทีละ 1 case แล้วจึง implement code เพื่อให้ test case นั้นผ่าน แล้วถ้าเห็นว่าโค้ดมี bad smell ควร refactor ก็จะ refactor ทำ 3 ขึ้นตอนนี้วนไป

ส่วนใหญ่ที่ทำจะเริ่มจาก controller ที่อยู่ใกล้กับ User ก่อน โดยเขียน Spring Boot Test ขึ้นมา แล้วทำการ mock service ทุก service ที่ controller นั้นเรียกใช้งาน เพื่อสร้าง isolated environment ที่มีแค่ controller ตัวนั้น เท่านั้น ขึ้นมา แล้วจึงเขียน code เพื่อทำให้ test case ผ่าน

หลังจากนั้นจึงทำแบบเดียวกันกับ service คือ mock repository ต่าง ๆ เพื่อสร้าง isolated environment ที่มีแค่ service ตัวนั้น เท่านั้นขึ้นมา ...

ส่วน repository ที่ใช้ใน project นี้ มองว่าอาจจะไม่ต้องทำ test เพราะส่วนใหญ่เรียกใช้จาก JpaRepository แบบตรง ๆ ไม่มี logic ไม่มีอะไรซับซ้อน