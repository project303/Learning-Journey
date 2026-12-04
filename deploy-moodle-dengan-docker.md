**Judul:** Deploy Moodle dengan Docker

**Penulis:** Jose Garcia

**Tanggal:** 7/1/2026

**Sumber:** [https://medium.com/@jogarcia/deploy-moodle-with-docker-9756bc83ed3f](https://medium.com/@jogarcia/deploy-moodle-with-docker-9756bc83ed3f)

---

# Peta Struktur Halaman
```text
Deploy Moodle dengan Docker
├── elestio/moodle - Docker Image
│   └── ⁠ adalah platform pembelajaran sumber terbuka (open source) terpopuler di dunia. Ini adalah Manajemen Pembelajaran yang fleksibel, dapat disesuaikan, dan kaya fitur…
├── Nonaktifkan SSL untuk tujuan pengujian
├── Dapatkan cerita Jose Garcia di kotak masuk Anda
└── Kesimpulan
```

---

Gambar oleh Grok

Setiap kali saya mencoba men-deploy Moodle, rasanya sangat menyakitkan. Karena saya membuat panduan ini dengan penuh perjuangan, saya harap panduan ini membantu Anda menghindari membuang-buang waktu sebanyak yang saya alami.

Orang-orang hebat di Elestio memberi kita image yang akan kita gunakan. Anda dapat menemukannya di:

## elestio/moodle - Docker Image

### ⁠ adalah platform pembelajaran sumber terbuka (open source) terpopuler di dunia. Ini adalah Manajemen Pembelajaran yang fleksibel, dapat disesuaikan, dan kaya fitur…

hub.docker.com

Singkatnya, konfigurasinya seperti ini:

```yaml
version: '3.3'

services:
  mariadb:
    image: mariadb:10.11
    restart: always
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--su-mysql", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    environment:
      MARIADB_ROOT_PASSWORD: 123
      MARIADB_USER: admin
      MARIADB_PASSWORD: 123
      MARIADB_DATABASE: moodledb
    volumes:
      - mariadbdata:/var/lib/mysql

  moodleweb:
    image: elestio/moodle:v5.2.1
    restart: always
    environment:
      MOODLE_DATABASE_TYPE: mariadb
      MOODLE_DATABASE_HOST: mariadb
      MOODLE_DATABASE_PORT_NUMBER: 3306
      MOODLE_DATABASE_NAME: moodledb
      MOODLE_DATABASE_USER: admin
      MOODLE_DATABASE_PASSWORD: 123
      MOODLE_USERNAME: admin
      MOODLE_PASSWORD: 123
      MOODLE_EMAIL: test@test.com
      MOODLE_SITE_NAME: Moodle
      MOODLE_HOST: http://localhost:8080
    volumes:
      - moodledata:/var/moodledata
    ports:
      - "8080:80"
    depends_on:
      mariadb:
        condition: service_healthy

volumes:
  moodledata:
  mariadbdata:
```

Saya membuat beberapa perubahan.

1. Saya mengatur nilai uji coba (*test values*) agar mudah dijalankan.
2. Saya menambahkan pemeriksaan kesehatan (*health check*) pada MariaDB untuk menghindari status yang aneh/bermasalah.

## Nonaktifkan SSL untuk tujuan pengujian

Jika Anda mencoba menjalankan compose secara lokal, Anda akan mendapatkan kesalahan berikut:

Halaman kesalahan Moodle

Kontainer ini dirancang untuk digunakan di lingkungan produksi. Dengan HTTPS, SSL, dan sebagainya. Saya tidak tahu bagaimana dengan Anda, tetapi saya ingin melihat sesuatu berjalan secara lokal terlebih dahulu sebelum mengatur domain untuknya.

## Dapatkan cerita Jose Garcia di kotak masuk Anda

Bergabunglah dengan Medium secara gratis untuk mendapatkan pembaruan dari penulis ini.

Untuk menonaktifkan SSL, Anda dapat menjalankan perintah:

```bash
docker exec yourmoodlewebcontainer sed -i "s/sslproxy = true;/sslproxy = false;/" /var/www/html/config.php
```

Ingatlah untuk menyesuaikan nama kontainer Anda sendiri. Perubahan ini bersifat non-persisten (tidak permanen), dan memang itulah yang kita inginkan.

## Kesimpulan

Kita telah membahas cara:

- Men-deploy Moodle dengan Docker.
- Menonaktifkan SSL di Moodle.

Semoga berhasil.