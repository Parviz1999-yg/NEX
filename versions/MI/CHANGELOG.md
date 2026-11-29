# MI Changelog

## 0.15.1
- Har bir ssenariy sahnasiga alohida davomiylik slayderi qo‘shildi; o‘zgarishlar darhol saqlanadi.
- Yakuniy studiyadagi vaqt boshqaruvi sahna muharriri bilan ikki tomonlama sinxronlandi.
- Sahna tanlash tugmalarida har bir sahnaning davomiyligi ko‘rsatiladi; umumiy rolik vaqti qayta hisoblanadi.
- Ekran yozish rejimida Pauza/Davom etish va Studiyaga qaytish tugmalari bitta ixcham panelga jamlandi.
- Yozuv boshqaruvlari 2,2 soniyadan so‘ng avtomatik yashiriladi va preview ustiga bosilganda qayta ko‘rinadi.
- NEX outro davomiyligi 5,2 soniya bo‘lib qoladi; TA fayllari o‘zgartirilmadi.
- Static syntax and layout checks completed; Android real-device visual verification remains pending.

## 0.15.0 — TA darajasidagi sahna boshqaruvi va 3D barqarorligi

- Three.js animatsiyasi endi har bir sahna uchun alohida kamera, obyekt joylashuvi, masshtab va orbit harakatiga ega; oltita sahna vizual jihatdan aniqroq farqlanadi.
- Animatsiya vaqti real playback vaqtiga bog‘landi: pauza bosilganda 3D obyekt ham muzlaydi, davom ettirilganda ayni joyidan davom etadi.
- Three.js renderer qayta yaratilganda eski geometriya/materiallar tozalanadi; eskirgan animatsiya sikllari va parallel render loop’lar to‘xtatildi.
- Sahna almashganda matn, davomiylik boshqaruvi, faol timeline va preview bir vaqtda sinxronlanadi.
- Sahna matni va davomiyligi tahrirlanganda o‘zgarish darhol qo‘llanadi; umumiy vaqt va timeline ham darhol yangilanadi.
- Ekran yozish rejimiga kirilganda rolik avtomatik ijroga tushadi; pauza/davom ettirish va studiyaga qaytish bitta playback holatini boshqaradi.
- MI’ning olti sahnali hikoya tuzilishi va 5,2 soniyalik NEX Liquid Metal outro saqlandi. TA kodi o‘zgartirilmadi.
- JavaScript sintaksisi va statik funksional tekshiruvlar bajarildi; Android qurilmadagi vizual/WebGL sinovi hali alohida talab etiladi.

## 0.14.2 — Restore seven-stage wizard

- Avvalgi sessiya yettinchi bosqichda saqlangan bo‘lsa ham, sahifa qayta ochilganda endi birinchi bosqich ko‘rsatiladi.
- Saqlangan ibora, HOOK, ssenariy, vizual profil va sozlamalar o‘chirilmaydi; yettinchi bosqichga qayta o‘tish mumkin.
- Barcha yetti bosqich navigatsiyasi saqlanadi.

## 0.14.1 — Asset cache fix

- HTML sahifasidagi JavaScript havolasi 0.13.0 eski cache kalitidan 0.14.1 ga yangilandi; CSS va JS uchun yagona versiya kaliti ishlatiladi.
- Bu eski brauzer keshidan avvalgi MI skriptini yuklash ehtimolini bartaraf etadi.
- JavaScript sintaksisi tekshirildi; haqiqiy Android/WebGL brauzer sinovi hali bajarilmagan.

## 0.14.0 — Unified mobile interface

- Yagona mobil interfeys: to‘q ko‘k gradient, moviy konturlar, yumaloq panellar, bir xil tugma va maydon uslubi. MI mazmuniy funksiyalari va alohida 3D preview saqlandi.
- Existing studio workflows and content fields were not intentionally changed.
- Visual validation on a physical Android device is still pending.

# MI — Maxsus iboralar o‘zgarishlar tarixi

## [0.11.1] — 2026-11-29

- MI konsepsiyasi ibora-markazli qilindi: ibora sahnasi kattalashtirildi va davomiyligi uzaytirildi.
- Muallif formasi qisqartirildi: ism va ixtiyoriy yillar, tarjimayi hol va asarlar maydonlari olib tashlandi.
- Muallif sahnasi qisqa atributsiya ko‘rinishiga o‘tkazildi; muallifni kiritish majburiy emas.
- Mazmun va kontekst ikkilamchi izohlovchi qatlam bo‘lib qoldi.


## [0.11.0] — 2026-11-29

- MI besh bosqichli mustaqil Reels studiyasiga aylantirildi.
- Muallif profili kengaytirildi: ism, yillar, faoliyat sohasi, mamlakat/davr, tarjimayi hol, asarlar va mualliflik holati.
- Ssenariy olti sahnaga o‘tkazildi: HOOK, IBORA, MUALLIF, MA’NO, KONTEKST, YAKUN.
- Kategoriya va matn signallari asosida besh deterministik vizual profildan biri tanlanadi; tanlov sababi ko‘rsatiladi.
- 9:16 jonli preview, Canvas tipografik qatlam, Three.js shaffof WebGL metall dekor va 2D fallback qo‘shildi.
- Olti sahnali timeline, matn/davomiylik tahriri, ijro/pauza/qayta boshlash va 5,2 soniyalik NEX outro qo‘shildi.
- Sessiya tiklash va tasdiqlanadigan «Yangi Reels» oqimi saqlandi.
- Ichki MP4 eksporti va audio montaj qo‘shilmadi; telefon ekran yozuvi va tashqi audio montaj ishlatiladi.
- Real qurilma sinovi hali bajarilmagan.

## [0.10.1] — 2026-11-29

- Iboraning maydonlari va yig‘ilgan matn sahifa yangilanganda brauzer sessiyasi ichida tiklanadi.
- «Yangi Reels» tasdiqlangandagina joriy ma’lumotlarni tozalaydi; tasdiq bekor qilinsa, ish saqlanadi.

## [0.10.0] — 2026-11-22 (boshlang‘ich qayd)

- Mustaqil MI modulining boshlang‘ich versiyasi.
- Ushbu boshlang‘ich qayd oldingi umumiy CHANGELOG tarixidan ko‘chirilgan to‘liq modul tarixini anglatmaydi; keyingi modulga tegishli o‘zgarishlar shu faylda alohida qayd etiladi.


## [0.12.0] — 2026-11-29

- MI oqimi avvalgi NEX studiyalariga mos yetti bosqichga ajratildi: IBORA → SSENARIY → OHANG → VIZUAL USLUB → RANG PALETRASI → ANIMATSIYA → STUDIO.
- HOOK majburiy qo‘lda kiritiladi; avtomatik hook fallback olib tashlandi. Ssenariyni qayta yig‘ish muallif yozgan HOOK’ni saqlaydi.
- Vizual yo‘nalish, sakkiz rang palitrasi va oltita animatsiya rejimi qo‘shildi. Standartlar: Gibrid vizual va Aqlli avtomatik animatsiya.
- Tanlangan sozlamalar 2D preview fon/typografika va 3D harakat tezligiga tatbiq qilinadi.
- Yakuniy studiyada ibora, HOOK, tanlangan sozlamalar va umumiy vaqt ko‘rsatiladi; olti sahna va 5,2 soniyalik NEX outro bir timeline’da ko‘riladi.
- Eski MI 0.11.1 sessiyasidagi avvalgi 05-bosqich (studio) yangi 07-bosqichga ko‘chiriladi. TA/FM/QF/PA kodlari o‘zgartirilmadi.

## [0.13.0] — 2026-11-29

- Yakuniy Reels Studio sahifasi TA/FM studiyalaridagi boshqaruv-paneli va preview tartibiga moslashtirildi; mobil ko‘rinishda boshqaruvlar va 9:16 preview vertikal joylashadi.
- Timeline’dagi NEX outro bandi bosilganda 5,2 soniyalik yakuniy sahnaga bevosita o‘tadi.
- Outro 3D qatlamiga xrom-suyuqlik oqimini ifodalovchi metall lentalar va orbit geometriyalari qo‘shildi; NEX logotipi oqim ustida ochiladi.
- Asosiy 3D obyekt ibora profili va ibora matni hash qiymatiga qarab farqlanadi; vizual natija deterministik presetlar asosida o‘zgaradi, generativ AI emas.
- TA/FM/QF/PA modullari o‘zgartirilmadi. Haqiqiy qurilma/WebGL tekshiruvi alohida talab etiladi.


## 0.14.3 — Yagona NEX vizual standarti
- TA mobil studiyasi skrinshotidagi to‘q ko‘k fon, moviy kontur, yumaloq panellar va yorqin gradient boshqaruv elementlari umumiy dizayn standarti sifatida ulandi.
- Umumiy tema `assets/css/studio-theme.css` faylidan yuklanadi; modul bosqichlari, matnlari va funksional mantiqi saqlandi.
- Mobil ekranlarda panellar, boshqaruv elementlari va tugmalar uchun bir xil kontrast va o‘lcham qoidalari qo‘llandi.


## 0.14.4 — Yakuniy studiya qayta qurildi
- Yakuniy sahifa TA ish oqimiga mos boshqaruv-paneli, sahna tanlash, davomiylik, kreativ variant va 9:16 preview tartibida qayta tuzildi.
- Sahna tanlash tugmalari endi tanlangan sahnaning vaqt nuqtasiga haqiqatan o‘tadi; outro tugmasi yakuniy 5,2 soniyaga o‘tkazadi.
- Android ekran yozuvi uchun alohida to‘liq ekran rejimi qo‘shildi; video eksporti va audio yozuvi qo‘shilmadi.
- JavaScript kesh versiyasi HTML bilan birxillashtirildi.


## 0.14.5 — TA studiya shabloniga to‘liq port
- Yakuniy sahifa TA studiyasidagi boshqaruv/preview ierarxiyasi, panel tartibi, sahna navigatsiyasi, vaqt indikatori va mobil joylashuv namunasi asosida qayta yig‘ildi.
- MI uchun maxsus 6 sahna + NEX Liquid Metal outro tarkibi va MI matn/3D renderer saqlandi.
- Sahna matni va davomiyligini qo‘llash hodisasidagi noto‘g‘ri selector tuzatildi; progress va faol sahna holati sinxronlashtirildi.
- Android ekran yozish rejimida preview markaziy 9:16 kadrga ajratildi.


## 0.14.6 — TA uslubidagi pauza va studiyaga qaytish
- Ekran yozish rejimida preview ustida alohida pauza/davom ettirish tugmasi ko‘rsatiladi.
- «Studiyaga qaytish» tugmasi TA’dagi kabi yozuv rejimidan xavfsiz chiqadi va rolikni pauzaga qo‘yadi.
- Oddiy studiya ijrosi va ekran yozish rejimi bitta playback holatini sinxron boshqaradi.
- Rolik davomiyligiga 30 soniyalik qat’iy limit qo‘yilmagan; har bir sahna 1,5–9 soniya oralig‘ida sozlanadi, NEX outro 5,2 soniya.
