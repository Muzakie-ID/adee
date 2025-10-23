# Tugas Praktikum: Aplikasi Penjualan Sederhana (Delphi)

Ini adalah program aplikasi penjualan sederhana yang dibuat menggunakan Delphi. Program ini bertujuan untuk menghitung total belanja dan uang kembalian berdasarkan input harga satuan, jumlah barang, dan jumlah uang yang dibayarkan.

[cite_start]Proyek ini dibuat berdasarkan tugas praktikum dari Modul 1 - Dasar Pemrograman[cite: 73, 74].

## 1. Desain Form (Komponen)

Sebelum menambahkan kode, pastikan Anda telah mendesain form dengan komponen-komponen berikut dan mengatur properti **Name**-nya:

* **Input:**
    * `TEdit` untuk "Harga Satuan": Atur **Name** ke `EdHarga`
    * `TEdit` untuk "Jumlah Barang": Atur **Name** ke `EdJumlah`
    * `TEdit` untuk "Input Pembayaran": Atur **Name** ke `EdBayar`
* **Output:**
    * `TLabel` untuk "Total Bayar": Atur **Name** ke `LblTotal`
    * `TLabel` untuk "Kembalian": Atur **Name** ke `LblKembalian`
* **Tombol (Buttons):**
    * `TButton` "New": Atur **Name** ke `BtnNew`
    * `TButton` "Hitung": Atur **Name** ke `BtnHitung`
    * `TButton` "Keluar": Atur **Name** ke `BtnKeluar`

## 2. Kode Program

Klik dua kali pada setiap tombol di desain form Anda untuk membuat *event handler* (procedure), lalu masukkan kode di bawah ini.

### Tombol "Hitung" (BtnHitung)

Kode ini akan dieksekusi ketika tombol "Hitung" diklik. [cite_start]Fungsinya adalah mengambil nilai input, melakukan perhitungan total bayar (harga \* jumlah) dan kembalian (bayar - total), lalu menampilkannya[cite: 85, 86, 88, 89].

```delphi
procedure TForm1.BtnHitungClick(Sender: TObject);
var
  // Deklarasikan variabel untuk menampung nilai
  Harga, Bayar, Total, Kembalian: Real;
  Jumlah: Integer;
begin
  // 1. Ambil nilai dari Edit Box
  // Gunakan StrToFloat untuk mengubah Teks menjadi angka Real
  // Gunakan StrToInt untuk mengubah Teks menjadi angka Integer
  Harga   := StrToFloat(EdHarga.Text);
  Jumlah  := StrToInt(EdJumlah.Text);
  Bayar   := StrToFloat(EdBayar.Text);

  // 2. Lakukan operasi aritmatika
  // Operator * (Perkalian)
  Total := Harga * Jumlah;
  
  // Operator - (Pengurangan)
  Kembalian := Bayar - Total;

  // 3. Tampilkan hasil ke Label
  // Gunakan FormatFloat agar tampilannya sesuai contoh (Rp 10.500,00)
  LblTotal.Caption      := FormatFloat('Rp #,##0.00', Total);
  LblKembalian.Caption  := FormatFloat('Rp #,##0.00', Kembalian);
end;
```

### Tombol "New" (BtnNew)

[cite_start]Kode ini akan membersihkan semua field input dan output, lalu memfokuskan kursor kembali ke field "Harga Satuan" untuk transaksi baru[cite: 80].

```delphi
procedure TForm1.BtnNewClick(Sender: TObject);
begin
  // Kosongkan semua field input
  EdHarga.Text := '';
  EdJumlah.Text := '';
  EdBayar.Text := '';

  // Reset field output
  LblTotal.Caption := 'Rp 0,00';
  LblKembalian.Caption := 'Rp 0,00';

  // Pindahkan kursor (fokus) kembali ke EdHarga
  EdHarga.SetFocus;
end;
```

### Tombol "Keluar" (BtnKeluar)

[cite_start]Kode ini berfungsi untuk menutup form atau aplikasi ketika tombol "Keluar" diklik[cite: 87].

```delphi
procedure TForm1.BtnKeluarClick(Sender: TObject);
begin
  // Perintah untuk menutup form / aplikasi
  Close;
end;
```
