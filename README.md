# source-Scraper-contact-group-WhansApp
## Ekstraksi Menggunakan Script JavaScript

Ini adalah metode "hacker-style" yang sangat efektif untuk mengekstrak data dari WhatsApp Web tanpa perlu instalasi aplikasi tambahan.

Cara Kerjanya:
- Anda membuka WhatsApp Web di browser
- Membuka grup yang ingin direkap
- Buka Developer Tools (F12)
- Jalankan script JavaScript khusus yang akan "membaca" DOM/halaman web dan mengekstrak semua nomor telepon anggota grup


### 📋 LANGKAH YANG BENAR:
1. Buka grup di WhatsApp Web
2. Klik nama grup → Klik "Lihat semua (184 lainnya)"
3. Tunggu popup muncul → Scroll sampai bawah popupnya
4. Buka Developer Tools (F12) → Console
5. Paste script di atas → Enter
6. Data akan muncul di console

#### 🎲 SCRIP CODE COPY PASTE:
```
// QUICK POPUP EXTRACTOR
function quickPopupExtract() {
    // Ambil semua teks dari popup anggota
    const allText = document.body.innerText;
    
    // Cari semua nomor dengan berbagai format
    const numbers = allText.match(/(62|08|\+62)[\d\s\-]{10,15}/g) || [];
    
    // Bersihkan dan format
    const cleanNumbers = [...new Set(numbers)]
        .map(num => num.replace(/[^\d]/g, ''))
        .map(num => num.startsWith('0') ? '62' + num.substring(1) : num)
        .filter(num => num.startsWith('62') && num.length >= 10);
    
    console.log('🚀 QUICK EXTRACTION:');
    console.log('Found:', cleanNumbers.length, 'members');
    console.log('='.repeat(40));
    cleanNumbers.forEach((n, i) => console.log(`${i+1}. ${n}`));
    
    return cleanNumbers;
}

// Jalankan
quickPopupExtract();
```
### 🔧 PEMBERSIHAN DATA OTOMATIS:
Saya akan membersihkan data ini dengan:
- Menghapus duplikat

- Memastikan format 62xxxxxxxxxx

- Validasi panjang nomor

```
// Data mentah dari hasil ekstraksi
const rawData = [
    "6282363005893", "6282139456395", "6288276477014", "62882019733862", 
    "6281573488873", "6285691781835", "6283869632986", "6288976064734",
    "6289657578450", "6281578627778", "6285212539871", "62895397510055",
    // ... (semua data lainnya)
];

// Proses pembersihan
const cleanData = [...new Set(rawData)]
    .map(phone => {
        // Hapus karakter non-digit
        let clean = phone.replace(/[^\d]/g, '');
        // Normalize ke format 62
        if (clean.startsWith('0')) {
            clean = '62' + clean.substring(1);
        } else if (clean.startsWith('8')) {
            clean = '62' + clean;
        }
        return clean;
    })
    .filter(phone => {
        // Filter hanya nomor yang valid
        return phone.startsWith('62') && 
               phone.length >= 10 && 
               phone.length <= 15;
    })
    .sort(); // Urutkan

console.log('📊 HASIL PEMBERSIHAN:');
console.log('Data mentah:', rawData.length, 'nomor');
console.log('Setelah dibersihkan:', cleanData.length, 'nomor unik');
console.log('='.repeat(50));
console.log('📋 DATA BERSIH:');
cleanData.forEach((phone, index) => {
    console.log(`${index + 1}. ${phone}`);
});
```

#### 💾 UNTUK MENYIMPAN DATA:
1. Copy semua teks dari output console

2. Paste ke file .txt dan simpan sebagai anggota_grup.txt

3. Atau paste ke Excel/Google Sheets untuk pengolahan lebih lanjut

Data sudah siap digunakan untuk:

- ✅ Broadcast WhatsApp

- ✅ Database marketing

- ✅ Backup anggota grup

- ✅ Analisis statistik

