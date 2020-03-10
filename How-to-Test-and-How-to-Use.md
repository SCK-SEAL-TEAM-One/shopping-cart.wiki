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

### วิธีการใช้ Script make files

1. `make frontend` เป็นคำสั่งรวมของ install_dependency_frontend code_analys_frontend run_unittest_frontend build_frontend ของ Front-end
2. `make backend` เป็นคำสั่งรวมของ code_analys_backend run_unittest_backend run_integratetest_backend build_backend 
3. `make run_robot` เป็นคำสั่ง run test ของ Acceptance Test(UI)
4. `make run_newman` เป็นคำสั่ง run test ของ Acceptance Test(API)
5. `make start_service`  เป็นคำสั่ง start service ของ docker
6. `make seed` เป็นคำสั่งการ insert data ลงใน database
7. `make stop_service` เป็นคำสั่ง down service ของ docker

### Front-end
1. `make install_dependency_frontend` เป็นคำสั่งติดตั้ง dependency
2. `make code_analys_frontend` เป็นคำสั่งในการตรวจสอบ code
3. `make run_unittest_frontend` เป็นคำสั่งการ run unit test
4. `make build_frontend` เป็นคำสั่งการ build image docker

### Back-end
1. `make code_analys_backend` เป็นคำสั่งในการตรวจสอบ code
2. `make run_unittest_backend` เป็นคำสั่งการ run unit test
3. `make run_integratetest_backend` เป็นคำสั่งการ run integrate test (ในชั้นของ repository)
4. `make build_backend` เป็นคำสั่งการ build image docker