Adalah modul yang menyediakan layanan `banner` untuk menggenerasi banner di front-end. Semua data banner/ads disimpan di tabel `banner`. Modul ini menyediakan layanan `banner` yang bisa diakses dari kontroler atau view dengan perintah `$this->banner->{method}`.

Sampai rilis terakhir, modul ini mendukung 4 tipe banner, yaitu:

1. Banner. Link dan gambar disediakan secara manual.
2. Script. HTML standar.
3. Google Ads. Standar iklan google ads.
4. iFrame. Standar iframe dengan optional `timer`.

## Instalasi

Modul `banner` membutuhkan jQuery terinstal di front-end agar bisa berjalan. Pastikan tambahkan script jQuery pada front-end:

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js">
</script>
```

Selanjutnya tambahkan script `js/friend.js` yang adalah script bawaan miliki modul ini.

```php
<script async src="<?= $this->asset('js/friend.js'); ?>"></script>
```

Pada bagian di mana akan dipasang ads, panggil script di bawah dengan parameter `placement` banner:

```php
...
    <?= $this->banner->single('placement_name'); ?>
...
```

## Pemasangan

Modul banner memberikan opsi pemasangan banner dengan berbagai cara sesuai dengan kebutuhan developer. Sampai saat ini ada 4 cara yang bisa digunakan. Keempat cara tersebut adalah:

### Fungsi Single

Fungsi ini menggenerasi script untuk load ads di mana dia dipanggil. Fungsi `single` menerima satu parameter yaitu nama `placement` banner yang ingin dipasang:

```php
    <?= $this->banner->single('placement'); ?>
```

### Fungsi Single Dengan Template

Fungsi `single` juga menerima parameter kedua yang adalah path ke view yang akan digunakan untuk template banner.

```php
// ./theme/site/banner/ads.phtml
<a href="#link" target="_blank" title="#title">
    <img src="#image" alt="#title">
</a>
```

```php
...
    <?= $this->banner->single('placement', 'banner/ads'); ?>
...
```

Dengan cara ini, banner akan ditampilkan berdasarkan view file `./theme/site/banner/ads.html`. Perhatikan pada template bahwa teks `#link`, `#title`, #image`, dan `#title` akan diganti dengan properti banner.

### Dengan Script

Banner juga bisa ditempatkan dengan menulis standar tag `script` seperti berikut:

```html
<script data-placement="placement" type="application/friend"></script>
```

Dengan tag script dan attribute `data-placement` diisi dengan nama placement banner, dan attribute `type` dengan nilai `application/friend`.

Metode `script` juga menerima attribute `data-callback` yang akan dipanggil ketika ads pada placement ini ada.

### Script Dengan Template

Type script juga bisa menggunakan custom template banner dengan mengisi template banner tersebut didalam tag script seperti berikut:

```html
<script data-placement="placement" type="application/friend">
    <a href="#link" target="_blank" title="#title">
        <img src="#image" alt="#title">
    </a>
</script>
```

Sama seperti pada penggunaan fungsi single dengan template, fungsi ini juga akan mengganti teks `#link` dan lainnya dengan properti banner.

Metode ini juga meneripa placeholder `#template` yang akan menggantinya menjadi default template banner:

```html
<script data-placement="placement" type="application/friend">
    <div class="ads-place">
        <div class="ads-place-header">
            <a href="#close" onclick="removeAds()">x</a>
        </div>
        <div class="ads-place-content">
            #template
        </div>
    </div>
</script>
```

Dengan contoh seperti di atas, placeholder `#template` akan diganti dengan template ads yang paling sesuai dengan type banner.

## Preview Ads

Ada mungkin kebutuhan dimana Anda ingin melihat bagaimana suatu banner terlihat, untuk tujuan ini, Anda bisa menambahkan attribute `data-example` dengan jumlah test banner akan di loop, `data-size` dengan ukuran banner. Lihat contoh di bawah cara penggunaannya:

```php
// dengan tag script
<script data-placement="placement" type="application/friend" data-example="2" data-size="250x50"></script>

// dengan fungsi single
<?= $this->banner->single('placement', null, 2, '250x50'); ?>
```

Dan untuk menampilkannya dari front-end, tambahkan `?friend=1` di URL. Dengan begitu, semua banner akan ditampilkan dengan data dummy.

## Callback

Jika ingin memanggil suatu fungsi javascript ketika banner ada dan selesai ditempatkan, maka tambahan atribut `data-callback` pada tag script, atau parameter kelima pada fungsi single.

```php
// dengan tag script
<script data-placement="placement" type="application/friend" data-callback="friendInit"></script>

// dengan fungsi single
<?= $this->banner->single('placement', null, null, null, 'friendInit'); ?>
```