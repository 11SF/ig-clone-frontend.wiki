# ขั้นตอนสำหรับการ Deploy โปรเจค ig-clone ไปยัง Amazon Web Services - AWS


**โปรเจคประกอบด้วย 2 ส่วน คือ**
* Front-End (ReactJS)
* Back-End (NodeJS, ExpressJS)

ซึ่งทั้งสองส่วนนั้นจะใช้ NodeJS เป็น runtime enviroment ดังนั้น เราต้องติดตั้งตัว nodejs ลงบนเครื่อง EC2 ของเราก่อน
### วิธีติดตั้ง NodeJS
* เลือก Version NodeJS ที่จะทำการติดตั้ง : `curl --silent --location https://rpm.nodesource.com/setup_14.x | bash -` 

* ทำการติดตั้ง :  `sudo yum install -y nodejs`


***
ในการ Deploy เราจะทำการ Deploy ทั้งสองส่วนขึ้นไปยัง EC2 ตัวเดียวกัน จึงจะนำตัว PM2 ซึ่งเป็น Process Management ที่จะทำให้การจัดการ Process ของแต่ละส่วนทำได้ง่ายขึ้นมาใช้ในการ Deploy ในครั้งนี้ด้วย

### วิธีติดตั้ง PM2
`sudo npm install -g pm2`
***


เมื่อจัดการกับเครื่องมือที่จะต้องใช้เสร็จเรียบร้อยแล้ว ต่อไปเราจะมาจัดการเกี่ยวกับ source code ของโปรเจคเรากันบ้าง 

ขั้นแรกที่ต้องทำคือการ clone source code ทั้งสองส่วนมาจาก github repo ก่อน

`git clone https://github.com/11SF/ig-clone-frontend.git`

`git clone https://github.com/11SF/ig-clone-backend.git`

หลังจากนั้นลอง ls เพื่อแสดงไฟล์ภายในเครื่องออกมาดู จะเห็นโฟลเดอร์ ig-clone-frontend และ ig-clone-backend แล้ว

![ls](https://cdn.discordapp.com/attachments/557626019247423508/889076996590682132/unknown.png)

แต่ source code ของเรานั้นยังใช้งานไม่ได้ เพราะเราต้องทำการติดตั้ง node_modules ก่อน เนื่องจากเป็นโฟลเดอร์ที่รวม package ต่างๆ ที่โปรเจคเราต้องใช้

วิธีการคือ เขาไปยังโปรเจคของเรา ในที่นี้จะเริ่มจาก ig-clone-frontend

1. `cd ig-clone-frontend`

2. `npm i` หรือ `npm install`

และทำแบบเดียวกันกับส่วนของ backend

***

## ขั้นตอนการ Deploy

### Backend

1. เข้าไปยังโฟลเดอร์โปรเจค ig-clone-backend และใช้คำสั่ง

`nano index.js`

2. เพิ่ม Allow domain ของ FrontEnt ในตัว BackEnd เพื่อป้องกันการเกิด CORS Policy ซึ่งจะต้องใส่ 

`http://(public ip ของ ec2 ที่เราทำการ deploy):3000` ในส่วนของ Access-Control-Allow-Origin

![cors](https://cdn.discordapp.com/attachments/557626019247423508/889096212450525194/unknown.png)

3. เพิ่มไฟล์ .env

พิมพ์คำสั่ง `nano .env` และ copy ข้อความตามด้านล่างลงไป หลังจากนั้น save ไปที่ root directory ของ project backend

`PORT = 3001`

`DB_USERNAME = "mentos"`

`DB_PASSWORD = "dbD9wlpvKVZaZLDa"`

`DB_NAME = "ig-clone"`

`TOKEN_KEY = alsjfdlsfm,cx,vpoewjofjl;szdfoq33r0-3qwl;j`

4. ใช้คำสั่ง `pm2 start index.js --name "ig-clone-backend"` เพื่อรันตัว index.js ขึ้นมา และใช้ --name เพื่อตั้งชื่อโปรเจคในตัว pm2

![deployBack](https://cdn.discordapp.com/attachments/557626019247423508/889082368571375626/unknown.png)

เมื่อ Enter แล้ว PM2 จะแสดง Status ของ Process ที่ทำงานขึ้นมา ในที่นี้จะเห็นตัว Process ig-clone-backend ที่เราพึ่งสั่ง run เมื่อกี้นี้ขึ้นมาแล้ว

***


### Frontend

1. เข้าไปยังโฟลเดอร์โปรเจค ig-clone-frontend

2. ทำการเปลี่ยน Link api ในไฟล์ src/axios.js ให้เรียกไปยังตัวที่อยู่บน EC2 แทน ซึ่งจะเป็น 

url : `http://(public ip ของ ec2 ที่ใช้):3001/api` ลงไปที่ baseURL

![fetchApi](https://cdn.discordapp.com/attachments/557626019247423508/889095430204428308/unknown.png)

3. ใช้คำสั่ง `npm run build` เพื่อ build ตัวโปรเจค react ก่อน

![build](https://cdn.discordapp.com/attachments/557626019247423508/889085273508544522/unknown.png)

จะได้โฟลเดอร์ build ออกมา

4. ใช้คำสั่ง `pm2 serve build 3000 --spa --name "ig-clone-frontend"` เพื่อ run Process กำหนด Port = 3000 และ --spa เพื่อบอก PM2 ว่าเป็นรูปแบบ Single Page Application

![front](https://cdn.discordapp.com/attachments/557626019247423508/889088893905936394/unknown.png)

***

### Config ค่าในตัว EC2

ต้องทำการ Config ในส่วนของ Security groups เพื่อทำการกำหนด Inbound rules 

กำหนด TCP Port ที่สามารถ access เข้ามาในเครื่อง EC2 จาก Public IP ได้ ซึ่งจะต้องตั้งค่าตาม Port ที่กำหนดไว้ของ FrontEnd และ BackEnd. 

ในโปรเจคนี้ Port ของส่วนต่างๆ มีค่าดังนี้
* FrontEnd = 3000
* BackEnd = 3001

![port](https://cdn.discordapp.com/attachments/557626019247423508/889090200561655828/unknown.png)

กำหนด source เป็น 0.0.0.0/0 หมายความว่าสามารถเข้าถึงได้จากทุกที

***

เป็นอันเสร็จเรียบร้อยสำหรับการ Deploy โปรเจค ig-clone

สามารถเข้าถึง website ได้จาก : http://35.153.93.25:3000/