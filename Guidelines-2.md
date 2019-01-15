TEST
1.	Gunakan Katalon Terbaru, upgrade akan didiskusikan.
2.	“Test Cases” : Folder Structure 
a.	Terdiri dari 2 folder utama: Screens dan Scenarios (Screens berisi flow aplikasi pada halaman tersebut, sedangkan Scenarios berisi flow urutan Screen yang dijalankan)
b.	Struktur Folder pada Screens WAJIB sama dengan struktur folder “Object Repository”
c.	Penamaan Screens oleh QC
d.	Penamaan Scenario oleh QC
e.	Pengelompokan setiap Screens berdasarkan Submenu Utama
f.	Pengelompokan Scenario ditentukan sendiri oleh QCx

3.	“Test Cases” : Setiap Scenario 
a.	Scenario terdiri dari pemanggilan test screen dan prepossessing sederhana. Sederhana berarti Scenario dapat dengan mudah dibaca dan dipahami. 
b.	Pada Katalon, setiap pemanggilan test case dapat disertai dengan parameter. 
Contoh: WebUI.callTestCase(findTestCase('Screens/…'), [“param1”:”value1”] , FailureHandling.STOP_ON_FAILURE).
Fitur ini dapat digunakan dengan membuat sebuah Screens yang membutuhkan parameter yang dikirim, sehingga script menjadi lebih dynamic.
c.	Penjelasan singkat suatu scenario sebaiknya diletakkan di …. (Description/Comment)

4.	 “Test Cases” : Setiap Screens
a.	Gunakan database LiTT untuk menyimpan data-data yang dibutuhkan untuk Testing.
b.	Saat membuat table untuk suatu testing, siapkan kemungkinan Parallel Run (Suatu running scenario yang bergantung pada data di database tidak akan terganggu oleh running scenario lain) Minimalkan pembuatan table baru. Penamaan table sebaiknya didiskusikan.
c.	Jika suatu screen memiliki 2 atau lebih flow Scenario, apa yang harus dilakukan?
i.	Jika perbedaan hanya pada parameter, dan jumlah parameter tersebut sedikit, gunakan pemanggilan test case disertai parameter. Contoh: Login
ii.	Jika perbedaan terlalu banyak, pisahkan flow pada file tersendiri. Contoh: halaman yang jika Role-nya berbeda maka elemen nya berbeda. 
d.	Gunakan selalu Keywords untuk task yang berulang(Contoh: select DB, Extract data tanggal, string manipulation)
e.	Test Cases memiliki limit character dan nested
f.	Fitur “Variables” pada Katalon tidak perlu dipergunakan

5.	“Object Repository”:
a.	Struktur Folder pada  “Object Repository” WAJIB sama dengan struktur folder “Test Cases - Screens”
b.	Setiap object harus menggunakan Xpath 

6.	“Test Suites”:  Struktur Folder seharusnya sederhana, karena pada “Test Cases – Scenario” telah memilik struktur secara detail.
7.	“Data Files”: Gunakan fitur “Database Data” saja, abaikan yang lain.
8.	 “Keywords”:
a.	Keywords General akan digunakan sebagai master Keywords
b.	Penamaan keywords sebaiknya sesuai fungsi yang dilakukan.
c.	Keywords bisa memiliki return value (Seperti function)
d.	
9.	 “Reports” : Tambahkan /Reports/ pada .gitignore
