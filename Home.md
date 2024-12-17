# Tentang AjiScrape
AjiScrape adalah alat untuk melakukan scraping link media sosial dari situs web dan memeriksa apakah ada link yang rusak. Alat ini dapat digunakan untuk mengidentifikasi link media sosial yang rusak atau tidak valid yang ada di situs web seperti Facebook, Instagram, Twitter, LinkedIn, dan YouTube. Alat ini bermanfaat dalam melakukan audit keamanan atau bug hunting.

# Fitur
Scraping link media sosial dari situs web.
Memeriksa link rusak: Cek apakah link media sosial berfungsi dengan baik atau rusak.
Mendukung berbagai platform media sosial: Facebook, Instagram, Twitter, LinkedIn, dan YouTube.
Menyimpan hasil: Output dapat disimpan dalam file teks.
# Instalasi dan Penggunaan

## a. Instalasi
Untuk menginstal AjiScrape secara manual, ikuti langkah-langkah berikut:

### Clone Repositori
git clone https://github.com/mas4ji/ajiscraper.git

### Masuk ke Direktori Proyek
cd ajiscraper

### Instal Dependensi
pip install -r requirements.txt

##  Penggunaan
Untuk menggunakan AjiScrape, Anda dapat memilih untuk memproses satu domain atau beberapa domain sekaligus.
### Menggunakan Satu Domain
`python3 ajiscrape.py -d example.com -o hasil_scraping.txt`

## Menggunakan Banyak Domain
Anda bisa menggunakan opsi -f dan memasukkan file yang berisi daftar domain yang akan di-scrape:
`python3 ajiscrape.py -f domains.txt -o hasil_scraping.txt`

# Fitur Lanjutan
Jika Anda ingin menggunakan proxy untuk menghindari pemblokiran saat scraping, gunakan opsi -p:
`python3 ajiscrape.py -d example.com -p http://127.0.0.1:8080 -o hasil_scraping.txt`

# Kontribusi
Jika Anda ingin berkontribusi pada proyek ini, ikuti langkah-langkah berikut:
1. Fork repositori ini.
1. Buat cabang (branch) untuk fitur atau perbaikan yang ingin Anda buat.
1. Lakukan perubahan yang diperlukan dan buat pull request.

# Keamanan
Alat ini ditujukan untuk tujuan pendidikan dan audit keamanan. Pastikan Anda memiliki izin eksplisit untuk melakukan scraping pada situs web yang dituju. Penggunaan alat ini untuk tujuan yang melanggar hukum atau merusak adalah tanggung jawab pengguna sepenuhnya.

