# 5. Dorining haqiqiyligini blockchain orqali tekshirish

## Amalga oshirish rejasi
1. Dori partiyasi uchun ishlab chiqaruvchi tomonidan `batchId`, `serial`, `expiryDate`, `hash` blockchain’ga yoziladi.
2. QR-kod ichiga `serial` va tekshiruv URL joylanadi.
3. Poliklinika yoki bemor QR-kodni skaner qiladi.
4. Backend contractdan serial bo‘yicha yozuvni oladi va mahsulot statusini tekshiradi.
5. Natija: `haqiqiy`, `muddati o‘tgan`, `topilmadi`, `qora ro‘yxat`.

## Qo‘shimcha nazorat
- Distributorlar uchun transfer eventlar zanjiri
- Soxta kodlar uchun alert mexanizmi

## Natija
Dori soxtaligini aniqlash va xavfli preparatlarni tez bloklash imkoni paydo bo‘ladi.
