# Design Update - Black & White Minimalist Theme

## Perubahan yang Dilakukan

Aplikasi PassGuard telah diperbarui dengan desain minimalis hitam putih yang modern dan elegant, sesuai dengan permintaan untuk skema warna yang hanya menggunakan hitam dan putih.

### 1. Landing Page (Halaman Utama)

**Perubahan Utama:**
- Background hitam pekat (#000000)
- Logo minimalis dengan border putih dan ikon lock outline
- Typography yang lebih kuat dengan font weight 900
- Nama aplikasi diubah menjadi "PassGuard" 
- Feature boxes dengan border abu-abu dan ikon putih
- Button CTA putih dengan teks hitam
- Spacing dan padding yang lebih konsisten

**Fitur Desain:**
- Logo container dengan border radius 24px dan border putih 2px
- Typography dengan letter spacing -1 untuk tampilan yang modern
- Feature highlights dengan ikon security, speed, dan offline
- Button dengan border radius 12px dan shadow yang minimal

### 2. Login Page (Halaman Masuk)

**Perubahan Utama:**
- Background hitam pekat dengan form container abu-abu gelap
- Header typography yang bold dan minimal
- Form fields dalam container dengan border abu-abu tipis
- Input fields tanpa border dengan divider sebagai separator
- Button masuk putih dengan teks hitam
- Icon visibility yang lebih subtle

**Fitur Desain:**
- Form container dengan background grey[950] dan border radius 16px
- Input fields dengan prefix icons dan consistent spacing
- Password visibility toggle dengan icon outlined
- Divider sebagai separator antar fields

### 3. Register Page (Halaman Daftar)

**Perubahan Utama:**
- Layout yang konsisten dengan login page
- Form fields untuk nama, email, password, dan konfirmasi password
- Checkbox agreement dengan styling custom hitam putih
- Button yang disabled/enabled berdasarkan agreement
- Typography dan spacing yang konsisten

**Fitur Desain:**
- Custom checkbox dengan fill color putih dan check color hitam
- Button state management (enabled/disabled)
- Consistent form layout dengan dividers
- Scroll support untuk form yang panjang

### 4. Theme Configuration (Konfigurasi Tema)

**Perubahan Global:**
- `scaffoldBackgroundColor`: Colors.black
- `appBarTheme`: Background hitam, foreground putih, elevation 0
- `textTheme`: Semua text putih dengan font weights yang bervariasi
- `inputDecorationTheme`: Background abu-abu gelap dengan border abu-abu
- `elevatedButtonTheme`: Background putih, foreground hitam
- `cardTheme`: Background abu-abu gelap dengan border tipis

## Prinsip Desain

### Color Palette
- **Primary Black**: #000000 (background utama)
- **Primary White**: #FFFFFF (text utama, buttons, borders)
- **Grey 950**: Form containers dan cards
- **Grey 800**: Borders dan dividers  
- **Grey 600**: Secondary text dan disabled states

### Typography
- **Display Text**: Font weight 900, letter spacing -1
- **Body Text**: Font weight 300-600 tergantung hierarchy
- **Labels**: Font weight 400-500 dengan color grey
- **Buttons**: Font weight 600

### Spacing & Layout
- **Container Padding**: 32px horizontal, 24px vertical
- **Border Radius**: 12-16px untuk components utama, 24px untuk logo
- **Button Height**: 56px untuk consistency
- **Input Padding**: 16px vertical untuk comfortable touch targets

## Hasil Akhir

Aplikasi sekarang memiliki tampilan yang:
1. **Minimalis** - Hanya menggunakan warna hitam dan putih
2. **Modern** - Typography yang kuat dan spacing yang konsisten  
3. **Accessible** - Contrast ratio yang tinggi untuk readability
4. **Consistent** - Design language yang sama di semua halaman
5. **Clean** - Tanpa elemen visual yang berlebihan

Desain ini mengikuti prinsip minimalism yang mengutamakan functionality over decoration, dengan fokus pada user experience yang clean dan modern.