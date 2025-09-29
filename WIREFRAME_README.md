# PassManager - Wireframe Mobile App

Aplikasi password manager mobile dengan tema dark modern dan simplistic menggunakan Flutter.

## 📱 Wireframe Halaman

### 1. Landing Page (`/`)
- **Layout**: Center-aligned dengan logo, judul, dan tombol aksi
- **Komponen**:
  - Logo placeholder (Container dengan icon Security)
  - Judul aplikasi "PassManager"
  - Subtitle deskripsi
  - Button "Mulai Sekarang" (primary)
  - Link "Masuk" untuk user yang sudah punya akun

### 2. Register Page (`/register`)
- **Layout**: Form vertikal dengan scroll
- **Komponen**:
  - AppBar dengan tombol back
  - Judul "Buat Akun Baru"
  - Form fields:
    - Nama Lengkap (TextField)
    - Email (TextField)
    - Password (TextField dengan toggle visibility)
    - Konfirmasi Password (TextField dengan toggle visibility)
  - Button "Daftar" (primary)
  - Link ke halaman login

### 3. Login Page (`/login`)
- **Layout**: Form vertikal
- **Komponen**:
  - AppBar dengan tombol back
  - Judul "Selamat Datang Kembali"
  - Form fields:
    - Email (TextField)
    - Password (TextField dengan toggle visibility)
  - Link "Lupa Password?"
  - Button "Masuk" (primary)
  - Link ke halaman register

### 4. Home Page (`/home`)
- **Layout**: List view dengan header dan floating action button
- **Komponen**:
  - AppBar dengan judul dan menu icons
  - Welcome card dengan statistik
  - Section title "Password Tersimpan"
  - ListView dengan password items:
    - Leading icon (berdasarkan kategori)
    - Title dan subtitle
    - Trailing actions (copy, menu)
  - FloatingActionButton untuk tambah password

### 5. Add Password Page (`/add-password`)
- **Layout**: Form dengan scroll dan modal dialogs
- **Komponen**:
  - AppBar dengan close button dan save button
  - Form fields:
    - Dropdown kategori
    - Nama/Judul (TextField)
    - Username/Email (TextField)
    - Password (TextField dengan generator dan toggle)
    - Website/URL (TextField optional)
    - Catatan (TextField multiline optional)
  - Button "Generate Password Kuat"
  - Modal bottom sheet untuk password generator

## 🎨 Design System

### Color Scheme
- **Theme**: Dark mode
- **Primary Color**: Blue (#2196F3)
- **Background**: Dark grey tones
- **Surface**: Grey[900] untuk cards dan containers
- **Text**: White/Grey hierarchy

### Typography
- **Headings**: Bold, size 20-32
- **Body**: Regular, size 14-16
- **Buttons**: Semi-bold, size 16-18

### Components
- **Buttons**: Rounded corners (16px), filled atau outlined
- **Text Fields**: Dark background, rounded corners (12px)
- **Cards**: Rounded corners (12px), elevated
- **Icons**: Material Design icons
- **Spacing**: Consistent 8px grid system

### Layout Patterns
- **Padding**: 16-24px untuk halaman
- **Spacing**: 8, 16, 24, 32px antara elements
- **Button Height**: 56px untuk primary actions
- **App Bars**: Transparent dengan elevation 0

## 🚀 Navigation Flow

```
Landing Page
├── Register Page → Home Page
└── Login Page → Home Page

Home Page
├── Search (AppBar)
├── Settings (AppBar menu)
├── Password Detail (tap item)
├── Password Options (long press/menu)
└── Add Password Page
    └── Password Generator (Modal)
```

## 📋 Features Wireframe

### Password List (Home)
- ✅ Welcome card dengan statistik
- ✅ Search functionality placeholder
- ✅ Kategorisasi dengan icons
- ✅ Copy password quick action
- ✅ Context menu untuk edit/delete

### Add/Edit Password
- ✅ Category selection dropdown
- ✅ Form validation placeholders
- ✅ Password generator dengan preview
- ✅ Optional fields (URL, notes)
- ✅ Save/cancel actions

### Authentication
- ✅ Clean login/register forms
- ✅ Password visibility toggle
- ✅ Forgot password link
- ✅ Navigation between forms

## 🛠 Widget Structure

### Dasar Widgets yang Digunakan:
- `Scaffold` - Struktur halaman
- `AppBar` - Header navigasi
- `Container` - Layout dan styling
- `Column/Row` - Layout linear
- `TextField` - Input forms
- `ElevatedButton/TextButton` - Actions
- `ListView.builder` - Dynamic lists
- `Icon` - Visual indicators
- `Text` - Typography
- `SafeArea` - Platform safe areas
- `Padding` - Spacing
- `SizedBox` - Fixed spacing
- `Spacer` - Flexible spacing

### Advanced Widgets:
- `DropdownButton` - Category selection
- `BottomSheet` - Modals
- `AlertDialog` - Confirmations
- `FloatingActionButton` - Primary actions

## 📱 Responsive Design

Wireframe dirancang untuk:
- Portrait orientation
- Mobile screen sizes (360-414px width)
- Dark theme yang nyaman untuk mata
- Touch-friendly button sizes (minimum 44px)

## 🔜 Next Steps

1. Implementasi state management
2. Database integration untuk menyimpan password
3. Encryption untuk keamanan data
4. Biometric authentication
5. Search dan filter functionality
6. Export/import features
7. Password strength analysis