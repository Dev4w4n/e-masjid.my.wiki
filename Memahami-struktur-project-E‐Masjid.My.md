Screenshot di bawah menunjukkan folder project e-masjid.my setelah di clone ke komputer dan di buka dengan Visual Code.

![Screenshot 2024-03-23 at 11 10 57 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/419c5040-6413-4f7a-aecb-9e3b9b1d9617)

## Memulakan development environment
Kebiasaannya, developer harus menggunakan terminal VSCode untuk memulakan "development environment", seperti screenshot di bawah.

![Screenshot 2024-03-23 at 11 15 39 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/4a877ba7-c6d6-4c09-8414-a4d9459af0ab)

Proses ini mengambil masa lebih kurang 1 ke 2 minit bergantung kepada keupayaan kamputer anda.

Setelah proses penyediaan ini selesai, anda akan memperolehi keputusan seperti screenshot di bawah.

![Screenshot 2024-03-23 at 11 18 29 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/2e096cb5-8d1d-443e-a93b-28b22bba0651)


## Pengerangan folder-folder e-masjid.my
Folder utama e-masjid.my mengandungi 4 project yang berbeza.

![Screenshot 2024-03-23 at 11 19 51 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/3ebfb880-9a62-4e46-8f2e-77e048646c43)

1. api/  - Folder ini menyimpan kod API yang digunakan oleh dashbord dan public-web (Go languange)
2. dashboard/ - Folder ini menyimpan kod dashboard ataupun, Portal AJK Masjid (ReactJS)
3. postgres/ - Folder ini menyimpan kod SQL (PostgreSQL)
4. public-web/ - Folder ini menyimpan kod public-web ataupun, Potal Anak Kariah (ReactJS)


## Contoh menyumbang ke project dashboard

Sekiranya anda ingin memulakan kerja untuk dashboard, sila ikut langkah-langkah berikut:

1. "Right-click" folder dashboard dan pilih "Open in Integrated Terminal"

![Screenshot 2024-03-23 at 11 36 57 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/580c4877-0cf7-49c7-adaf-ac9f44cadde7)

2. Type "code ." , untuk membuka project dashboard di VSCode yang baru

![Screenshot 2024-03-23 at 11 39 01 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/136c8d44-5328-44d0-b88e-00dc73f1cb83)

3. Screenshot di bawah menunjukkan projek dashboard telah di buka.

![Screenshot 2024-03-23 at 11 40 57 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/767772bb-11b9-410f-ad97-3c002f79d092)

4. Buka Docker Desktop, dan hentikan container dashboard-1 supaya port 3000 tidak bertindih dengan projek dashboard anda buka tadi.

<img width="1232" alt="Screenshot 2024-03-23 at 11 41 37 PM" src="https://github.com/Dev4w4n/e-masjid.my/assets/11247162/cabbee88-6e48-416c-a52f-5273995f23c5">

5. Anda boleh memulakan kerja di projek dashboard ini dengan, npm install && npm start.

![Screenshot 2024-03-23 at 11 46 02 PM](https://github.com/Dev4w4n/e-masjid.my/assets/11247162/69b70ff0-2099-4adf-90af-10427e046c81)
