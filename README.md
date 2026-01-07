# Microservice TST 18223080

Repositori ini berisi microservice Rental Price yang memberikan informasi harga rental properti.

Informasi dari microservice Rental Price berisi harga properti yang dapat disewa beserta dengan lokasi kota dan Statenya.

## Panduan Akses
Anda bisa mengakses microservice ini secara live maupun menjalankannya sendiri di komputer anda.

### Akses Live Endpoint
**Pastikan anda mengakses link-link ini melalui HTTP dan bukan HTTPS** <br>
Bisa melalui: <br>
Link API STB-deployed Rent Listing (Michael Ballard): http://ballard.tugastst.my.id <br>
Link API JSON Mentah Rent Listing (Michael Ballard): http://ballard.tugastst.my.id/api/rents <br>
Link API STB-deployed Job Listing (Rafi): http://rafi.tugastst.my.id <br>
Link API JSON Mentah Job Listing (Rafi): http://rafi.tugastst.my.id/api/jobs <br>

### Akses Lokal
1. Lakukan "git clone" terhadap repositori ini di terminal anda. <br>
2. Lakukan command cd untuk pindah directory ke folder baru yang telah tercipta <br>
3. Lakukan command "npm i" <br>
4. Lakukan command "node Server.js"<br>
5. Buka localhost:8881 di perangkat anda. <br>

## Teknologi yang digunakan
### Backend
- Runtime: NodeJS <br>
- Framework: ExpressJS
- Middleware: CORS (supaya bisa ada cross-origin request antara microservice Job Listing dan Rent Listing) <br>
### Frontend
- Pure HTML5, CSS3, dan Vanilla Javascript <br>
### Data
- Format: JSON <br>
### Infrastruktur
- Containerization: Docker, untuk meng-kontainerisasi aplikasi memakai image node:18-alpine <br>
- Orchestration: Docker Compose, mendefinisikan dan menjalankan microservicenya di port 8880 dan 8881 <br>

## Anggota
### Utama
**18223080 - Michael Ballard Isaiah Silaen - Rent Listing Microservice** <br>
### Rekan
**18223094 - Muhammad Rafi Ramadhan - Job Listing Microservice** <br>
