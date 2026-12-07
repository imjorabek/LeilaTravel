# Leila Travel — serverga joylashtirish qo'llanmasi

Bu hujjat yangi boshlovchi uchun yozilgan. Har bir buyruq qayerda bajarilishi ko'rsatilgan.

## 1. Loyiha haqida hisobot

**Turi:** statik veb-sayt (build/kompilyatsiya kerak emas). Bitta `index.html` (HTML + CSS + JavaScript), rasmlar `img/` papkasida.
**Frontend:** toza HTML/CSS/JS, framework yo'q. 5 til (uz, en, ru, tr, ar), kun/tun rejimi, mobil moslashuv.
**Backend:** ixtiyoriy. `config.js` da Supabase kalitlari yozilsa, sayt haqiqiy bazaga ulanadi:
ro'yxatdan o'tish/kirish/parolni tiklash, band qilishlar, sevimlilar, profil, xabarlar, obunalar, admin ko'rinishi.
`config.js` bo'sh bo'lsa, sayt **demo rejimda** ishlaydi (ma'lumotlar faqat brauzerda).
**Tashqi xizmatlar:** Google Fonts (shrift) va jsDelivr (Supabase kutubxonasi, versiya qotirilgan: 2.45.4).
**10 kunlik cheklov:** saytda yo'q. Amal qilish muddati, taymer yoki o'chirish mexanizmi yo'q.
Faqat server sinovi 10 kun davom etadi. Sayt doimiy loyiha.

### Tekshirilgan va tuzatilganlar
- Barcha sahifalar, tugmalar va havolalar mavjudligi (tekshirildi).
- Rasmlar 0,5 MB li `index.html` ichidan chiqarilib, `img/` papkasiga ko'chirildi (tezroq yuklanadi, keshlanadi).
- Hero bo'limidagi qidiruv paneli rasmlarni qoplab qo'yishi tuzatildi.
- Supabase so'rovlari (bekor qilish, sevimlilar, xabarlar, obuna) yuborilmayotgani aniqlanib, tuzatildi.
- Foydalanuvchi kiritgan matnlar HTML dan tozalanadi (XSS dan himoya).
- Qo'shildi: favicon, `_headers` (xavfsizlik sarlavhalari), `robots.txt`, `.gitignore`.

### Nima uchun `.env.example` va build fayllari yo'q
Sayt statik, serverda yashirin o'zgaruvchi o'qiydigan kod yo'q. Supabase **anon** kaliti ochiq bo'lishi mo'ljallangan
(himoyani `schema.sql` dagi RLS qoidalari beradi), shuning uchun u `config.js` da turadi. `package.json` ham kerak emas.
`service_role` kalitni **hech qachon** saytga yoki GitHub'ga qo'ymang.

## 2. Papkalar tuzilishi
```
leila-travel/
├── index.html      ← butun sayt
├── config.js       ← Supabase URL va anon kalit (shu faylni to'ldirasiz)
├── schema.sql      ← baza jadvallari + xavfsizlik qoidalari (Supabase SQL Editor ga)
├── _headers        ← xavfsizlik va kesh sarlavhalari (Cloudflare Pages va Netlify o'qiydi)
├── robots.txt
├── .gitignore
├── README.md
└── img/            ← 25 ta shahar rasmi
```

## 3. Hosting tanlovi: Cloudflare Pages (tavsiya)
Tekshirilgan joriy bepul limitlar (2026):
- **Cloudflare Pages Free:** statik trafik va tezlik cheksiz, oyiga 500 ta build, bir saytda 20 000 tagacha fayl, karta talab qilinmaydi. Bizga build kerak emas, ya'ni limit muammo emas.
- **Netlify Free:** endi kredit tizimida (oyiga 300 kredit). Ishlaydi, lekin trafik oshsa cheklanishi mumkin.
- **GitHub Pages:** ishlaydi (statik fayllar uchun), lekin `_headers` fayli ishlamaydi.
- **Vercel Hobby:** bepul tarif odatda faqat notijorat uchun. Turizm agentligi sayti tijoriy bo'lgani uchun tavsiya etmayman.
- **Supabase Free (baza):** 500 MB baza, oyiga 50 000 faol foydalanuvchi, **lekin 7 kun hech kim ishlatmasa loyiha avtomatik to'xtatiladi** (ma'lumot saqlanadi, Dashboard'dan qo'lda "Restore" qilinadi). 10 kunlik sinovda saytga muntazam kirib turing.

Xulosa: 10 kunlik (va undan uzoq) sinov uchun Cloudflare Pages + Supabase Free mos.
Cheklov: sinov uchun domen shart emas, `loyiha-nomi.pages.dev` manzili beriladi.

## 4. Qadamlar

### A) Supabase (baza) — brauzerda, kompyuterda qulayroq
1. supabase.com ga kiring, bepul hisob oching, "New project" bosing (nom: leila-travel, kuchli parol, yaqin region).
2. Chap menyudan **SQL Editor** → New query → `schema.sql` mazmunini to'liq joylab **Run**. "Success" chiqishi kerak.
3. **Authentication → Sign In / Providers → Email**: sinov vaqtida "Confirm email" ni o'chiring (keyin yoqing).
4. **Authentication → URL Configuration**: Site URL ga sayt manzilini yozing (hosting havolasi tayyor bo'lgach). Redirect URLs ga ham qo'shing (parolni tiklash havolasi shu yerga qaytadi).
5. **Project Settings → API**: `Project URL` va `anon public` kalitni nusxalang.
6. `config.js` faylni oddiy matn muharririda (Bloknot) oching, qiymatlarni qo'ying, saqlang.

### B) GitHub'ga yuklash (ixtiyoriy, lekin tavsiya)
**Brauzer orqali (buyruqsiz):**
1. github.com → New repository → nom `leila-travel` → Create.
2. "uploading an existing file" havolasini bosing.
3. ZIP ni kompyuterda oching va ichidagi **hamma narsani** (img papkasi bilan) sudrab tashlang. Commit changes.

**Buyruq bilan (kompyuterdagi Terminal / Git Bash, loyiha papkasi ichida):**
```
git init
git add .
git commit -m "Leila Travel"
git branch -M main
git remote add origin https://github.com/SIZNING-NOM/leila-travel.git
git push -u origin main
```

### C) Cloudflare Pages'ga joylash
**Usul 1 — GitHub orqali:** dash.cloudflare.com → Workers & Pages → Create → Pages → Connect to Git → repoyni tanlang.
Sozlamalar: Framework preset: **None**, Build command: **bo'sh**, Build output directory: **/** (yoki bo'sh).
**Usul 2 — GitHub'siz:** Create → Pages → **Upload assets** → loyiha nomi → papkani (yoki ZIP ni) yuklang → Deploy.
Tayyor bo'lgach `https://nom.pages.dev` manzili chiqadi. Menyu nomlari vaqt o'tishi bilan biroz o'zgarishi mumkin.

### D) Domen (keyinroq)
Domen sotib oling (masalan leilatravel.com), Cloudflare Pages → Custom domains → Set up a domain, ko'rsatmalarga amal qiling. Keyin Supabase'da Site URL ni yangi domenga almashtiring.

### E) Admin bo'lish
Saytda ro'yxatdan o'ting, so'ng Supabase SQL Editor'da (emailni almashtirib) ishga tushiring:
```
update public.profiles set is_admin = true where email = 'sizning@pochtangiz.com';
```

## 5. Buyruqlar
- **Build:** kerak emas.
- **Start (ishga tushirish):** kerak emas, hosting o'zi tarqatadi.
- **Kompyuterda ko'rib chiqish (ixtiyoriy):** Terminalda loyiha papkasida `python3 -m http.server 8000`, so'ng brauzerda `http://localhost:8000`.

## 6. Muhit o'zgaruvchilari
Yo'q. Faqat `config.js` ichidagi `SUPABASE_URL` va `SUPABASE_ANON_KEY` (ikkalasi ochiq bo'lishi mumkin).

## 7. Sinov ro'yxati (joylangandan keyin o'zingiz bajaring)
- [ ] Sayt ochiladi, rasmlar ko'rinadi, shriftlar yuklanadi.
- [ ] Telefon va kompyuterda tuzilma buzilmaydi.
- [ ] 5 ta tilni almashtirish, arab tilida o'ngdan chapga yozilishi.
- [ ] Kun/Tun rejimi.
- [ ] Ro'yxatdan o'tish → Supabase **Authentication → Users** da foydalanuvchi paydo bo'ladi.
- [ ] Chiqish va qayta kirish.
- [ ] Parolni tiklash: pochtaga havola keladi, yangi parol o'rnatiladi.
- [ ] Yo'nalish → Band qilish → Profil'da ko'rinadi; **Table Editor → bookings** da qator paydo bo'ladi.
- [ ] Bekor qilish → bazada status `cancelled` bo'ladi.
- [ ] Sevimlilar, aloqa formasi, obuna → tegishli jadvallarda ko'rinadi.
- [ ] Admin sahifasi faqat admin hisobida ma'lumot ko'rsatadi.
- [ ] Boshqa foydalanuvchi sizning band qilishlaringizni ko'rmasligi (ikkinchi hisob bilan tekshiring).

## 8. Xatolarni aniqlash
- **Sayt demo rejimda ishlayapti (baza ulanmagan):** `config.js` to'ldirilmagan yoki hostingga yuklanmagan; sahifani Ctrl+F5 bilan yangilang.
- **Brauzerda F12 → Console:** qizil xatolar sababini ko'rsatadi.
- **Ro'yxatdan o'tdim, lekin kira olmayapman:** "Confirm email" yoqilgan, pochtadagi havolani bosing.
- **Parolni tiklash havolasi ishlamayapti:** Supabase → URL Configuration da Site URL va Redirect URLs noto'g'ri.
- **Pochta kelmayapti:** Supabase'ning standart pochta xizmati juda cheklangan; spamni tekshiring, jiddiy ishga o'z SMTP (masalan Resend) ulang.
- **"permission denied" / "row-level security" xatosi:** `schema.sql` to'liq bajarilmagan; qayta Run qiling.
- **Sayt bir kundan keyin ishlamay qoldi:** Supabase loyihasi 7 kun faolsizlikdan to'xtagan; Dashboard → Restore.
- **Rasmlar chiqmayapti:** `img/` papkasi yuklanmagan (GitHub'ga sudrab tashlaganda papka tushmagan bo'lishi mumkin).
- **`_headers` ishlamayapti:** faqat Cloudflare Pages / Netlify'da ishlaydi. CSP hozir `Report-Only` rejimida, hech narsani to'smaydi; konsolda ogohlantirish yo'q bo'lsa, `Content-Security-Policy-Report-Only` ni `Content-Security-Policy` ga almashtirishingiz mumkin.

## 9. Keyinchalik doimiy serverga ko'chirish
- Statik fayllarni istalgan hostingga (VPS + Nginx, Netlify va h.k.) ko'chirish mumkin: papkani nusxalash kifoya.
- Baza: Supabase'dan `pg_dump` bilan eksport qilib, o'z PostgreSQL'ingizga ko'chirish mumkin. Doimiy ishlash uchun Supabase Pro (to'xtatilmaydi) ni ko'rib chiqing.
- Haqiqiy to'lov (Payme/Click) qo'shishdan **oldin**: narxni hisoblash va band qilishni server tomonda (Supabase Edge Function yoki RPC) bajaring. Hozir summa brauzerda hisoblanadi, buzuvchi uni o'zgartirishi mumkin.
- Yo'nalishlar va narxlar hozir kodda; admin paneldagi o'zgartirishlar umumiy bazaga yozilmaydi. Keyingi qadam: `destinations` jadvali.
- Rasmlar kichik (~300 px). Haqiqiy yuqori sifatli rasmlarni `img/` ga qo'ying va nomini saqlang.
