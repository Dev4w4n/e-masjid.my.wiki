Kebiasaannya, untuk projek open source di mana akan ada ramai penyumbang kod, _fork_ adalah untuk minimumkan jumlah branch yang di bina di repository utama supaya kelihatan lebih kemas.

Bayangkan, jika ada 30 orang contributor ingin menyumbang kod masing-masing, di repository utama akan ada 30 feature branch dan ini akan menyebabkan pengurusan branch yang tidak kemas.

## TIPS

1. Setelah anda fork repository ini, **JANGAN COMMIT KE MAIN BRANCH ANDA**, sebaliknya buat satu branch baru "feature-saya" di fork anda sendiri.
2. Setelah siap kerja gunakan branch "feature-saya" itu untuk submit PR.
3. Branch main di Fork anda digunakan untuk Sync dari repository utama, atau digunakan sebagai jambatan update untuk mendapatkan changes terkini ke fork repository anda.