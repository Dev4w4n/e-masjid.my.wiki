Kebiasaannya, untuk projek _open source_ di mana akan ada ramai penyumbang kod, _fork_ adalah untuk minimumkan jumlah _branch_ yang di bina di _repository_ utama supaya kelihatan lebih kemas.

> Bayangkan, jika ada 30 orang contributor ingin menyumbang kod masing-masing ke repository utama, 
ini akan mengundang 30 feature branch dan menyebabkan pengurusan branch yang tidak kemas.

## TIPS

1. Setelah anda _fork repository_ ini, **JANGAN COMMIT KE MAIN BRANCH ANDA**, sebaliknya buat satu _branch_ baru "feature-saya" di fork anda sendiri.
2. Setelah siap kerja gunakan branch "feature-saya" itu untuk hantarkan _Pull Request_.
3. _Branch_ main di _Fork_ anda digunakan untuk _Sync_ dari repository utama, atau digunakan sebagai jambatan update untuk mendapatkan perubahan kod terkini ke _fork repository_ anda, tanpa menyentuh kerja 'in-progress' anda.