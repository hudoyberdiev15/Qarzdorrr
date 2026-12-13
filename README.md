# Qarz daftari (Yangi yil versiyasi)

Hammasi bitta faylda: `index.html` (umumiy daftar, gulchambar, qor, musiqa, ikonka).

## Kirish
Google hisob SO‘RALMAYDI. Ilova o‘zi avtomatik, ko‘rinmas tarzda kiradi (Firebase Anonymous).
Buning uchun Firebase -> Authentication -> Sign-in method -> Anonymous -> Enable qilingan bo‘lishi kerak.
Hamkor bilan ulashish: ilovadagi "Taklif havolasini yuborish". Kodni (ilovada "Kod: ...") saqlab qo‘ying.

## WebStorm da ochish
1. File -> Open -> shu papkani tanlang
2. `index.html` ustida o‘ng tugma -> Open in -> Browser
   (WebStorm `http://localhost:63342/...` da ochadi. `localhost` Firebase da odatda ruxsat etilgan.
   Bo‘lmasa: Firebase -> Authentication -> Settings -> Authorized domains)
3. `file://` orqali ochmang: Firebase ishlamaydi, localhost yoki https kerak.

## Qor tugmasi (pastki menyuda)
1-bosish: qor yog‘adi, 2-bosish: ancha tez yog‘adi, 3-bosish: butunlay to‘xtaydi.
Yig‘ilgan qorni tozalash:
- sichqoncha (MacBook / Windows): kursorni pastdagi qor ustida yurgizing, qor tozalanadi
- sichqoncha yoki barmoq bilan bosib chapga/o‘ngga surish: qor shu tomonga siljib, chetdan to‘kiladi

## Musiqa (pastki menyuda "Musiqa" tugmasi: bosilsa o‘chadi, yana bosilsa yonadi)
Standart: Jingle Bells minusi (xalq kuyi, brauzerning o‘zida yaratiladi, fayl kerak emas).
O‘z musiqangiz bo‘lsa:
1. mp3 faylni `musiqa.mp3` nomi bilan `index.html` yoniga qo‘ying (huquqi o‘zingizda bo‘lgan musiqa)
2. `index.html` ichida `MUSIC_PARTS=[];` qatorini toping va eng yaxshi joylarni soniyalarda yozing:
   `MUSIC_PARTS=[[30,75],[95,140]];`  (30-75 soniya, keyin 95-140 soniya, so‘ng yana boshidan)
   Bo‘sh qoldirsangiz, butun trek aylanib chalinadi.
Brauzerlar (ayniqsa iPhone) ovozni faqat ekranga birinchi tegilgandan keyin boshlashga ruxsat beradi.

## Fayllar
- `index.html` - ilova (GitHub ga yuklanadigan asosiy fayl)
- `apple-touch-icon.png` - iPhone bosh ekrani ikonkasi (index.html bilan bir joyga yuklang)
- `firestore.rules` - Firebase -> Firestore Database -> Rules ga qo‘yiladi
- `gusht-hisobi-qarzlar.html` - gusht hisobi saytiga qo‘shiladigan blok

## Kirish
Google hisobi yoki parol so‘ralmaydi. Ilova jim (anonim) ulanadi. Firebase da bir marta yoqing:
Authentication -> Sign-in method -> Anonymous -> Enable.
Hamkor: "Taklif havolasini yuborish" tugmasidagi havolani ochsa, daftar ikkalangizda bir xil bo‘ladi.
