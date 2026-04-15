# 2. Bemorning elektron tibbiy kartasini yaratish va blockchain’da saqlash

## Amalga oshirish rejasi
1. Backendda `Patient`, `MedicalRecord`, `RecordVersion` jadvallarini yaratish.
2. Tibbiy karta ma'lumotlarini JSON formatga keltirish.
3. Ma'lumotni shifrlash (`AES-256`) va IPFSga yuklash.
4. IPFS CID + ma'lumot hashini smart-contractga yozish.
5. Contract event orqali `recordCreated` logini chiqarish.

## On-chain saqlanadiganlar
- `patientId` (psevdonim identifikator)
- `recordHash`
- `ipfsCid`
- `createdAt`
- `createdBy`

## Off-chain saqlanadiganlar
- F.I.Sh, pasport, telefon, klinik tafsilotlar (shifrlangan)

## Natija
Bemor kartasi o‘zgarmas audit iziga ega bo‘ladi va soxtalashtirish xavfi kamayadi.
