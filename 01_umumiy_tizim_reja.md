# 1. Umumiy tizim reja

## Maqsad
Poliklinika uchun xavfsiz, ruxsatga asoslangan va audit qilinadigan bemorlar boshqaruv tizimini yaratish.

## Arxitektura
- Frontend: React (Vite) web panel (bemor, shifokor, admin rollari)
- Backend API: Node.js (NestJS yoki Express)
- Ma'lumotlar bazasi: PostgreSQL (tezkor izlash va operatsion ma'lumotlar uchun)
- Blockchain qatlami: EVM testnet (Polygon Amoy yoki Sepolia) smart-contractlar
- Fayl saqlash: IPFS (karta fayllari hashlarini saqlash uchun)
- Audit va loglar: append-only audit table + blockchain eventlar

## Asosiy modullar
1. Elektron tibbiy karta (EMR)
2. Ruxsat va rollar boshqaruvi
3. Bemor tomonidan ma'lumot ochish nazorati
4. Dori haqiqiyligini tekshirish
5. Tashxis va davolanish yozuvlarini qo‘shish
6. Audit va kirishlarni kuzatish
7. GitHub CI/CD va bepul serverlarda deploy

## Texnologik tanlov
- Auth: JWT + wallet signature (zarur joylarda)
- Smart contract: Solidity
- On-chain: hash, permission, audit eventlar
- Off-chain: shaxsiy ma'lumotlar (shifrlangan holda)

## Bosqichlar
1. Talablarni aniqlash va ER-diagram
2. Smart contractlarni yozish va test qilish
3. API va frontend integratsiyasi
4. Audit log va permission oqimini yakunlash
5. Testnet deploy va demo tayyorlash
