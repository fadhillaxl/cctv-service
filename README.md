# CCTV RTSP to HLS Microservice

## Cara Menjalankan di Server
1. Ekstrak file zip ini ke direktori server (misal `/opt/cctv-service`):
   ```bash
   unzip cctv-service.zip -d /opt/
   cd /opt/cctv-service
   ```
2. Sesuaikan URL RTSP pada file `.env` jika diperlukan.
3. Jalankan container:
   ```bash
   docker compose up -d
   ```
4. Cek status stream:
   ```bash
   curl -I http://localhost:8080/cam1/stream.m3u8
   curl -I http://localhost:8080/cam2/stream.m3u8
   ```
