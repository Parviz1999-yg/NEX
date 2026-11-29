## 0.3.0 — Version/cache alignment (2026-11-29)

- PA JavaScript cache-buster `app.js?v=0.3.0` bilan modulning `VERSION`, CSS va interfeys versiyasiga moslandi.
- Funksional kod va modul versiyasi o‘zgartirilmadi; bu faqat eskirgan brauzer keshini chetlab o‘tish va versiya belgilashni birxillashtirish tuzatishidir.

## 0.2.9 — Unified mobile interface

- Yagona mobil interfeys: to‘q ko‘k gradient, moviy konturlar, yumaloq panellar, bir xil tugma va maydon uslubi. PA mazmuniy funksiyalari saqlandi.
- Existing studio workflows and content fields were not intentionally changed.
- Visual validation on a physical Android device is still pending.

## [0.2.8] — 2026-11-29

- PA sessiya tiklashi joriy sahifa, tanlangan sahna va kreativ variant indeksini ham qamrab oladi.
- «Yangi Reels» tasdiqlangandagina joriy ishni tozalaydi; sahifa yangilanganda esa sessiya ichidagi ish tiklanadi.
- Studio sahifasiga qaytilganda 3D ko‘rinish qayta ishga tushiriladi.

## [0.2.5] — 2026-11-27

- Fan sohasi olib tashlanganidan keyin qolgan iqtisodiyotga xos eski shartli tarmoq tozalandi; 3D generator endi aniqlanmagan fan o‘zgaruvchisiga murojaat qilmaydi.
- 3D sahna aksent funksiyasi ham fan parametridan ajratildi.
- Asset cache va interfeys versiyasi 0.2.5 ga yangilandi.

## [0.2.4] — 2026-11-27

- Boshlang‘ich indikator va rang tavsifidagi QF’dan qolgan “fakt” yozuvlari PA terminlariga moslandi.
- PA vizual identifikatsiyasi uchun rang palitrasi xrom-kumush bilan cheklab qo‘yildi; tasodifiy variant almashtirish endi yorqin ranglarni yoqmaydi.
- Versiya va asset cache 0.2.4 ga yangilandi.

## [0.2.3] — 2026-11-27

- Fanlar tanlovi butunlay olib tashlandi: u mazmuniy aniqlikni yetarli oshirmasdan ortiqcha bosqich va noto‘g‘ri vizual ustuvorlik keltirayotgan edi.
- 3D kompozitsiya endi bevosita tushuncha turiga bog‘langan; aksioma, postulat, falsafiy tamoyil, mantiqiy qonun va nazariy tamoyil alohida vizual mantiqqa ega.
- Interfeysdan fan sohasi maydoni va unga bog‘liq kod olib tashlandi.
- Cache va ko‘rinadigan versiya 0.2.3 ga yangilandi.

## [0.2.2] — 2026-11-27

- Fan sohasi ixtiyoriy qilindi; tanlanmasa 3D kompozitsiya tamoyil turiga qarab tanlanadi.
- 3D sahna mantiqi fan nomidan oldin tushuncha turiga (aksioma, postulat, falsafiy tamoyil, mantiqiy qonun, nazariy tamoyil) tayanadi.
- QF’dan qolgan LED-displey dekor elementi olib tashlandi; PA’ning suyuq xrom vizual tili saqlandi.
- Manba va qo‘llanish doirasi yakuniy sahnada ko‘rsatiladi; manba hamda nazariy asos majburiy maydonlarga aylandi.
- Sessiya ichida avtomatik qoralama saqlash va tiklash qo‘shildi.
- Interfeys versiyasi hamda CSS/JS cache versiyalari 0.2.2 ga moslandi.

## [0.2.1] — 2026-11-27

- Suyuq xrom yuzalar uchun studiya ichida yaratiladigan CubeTexture reflection muhiti qo‘shildi; metall yuzalarda realistik yorug‘lik akslari kuchaytirildi.

## [0.2.0] — 2026-11-27

- PA 3D sahnalari g‘oya va bilim sohasiga mos abstrakt kompozitsiyalarga qayta qurildi.
- Suyuq xrom/metall materiallari (yuqori metalness, silliq clearcoat, deformatsiyalangan organik geometriya) kiritildi.
- Neon emissive effektlar, yorqin aksentlar va haddan tashqari kuchli yoritish pasaytirildi; ACES tone mapping qo‘llandi.
- Katta 2D dekor fonlari, panjara va parametr kartasi olib tashlanib, 2D canvas asosan matn va minimal identifikatsiya uchun qoldirildi.
- 3D obyekt yuqoriroq kompozitsiyaga, matn esa pastki qismga ko‘chirildi.
- WebGL preview va ekran yozish qatlamlari bir xil 3D sahnadan foydalanishda davom etadi.

## [0.1.0] — 2026-11-26

- QF mustaqil studiyasining yetti bosqichli interfeysi PA uchun nusxalandi va mazmuni postulatlar, aksiomalar hamda falsafiy tamoyillarga moslashtirildi.
- Besh sahnali ssenariy HOOK → TAMOYIL → MA’NO → QO‘LLANISH → CHEGARA VA XULOSA tartibiga o‘zgartirildi.
- Forma tushuncha turi, bilim sohasi, manba, nazariy asos va qo‘llanish doirasi uchun qayta tuzildi.
- Faktga xos obyektlar o‘rniga abstrakt mantiqiy/geometrik 3D kompozitsiyalar qo‘llandi.
- NEX vizual identifikatsiyasi, 9:16 preview, yozuv rejimi va 5,2 soniyalik NEX outro saqlandi.
- Statik kod tekshiruvi va haqiqiy qurilma sinovlari alohida bajarilishi kerak.


## 0.3.0 — Yagona NEX vizual standarti
- TA mobil studiyasi skrinshotidagi to‘q ko‘k fon, moviy kontur, yumaloq panellar va yorqin gradient boshqaruv elementlari umumiy dizayn standarti sifatida ulandi.
- Umumiy tema `assets/css/studio-theme.css` faylidan yuklanadi; modul bosqichlari, matnlari va funksional mantiqi saqlandi.
- Mobil ekranlarda panellar, boshqaruv elementlari va tugmalar uchun bir xil kontrast va o‘lcham qoidalari qo‘llandi.
