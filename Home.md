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

# C. Membuat Unit Test

## C.1. Kode : Hello World Function

## C.2. Aturan File Test
* Go-Lang memiliki aturan cara membuat file khusus untuk unit test
* Untuk membuat file unit test, kita harus menggunakan akhiran _test
* Jadi kita misal kita membuat file hello_world.go , artinya untuk membuat unit testnya, kita harus membuat file hello_world_test.go

## C.3. Aturan Function Unit Test
* Selain aturan nama file, di Go-Lang juga sudah diatur untuk nama function unit test
* Nama function untuk unit test harus diawali dengan nama Test
* Misal jika kita ingin mengetest function HelloWorld, maka kita akan membuat function unit test dengan nama TestHelloWorld
* Tak ada aturan untuk nama belakang function unit test harus sama dengan nama function yang akan di test, yang penting adalah harus diawalin dengan kata Test.
* Selanjutnya harus memiliki parameter **(t* testing.T)** dan tidak mengembalikan return value.

## C.4. Kode : Hello World Unit Test. (gambar)

## C.5. Menjalankan Unit Test
* Untuk menjalankan unit test kita bisa menggunakan perintah : **go test**
* Jika kita ingin lihat lebih detail function test apa saja yang sudah di running, kita bisa gunakan perintah : **go test -v**
* Dan jika kita ingin memilih function unit test mana yang ingin di running, kita bisa gunakan perintah : **go test -v TesNamaFunction**

## C.6. Menjalankan Semua Unit Test
* Jika kita ingin menjalankan semua unit test dari top folder module nya, kita bisa gunakan perintah : **go test ./...**

# D. Mengagalkan Unit Test
* Menggunakan unit test menggunakan "panic" bukanlah hal yang bagus.
* Go-Lang sendiri sudah menyediakan cara untuk menggagalkan unit test menggunakan testing.T .
* Terdapat function Fail(), FailNow(), Error() dan Fatal() Jika kita ingin menggagalkan unit test.
* Rekomendasi untuk memakai t.Error(args...) dan t.Fatal(args...).

## D.1. t.Fail() dan t.FailNow()
* Terdapat dua function untuk menggagalkan unit test,yaitu Fail() dan FailNow. Lantas apa bedanya?
* Fail() akan menggagalkan unit test, namun tetap melanjutkan eksekusi unit test. Namun diakhir ketika selesai,
  maka unit test tersebut dianggap gagal.
* FailNow() akan menggagalkan unit test saaat ini juga, tanpa melanjutkan eksekusi unit test.

## D.2. t.Error(args...) dan t.Fatal(args...) 
* Selain Fail() dan FailNow(), ada juga Error() dan Fatal().
* Error() function lebih seperti melakukan log(print) error, namun setelah melakukan log error, dia akan secara
  otomatis memanggil function Fail(), sehingga mengakibatkan unit test dianggap gagal.
* Namun karena hanya memanggil Fail(), artinya eksekusi unit test akan tetap berjalan sampai selesai.
* Fatal() mirip dengan Error(), hanya saja, setelah melakukan log error, dia akan memanggil FailNow(), sehingga
  mengakibatkan eksekusi unit test berhenti.

# E. Assertion
* Melakukan pengecekan  di unit test secara manual menggunakan if else sangatlah menyebalkan.
* Apalagi jika result data yang harus di cek itu banyak.
* Oleh karena itu, sangat disaranan untuk menggunakan Assertion untuk melakukan pengecekan
* Sayangnya, Go-Lang tidak menyediakan package untuk assertion, sehingga kita butuh menambahkan library untuk melakukan
  Assertion ini.

## E.1 Testify 
* Salah satu library assertion yang paling populer di Go-Lang adalah Testify.
* Kita bisa menggunakan library ini untuk melakukan assertion terhadap result data di unit test.
* https://github.com/stretchr/testify
* Kita bisa menambahkannya di Go module kita : go get github.com/stretchr/testify

## E.2. assert vs require
* Testify menyediakan dua package untuk assertion, yaitu assert dan require
* Saat kita menggunakan assert, jika pengecekan gagal, maka assert akan memanggil Fail(), artinya ekseskusi unit test akan tetap dilanjutkan
* Sedangkan jika kita menggunakan require, jika pengecekan gagal, maka require akan memanggil FailNow(), artinya eksekusi unit test tidak akan dilanjutkan.

# F. Skip Test
* Kadang dalam keadaan tertentu, kita ingin membatalkan eksekusi unit test.
* Di Go-Lang juga kita bisa membatalkan eksekusi unit test jika kita mau.
* Untuk membatalkan unit test kita bisa menggunakan function Skip()

# G. Before and After Test
* Biasanya dalam unit test, kadang kita ingin melakukan sesuatu sebelum dan setelah sebuah unit test dieksekusi.
* Jikalau kode yang kita lakukan sebelum dan setelah selalu sama antar unit test function, maka membuat manual di unit test function nya adalah hal yang membosankan dan terlalu banyak kode duplikat jadinya.
* Function nya adalah hal yang membosankan dan terlalu banyak kode duplikat jadinya.
* Untungnya di Go-Lang terdapat fitur yang bernama testing.M
* Fitur ini bernama Main, dimana digunakan untuk mengatur eksekusi unit tes, namun hal ini juga bisa kita gunakan untuk melakukan
  Before dan After di unit test.

##  G.1. testing.M 
* Untuk mengatur eksekusi unit test, kita cukup membuat sebuah function bernama **TestMain** dengan parameter testing.M
* Jika terdapat function TestMain tersebut,maka secara otomatis Go-Lang akan mengeksekusi function ini tiap kali akan menjalankan unit test di sebuah package.
* Dengan ini kita bisa mengatur Before dan After unit test sesuai dengan kita mau.
* Ingat, function TestMain itu dieksekusi hanya sekali per Go-Lang package, bukan per tiap function unit test.

# H. Sub Test
* Go-Lang mendukung fitur pembuatan function unit test di dalam function unit test.
* Fitur ini memang sedikit aneh dan jarang sekali dimiliki di unit test di bahasa pemrograman yang lainnya.
* Untuk membuat sub test, kita bisa menggunakan function Run()

## H.1. Menjalankan Hanya Sub Test 
* Kita sudah tahu jika ingin menjalankan sebuah unit test function, kita bisa gunakan perintah : go test -v - run TestNamaFucntion
* Jika kita ingin menjalankan hanya salah satu sub test, kita bisa gunakan perintah : go test -v -run TestNamaFunction/NamaSubTest
* Atau untuk semua test semua sub test di semua function, kita bisa gunakan perintah : go test -run/NmaSubTest

# I. Table Test
* Sebelumnya kita sudah belajar tentang sub test
* Jika diperhatikan, sebenarnya dengan sub test, kita bisa membuat test secara dinamis
* Dan fitur sub test ini,biasa digunakan oleh programmer Go-Lang untuk membuat test dengan konsep table test
* Table test yaitu dimana kita menyediakan data berubah slice yang berisi parameter dan ekspektasi hasil dari unit test
* Lalu slice tersebut kita iterasi menggunakan sub test.

# J. Mock
* Mock adalah objeck yang sudah kita program dengan ekspektasi tertentu sehingga ketika dipanggil, dia akan menghasilkan data yang
  sudah kita program diawal.
* Mock adalah salah satu teknik dalam unit testing,dimana kita bisa membuat mock objeckt dari suatu object yang memang sulit untuk testing.
* Misal kita ingin membuat unit test, namun ternyata ada program kita yang harus memanggil API Call ke third party service. Hal unu sangat sulit untuk di test, karena unit testing kita harus selalu memanggil third party service, dan belum tentu response nya sesuai dengan apa yang kita mau.
* Pada kasus seperti ini, cocok sekali untuk menggunakan mock object.

## J.1. Testify Mock 
* Untuk membuat mock object, tidak ada fitu bawaan Go-Lang, namun kita bisa menggunakan library testify yang sebelumnya kita gunakan untuk assertion.
* Testify mendukung pembuatan mock object, sehingga cocok untuk kita gunakan ketika ingin membuat mock object.
* Namun, perlu diperhatikan, jika desain kode program kita jelek, akan sulit untuk melakukan mocking, jadi pastikan kita melakukan pembuatan desain kode program kita dengan baik.
* Mari kita buat contoh kasus di Package "entity, repository, dan service".

## J.2. Aplikasi Query Ke Database 
* Kita akan coba contoh kasus dengan membuat contoh aplikasi golang yang melakukan query ke database.
* Dimana kita akan buat layer Service sebagai business logic, dan layer Repository sebagai jembatan ke database.
* Agar kode kita mudah untuk di test, disarankan agar membuat kontrak berupa interface.
 
# H. Benchmark 
* Selain unit test, Go-Lang testing package juga mendukung melakukan benchmark.
* Benchmark adalah mekanisme menghitung kecepatan performa kode aplikasi kita.
* Benchmark di Go-Lang dilakukan dengan cara secara otomatis melakukan itearsi kode yang kita panggil berkali-kali sampai waktu tertentu.
* Kita tidak perlu menentukan jumlah iterasi dan lamanya, karena itu sudah diatus oleh testing.B bawaan dari testing package.

## H.1. Testing B 
* testing.B adalah struct yang digunakaan untuk melakukan benchmark.
* testing.B mirip dengan testing.T, terdapat function Fail(), FailNow(), Error(), Fatal() dan lain-lain.
* Yang membedakan, ada beberapa attribute dan function tambahan yang digunakan untuk melakukan benchmark.
* Salah satunya adalah attribute N, ini digunakan untuk melakukan total iterasi sebuah benchmark.

## H.2. Cara Kerja Benchmark 
* Cara Kerja benchmark di Go-Lang sangat sederhana.
* Gimana kita hanya perlu membuat perulangan sejumlah N attribute.
* Nanti secara otomatis Go-Lang melakukan eksekusi sejumlah perulangan yang ditentukan secara otomatis, lalu mendeteksi berapa lama proses tersebut
  berjalan, dan simpulkan performa benchmark nya dalam waktu.

## H.3. Benchmark Function 
* Mirip seperti unit test, untuk benchmark pun, di Go-Lang sudah ditentukan nama function nya, harus diawali dengan kata Benchmark, misal BenchmarkHelloWorld, BenchmarkXxxx
* Selain itu, harus memiliki parameter (b *testing.B)
* Dan tidak boleh mengembalikan return value.
* Untuk nama file benchmark,sama seperti unit test, diakhiri dengan_test, misal hello_world-test.go

## H.4. Menjalankan Benchmark 
* Untuk menjalankan seluruh benchmark di module, kita bisa menggunakan perintah sama seperti test, namun ditambahkan parameter bench : go test -v -bench=.
* Jika kita ingin menjalankan benchmark tanpa unit test, kita bisa gunakan perintah : go test -v -run=NotMathUnitTest -bench=.
* Kode diatas selain menjalankan benchmark, akan menjalankan unit test juga, jika kita hanya ingin menjalankan benchmark tertentu, kita bisa gunakan perintah : go test -v -run=NotMathUnitTest -bench=BenchmarkTest
* Jika kita menjalankan bencchmark di root module dan ingin semua module dijalankan, kita bisa gunakan perintah : go test -v -bench=../...

## H.5. Table Benchmark  
* Sama seperti di uniit test, programmer Go-Lang terbiasa membuat table benchmark juga
* Ini digunakan agar kita bisa mudah melakukan performance test dengan kombinasi data berbeda-beda tanpa harus membuat 
  Banyak benchmark function.

