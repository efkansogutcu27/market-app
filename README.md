# Efkan Market Uygulaması

## Proje Yapısı

```
market-app/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   ├── manifest.json
│   └── sw.js
├── admin/
│   ├── index.php
│   ├── login.php
│   ├── logout.php
│   ├── products.php
│   ├── add-product.php
│   ├── orders.php
│   ├── order-detail.php
│   ├── users.php
│   └── favorites.php
├── backend/
│   └── server.py
└── data.json
```

## Kurulum

### Frontend (JavaScript Uygulaması)

```bash
python -m http.server 4173 --bind 127.0.0.1
```

Sonra açın: `http://127.0.0.1:4173`

### Admin Panel (PHP)

PHP ile çalıştırmak için:

```bash
php -S localhost:8000 -t admin/
```

Sonra açın: `http://localhost:8000/login.php`

## Admin Girişi

```
Email: admin@market.local
Şifre: admin123
```

## Özellikler

✅ Ürün listeleme ve arama
✅ Kategori filtreleme
✅ Sepete ürün ekleme
✅ Sipariş oluşturma
✅ Sipariş takip etme
✅ Üyelik sistemi
✅ Admin paneli (Dashboard)
✅ Ürün yönetimi
✅ Sipariş yönetimi
✅ PWA desteği
✅ Offline mod
