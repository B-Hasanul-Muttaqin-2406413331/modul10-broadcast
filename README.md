# commit 2.1

![alt text](image.png)
![alt text](image-1.png)

## penjelasan
binary server mendengar port 2000 dan kemudian binary client melakukan koneksi ke server. cara menjalankan server dan client adalah dengan `cargo run --bin server` kemudian `cargo run --bin client` sebanyak client yang ingin di buat(dalam urutan tersebut karena client harus connect ke server). mengetik text di client(kemudian klik enter) mengirim pesan ke server yang kemudian di broadcast kembali ke clients.

# commit 2.2

![alt text](image-2.png)
![alt text](image-3.png)

## penjelasan
Port aplikasi diubah dari 2000 menjadi 8080. Perubahan ini harus dilakukan di dua sisi karena aplikasi websocket membutuhkan server dan client yang memakai alamat yang sama. Sisi server ada di `src/bin/server.rs` (tepatnya pada `TcpListener::bind("127.0.0.1:8080")`) sehingga server mendengar koneksi masuk dari port 8080. Sisi client ada di `src/bin/client.rs`(tepatnya pada `ClientBuilder::from_uri(Uri::from_static("ws://127.0.0.1:8080"))`) sehingga client melakukan koneksi ke server pada port yang sama.

# commit 2.3
![alt text](image-4.png)

## penjelasan
sudah di-add dari awal(lihat image di commit 2.1) karena saya asumsi memang harus dari TODO tasks yang diberikan di laman tutorial. hal ini dilakukan dengan mengambil addr dari socket address dan memformat-nya dengan text message yang sudah di unwrap