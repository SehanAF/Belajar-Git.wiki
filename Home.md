
# Agenda
1. Pengenalan Version Control
2. Pengenalan Git
3. Repository
4. The Three Tree
5. Working Directory
6. Staging Index
7. Commit
8. Reset Commit
9. Dan lain-lain

# A. Sebelum Ada Version Control System **(Materi Teori)**
1. Saat kita mengerjakan pekerjaan, kita sering sekali melakukan revisi. Misal saja kita membuat dokumen proposal atau skripsi.
2. Biasanya kita akan simpan dokumen pertama dengan nama document_1, setelah mendapat revisi, kita akan simpan dengan nama document_2, jika masih ada reivisi, kita akan simpan dengan nama document_3, dan seterusnya.
3. Kenapa kita lakukan hal tersebut? Agar kita bisa menegtahui perubahan yang terjadi antar ervisi document, dan jika sewaktu-waku kita perlu menggunakan revisi yang sebelumnya, kita bisa menggunakannya dengan mudah.

## A.1. Version Control System
1. Version Control adalah sebuah system yang merekam perubahan pada file dari waktu ke waktu, sehingga kita bisa melihat versi sebelumnya jika diinginkan.
2. Version Control sangat populer dikalangan programmer, karena programmer selalu membuat kode program dalam bentuk kode tulisa. Dengan version control, programmer bisa merekam semua perubahan yang terjadi, sehingga jika terjadi kesalalhan, programmer bisa dengan mudah kembali ke versi sebelumnya.
3. Tapi tidak hanya untuk file dalam bentuk text, jika misal kita adalah seorang Grapic Designer, kita juga biisa memanfaatkan Version Control untuk merekam perubahan dari file gambar atau layput, sehingga kita tidak perlu membackup tiap perubahan secara manual.

## A.2. Tipe Version Control
1. Secara garis besar, version control dibagi menjadi 3 jenis :
> Local Version Control,
> Centralized Version Control, dan
> Distributed Version Control

## A.3. Local Version Control
1. Local version control merupakan version control yang berjalan hanya di local komputer.
2. Pendekatan ini biasa digunakan karena sederhana dan tidak buth server, karena semua riwayat pekerjaan disimpan di local komputer.
3. Setiap perubahan versi yang terjadi pada file hanya disimpan di local komputer.

## A.4. Diagram Local Version Control
![Screenshot_2022-08-14-09-03-43-735_com google android youtube](https://user-images.githubusercontent.com/106533701/185744711-b6dde4a9-5a85-4458-a9b2-9ecc802c53d2.jpg)

## A.5. Centralized Version Control
1. Masalah yang terjadi pada Local Version Control adalah, jika komputer rusak, maka seluruh data bisa hilang.
2. Selain itu agak sulit untuk berkolaborasi dengan pengguna lain Centralized Version Control.
3. Crealized Version Control menyimpan seluruh data revisi di Server.
4. Pengguna bisa mengakses data ke Server untuk melihat file.
5. Kekurangannya adalah, jika pengguna offlien, mereka tidak bisa melihat riwayat file karena semua riwayat hanya ada di Server.
6. Jika Server down, maka seluruh pengguna tidak bisa melakukan perubahan dan mmelihat revisi file.
7. Contoh Centralized Version Control adalah Subversion.

## A.6. Diagram Centralized Version Control
![Screenshot_2022-08-14-09-03-57-411_com google android youtube](https://user-images.githubusercontent.com/106533701/185744694-f1f731fc-802c-4152-832c-bbd71a4897c4.jpg)

## A.7. Distributed Version Control
1. Distributed Version Control adalah alternatif lain dari Centralized Version Control.
2. Dalam DVCs, client tidak hanya mengambil file versi terakhir, namun seluruh riwayat revisi di copy seluruhnya.
3. Hal ini menjadikan jika terjadi masalah dengan Server, client masih tetap bekerja, memanipulasi file, sampai melihat riwayat perubahan.
4. Bahkan dalam DVCs, Server bisa lebih dari satu, karena tiap server isinya sama, full backup data.
5. Contoh DVCs adalah Git, Mercurial dan lain-lain.

## A.8. Diagram Crentralized Version Control
![Screenshot_2022-08-14-09-04-24-220_com google android youtube](https://user-images.githubusercontent.com/106533701/185744632-183c773b-c17a-4455-879f-63994c338ff9.jpg)

## A.9. Distributed Version Control
1. Distributed Version Control adalah alternatif lain dari Centralized Version Control.
2. Dalam DVCs, Client tidak hanya mengambil file versi terakhir, namun seluruh riwayat revisi di copy seluruhnya.
3. Hal ini menjadikan jika terjadi masalah dengan Server, client masih tetap bekerja, memanipulasi file, sampai melihat riwayat perubahan.
4. Bahkan dalam DVCs, Server bisa lebih dari satu, karena tiap server isinya sama, full backup data.
5. Control DVCs adalah Git, Mecurial dan lain-lain

## A.10. Diagram Distributed Version Control.
![Screenshot_2022-08-14-09-04-35-329_com google android youtube](https://user-images.githubusercontent.com/106533701/185744605-32fe6b63-b89e-48f2-a948-dfabadf847f2.jpg)

## A.11. Sejarah Git 
1. Git muncul dengan latar belakang OpenSource project Linux Kerne.
2. Tahun 1991-2002, Linux Kernel di develop hanya dengan memanfaatkan patch dan archived files
3. Tahun 2002, Linux Kernel mulai menggunakan DVCs bernama BitKeeper
4. Di tahun 2005, hubungan antara perusahaan pemilik BitKeeper dengan komunitas Linux Kerner kurang baik, sehingga pembuat Linux, Linus Torvalds mulai membuat DVCs sendiri.
5. Git Pertama kali diperkenalkan tahun 2005, semakin kesini Git semakin populer dan sekarang menjadi DVCs yang paling populer di dunia.
6. Git sangat cepat, ringan dan baik dalam me-manage projext dengan ukuran besar.

## A.12. Pengenalan Git
1. Jadi, Git adalah salah satu DVCs yang ada.
2. Git tidak membutuhkan server untuk melakukan perubahan atau melihat riwayat revisi, hal ini dikarenakan dalam Git, semua riwayat project akan selalu di duplikat, baik itu di server ataupun di local komputer.
3. Artinya sebenarnya Git juga bisa digunakan sebagai Local Version Control.
4. Setiap perubahan yang terjadi di Git akan selalu dibuat signature (tanda) nya menggunakan algoritma hashing SHA-1. Hal ini menjadikan perubahan sekecil apapun pasti bisa dideteksi oleh git.
5. Semua hal yang terjadi di git secara otomatis akan di catat, hal ini menjadikan perubahan apapun di Git, pasti selalu bisa dikembalikan ke versi sebelumnya.

## A.13. Memastikan Git Berjalan
1. Git merupakan aplikasi berbasis terminal/command line, oleh karena itu, untuk menggunakan Git, kita perlu membuat terminal/command line.
2. Untuk mengecek versi Git yang terinstall di local komputer kita, kita bisa gunakan perintah: git --version

## A.14. Repository
1. Repository merupakan sebutan project di Git.
2. Kita bisa membuat folder kosong atau folder yang sudah berisi file, lalu membuatnya sebagai Git Repository.
3. Atau kita bisa melakukan clone Git Repository yang sudah ada dari Server Git.

## A.15. Kode : Git Init (Gambar)
![Screenshot_2022-08-14-09-06-26-370_com google android youtube](https://user-images.githubusercontent.com/106533701/185744460-bd812f50-ae67-40f9-98bc-4b132595f85c.jpg)

## A.16. Praktek (gambar)
![Screenshot_2022-08-14-09-06-40-767_com google android youtube](https://user-images.githubusercontent.com/106533701/185744470-cf052906-c4db-4a75-9e10-d76b010cbf94.jpg)

## A.17. Kode : Git Status (Gambar)
![Screenshot_2022-08-14-09-06-45-850_com google android youtube](https://user-images.githubusercontent.com/106533701/185744487-638d633f-97fc-4a39-a64f-2a95a9eb04b8.jpg)

## A.18. Praktek (gambar)
![Screenshot_2022-08-14-09-07-07-745_com google android youtube](https://user-images.githubusercontent.com/106533701/185744513-20aaa536-7405-4976-b9d7-fa8a291f662e.jpg)

## A.19. The Three States
1. Harap diperhatikan, ini adalah hal utama yang wjib dimengerti di Git agar selanjutannya bisa mengerti dengan baik.
2. Git memiliki tiga state terhadap file kita: modified, staged, dan committed.
3. Modified artinya kita mengubah(menambah, mengedit, menghapus) file, namun belum disimpan secara permanen ke repository.
4. Staged artinya kita menandai modifikasi yang kita lakukan terhadap file akan disimpan secara permanen ke repository.
5. Committed artinya data sudah aman disimpan di repository.

## A.20. Three Selection
1. Tiga state sebelumnya di dalam Git dilakukan di section yang berbeda-beda, yaitu Working Directory, Staging Area dan Repository.
2. Saat kita melakukan modifikasi file, itu dilakukan di working directory.
3. Staging Area merupakan section dimana file sudah disiapkan untuk disimpan secara permanen, di Staging Area semua informasi perubahan file akan disimpan.
4. Repository merupakan tempat dimana semua file dan database riwayat  versi file disimpan.

## A.21. Diagram Three Tree (Gambar)
![Screenshot_2022-08-14-13-14-22-698_com google android youtube](https://user-images.githubusercontent.com/106533701/185744743-98bddd91-c99a-45f5-9db7-4f92d0a6be62.jpg)

## A.22. Workflow
1. Sekarang kita sudah tahu tentang arsitektur Three Tree, sekarang pertanyaannya, bagaimana alur kerja menggunakan Git.
2. Secara sederhaa, setiap perubahan akan kita lakukan di working directory.
3. Jikka ada yang mau kita siapkan untuk disimpan secara permanen, kita akan bawa perubahan tersebut ke staging index.
4. Selanjutnya, kita bisa melakukan penyimpanan versi baru secara permanen ke repository.

## A.23. Snapshot
1. Pada materi sebelumnya kita selalu menyebutkan versi pada perubahan file.
2. Sebenarnya perubahan yang dilakukan bisa jadi dilakukan secara bersaman untuk beberapa file, hal ini berarti sebenarnya tidak ada yang namanya versi file, hal ini berarti sebenarnya tidak ada yang namanya versi file.
3. Semua perubahan yang terjadi akan diremakn, dan kita sebut namanya adalah snapshot.
4. Snapshot berisikan semua perubahan yang terjadi disemua file yang kita commit.
5. Setiap snapshot akan menghasilkan has.

## A.24. Hash
1. Setiap snapshot yang kita lakukan, semua akan menghasilkan hash sebagai identitas snapshot nya.
2. Has meruapakan checksum untuk menghitung perubahan yang terjadi.
3. Giti menggunakan algoritma SHA-1 untuk menghitung hash.
4. Hash dibutuhkan untyj menjaga data integrity, sehingga tidak tiap snapshot yang sudah kita lakukan tidak bisa diubah, hal ini karena akan secara otomatis merusak hash yang sudah dibuat.
5. Contoh hash Git :12321832jkj41k0dda9sd2n198821fdafao

## A.25. Diagram Snapshot(gambar)

## A.26. Perhitungan Hash
* Perhitungan has dilakukan tidak hanya dari perubahan file,
* Namun juga dari parent, author dan message.
* Artinya perubahan yang terjadi pada snapshot sebelumnya, maka akan menimbulkan efek bereantai, karena semua has selanjutnya akan berubah.
* Oleh karena itu, hal tersebut tidak bisa dilakukan di Git.

## A.27. HEAD
* HEAD meruapakan pointer menuju hash yang paling akhir.
* Karena kadang sangat menyulistkan jika harus menuliskan has value, jika kita akan menuju ke has paling baru, kita bisa gunakan kata HEAD.

## A.28. Diagram HEAD (Gambar)

# B. Menambah File **(Materi Praktek)**
* Untuk menambah file baru ke Repository, kita cukup tambahkan file nya saja
* Secara otomatis file yang kita tamabahkan awalanya akan berada di working directory
* Secara defaul saat menambah file baru, file tersebut tidak akan di track perubahannya
* Agar perubahan di track, kita harus pindahkan dari working directory ke staging index.

## B.1. Kode : Untracked Files (gambar)

## B.2. Kode : Memindahkan ke Staging Index (gambar)

## B.3. Kode : Commit ke Repository (gambar)

## B.4. Mengubah File 
* Untuk melakukan perubahan file, kita cukup lakukan perubahan file terhadap file yang sudah ada di Repository
* Secara otomatis git bisa mendeteksi perubahan
* Sama seperti dengan menambahkan file, jika perubahan ingin kita simpan secara permanen, kita bisa pinsahkan ke staging index, lalu commit ke Repository.

## B.5. Kode : Git Status (gambar)

## B.6. Melihat Perubahan File
* Ketika kita melakukan perubahan, Git secara otomatis mendeteksi bahwa file tersebut berubah
* Jika kita ingin melihat perubahan terjadi, kita juga bisa menggunakan Git untuk melihat perubahannya dengan perintah : **git diff**

## B.7. Kode : Melihat Perubahan File (gambar)

## B.8. Praktek (gambar)

## B.9. Menghapus File
* Untuk file di Repository, kita cukup lakukan delete file nya di folder nya
* Secara otomatis Git akan menedeteksi file yang hilang
* Sama seperti menambah dan menghapus, jika ingin simpan secara permanen di Repository, kita harus menambahkan operasi tersebut ke Staging Index, lalu commit ke Repository.

## B.10. Kode : Git Status (gambar)

## B.11. Praktek(gambar)

## B.12. Membatalkan Penambahan File
* Jika kita menambah file di Working Directory, mlalu misal kita ingin membatalkan perubahannya
* Caranya cukup sederhana, kita hanya perlu menghapus file tersebut, atau bisa menggunakan perintah : **git clean -f**

## B.13. Praktek (gambar)

## B.14. Membatalkan Perubahan File
* Jika kita ingin membatalkan perubahan file yang telah kita lakukan, kita bisa menggunakan perintah : **git restore namafile**

## B.15. Kode : Git Restore (gambar)

## B.16. Membatalkan Penghapusan File
* Penghapusan file sebenarnya sama dengan perubahan file, jadi jika kita ingin membatalkan penghapusan file, kita bisa gunakan perintah yang sama dengan membatalkan perubahan file : **git restore namafile**

## B.17. Kode : Git Restore (gambar)

## B.18. Praktek (gambar)

## B.19. Membatalkan dari Staging Index
* Perintah gi resore hanya bisa dilakukan untuk membatalkan perubagan yang terjadi di Working Directory
* Artinya jika perubahan terlanjut kita masukkan ke Staging Index, maka untuk membatalkannya tidak bisa kita lakuukan secara langsung dari Staging Index
* Kita perlu mengembalikan posisi dari Staging Index ke Working Directory terlebih dahulu, caranya kita bisa gunakan perintah : **git restore --staged namafile**

## B.20. Kode : Git Restore di Staging Index

## B.21. Membatalkan Yang Sudah di Commit
* Bagaimana jika perubahan yang kita lakukan terlanjut di commit?
* Tidak ada cara yang bisa kita lakukan jika perubahan sudah terlanjut di commit
* Yang bisa kita lakukan adalah dengan dua cara, Rollback Commit atau Revert Commit
* Kedua cara tersebut akan kita bahas di materi sendiri-sendiri.

## B.22. Commit Log
* Git adalah distributed version control, artinya walaupun kita Repository di local komputer kita, semua riwayat perubahan diisimpan di komputer kita
* Kekurangannya menjadi makin lama Repository akan semakin besar ukurannya, namun keuntuungannya, kita bisa melihat semua riwayat commit, atau disebut Commit log
* Untuk melihat Commit Log, kita bisa gunakan perintah : **git log**

## B.23. Kode : Git Log (gambar)

## B.24. Log Sederhana
* Kadang kita hanya ingin melihat commit log message nya saja atau istilahnya adalah versi sederhananya saja
* Untuk melakukan itu, kita bisa gunakan perintah : **git log --oneline**

## B.25. Kode : Git Log Oneline (gambar)

## B.26. Graph 
* Saat nanti kita sudah belajar tentang Git Branching, kadang kita ingin melihat commit log dengan hubungannya dengan commit log sebelumnya
* Hal ini bisa kita lakukan menggunakan perintah : **git log --oneline --graph**

## B.27. Kode : Git Log Graph (gambar)

## B.28. Kode : Contoh Git Graph Kompleks (gambar)

## B.29. Melihat Detail Commit
* Kadang kita ingin melihat detail perubahan yang terjadi pada sebuah commit
* Untuk melakukan itu, kita bisa gunakan perintah : **git show hash**

## B.30. Praktek (gambar)

## B.31. Compare Commit 
* Git memeliki fitur untuk membandingkan antara commit dengan commit lainnya
* Namun jangan sampai salah pengertian, membandingkan disini adalah membandingkan snapshot hasil commit, bukan perubahan yang terjadi antara commit
* Misal pada commit sebelumnya kita pernah menambah file3.txt, namun jika kita bandingkan antara commit pertama dan terakhir (HEAD), hasilnya anyalah perbandingan antara file1 dan file2, tidak ada file3.
* Hal ini dikarenakan membandingkan commit bukanlah membandingkan perubahan yang pernah terjadi, melainkan membandingkan hasil di commit
* Untuk membandingkan commit, kita bisa gunakan perintah : **git diff hash1 hash2**

## B.32. Kode : Git Diff (gambar)

## B.33. Difftool
* Sebelumnya kita udah melakukan pengaturan menggunakan Visual Studio Code untuk melihat diff
* Jika kita ingin menggunakan visual studio code untuk melihat perbedaan antar commit, kita bisa gunakan perintah : **git difftool hash1 hash2**

## B.34. Difftool Visual Studio Code (gambar)

## B.35. Rename File 
* Hal ini yang paling menarik di Git adalah, Git bisa mendeteksi rename file
* Secara sederhana sebenarnya rename file merupakan operasi gabungan antara hapus file, lalu menambah file baru dengan isi yang sama
* Namun Git bisa otomatis mendeteksi jika terjadi perubahan nama file, karena isi file sebagian besar masih sama.

## B.36. Kode : Git Status (gambar)

## B.37. Kode : Git Status di Staging Index

## B.38. Reset Commit 
* Sebelumnya kita sudah tahu membatalkan perubahan, namun bagaimana jikka ternyata perubahan sudah terlanjut kita commit ke Repository??
* Untuk hal seperti itu, kita bisa melakukan reset commiit
* Reset commit merupakan mekanisme dimana kita menggeser HEAD pointer ke posisi commit yang kita mau, artinya commit selanjutnya akan dilakukan pada posisi HEAD baru
* Untuk melakukan reset commit, kita bisa gunakan perintah : **git reset <mode> hash**
* Ada beberapa mode pengaturan melakukan reset commit

## B.39. Diagram Git Reset (gambar)

## B.40. Kode : Git Log (gambar)

## B.41. Mode Git Reset
* **--soft**, memindahkan HEAD pointer, namun tidak melakukan perubahan apapun di Staging Index dan Working Directory.
* **--mixed (default)**,memindahkan HEAD pointer, mengubah Staging Index menjadi sama seperti dengan Repository, namun tidak mengubah apapun di Working Directory.
* **--hard**, memindahkan HEAD pointer, dan mengubah Staging Index dan Working Directory sehingga sama dengan Repository.

## B.42. Kode : Git Log (gambar)

## B.43. Kode : Git Reset Soft (gambar)

## B.44. Rewrite Riwayat Commit
* Jika kita melakukan reset, namun kita belum membuat commit baru
* Kita masih bisa kembali maju lagi ke commit yang paling baru
* Namun jika kita membuat commit baru, secara otomatis commit lama akan ditimpa oleh commit baru.

## B.45. Kode : Git Reset Mixed (gambar)

## B.46. Kode : Git Reset Hard (gambar)

## B.47. Amend Commit 
* Kadang saat sudah melakukan commit, mungkin ada beberapa hal yang terlupakan
* Biasanya kita akan lakukan reet soft ke commit sebelumnya, lalu tambahkan perubahan yang terlupakan, lalu kita lakukan commit ulang
* Hal tersebut bisa dilakukan tanpa manual melakukan reset, caranya bisa menggunakan perintah : **git commit --amend**
* Perlu diingat, amend akan mengubah hash commit karena data perubahan yang di commit bertambah.

## B.48. Versi Sebelumnya
* Kdang kita sering mengalami masalah dengan file yang sudah kita commit ke Repository
* Git memiliki fitur dimana kita bisa melihat versi file pada commit sebelumnya
* Saat kita ambil versi file sebelumnya, file pada commit tersebut akan berada di Staging Index
* Untuk melakukannya, kita bisa gunakan perintah : **git checkout hash--namafile**

## B.49. Kode : Git Status (gambar)

## B.50. Snapshot Sebelumnya
* Git juga memiliki fitur seperti mesin waktu, dimana kita bisa kembali pada snapshot sebelumnya
* Kita bisa tentukan kemana tujuan snapshot kita hanya dengan menggunakan hash commit
* Cara jika kita ingin menuju ke snapshot tertentu, cukup gunakan perintah : **git checkout hash**
* Jika ingin kembali ke paling awal, kita bisa gunakan perintah : **git checkout namabranch**

## B.51. Git Branch
* Materi branching akan dibahas pada course terpisah, namun secara default saat kita membuat Git Repository, maka secara otomatis Git akan membuat branch
* Untuk melihat nama branch saat ini, kita bisa gunakan perintah : **git branch --show-current**

## B.52. Kode : Git Checkout (gambar)

## B.53. Kode : Kembali Ke Commit Terakhir (gambar)

## B.54. Revert Commit 
* Git memiliki fitur revert commit, yaitu fitur untuk membatalkan commit yang sudah kita lakukan dengan cara membuat commit baru yang membatalkan commit sebelumnya
* Misal kita sudah melakukan commit data pebahan dari text Eko menjadi Eka, jika kita revert, secara otomatis akan membuat commit baru dengan melakukan perubahan dari Eka ke Eko.
* Untuk melakukan revert commit, kita bisa gunakan perintah : **git revert hash**

## B.55. Kode : Git Status (gambar)

## B.56. Kode : Git Revert (gambar)

## B.57. Kode : Git Log Setelah Revert (gambar)

## B.58. Ignore
* Kadang saat membuat aplikasi, tidak semua file ingin kita track di Git, contoh sperti file log, hasil kompilasi, kadang itu tidak butuh di track di Git
* Git memiliki fitur ignore, dimana kita bisa meminta Git secara otomatis tidak men-track file di Git
* Caranya kita bisa tambahkan file .gitignore di Repository
* Lalu kita bisa tambahkan tiap baris di file .gitignore berisikan file atau folder yang tidak kita ingin track.

## B.59. Kode : File .gitignore (gambar)

## B.50. Kode : Git Status (gambar)

## B.51. Blame 
* Saat membuat kode program kadang kita ingin tahu, siapa yang menambahkan baris kode program tersebut, dan apa saja yang ditambahkan
* Git memiliki fitur yang bernama blame, ini digunakan untuk mencari tahu, siapa yang menambah perubahan pada file dan juga untuk mengetahui commit nya
* Caranya kita bisa gunakan perintah : **git blame namafile**

## B.52. Kode : Git Blame (gambar)

## B.53. Alias 
* Git memiliki fitur yang bernama alias
* Dengan alias, kita bisa menambah nama perintah lain untuk perintah yang sudah ada di git
* Misal kita bisa menambah perintah co, koomit untuk nama lain dari commit misalnya.
* Atau misal menambah alias logline untuk nama lain dari log --oneline.

## B.54. Kode : Menambah Alias (gambar)

## B.55. Kode : Menggunakan Alias (gambar)


