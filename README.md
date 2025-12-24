# ✈️ Aircraft Parts Tracker

Sistem manajemen inventory part pesawat terpadu dengan fitur lengkap untuk pencatatan masuk/keluar part, laporan stok, dan manajemen pengguna.

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38bdf8)

---

## ✨ Fitur Utama

### 📦 Manajemen Parts
- ✅ Tambah, Edit, Hapus part
- ✅ Informasi: No, Nama Part, Part Number
- ✅ Real-time stock tracking (In/Out/Current)
- ✅ Warna indikator stok (Hijau=Aman, Kuning=Rendah, Merah=Habis)

### 🔄 Transaksi Masuk/Keluar
- ✅ Record part IN (masuk)
- ✅ Record part OUT (keluar) dengan validasi stok
- ✅ Reference Sheet/MDR untuk dokumentasi
- ✅ Catatan tambahan untuk setiap transaksi
- ✅ Tracking user yang melakukan transaksi

### 📊 Laporan & Dashboard
- ✅ Summary inventory lengkap
- ✅ Alert stok rendah (< 5 unit)
- ✅ Alert stok habis (0 unit)
- ✅ Riwayat transaksi terbaru
- ✅ Statistik: Total Parts, Total Stock, Low Stock, Out of Stock

### 👥 Manajemen Pengguna & Role
- ✅ Multi-user dengan berbagai role:
  - **Admin** - Akses penuh (termasuk user management)
  - **Manager** - Nilai Safiana Sari (akses penuh kecuali user management)
  - **PPC** - Sigit Prastiya (akses: parts, transactions, reports)
  - **Produksi** - Reggy Genio (akses: parts, transactions, reports)
- ✅ Admin dapat menambah/edit/hapus user

### 📱 Responsive Design
- ✅ Mobile-friendly (Android/iPhone)
- ✅ Desktop optimized
- ✅ Dark mode support
- ✅ Sidebar navigasi yang intuitif

---

## 🚀 Deployment ke Vercel (Recommended)

### Langkah 1: Siapkan Repository GitHub

```bash
# Initialize git jika belum
git init

# Add semua file
git add .

# Commit
git commit -m "Initial commit: Aircraft Parts Tracker"

# Create repository di GitHub, lalu:
git remote add origin https://github.com/YOUR_USERNAME/aircraft-parts-tracker.git

# Push
git push -u origin main
```

### Langkah 2: Deploy ke Vercel

1. Buka [vercel.com](https://vercel.com)
2. Login atau Sign Up
3. Klik **"Add New Project"**
4. Import repository GitHub Anda
5. Configure settings:
   - **Framework Preset**: Next.js
   - **Root Directory**: `./`
   - **Build Command**: `bun run build`
   - **Output Directory**: `.next/standalone`

### Langkah 3: Setup Environment Variables di Vercel

Di dashboard Vercel project, tambahkan:

```
DATABASE_URL=file:./db/dev.db
```

### Langkah 4: Deploy!

Klik **"Deploy"** dan tunggu beberapa menit. URL akan diberikan oleh Vercel.

---

## 🎯 Cara Presentasi

### Persiapan

1. **Buat akun-akun demo**:
   ```
   Admin:    admin@system.com    / admin123
   Manager:   nilai.sari@company.com / manager123
   PPC:       sigit.prastiya@company.com / ppc123
   Produksi:  reggy.genio@company.com / produksi123
   ```

2. **Siapkan data dummy** untuk demo:
   - 5-10 parts berbeda
   - 10-20 transaksi IN
   - 5-10 transaksi OUT
   - Beberapa dengan stock rendah untuk demo alerts

### Flow Presentasi

#### 1. Introduction (2-3 menit)
- Buka homepage aplikasi
- Login dengan akun **Admin**
- Tunjukkan fitur login dan responsive design

#### 2. Dashboard Overview (2 menit)
- Tunjukkan dashboard dengan statistik
- Jelaskan fitur-fitur utama
- Navigation ke berbagai menu

#### 3. Parts Management (3-4 menit)
- Buka menu **Parts Management**
- **Demo Add Part**:
  - Klik "Add Part"
  - Isi form (No, Name, Part Number)
  - Submit dan tunjukkan di tabel
- **Demo Edit Part**:
  - Klik icon pensil
  - Ubah data
  - Save dan tunjukkan perubahan
- **Demo Delete Part**:
  - Klik icon hapus
  - Konfirmasi delete
- Tunjukkan warna indikator stock

#### 4. Transactions Demo (4-5 menit)
- Buka menu **Transactions**
- **Demo Part IN**:
  - Klik "Record Transaction"
  - Pilih Part dari dropdown
  - Pilih "In (Part Masuk)"
  - Masukkan quantity
  - Isi Reference (Sheet/MDR)
  - Submit dan tunjukkan stock bertambah
- **Demo Part OUT**:
  - Pilih "Out (Part Keluar)"
  - Masukkan quantity
  - Tunjukkan validasi: tidak bisa > stock tersedia
  - Submit dan tunjukkan stock berkurang
- Tunjukkan tabel riwayat transaksi

#### 5. Reports (3-4 menit)
- Buka menu **Reports**
- Tunjukkan dashboard cards:
  - Total Parts
  - Total Stock
  - Low Stock
  - Out of Stock
- Buka tab **Inventory Summary**
- Buka tab **Low Stock Alert**
- Buka tab **Transaction History**
- Jelaskan manfaat untuk monitoring inventory

#### 6. User Management (2-3 menit)
- Login dengan akun **Manager** (bisa akses user management)
- Buka menu **User Management**
- **Demo Add User**:
  - Klik "Add User"
  - Isi name, email, password, role
  - Submit
- Tunjukkan daftar user dengan role badges
- Jelaskan permission untuk setiap role

#### 7. Mobile Demo (2-3 menit)
- Buka di HP atau resize browser
- Tunjukkan mobile layout
- Demo menu hamburger
- Demo form mobile

#### 8. Closing (2 menit)
- Summary fitur-fitur:
  - ✅ Real-time inventory tracking
  - ✅ User role management
  - ✅ Comprehensive reports
  - ✅ Responsive design
  - ✅ Easy to use
- Buka possibility untuk deployment ke production

### Tips Presentasi

✅ **Gunakan data yang relevan** - Gunakan nama part pesawat nyata
✅ **Buat scenarios** - Tunjukkan kasus stok habis, stok rendah, dll
✅ **Highlight benefits** - Efisiensi, tracking, reporting
✅ **Prepare Q&A** - Antisipasi pertanyaan tentang:
   - Deployment
   - Customisasi
   - Integration dengan sistem lain
   - Backup data

---

## 📋 Penggunaan Lokal

### Setup

```bash
# Install dependencies
bun install

# Setup database
bun run db:push

# Seed default users
bun run db:seed

# Start development
bun run dev
```

Buka [http://localhost:3000](http://localhost:3000)

### Akun Default

| Role | Email | Password | Permissions |
|-------|--------|----------|-------------|
| Admin | admin@system.com | admin123 | Penuh |
| Manager | nilai.sari@company.com | manager123 | Penuh (kecuali user management) |
| PPC | sigit.prastiya@company.com | ppc123 | Parts, Transactions, Reports |
| Produksi | reggy.genio@company.com | produksi123 | Parts, Transactions, Reports |

---

## 🛠️ Stack Teknologi

- **Framework**: Next.js 15 dengan App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui
- **Database**: SQLite dengan Prisma ORM
- **State Management**: Zustand
- **Icons**: Lucide React
- **Animations**: Framer Motion

---

## 📁 Struktur Project

```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   │   ├── auth/         # Authentication
│   │   ├── parts/        # Parts CRUD
│   │   ├── transactions/  # Transaction logic
│   │   └── users/        # User management
│   ├── layout.tsx        # Root layout
│   └── page.tsx          # Homepage
├── components/            # React components
│   ├── ui/              # shadcn/ui components
│   ├── Dashboard.tsx      # Main dashboard
│   ├── PartsManagement.tsx
│   ├── Transactions.tsx
│   ├── Reports.tsx
│   ├── UserManagement.tsx
│   └── LoginPage.tsx
├── stores/               # Zustand stores
│   └── authStore.ts      # Authentication state
└── lib/                 # Utilities
    ├── db.ts           # Prisma client
    └── utils.ts        # Helper functions

prisma/
└── schema.prisma           # Database schema
```

---

## 🔐 Fitur Keamanan

- ✅ Password hashing dengan bcryptjs
- ✅ Role-based access control (RBAC)
- ✅ Protected API endpoints
- ✅ Input validation
- ✅ SQL injection prevention (via Prisma)

---

## 📦 Commands

```bash
# Development
bun run dev              # Start dev server

# Database
bun run db:push         # Push schema to database
bun run db:seed         # Seed default users

# Build & Deploy
bun run build            # Build for production
bun run lint             # Check code quality
```

---

## 🎨 Customisasi

### Mengubah Warna Tema
Edit `src/app/globals.css` dan ubah CSS variables:

```css
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    /* ... ubah warna di sini */
  }
}
```

### Menambah Role Baru
Edit `prisma/schema.prisma` dan tambahkan di model User:
```prisma
model User {
  // ...
  role  String @default("staff") // Tambahkan role baru di sini
}
```

---

## 🐛 Troubleshooting

### Masalah: Login tidak berhasil
- Clear localStorage: Buka dev tools → Application → Clear site data
- Refresh halaman dengan Ctrl+Shift+R
- Cek password di .env.example

### Masalah: Database error
```bash
# Reset database
rm -rf db/dev.db
bun run db:push
bun run db:seed
```

### Masalah: Part tidak muncul di dropdown
- Pastikan sudah menambah part di menu Parts Management
- Refresh halaman Transactions
- Cek browser console untuk error

---

## 📞 Deployment Alternatif

### Netlify
```bash
# Install Netlify CLI
bun install -g netlify-cli

# Build
bun run build

# Deploy
netlify deploy --prod
```

### Railway
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Deploy
railway up
```

---

## 📞 License & Attribution

This project is built with ❤️ using modern web technologies.

Powered by [Z.ai](https://chat.z.ai) - AI coding assistant

---

## 🤝 Support & Kontribusi

Untuk pertanyaan atau bantuan:
- Check README ini
- Cek console browser untuk error
- Review logs di `/dev.log`

---

## 🎉 Fitur yang Akan Datang (Enhancement Ideas)

- [ ] Export laporan ke PDF/Excel
- [ ] Barcode/QR code scanning
- [ ] Email notifikasi untuk low stock
- [ ] Audit log lengkap
- [ ] Integration dengan ERP sistem
- [ ] Multi-warehouse support
- [ ] Photo attachment untuk parts
- [ ] Advanced filtering & sorting
- [ ] Dashboard charts visual
- [ ] Backup & restore data

---

**🚀 Ready to deploy! Hubungi [Z.ai](https://chat.z.ai) untuk bantuan lebih lanjut.**
