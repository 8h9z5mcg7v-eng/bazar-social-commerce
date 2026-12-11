# BAZAR — Sosial şəbəkə və alış-veriş platforması

Bu repozitoriya BAZAR layihəsinin **v1.9.5 HTML prototipini** başlanğıc versiya kimi saxlayır.

## Məqsəd
Instagram tipli sosial paylaşım və kəşf təcrübəsini, Reels/hekayələri, mağaza vitrinlərini və onlayn alış-verişi vahid platformada birləşdirmək.

## v1.9.5-də olan əsas modullar
- Ana səhifə və paylaşım lenti
- Kəşf et / Reels
- Hekayələr
- İstifadəçi profilləri
- Mağaza və məhsul ekranları
- Məhsul yerləşdirmə
- Səbət və sifariş axını
- Mesajlaşma
- Satıcı kabineti üçün funksiyalar

## Hazırkı texniki vəziyyət
- `index.html` yüklənmiş v1.9.5 faylından götürülüb və ilkin baza kimi saxlanılıb.
- Hazırkı prototip məlumatların bir hissəsini brauzerin `localStorage` yaddaşında saxlayır.
- Mənbədə Supabase inteqrasiyası və server API çağırışları yoxdur.
- Şəkil/video seçimi brauzer tərəfdə Data URL üsulu ilə aparılır; bu, real istehsal mühiti üçün media storage əvəzi deyil.
- Tailwind CSS və Google Fonts CDN vasitəsilə yüklənir; internet bağlantısı tələb olunur.

**Qeyd:** İlkin commit prototipi qoruyur. Çoxistifadəçili istehsal sistemi, təhlükəsiz autentifikasiya, verilənlər bazası, fayl saxlama, real ödəniş və server yoxlamaları ayrıca mərhələlərlə əlavə edilməlidir.

## İnkişaf istiqaməti
1. Mövcud HTML prototipini qorumaq və mobil/desktop görünüşünü yoxlamaq.
2. Layihəni komponentlərə bölünmüş frontend arxitekturasına keçirmək.
3. Supabase Auth, PostgreSQL və Row Level Security qurmaq.
4. Supabase Storage və ya uyğun obyekt yaddaşı ilə şəkil/video yükləmələrini qurmaq.
5. Profil, izləmə, post, reels, hekayə və şərh məlumatlarını backend-ə keçirmək.
6. Mağaza, məhsul, səbət, sifariş və çatdırılma axınlarını server tərəfdə təhlükəsizləşdirmək.
7. Mesajlaşma, bildirişlər, admin moderasiyası və analitika əlavə etmək.
8. Test, performans və təhlükəsizlik yoxlamalarından sonra yayımlamaq.

## Lokal baxış
`index.html` faylını brauzerdə açmaq olar. Daha etibarlı lokal test üçün:
```bash
python3 -m http.server 8000
```
Sonra `http://localhost:8000` ünvanına daxil olun.

## Təhlükəsizlik
- Heç bir API açarı, parol və ya `.env` sirri repozitoriyaya əlavə edilməməlidir.
- İstifadəçi rolları və icazələr yalnız frontend yoxlamaları ilə qorunmamalıdır.
- Ödəniş məlumatları brauzerdə saxlanmamalıdır.


## Backend connection

The v1.9.5 prototype now uses the existing BAZAR Supabase project for email/password authentication, session restoration, profile creation after authenticated login, logout, and pending store creation. Other social-commerce modules still require incremental migration from local prototype state to the database. See [`docs/BACKEND_INTEGRATION.md`](docs/BACKEND_INTEGRATION.md) for verified scope and remaining work.
