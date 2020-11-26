# 23/11/2562 <br> สรุปไอเดีย Shopping cart release 2.0
## ส่วนงานที่เกี่ยวกับ Application
- ปรับตัว Compile Code Style ให้เป็นไปตาม Coding Convention ของทีม
- เพิ่ม Contract Test ระหว่างจุดที่เป็น Integration ของระบบ
- ปรับเรื่องการจัดการ Configuration ของ Store Web และการ Build Artifact สำหรับใช้ Deploy แต่ละ Environment
- สร้าง Monitoring เพื่อดูการใช้ Resource ของ Application เช่น CPU , Memory , Network
- ทำ Database Schema Versioning เพื่อจัดการโครงสร้างของฐานข้อมูลที่จะใช้กับตัวระบบว่าสามารถทำงานร่วมกันได้ตามเวอร์ชั่นที่กำหนด และสามารถ Rollback กลับมาเวอร์ชั่นก่อนหน้าได้หากมีปัญหา
- ทำกระบวน Generate Test Data เพื่อเตรียมข้อมูลสำหรับทดสอบทั้ง Functional และ Non-Functional
## ส่วนงานที่เกี่ยวข้องกับกระบวนการ Deployment
- ทำ Zero Down Time Deployment เพื่อลดผลกระทบกับการใช้งานของ User เมื่อเกิด Down time จากการ Deploy ระบบเวอร์ชั่นใหม่
- นำ Kubernetes มาช่วยในทำ Scaling ระดับ Container
- ทำกระบวนการ Configuration Management เพื่อจัดการ Configในแต่ละ Environment มีการ Deploy Service Version อะไรไว้บ้าง

![draft](images/draft-2.0.jpg)