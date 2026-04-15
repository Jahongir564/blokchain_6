# 6. Bemorning yangi tashxis yoki davolanish ma’lumotlarini qo‘shish

## Amalga oshirish rejasi
1. Shifokor tashxis formasini to‘ldiradi (ICD kod, izoh, davolash rejasi).
2. Ma'lumot backendda validatsiyadan o‘tadi.
3. Yangi yozuv `MedicalRecordVersion` sifatida saqlanadi (versioning).
4. Yozuv hash qiymati blockchain’ga append qilinadi.
5. Bemor va ruxsatli shifokorlarga yangilanish xabari yuboriladi.

## Muhim jihatlar
- Oldingi yozuv o‘chirilmaydi, faqat yangi versiya qo‘shiladi.
- Har bir qo‘shilgan yozuv uchun `author`, `timestamp`, `reason` saqlanadi.

## Natija
Tibbiy tarix ketma-ketligi to‘liq saqlanadi va tahrirlar izsiz yo‘qolmaydi.
