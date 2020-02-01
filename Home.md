Nama: Yuki Kirana

Kelas: IF - 7B

NIM: D11161065

Install dan Konfigurasi Suricata di Debian Server dan Attack Server Menggunakan Metode Brute Force Dengan Tools Hydra di Kali Linux

-> Install Suricata

Pertama, perbarui repositori dengan perintah berikut:

apt-get update

Selanjutnya, download versi stabil terbaru dari Suricata dari situs. Jika tidak, Anda dapat mengunduhnya langsung dengan perintah berikut:

wget https://www.openinfosecfoundation.org/download/suricata-3.2.tar.gz

Setelah download selesai, ekstrak file yang didownload dengan perintah berikut:

tar -xvzf suricata-3.2.tar.gz

Selanjutnya, Ubah direktori ke suricata-3,2 dan bangun Suricata dengan kemampuan IDS dengan perintah berikut:

cd suricata-3.2

./configure --enable-nfqueue --prefix=/usr --sysconfdir=/etc --localstatedir=/var

Selanjutnya, instal Suricata dengan menjalankan perintah berikut:

make

make install

Selanjutnya, instal file konfigurasi default suricata dengan perintah berikut:

make install-conf

-> Konfigurasi Suricata

Suricata tidak berguna tanpa aturan, jadi Anda juga perlu menginstal set aturan Suricata IDS. Anda dapat menginstal semua rangkaian aturan dengan menjalankan perintah berikut di dalam direktori sumber Suricata:

make install-rules

Anda dapat melihat semua set aturan yang terinstal di dalam direktori /etc/suricata/rules:

ls /etc/suricata/rules/

Setelah semua set aturan diinstal, Anda perlu mengkonfigurasi suricata dengan mengedit file /etc/suricata/suricata.yaml:

nano /etc/suricata/suricata.yaml

Di bawah bagian var, Anda akan perlu untuk mengubah beberapa variabel penting seperti HOME_NET dan EXTERNAL_NET. Anda dapat mengubah variabel tersebut sesuai persyaratan infrastruktur Anda:

HOME_NET: "[45.77.246.82]"

EXTERNAL_NET: "!$HOME_NET"

Simpan dan tutup berkas setelah Anda selesai.

Catatan: HOME_NET adalah alamat IP atau blok jaringan jaringan yang ingin Anda Pertahankan dan 45.77.246.82 adalah alamat IP Suricata server. Suricata akan waspada pada serangan ke HOME_NET.

Selanjutnya, buat file Test. Rules di dalam direktori /etc/suricata/rules.

nano /etc/suricata/rules/test.rules

Tambahkan aturan berikut:

alert icmp any any -> $HOME_NET any (msg:"ICMP connection attempt"; sid:1000002; rev:1;)

alert tcp any any -> $HOME_NET 23 (msg:"TELNET connection attempt"; sid:1000003; rev:1;)

Aturan di atas akan menghasilkan peringatan dalam file /var/log/suricata/fast.log ketika seseorang mencoba ping atau Telnet ke server.

Selanjutnya, Anda juga akan perlu menentukan path file aturan ini di suricata.yaml:

nano /etc/suricata/suricata.yaml

Di bawah bagian Rule-Files, tambahkan baris berikut:

- test.rules

Untuk menjalankan Suricata dalam mode hidup dengan menggunakan perintah berikut:

/usr/bin/suricata -D -c /etc/suricata/suricata.yaml -i ens3


-> Pengertian Brute Force

Brute force merupakan algoritma yang memecahkan masalah dengan sangat sederhana, langsung, dan dengan cara yang jelas/lempang. Penyelesaian permasalahan password cracking dengan menggunakan brute force akan menempatkan dan mencari semua kemungkinan password yang masuk karakter dan panjang passwword tertentu.

-> Pengertian Hydra

Hydra adalah tool untuk melakukan hacking password dengan menggunakan brute force, yaitu menggunakan banyak kamus yang berisikan untuk melakukan kemungkinan pada password atau username yang digunakan.

-> Uji Coba Tools Hydra

Testing IP

Hal pertama ialah kita akan test IP Address server yang akan kita hack. Dengan cara PING ip address tujuan. Tujuannya untuk melihat apakah server tersebut aktif atau tidak, sehingga kita dapat melanjutkan langkah selanjutnya

Scaning port

Pada langkah ini kita akan chek port yang terbuka dari server. kita akan mendapatkan port yang terbuka dari server, seperti pada gambar terlihat port ssh dengan state open , Port 22 ini yang nantinya kita akan gunakan dalam hack dengan menggunakan tool hydra. Cara scaning port dengan linux yaitu: nmap ip address tujuan

nmap 45.77.246.82

Melakukan Teknik Brute Force

Kemudian kita akan memulai teknik brote force dengan tool hydra. Hydra adalah tool untuk melakukan hacking password dengan menggunakan brute force, dengan anda menggunakan banyak kamus yang berisikan password atau username, dan kalian bisa membuat world list dinotepad yg berisi username dan password server. Berikut ini perintah yang akan digunakan:

Hydra –L (sources kamus username) –P (sources kamus password) IP tujuan SSH

Hydra -L Username.txt -P Password.txt 45.77.246.82 SSH

Menggunakan –L dan –P karena kita sebelumnya belum mengetahui username dan pasword, sehingga kita menggunakan huruf besar. –L yang nantinya akan mengecek username sedangkan –P yang nantinya akan mengecek password.

-> Sesudah mendapatkan Username dan Password Server lalu kita cek disuricatanya apakah Lognya ada atau tidak

Untuk melihat Lognya dengan menggunakan perintah:

cat /var/log/suricata/fast.log

Nanti Outputnya seperti ini kalau Lognya ada

01/26/2020-02:17:11.007193 [**] [1:2019876:4] ET SCAN SSH BruteForce Tool with fake PUTTY version [**] [Classification: Detection of a Network Scan] [Priority: 3] {TCP} 49.88.112.113:27808 -> 45.77.246.82:22

01/26/2020-03:47:45.693817 [**] [1:2019876:4] ET SCAN SSH BruteForce Tool with fake PUTTY version [**] [Classification: Detection of a Network Scan] [Priority: 3] {TCP} 49.88.112.113:50846 -> 45.77.246.82:22