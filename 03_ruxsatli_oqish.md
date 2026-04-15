# 3. Shifokor yoki ruxsat berilgan foydalanuvchi bemor ma’lumotlarini o‘qishi

## Amalga oshirish rejasi
1. RBAC modeli: `doctor`, `nurse`, `lab`, `admin`, `patient` rollari.
2. API gatewayda har bir so‘rov uchun access token tekshiruvi.
3. Smart contractda `hasAccess(patientId, userAddress)` funksiyasi.
4. Backend ma'lumotni chiqarishdan oldin contractdan ruxsatni tekshiradi.
5. Ruxsat bo‘lsa shifrlangan ma'lumot decrypt qilinib, minimal kerakli maydonlar qaytariladi.

## Xavfsizlik
- Principle of least privilege
- Sessiya muddati qisqa JWT
- Har bir o‘qish amalini audit logga yozish

## Natija
Faqat ruxsatli foydalanuvchi bemor ma'lumotlarini ko‘ra oladi.
