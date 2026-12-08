#3 Penjelasan mengenai JS dengan kata kata sendiri ;

Haloo teman – teman, saya zidan kalian bisa panggil saya zidan,

disini saya akan memberikan sebuah materi atau penjelasan singkat tentang beberapa kode” daftar belanja sederhana

disini saya akan menjelaskan beberapa fungsi dari kode daftar belanja secara sederhana dan singkat, baikk marii kitaa mulai

Kode pertama ialah bisa dibilang tempat / wadah untuk bikin daftar belanja, dan kode nya seperti ini ;

```javascript
class DaftarBelanja {    
  constructor() {
    this.items = [];    
    this.total = 0;
  }
```

Potongan kode “this.items = [] “ untuk daftar barang, awalnya kosong lalu untuk kode “this.total = 0” untuk total harga, awalnya nol

Kode kedua ialah untuk nambah barang dari daftar barang belanja

```javascript
  tambah(nama, harga, qty = 1) {
    const item = { nama, harga, qty, subtotal: harga * qty };
    this.items.push(item);
    this.total += item.subtotal;
    return this;
  }
```

Pada kode tersebut Kita kasih nama, harga, dan jumlah (qty).potongan kode “qty” itu berfungsi kalau jumlahnya nggak diisi, dianggap 1 

dan karena ditulis qty = 1, namanya parameter default /  parameter dengan nilai bawaan, lalu pada kode  subtotal itu harga dikali jumlah 

push berfungsi untuk masukin barang ke urutan paling belakang, terus totalnya ditambah lalu untuk “return this;” berfungsi mengembalikan objek itu sendiri/daftar belanja yang sedang dipakai supaya method bisa dirangkai

Kode ketiga ialah untuk hapus barang 

```javascript
  hapus(nama) {
    const idx = this.items.findIndex(i => i.nama === nama);
    if (idx !== -1) {
      this.total -= this.items[idx].subtotal;
      this.items.splice(idx, 1);
    }
    return this;
  }
```

idx itu nomor posisi barang, dihitung dari 0. findIndex nyari barang yang namanya cocok Kalau nggak ketemu, hasilnya -1, 

jadi isi if dilewati. Kalau ketemu, total dikurangi dulu, baru barangnya dibuang pakai splice dengan kode “splice(idx, 1)” yaitu untuk buang 1 barang di posisi idx,

jadi pada kode tersebut secara singkat seperti kurangi total dulu, baru hapus. kalau kebalik, data yang mau dikurangin udah hilang

kode keempat adalah untuk menampilkan hasil rincian daftar belanja

```javascript
  tampilkan() {
    this.items.forEach(i => {
      console.log(`${i.nama} x${i.qty} = Rp${i.subtotal}`);
    });
    console.log(`Total: Rp${this.total}`);
  }
}
```

Pada kode “forEach” berfungsi untuk ambil barang satu per satu,

dan code “console.log(`${i.nama} x${i.qty} = Rp${i.subtotal}`);” kode itu berfungsi untuk mencetak rincian satu barang ke console: nama, jumlah, dan subtotalnya 

lalu “console.log” berfungsi sebagai cetak ke layar console yang menampilkan seluruh rincian daftar belanja 

Itulah penjelasan singkat dari saya mengenai pembelajaran kode Js dan rangkumanya dari ke 4 kode tersebut yang saling terhubung dan fungsi nya masing masing

mulai dari method tambah tugasnya masukin barang, method hapus tugasnya buang barang dan yang terakhir ada method tampilkan untuk cetak daftar daftar barang
