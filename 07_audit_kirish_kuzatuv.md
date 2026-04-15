# 7. Kim, qachon, qanday ma’lumotga kirganini kuzatish

## Amalga oshirish rejasi
1. `AuditLog` jadvali yaratiladi: `userId`, `role`, `action`, `resource`, `timestamp`, `ip`, `txHash`.
2. Har bir `READ/WRITE/GRANT/REVOKE` amalida audit yozuvi yaratiladi.
3. Muhim audit hashlarini periodik ravishda blockchain’ga anchor qilish.
4. Admin panelda filtrlar: sana, foydalanuvchi, bemor, amal turi.
5. Shubhali faoliyat uchun avtomatik alertlar (ko‘p martalik kirish urinishlari).

## Natija
Tizimda to‘liq kuzatuvchanlik paydo bo‘ladi va tekshiruvlar aniq dalillarga tayangan holda olib boriladi.
