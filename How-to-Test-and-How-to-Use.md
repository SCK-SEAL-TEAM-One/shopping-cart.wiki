## Step ของการ Test & Deploy

****การทดสอบนี้ รองรับการทดสอบแค่ Linux กับ macOS เท่านั้น**
## สิ่งที่ต้องเตรียมให้พร้อมก่อนทดสอบ

| Tools | Version | Description |
| --- | --- | --- |
| nodejs | [10.13.0 ขึ้นไป](https://nodejs.org/en/download/) | ใช้สำหรับรัน npm และ newman ใน Command Line Interface |
| npm | [6.2.0 ขึ้นไป](https://docs.npmjs.com/cli/install) | ใช้สำหรับติดตั้ง newman ในเครื่องผ่าน Command Line Interface |
| docker | [18.03.0 Community Edition ขึ้นไป](https://docs.docker.com/install/) | ใช้สำหรับสร้างและรัน Container ของ Insurance Gateway |
| newman | [4.0.0 ขึ้นไป](https://www.npmjs.com/package/newman) | ใช้สำหรับรัน Acceptance Test เป็น Postman ในเวอร์ชันของ Command Line Interface |
| go | [1.12 ขึ้นไป](https://golang.org/dl/) | ใช้สำหรับรัน Unit Test, Build เป็น Binary File |
| wkhtmltopdf | [0.12.5](https://wkhtmltopdf.org/downloads.html) | ใช้สำหรับ generate file PDF |