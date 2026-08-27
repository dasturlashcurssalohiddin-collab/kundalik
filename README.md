# Kundalikchi

Shaxsiy rejalar va budilnik. Telefon raqam + ism + parol bilan kirasiz, rejalaringizni belgilangan vaqt bilan yozasiz — vaqti kelganda ovoz va (Android'da) qaltirash bilan signal beradi, javob bermasangiz avtomatik "Qilinmadi"ga o'tadi. To'liq tarix — hatto o'chirilganlar ham — saqlanadi.

## 1. Firebase loyihasini sozlash

1. https://console.firebase.google.com → yangi loyiha yarating
2. **Build → Authentication → Sign-in method** → "Email/Password" ni yoqing
   (telefon raqam ichkarida email formatiga aylantiriladi, shuning uchun bu usul yetarli)
3. **Build → Firestore Database** → baza yarating (production rejimida)
4. **Project settings → General → Your apps** → Web app qo'shing, config qiymatlarini oling

Firestore Rules (Rules bo'limiga qo'ying — har bir foydalanuvchi faqat o'z ma'lumotlarini ko'radi):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
      match /tasks/{taskId} {
        allow read, write: if request.auth != null && request.auth.uid == uid;
      }
    }
  }
}
```

## 2. Loyihani ishga tushirish

```bash
npm install
cp .env.local.example .env.local
# .env.local ichiga Firebase config qiymatlarini yozing
npm run dev
```

## 3. Vercel'ga deploy qilish

GitHub'ga push qiling → vercel.com → "Add New Project" → repo tanlang → Environment Variables bo'limiga `.env.local` dagi barcha `NEXT_PUBLIC_FIREBASE_*` qiymatlarni qo'shing → Deploy.

## Muhim: signal qanday ishlaydi (chinakam holatni bilib qo'ying)

- **Ilova ochiq/oldingi rejimda (foreground) bo'lsa** — bu eng ishonchli holat: vaqti kelganda tanlagan ovoz (yoki o'z yuklagan musiqangiz) chalinadi, ekranga to'liq signal oynasi chiqadi, Android'da telefon qaltiraydi. "Bajardim" bosmasangiz, 2 daqiqadan keyin avtomatik "Qilinmadi"ga o'tadi.
- **Ilova yopiq yoki telefon qulflangan bo'lsa** — bu brauzer platformalarining umumiy cheklovi: veb-sayt background'da ishlab, o'zi tanlangan musiqani chala olmaydi. Eng ishonchli yechim — telefonni **"Bosh ekranga qo'shish"** (Add to Home Screen) orqali ilova sifatida o'rnatib, kerakli vaqtda ilovani ochiq/fonda qoldirish.
- Vibratsiya faqat Android Chrome'da ishlaydi, iPhone Safari'da veb-saytlar uchun qo'llab-quvvatlanmaydi.

Agar kelajakda telefon yopiq bo'lsa ham signal kelishini xohlasangiz, buning yechimi — haqiqiy mobil ilova (Flutter/React Native) qurish, chunki u operatsion tizimning mahalliy budilnik/eslatma API'siga to'g'ridan-to'g'ri kira oladi. Xohlasangiz, shu web loyihani asos qilib Flutter versiyasini ham quramiz — siz Flutter bilan allaqachon ishlagansiz.

## Tuzilma

- `lib/auth.tsx` — kirish/ro'yxatdan o'tish (parol faqat sizga ma'lum, Firebase uni hech kimga ochiq ko'rsatmaydi)
- `lib/useTasks.ts` — Firestore bilan rejalarni saqlash/o'qish
- `lib/useAlarmEngine.ts` — signal berish, 2 daqiqalik kutish, avtomatik "Qilinmadi"
- `lib/sounds.ts` — sintez qilingan tonlar + o'z musiqangizni yuklash
- `components/` — shakl, ro'yxat, signal oynasi, sozlamalar, tarix
