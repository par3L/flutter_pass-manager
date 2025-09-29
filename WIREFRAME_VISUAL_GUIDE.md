# PassManager Wireframe - Visual Guide

## 📖 Overview
Wireframe aplikasi mobile password manager dengan Flutter menggunakan widget-widget dasar untuk menciptakan antarmuka yang modern, simplistic, dan menggunakan dark theme yang nyaman.

## 🎯 Design Goals
- **Modern & Simplistic**: Clean interface tanpa elemen yang tidak perlu
- **Dark Theme**: Nyaman untuk mata, modern appearance
- **User-Friendly**: Navigasi intuitif dan mudah digunakan
- **Secure Focus**: Visual emphasis pada aspek keamanan

## 🏗 Struktur Project

```
lib/
├── main.dart                 # Entry point dan app configuration
└── pages/
    ├── landing_page.dart     # Halaman pertama/splash
    ├── login_page.dart       # Form login
    ├── register_page.dart    # Form registrasi
    ├── home_page.dart        # Daftar password utama
    └── add_password_page.dart # Form tambah/edit password
```

## 📱 Visual Description setiap Halaman

### 1. Landing Page
```
┌─────────────────────────────────┐
│                                 │
│         [Security Icon]         │
│                                 │
│        PassManager              │
│                                 │
│    Kelola password Anda dengan  │
│    aman dan mudah dalam satu    │
│          aplikasi               │
│                                 │
│                                 │
│    ┌─────────────────────────┐  │
│    │    Mulai Sekarang       │  │
│    └─────────────────────────┘  │
│                                 │
│    Sudah punya akun? [Masuk]    │
│                                 │
└─────────────────────────────────┘
```

**Komponen Utama:**
- Logo security di tengah
- Judul besar "PassManager"
- Deskripsi singkat aplikasi
- CTA button biru "Mulai Sekarang"
- Link ke halaman login

### 2. Register Page
```
┌─────────────────────────────────┐
│ ← Daftar                        │
├─────────────────────────────────┤
│                                 │
│ Buat Akun                       │
│ Baru                            │
│                                 │
│ Daftar untuk mulai menggunakan  │
│ PassManager                     │
│                                 │
│ Nama Lengkap                    │
│ ┌─────────────────────────────┐ │
│ │ Masukkan nama lengkap...    │ │
│ └─────────────────────────────┘ │
│                                 │
│ Email                           │
│ ┌─────────────────────────────┐ │
│ │ Masukkan email...           │ │
│ └─────────────────────────────┘ │
│                                 │
│ Password                        │
│ ┌─────────────────────────┐ 👁  │
│ │ Buat password kuat...   │    │
│ └─────────────────────────┘    │
│                                 │
│ Konfirmasi Password             │
│ ┌─────────────────────────┐ 👁  │
│ │ Konfirmasi password...  │    │
│ └─────────────────────────┘    │
│                                 │
│ ┌─────────────────────────────┐ │
│ │         Daftar              │ │
│ └─────────────────────────────┘ │
│                                 │
│ Sudah punya akun? [Masuk]       │
└─────────────────────────────────┘
```

**Komponen Utama:**
- AppBar dengan back button
- Form fields dengan styling dark
- Password toggle untuk visibility
- Primary action button
- Link ke halaman login

### 3. Login Page
```
┌─────────────────────────────────┐
│ ← Login                         │
├─────────────────────────────────┤
│                                 │
│ Selamat Datang                  │
│ Kembali                         │
│                                 │
│ Masuk ke akun Anda untuk        │
│ melanjutkan                     │
│                                 │
│ Email                           │
│ ┌─────────────────────────────┐ │
│ │ Masukkan email Anda...      │ │
│ └─────────────────────────────┘ │
│                                 │
│ Password                        │
│ ┌─────────────────────────┐ 👁  │
│ │ Masukkan password...    │    │
│ └─────────────────────────┘    │
│                                 │
│                [Lupa Password?] │
│                                 │
│ ┌─────────────────────────────┐ │
│ │         Masuk               │ │
│ └─────────────────────────────┘ │
│                                 │
│                                 │
│ Belum punya akun? [Daftar]      │
└─────────────────────────────────┘
```

**Komponen Utama:**
- Judul welcome yang personal
- Simple form dengan 2 fields
- Forgot password link
- Navigation ke register

### 4. Home Page (Password List)
```
┌─────────────────────────────────┐
│ PassManager            🔍 ⋮      │
├─────────────────────────────────┤
│                                 │
│ ┌─────────────────────────────┐ │
│ │ 🎉 Selamat Datang!          │ │
│ │ Anda memiliki 3 password    │ │
│ │ tersimpan                   │ │
│ └─────────────────────────────┘ │
│                                 │
│ Password Tersimpan              │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ 📧 Gmail                    │ │
│ │    user@gmail.com       📋⋮ │ │
│ └─────────────────────────────┘ │
│ ┌─────────────────────────────┐ │
│ │ 👥 Facebook                 │ │
│ │    username             📋⋮ │ │
│ └─────────────────────────────┘ │
│ ┌─────────────────────────────┐ │
│ │ 🏦 Bank BCA                 │ │
│ │    1234567890           📋⋮ │ │
│ └─────────────────────────────┘ │
│                                 │
│                          ┌─────┐│
│                          │  +  ││
│                          │Tamb.││
│                          └─────┘│
└─────────────────────────────────┘
```

**Komponen Utama:**
- AppBar dengan search dan menu
- Welcome card dengan statistik
- List item dengan icon, title, subtitle
- Action buttons untuk copy dan menu
- Floating action button untuk tambah

### 5. Add Password Page
```
┌─────────────────────────────────┐
│ ✕ Tambah Password        [Simpan]│
├─────────────────────────────────┤
│                                 │
│ Kategori                        │
│ ┌─────────────────────────────┐ │
│ │ Email               ▼       │ │
│ └─────────────────────────────┘ │
│                                 │
│ Nama/Judul                      │
│ ┌─────────────────────────────┐ │
│ │ Contoh: Gmail, Facebook...  │ │
│ └─────────────────────────────┘ │
│                                 │
│ Username/Email                  │
│ ┌─────────────────────────────┐ │
│ │ Masukkan username...        │ │
│ └─────────────────────────────┘ │
│                                 │
│ Password                        │
│ ┌─────────────────────────┐🔄👁│
│ │ Masukkan password...    │   │ │
│ └─────────────────────────┘   │ │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ ⚡ Generate Password Kuat   │ │
│ └─────────────────────────────┘ │
│                                 │
│ Website/URL (Opsional)          │
│ ┌─────────────────────────────┐ │
│ │ https://example.com         │ │
│ └─────────────────────────────┘ │
│                                 │
│ Catatan (Opsional)              │
│ ┌─────────────────────────────┐ │
│ │ Tambahkan catatan...        │ │
│ │                             │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌─────────────────────────────┐ │
│ │     Simpan Password         │ │
│ └─────────────────────────────┘ │
└─────────────────────────────────┘
```

**Komponen Utama:**
- AppBar dengan close dan save buttons
- Dropdown untuk kategori
- Form fields dengan berbagai input types
- Password generator dengan tools
- Optional fields untuk fleksibilitas

## 🔧 Widget Components yang Digunakan

### Basic Layout
- `Scaffold` - Structure
- `SafeArea` - Platform compatibility
- `Padding` - Consistent spacing
- `Column/Row` - Linear layouts
- `Container` - Styling wrapper

### Navigation
- `AppBar` - Top navigation
- `IconButton` - Action buttons
- `TextButton` - Text links
- `Navigator` - Page routing

### Forms
- `TextField` - Input fields
- `DropdownButton` - Selections
- `ElevatedButton` - Primary actions
- `OutlinedButton` - Secondary actions

### Display
- `Text` - Typography
- `Icon` - Visual indicators
- `Card/Container` - Content grouping
- `ListView` - Scrollable content

### Interactions
- `GestureDetector` - Touch handling
- `BottomSheet` - Modals
- `AlertDialog` - Confirmations
- `FloatingActionButton` - Primary FAB

## 🎨 Dark Theme Configuration

```dart
ThemeData(
  brightness: Brightness.dark,
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.blue,
    brightness: Brightness.dark,
  ),
  useMaterial3: true,
)
```

### Color Palette
- **Primary**: Blue (#2196F3)
- **Background**: Material Dark
- **Surface**: Grey[900]
- **On Surface**: White/Grey variants
- **Error**: Red for destructive actions

## 🚀 Interactive Elements

### Buttons
- **Primary**: Blue filled buttons untuk main actions
- **Secondary**: Outlined buttons untuk alternative actions
- **Text**: Text buttons untuk navigation links

### Form Fields
- **Filled style** dengan background dark
- **Rounded corners** untuk modern look
- **Icon suffixes** untuk password visibility
- **Floating labels** untuk better UX

### Lists
- **Material cards** untuk password items
- **Leading icons** untuk visual categorization
- **Trailing actions** untuk quick access
- **Tap handlers** untuk detail view

Wireframe ini memberikan foundation yang solid untuk development selanjutnya dengan fokus pada usability dan visual appeal yang sesuai dengan tema dark modern.