# Network Programming Lab 1-2

## สมาชิก
- นายสุวิจักขณ์ ไฝ่แจ้คำมูล (รหัสนักศึกษา 6814952028)

---

## Lab 1: Load Balancer ด้วย Docker + HAProxy

### วิธีรัน
```bash
cd lab1
docker compose up -d --build
curl.exe http://localhost:8080
docker compose down
```

### ผลการทดสอบ
Request ถูกสลับไปยัง Server 1 และ Server 2 แบบ Round Robin

![Lab1 Server 1](docs/screenshots/lab1-server1.png)
![Lab1 Server 2](docs/screenshots/lab1-server2.png)

---

## Lab 2: Server Monitoring System

### วิธีรัน
```bash
cd lab2
docker compose up -d --build
# เปิด http://localhost:8080
docker compose down
```

### ผลการทดสอบ
ตอนทุกเครื่อง Online

![Lab2 Online](docs/screenshots/lab2-online.png)

ตอนจำลองเครื่องล่ม (แก้ config/servers.json)

![Lab2 Offline](docs/screenshots/lab2-offline.png)