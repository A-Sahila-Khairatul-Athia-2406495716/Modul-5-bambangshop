# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1

1. Di buku Head First Design Patterns, Subscriber didefinisikan sebagai interface agar bisa ada banyak jenis Subscriber yang berbeda-beda tapi tetap bisa diperlakukan sama oleh Publisher. Tetapi dalam case BambangShop ini, satu Model struct sudah cukup karena semua Subscriber memiliki behavior yang sama persis, yaitu menerima notifikasi via HTTP request ke URL mereka masing-masing. Tidak ada variasi jenis Subscriber yang perlu di-handle secara berbeda. Jika ke depannya ada Subscriber dengan cara notifikasi yang berbeda, baru perlu dibuatkan trait.

2. DashMap diperlukan di sini, karena id dan url harus unique. Jika kita menggunakan Vec (list), untuk mencari atau menghapus elemen tertentu harus iterate isi list satu per satu yang membuatnya tidak efisien (O(n)). DashMap bekerja seperti dictionary (Python) atau HashMap (Java), di mana kita bisa langsung akses data berdasarkan key-nya secara O(1), sekaligus memastikan tidak ada duplikasi key. Jadi untuk data yang memang harus unik dan sering di-lookup, DashMap jauh lebih tepat.

3. Singleton pattern (yang sudah diterapkan dengan lazy_static) memastikan SUBSCRIBERS hanya punya satu instance di seluruh program, tetapi itu tidak otomatis menyelesaikan masalah thread safety. Di Rust, compiler sangat strict mengenai concurrent access. Jika kita menggunakan Singleton dengan HashMap biasa, tetap harus manually manage lock-nya dengan Mutex atau RwLock agar aman saat diakses dari multiple threads sekaligus. DashMap sudah built-in thread-safe, jadi semua itu sudah ditangani secara internal. Jadi kesimpulannya, Singleton dan DashMap itu menyelesaikan masalah yang berbeda, DashMap tidak bisa digantikan begitu saja oleh Singleton pattern, kita tetap butuh keduanya.

#### Reflection Publisher-2

1. Di MVC biasa, Model menghandle semuanya mulai dari business logic sampai data storage. Tetapi ini sebenarnya melanggar prinsip Single Responsibility Principle (SRP). Dengan memisahkan Repository (yang khusus menghandle akses data, seperti CRUD ke "database") dan Service (yang khusus menghandle business logic, seperti validasi atau koordinasi antar bagian), setiap layer punya tanggung jawab yang jelas dan terisolasi. Jadi misal kita ingin mengganti cara penyimpanan data, kita cukup ubah Repository-nya saja tanpa harus mengubah-ubah logic di Service atau Model (Separation of Concerns).

2. Jika kita hanya menggunakan Model tanpa dipisah, Model Program, Subscriber, dan Notification akan menjadi yang melakukan semuanya, leading to high coupling and low cohesion. Model Product tidak hanya menyimpan data produk, tapi dia juga harus mengurus query ke database untuk menyimpan dirinya sendiri. Saat sebuah Product dibuat, Model Product itu juga harus langsung mengambil list Subscriber yang relevan, membuat object Notification, sekaligus trigger HTTP request ke masing-masing Subscriber. Artinya Product, Subscriber, dan Notification semuanya tightly coupled satu sama lain. Hal ini juga akan menyebabkan susah membuat testing Product secara terpisah.

3. Postman membantu saya untuk test backend tanpa membuat frontend terlebih dahulu, seperti di tutorial ini. Dengan Postman, kita bisa langsung mengirim HTTP request (GET, POST, DELETE, dll) ke endpoint yang sudah dibuat, dan dapat langsung terlihat response-nya. Menurut saya keberadaan fitur Collection sangat berguna, semua request yang sering dipakai dapat disimpan dalam satu folder yang terorganisir, jadi tidak perlu ketik ulang URL dan body setiap kali ingin melakukan test. Fitur ini juga akan sangat berguna untuk Group Project.

#### Reflection Publisher-3

1. Observer Pattern yang digunakan di tutorial ini adalah variasi Push model. Saat ada event (product dibuat, dihapus, atau dipublish), Publisher (BambangShop) langsung mengirimkan (push) data notifikasi ke semua Subscriber yang relevan melalui HTTP POST request ke URL mereka masing-masing, tanpa Subscriber perlu meminta (pull) data terlebih dahulu.

2. Menggunakan Pull model berarti Subscriber yang aktif meminta data ke Publisher secara berkala (polling), bukan Publisher yang kirim ke Subscriber. Kelebihannya, Subscriber bisa lebih fleksibel dalam mengontrol kapan dan data apa yang ingin mereka ambil. Subscriber juga tidak perlu khawatir ketinggalan notifikasi kalau mereka sedang offline, karena mereka bisa pull kapanpun mereka siap. Kekurangannya, menggunakan Pull model di case ini kurang cocok karena Subscriber harus terus-terusan polling ke Publisher untuk mengecek apakah ada update baru, jadi boros resource karena belum tentu ada yang terbaru. Selain itu, notifikasi jadi tidak real-time, ada delay antara event terjadi dan Subscriber mengetahuinya. Di case BambangShop yang notifikasinya harus langsung terkirim saat ada event dari product, Push model lebih tepat untuk digunakan.

3. Jika tidak menggunakan multi-threading, proses notifikasi akan berjalan secara sequential, di mana Publisher harus menunggu HTTP request ke Subscriber pertama selesai dulu, baru kirim ke Subscriber kedua, lalu ketiga, dan seterusnya. Ini jadi masalah karena HTTP request itu operasinya lambat dan bergantung pada jaringan. Kalau ada 100 Subscriber, Publisher harus menunggu 100 HTTP request selesai satu per satu sebelum bisa mendapatkan response dan melanjutkan yang lainnya. Akibatnya, endpoint seperti create atau delete product akan terasa sangat lambat jika dipanggil, aplikasi utama jadi seolah-olah freeze atau tidak responsif. Dengan multi-threading seperti yang sekarang diimplementasikan, setiap notifikasi dikirim di thread terpisah secara paralel, sehingga Publisher tidak perlu menunggu dan response ke user tetap cepat.
