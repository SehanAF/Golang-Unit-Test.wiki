# Agenda
* Pengenalan Software Testing
* testing Package
* Unit Test
* Assertion
* Mock, dan
* Benchmark

# A. Pengenalan Software Testing
* Software testing adalah salah satu disiplin ilmu dalam software engineering.
* Tujuan utama dari software testing adalah memastikan kualitas kode dan aplikasi kita baik.
* Ilmu untuk software testing sendiri sangatlah luas, pada materi ini kita hanya akan fokus ke unit testing

## A.1. Test Pyramid (gambar)

## A.2. Contoh High Level Architecture Aplikasi (gambar)

## A.3. Service Test / Integration Test (gambar)

## A.4. Contoh Internal Architecture Aplikasi (gambar)

## A.5. Unit Test (gambar)

## A.6. Unit Test
* Unit test akan fokus menguji bagian kode program terkecil, biasanya menguji sebuah method
* Unit test biasanya dibuat kecil dan cepat, oleh karena itu biasanya kadang kode unit test lebihh banyak dari kode program aslinya. karena semua skenario pengujian akan dicoba di unit test.
* Unit test bisa digunakan sebagai cara untuk meningkatkan kualitas kode program kita.

# B. testing Package
* Di bahasa pemrograman lain, biasanya untuk implementasi unit test, kita butuh library atau framework khusus untuk unit test.
* Berbeda dengan Go-Lang, di Go-Lang sudah utuk unit test sudah disediakan sebuah package khusus bernama testing.
* Selain itu untuk menjalankan unit test, di Go-Lang juga sudah disediakan perintah nya
* Hal ini membuat implementasi unit testing di golang sangat mudah dibanding dengan bahasa pemrograman yang lain.
* **https://golang.org/pkg/testing/**

## B.1. testing.T
* Go-Lang menyediakan sebuah struct yang bernama **testing.T**
* Struct ini digunakan untuk unit test di Go-Lang.

## B.2. testing.M
* testing.M adalah struct yang disediakan Go-Lang untuk mengatur life cycle testing
* Materi ini nanti akan kita bahas di chapter Main

## B.3. testing.B
* testing.B adalah struct yang di sediakan Go-Lang untuk melakukan benchmarking.
* Di Go-Lang untuk melakukan benchmark (mengukur kecepatan kode program) pun sudah disediakan, sehingga kita tidak perlu menggunakan library atau framework tambahan.

#
