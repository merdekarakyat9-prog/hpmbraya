# HPMBRAYA Frontend

React + TypeScript + Tailwind CSS frontend untuk aplikasi HPMBRAYA.

## 🚀 Quick Start

### Installation
```bash
npm install
```

### Development
```bash
npm run dev
```

Buka browser ke `http://localhost:3000`

### Production Build
```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
src/
├── components/       # Reusable components (Navbar, Footer, dll)
├── pages/           # Page components
│   ├── Home.tsx
│   ├── Members.tsx
│   ├── Events.tsx
│   ├── News.tsx
│   ├── Gallery.tsx
│   ├── auth/        # Authentication pages
│   └── admin/       # Admin pages
├── services/        # API service (axios)
├── hooks/          # Custom React hooks
├── App.tsx         # Main app component
├── main.tsx        # Entry point
└── index.css       # Global styles

```

## 🎯 Features

- **Responsive Design**: Mobile-friendly dengan Tailwind CSS
- **Member Management**: Lihat daftar anggota organisasi
- **Event Management**: Lihat dan kelola event
- **News & Updates**: Baca berita dan pengumuman
- **Gallery**: Lihat dokumentasi kegiatan
- **Admin Panel**: Dashboard untuk administrator

## 🔐 Authentication

Login dengan akun admin untuk akses dashboard. Token disimpan di localStorage dan otomatis ditambahkan ke setiap request.

## 🛠 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build untuk production
- `npm run preview` - Preview production build
- `npm run lint` - Check code dengan eslint

## 📦 Dependencies

- **react** - UI framework
- **react-router-dom** - Routing
- **axios** - HTTP client
- **tailwindcss** - CSS framework

## 🎨 Tailwind CSS

Customization tersedia di `tailwind.config.js`. Warna primer dan sekunder sudah dikonfigurasi.

## 📝 Notes

- API base URL dikonfigurasi via environment variable `VITE_API_URL`
- Untuk development, proxy ke backend sudah dikonfigurasi di vite.config.ts
