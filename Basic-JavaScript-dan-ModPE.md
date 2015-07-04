# Basic JavaScript dan ModPE
Pertama, marilah kita bahas soal basic script syntax, Script biasanya tersusun dari beberapa function komplit.<Br> Function adalah sesuatu yang akan dioperasi atau dijalankan oleh pembaca script, contohnya BlockLauncher untuk MCPE.<Br>
Inilah contoh Function : 
```javascript
function newLevel() {
// Konten untuk function
clientMessage("Hay, Selamat Datang di World");
}
```
Code yang beawal dengan // tidak akan di execute sampai line selanjutnya, dan code yg di awali dengan /* dan diakhiri dengan */ juga tidak akan di execute/dijalankan, kita menyebut ini dengan 'Comments'.<br><br>

Nama function bisa apa saja yang mau kamu gunakan, tapi ada beberapa function yang akan dijalanakan langsung dari blocklauncher, function itu adalah 'Hook', function yg telah langsung disediakan oleh blocklauncher. Bagaimana jika function tersebut bukan Hook ? akan dijelaskan nanti.<br><br>

function newLevel() hook yang dijalankan ketika player memasuki world, ataupun membuat world baru, daftar dari function hook ada di wiki ini > <br> <br>

Didalam function, ada tugas, tugas menjalankan sebuah perintah atau aksi, misalnya clientMessage("Selamat Datang"), maka akan keluar kata Selamat Datang, sebuah function hook harus diakhiri dengan titik koma ";", contoh peletakan titik koma di sebuah function : clientMessage("Hay"); atau bsa juga print("Aaa"); Ada beberapa pembaca script yg tidak memerlukan tanda ";" diakhir function, tpi memakai tanda ";" diakhir function sangat disarankan untuk praktik dalam pembelajaran :) <br><Br>
***