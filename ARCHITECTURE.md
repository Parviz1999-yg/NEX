# NEX — Arxitektura va modul chegaralari

**Versiya:** 0.10.2
**QF moduli:** 0.16.5  
**Holat:** mustaqil studiyalarga ajratishning birinchi arxitektura relizi.

## 1. Umumiy tuzilma

    NEX/
    ├── index.html
    ├── assets/css/dashboard.css
    ├── tavsiya-akkaunt/
    ├── foydali-manba/
    ├── qiziqarli-fakt/
    │   ├── index.html
    │   ├── style.css
    │   └── app.js
    ├── maxsus-iboralar/
    └── versions/
        ├── TA/{VERSION,CHANGELOG.md}
        ├── FM/{VERSION,CHANGELOG.md}
        ├── QF/{VERSION,CHANGELOG.md}
        └── MI/{VERSION,CHANGELOG.md}

## 2. Arxitektura qoidalari

1. Ildiz sahifa faqat modullar katalogi.
2. Har modul o‘z HTML, CSS va JavaScript fayllariga ega.
3. Umumiy NEX versiyasi ildizda, studiya versiyalari versions/ ichida mustaqil yuritiladi.
4. Modullararo o‘tish URL navigatsiyasi orqali bajariladi.
5. TA va FM himoyalangan. Ularning ichki funksiyalari, dizayni va ish oqimiga alohida ruxsatsiz tegilmaydi.


## 2.1 Reels sessiyasi va yangi Reels qoidasi

- Barcha amaldagi Reels studiyalarida joriy ish faqat shu brauzer sahifasi sessiyasi doirasida `sessionStorage` orqali vaqtincha tiklanadi; server yoki doimiy loyiha bazasi yaratilmaydi.
- Sahifa yangilansa, joriy Reelsning forma qiymatlari, sahna matnlari, davomiyligi va vizual sozlamalari tiklanadi.
- Joriy ish faqat foydalanuvchi «Yangi Reels» amalini tasdiqlaganda tozalanadi. Bekor qilinsa, joriy ish saqlanib qoladi.
- Yangi Reels oldingi mavzu, ssenariy yoki sahna ma’lumotlariga avtomatik bog‘lanmaydi.
- Har bir modul o‘zining alohida sessiya kalitidan foydalanadi; bir moduldagi yangi Reels boshqa modul ma’lumotlariga ta’sir qilmaydi.

## 3. TA chegarasi

- TA alohida tavsiya-akkaunt/ manzilida ishlaydi.
- TA ning ichki formasi, besh sahnali oqimi, ssenariy yaratish va render kodi alohida nusxada saqlanadi.
- TA fayllariga QF ishlari davomida o‘zgartirish kiritilmaydi.

## 4. FM chegarasi

- Mavjud foydali-manba/ moduli joyida qoldirilgan va himoyalangan.
- FM fayllariga QF ishlari davomida o‘zgartirish kiritilmaydi.

## 5. QF — Qiziqarli fakt

### Ma’lumot modeli
Fakt tasnifi:
- Ilmiy fakt
- Postulat (isbotsiz qabul qilinadigan)
- 100 foiz ishonchli
- Tekshiruvda

Fan sohasi tasnifdan mustaqil. Manba nomi, dalil/izoh va tekshiruv qaydi alohida maydonlarda saqlanadi. Manba URL/HTTPS maydoni va havola validatsiyasi mavjud emas.

### Reels ishlab chiqarish arxitekturasi — FM modelining QF’ga moslashtirilgan nusxasi
- QF yetti bosqichli sahifalararo oqimdan foydalanadi: 1) fakt ma’lumotlari, 2) besh qismli ssenariy, 3) bayon uslubi, 4) vizual til, 5) rang palitrasi, 6) animatsiya, 7) NEX Reels Studio.
- Har bir bosqich alohida sahifa; foydalanuvchi oldingi/keyingi tugmalari bilan o‘tadi.
- Reels Studio’da chap boshqaruv paneli, o‘ng tomonda 9:16 jonli preview, pastda vaqt chizig‘i va besh sahna tanlagichi mavjud.
- Ssenariy matnlari HOOK → FAKT E’LONI → MAZMUN → HOLAT → YAKUN tartibida alohida sahnalarda ketma-ket ko‘rsatiladi. Matn satrlari sahna davomida bosqichma-bosqich animatsiya bilan paydo bo‘ladi.
- Har bir sahna davomiyligi alohida sozlanadi; rolikni ko‘rish, pauza/davom ettirish va boshidan qayta boshlash mumkin.
- Ekran yozish rejimi 1080×1920 WebGL va matn qatlamlarini ko‘rsatadi; foydalanuvchi telefonning o‘z ekran yozish funksiyasi bilan yozib oladi. Bu browser ichidagi MP4 eksport emas.
- Fakt fan sohasi va matn kalit so‘zlariga mos 3D obyektlar saqlanadi.
- HTTPS/manba URL maydoni va URL validatsiyasi mavjud emas; manba nomi, dalil va tekshiruv qaydi saqlanadi.
- Ovoz va musiqa tashqi ilovalarda qo‘shiladi; audio montaj va yakuniy birlashtirish ham tashqi ilovada bajariladi.

### 01 — Fakt ma’lumotlari formasi
- Fakt tasnifi, fan sohasi, sarlavha, manba nomi, dalil/tekshiruv izohi va tekshiruv holati bitta `source-fields` konteynerida turadi.
- `source-fields` CSS’i select, input va textarea elementlarini bir xil o‘lcham, padding, chegara va fokus holati bilan boshqaradi.
- Bu QF ichidagi forma tuzilmasi; TA va FM kodlari bilan umumiy bog‘liqlik qo‘shilmaydi.

### Ssenariy
1. HOOK
2. FAKT E’LONI
3. MAZMUNI
4. HOLATI
5. FIKR SO‘RASH yoki CHORLOV

### 3D vizualizatsiya
- QF 0.11.0 da Three.js 0.180.0 dinamik CDN importi asosida haqiqiy WebGL renderer qo‘shildi.
- QF 0.12.0 da fakt sarlavhasi, e’lon, mazmun va dalildagi kalit iboralarga tayangan deterministik sahna profillari qo‘shildi. Masalan, qora tuynuk, Oy, Quyosh, DNK, H₂O, magnit, Misr piramidasi va aylana uchun maxsus kompozitsiyalar mavjud.
- Kamera ko‘rinishi, animatsiya tezligi, pauza/davom ettirish va besh ssenariy bosqichiga bog‘langan kamera urg‘usi boshqariladi.
- QF 0.14.0 da FM uslubidagi 9:16 jonli preview, besh sahnali Reels timeline, sahna matnini tahrirlash va har bir sahna davomiyligini alohida sozlash qo‘shildi.
- Har bir sahnadagi matn satrlari animatsiya bilan birma-bir paydo bo‘ladi; sahnalar HOOK’dan YAKUN’gacha avtomatik ketma-ket almashadi.
- 1080×1920 yozuv overlay’i telefon ekran yozuvi bilan olinadi. Bu ichki MP4 eksport emas; audio va yakuniy audio-video montaj tashqi ilovada bajariladi.
- Ushbu kalit so‘z qoidalari AI semantik tahlili emas; noma’lum yoki aniqlanmagan faktlar fan sohasi bo‘yicha bazaviy sahnadan foydalanadi.
- Ovoz yozish, musiqa yaratish/tanlash, audio montaj va yakuniy audio-video birlashtirish QF ichida bajarilmaydi; ovoz, musiqa va yakuniy montaj tashqi ilovalarda tayyorlanadi. Vizual rolik 1080×1920 ekran yozish oynasi orqali yozib olinadi.
- Mobil/desktop jonli WebGL sinovi hali real qurilmalarda tasdiqlanishi kerak.
- Fan sohasi bo‘yicha boshlang‘ich sahna kompozitsiyalari: Fizika, Biologiya, Tarix, Matematika, Astronomiya, Kimyo, Geografiya, Texnologiya va Psixologiya.
- Renderer canvas o‘lchamini konteynerga moslaydi va sahnani avtomatik aylantiradi.
- Kalit so‘zga asoslangan ayrim fakt profillari mavjud, lekin bu umumiy semantik tahlil yoki erkin faktlar uchun avtomatik 3D model generatsiyasi emas.
- Mobil qurilmalarda WebGL, CDN mavjudligi va sahna ishlashi real brauzerda tekshirilishi shart.

### QF 0.16.5: WebGL va video kompozitsiyasi

- Video qatlamlari qat’iy tartibda: 2D fon canvas → alpha shaffof WebGL canvas → 2D matn/ma’lumot canvas.
- WebGL sahnasi fonni o‘zi bo‘yamaydi; shaffof render orqali 2D fon ustida ko‘rinadi.
- Ma’lumot kartasi bitta: Tasnif, Manba, Dalil va Tekshiruv qiymatlari tegishli sahna boshida shtamp ko‘rinishida ochiladi.
- NEX outro paytida 3D sahna yashiriladi, metallik yakun va NEX brend qatlamlari ko‘rsatiladi.

### 3D sahna harakati va fakt e’loni displeyi
- Reels ichki matn qatlamida sahna nomlari va texnik indekslar chizilmaydi; ular faqat studiya boshqaruv interfeysida qoladi.
- 3D obyektlar tanlangan harakat uslubiga mos ritmik aylanish, suzish va masshtab animatsiyasini bajaradi.
- Fakt e’loni sahnasida metall romli, yoritilgan chetli, skan-chiziqli 3D smart LED displey ishlatiladi; Canvas qatlamida chuqur rangli panel, grid va yorug‘lik skani kompozitsiyasi chiziladi.

### Liquid Metal fon va NEX outro
- Har bir QF Reels sahnasida animatsiyalanuvchi xrom-kumush gradient, suyuq metall yorug‘lik oqimlari va vignette fon sifatida ishlatiladi.
- Fakt e’loni displeyining korpusi xrom-metal materialda; ekran qora-ko‘k, konturi sovuq oq emissiv.
- Umumiy video yakunida 5,2 soniya ajratilgan NEX outro: suyuq metall wipe, metallik NEX yozuvi, orbital halqa va brend shiori. QF 0.16.4 da brend yakuni qaytarildi.
- Manba/tekshiruv paneli asosiy video boshidan barcha sahnalarda ixcham ko‘rinadi; har sahna oxirida tasnif, manba, dalil yoki tekshiruv holati muhr uslubidagi animatsion shtamp bilan beriladi.
- Hook va 01/05 texnik indekslari faqat studiya interfeysida; Reels kadrlarida ko‘rsatilmaydi.

### Audio chegarasi
- Ovoz yozish, musiqa yaratish/tanlash, audio montaj va yakuniy Reels eksporti QF doirasiga kiritilmaydi; bular tashqi ilovalarda bajariladi.

### Epistemik talablar
- Postulat empirik isbotlangan fakt sifatida ko‘rsatilmaydi.
- “Tekshiruvda” ma’lumoti tasdiqlangan xulosa sifatida bayon qilinmaydi.
- “100 foiz ishonchli” mutlaq haqiqat kafolati emas; manba va dalil ko‘rsatilishi kerak.
- Kelajakdagi ma’lumotlar modelida fakt turi va verifikatsiya holati alohida maydonlar bo‘lishi ma’qul.

## 6. MI — Maxsus iboralar

### 6.1. Mahsulot maqsadi va modul chegarasi

MI — aforizm, mualliflik iborasi, hayotiy fikr, falsafiy jumla va qisqa mazmunli ifodalarni tipografik hikoya asosida 9:16 Reels ko‘rinishiga aylantiradigan mustaqil studiya. MI postulat/aksiomalarni ilmiy-nazariy tizim sifatida tahlil qiladigan PA o‘rnini bosmaydi; MI markazida iboraning ifodasi, talqini va hissiy ta’siri turadi.

- MI o‘zining HTML, CSS va JavaScript fayllariga ega; TA/FM/QF/PA kodidan runtime bog‘liqlik olmaydi.
- TA va FM himoyalangan; ularga o‘zgartirish kiritilmaydi.
- QF tarixiy/arxiv modulidir. MI uning faktga xos semantikasi yoki obyektlarini ishlatmaydi.
- NEX outro vizual tamoyili mustaqil implementatsiya qilinadi; boshqa modulning kodini bevosita import qilish yoki o‘zgartirish mumkin emas.
- Audio yozish, musiqa yaratish/tanlash va yakuniy audio-video montaj tashqi ilovalarda bajariladi.
- Reels 1080×1920 (9:16) kompozitsiyada ko‘rsatiladi; foydalanuvchi telefon ekran yozuvini ishlatadi. Ichki MP4 eksporti arxitektura doirasiga kirmaydi.

### 6.2. Foydalanuvchi oqimi — besh bosqich

1. **IBORA MA’LUMOTLARI:** xarakter/kategoriya, iboraning aniq matni, muallif yoki manba, mazmuniy talqin va qo‘llanish konteksti. Muallif/manba noma’lum bo‘lishi mumkin; noma’lum qiymat uydirib to‘ldirilmaydi.
2. **SSENARIY:** besh sahnali matn shakllanadi: HOOK → IBORA → MA’NO → KONTEKST → YAKUNIY FIKR. Dastlabki matn formadagi qiymatlardan tuziladi; foydalanuvchi har bir sahnani tahrirlashi mumkin.
3. **BAYON OHANGI:** jiddiy, falsafiy, sodda, motivatsion, tahliliy yoki boshqa oldindan belgilangan ohanglardan biri tanlanadi. Ohang matn ritmi, shrift vazni va animatsiya tezligiga ta’sir qiladi, iboraning mazmunini o‘zboshimchalik bilan o‘zgartirmaydi.
4. **AQLLI VIZUAL TAHLIL:** tizim ibora kategoriyasi, matn uzunligi, kalit so‘zlar, tinish belgilari va bayon ohangidan deterministik vizual profil tanlaydi. Tanlangan profil va uning sababi foydalanuvchiga ko‘rsatiladi. Bu bosqich internetga ulanmaydi va AI semantik tahlili deb taqdim etilmaydi.
5. **NEX REELS STUDIO:** 9:16 jonli preview, besh sahna tanlagichi, sahna matnini tahrirlash, har bir sahna davomiyligini sozlash, ijro/pauza/qayta boshlash, ekran yozish rejimi va NEX outro.

### 6.3. Aqlli avtomatik vizual profil

Animatsiya turi foydalanuvchidan majburiy qo‘lda tanlatilmaydi. MI ichida tushunarli, tekshiriladigan qoidalar asosidagi profil tanlash mexanizmi ishlaydi.

- **Kinetic Reveal:** qisqa, keskin va buyruq ohangidagi iboralar; so‘zlar ketma-ket ochiladi, masshtab va joylashuv urg‘usi ishlatiladi.
- **Chrome / Liquid Metal:** kuch, vaqt, imkoniyat, iroda, o‘zgarish kabi mazmuniy signallar; xrom material, suyuq metall oqimi va 3D tipografik urg‘u.
- **Editorial Composition:** falsafiy, mulohazali yoki uzun jumlalar; jurnal maketi, serif/sans kontrasti, tartibli satrlar va sokin kamera.
- **Cinematic Light:** hissiy, motivatsion yoki savol shaklidagi matn; yorug‘lik nuri, chuqurlik, parallax va sekin reveal.
- **Minimal Typography:** juda qisqa yoki bir necha so‘zli iboralar; ortiqcha dekorlarsiz yirik tipografika.

Profil tanlash ustuvorligi: aniq kategoriya signali → mazmuniy kalit so‘zlar → matn uzunligi va punktuatsiya → neytral fallback. Bir nechta profil mos kelsa, oldindan belgilangan ustuvorlik va barqaror hash/seed asosida bittasi tanlanadi; bir xil kirish ma’lumoti qayta ochilganda bir xil profil chiqishi kerak. Foydalanuvchi umumiy vizual intensivlik va harakat tezligini sozlashi mumkin, ammo animatsiya profilini qo‘lda almashtirish asosiy oqimda bo‘lmaydi.

### 6.4. Gibrid vizual til

- **2D qatlam:** tipografika, satr kompozitsiyasi, yorug‘lik/gradient, editorial elementlar va NEX brend qatlamlari.
- **3D qatlam:** xrom harflar, abstrakt metall shakllar, chuqurlik va kamera harakati. 3D dekor matnni bosib ketmasligi yoki asosiy iborani o‘qishni qiyinlashtirmasligi kerak.
- **Fon:** qora-ko‘mir va chuqur grafit asos, kumush/xrom akslar; rangli aksent faqat ibora kayfiyatini kuchaytirsa ishlatiladi. Bir xil binafsha yoki ko‘k rang barcha kontentga majburan qo‘llanmaydi.
- **Kompozitsiya:** asosiy ibora birinchi vizual ustuvorlikka ega; muallif/manba ikkilamchi, izoh esa uchinchi darajali qatlam.
- **Harakat:** sahna o‘tishlari, matn reveal va kamera harakati bitta ritmga moslanadi; doimiy aylanish yoki takroriy effektlardan qochiladi.
- **NEX outro:** asosiy besh sahnadan alohida yakuniy qatlam. Davomiyligi 5,2 soniya qilib belgilanadi; xrom/suyuq metall wipe, NEX logotipi, orbital urg‘u va tasdiqlangan brend shiori ishlatiladi.

### 6.5. Sahna va vaqt modeli

- Asosiy Reels beshta mustaqil sahnadan iborat; har bir sahna matni va davomiyligi alohida holatda saqlanadi.
- Dastlabki davomiylik matn uzunligi va tanlangan bayon ohangidan hisoblanadi; foydalanuvchi har bir sahnani alohida o‘zgartira oladi.
- Davomiylik uchun xavfsiz chegaralar belgilanadi; juda uzun matn bir kadrga tiqilmaydi, satrlarga bo‘linadi.
- Umumiy vaqt = besh asosiy sahna davomiyligi yig‘indisi + 5,2 soniyalik NEX outro.
- Timeline, preview, ekran yozish oynasi va vaqt indikatori bitta vaqt hisoblash funksiyasidan foydalanadi.
- HOOK/01–05 kabi texnik yorliqlar studiya boshqaruvida ko‘rinadi, lekin yakuniy Reels kadriga chiqarilmaydi.

### 6.6. Ma’lumot modeli va sessiya

MI joriy sessiyasi quyidagi mantiqiy qismlardan tashkil topadi:

- `phraseData`: category, phrase, author/source, meaning, context.
- `script`: hook, phraseScene, meaningScene, contextScene, ending.
- `presentation`: tone, audience (agar keyinchalik kiritilsa).
- `visualProfile`: avtomatik tanlangan profil, tanlash sababi, intensity, motionSpeed, deterministicSeed.
- `scenes[5]`: matn, davomiylik, tahrirlangan/tahrirlanmagan belgisi.
- `studioState`: joriy sahifa, faol sahna, playback vaqti, variant seed.

Sessiya faqat modulga xos `sessionStorage` kalitida vaqtincha saqlanadi. Sahifa yangilanganda forma, avtomatik profil, tahrirlangan sahna matnlari va davomiyliklar tiklanadi. «Yangi Reels» tasdiqlangandagina MI sessiyasi tozalanadi; bekor qilish hech narsani o‘zgartirmaydi. Doimiy server bazasi yoki foydalanuvchi akkauntiga bog‘langan saqlash qo‘shilmaydi. Saqlash hajmi cheklanganligi sababli katta rasm/audio fayllar sessiyaga joylanmaydi.

### 6.7. Texnik qatlamlar va javobgarlik

- `index.html`: besh bosqichli wizard, forma, studio boshqaruvi, 9:16 preview canvas qatlamlari va ekran yozish qobig‘i.
- `style.css`: MI ga xos, mobil-first interfeys; 2D/3D preview qatlamlarining z-index va aspect-ratio qoidalari.
- `app.js`: forma holati, validatsiya, ssenariy yig‘ish, qoidaviy vizual profil tanlash, sahna/timing modeli, sessiya tiklash va preview orkestratsiyasi.
- 2D Canvas: matn, fon, gradient, yorug‘lik va editorial kompozitsiya.
- Three.js/WebGL: shaffof fonli 3D metall obyektlar va kamera. WebGL ishlamasa, 2D tipografik fallback ishlashi kerak.
- Render qatlamlari qat’iy tartibda: 2D fon → shaffof WebGL 3D → 2D tipografika/ma’lumot → NEX outro.
- Tashqi kutubxona CDN orqali yuklansa, yuklanish xatosi foydalanuvchiga aniq ko‘rsatiladi; asosiy matn preview’si kutubxona yo‘qligida ham ishlaydi.

### 6.8. Matn sifati, manba va etik chegaralar

- Iboraning asl matni foydalanuvchi kiritgan shaklda saqlanadi; imlo yoki muallif nomi avtomatik ravishda taxmin bilan tuzatilmaydi.
- Muallif noma’lum bo‘lsa, «Muallifi noma’lum» yoki «Manba ko‘rsatilmagan» deb ochiq ko‘rsatiladi; mashhur shaxsga asossiz nisbat berilmaydi.
- Mazmuniy izoh iboraning talqini sifatida beriladi; u muallifning tasdiqlangan niyati sifatida ko‘rsatilmaydi.
- Tizim foydalanuvchi kiritmagan tarixiy kontekst, iqtibos manbasi yoki faktni o‘zi to‘qib chiqarmaydi.
- Avtomatik vizual tahlil faqat vizual tanlov mexanizmi; u iboraning tarixiy muallifligini, haqiqiyligini yoki ilmiy to‘g‘riligini tekshirmaydi.

### 6.9. Qabul mezonlari

MI birinchi to‘liq relizga tayyor deb hisoblanishi uchun:
1. Besh bosqichli oqimdan boshidan oxirigacha o‘tish mumkin.
2. Barcha besh sahna matni avtomatik tuziladi va alohida tahrirlanadi.
3. Bir xil kirish ma’lumoti bir xil avtomatik vizual profilni beradi; profil sababi ko‘rsatiladi.
4. 2D/3D qatlamlar matn o‘qilishini buzmaydi; WebGL ishlamasa 2D fallback mavjud.
5. Har sahna davomiyligi, umumiy vaqt, pause/resume va restart bir-biriga mos ishlaydi.
6. NEX outro besh asosiy sahnadan keyin bir marta ijro etiladi.
7. 9:16 ekran yozish rejimi mobil qurilmada moslashadi; audio tashqi ilovada qoladi.
8. Sahifa yangilanganda joriy sessiya tiklanadi; «Yangi Reels» faqat tasdiqdan keyin tozalaydi.
9. MI o‘zgarishlari TA/FM/QF/PA fayllariga ta’sir qilmaydi.
10. Android mobil brauzer va desktop brauzerda real runtime sinovidan o‘tadi.

### 6.10. Hozirgi holat

MI v0.10.1 — ibora ma’lumotlari formasi va sessiya tiklash mavjud bo‘lgan boshlang‘ich holat. Yuqoridagi bandlar keyingi ishlab chiqish uchun tasdiqlangan arxitektura mezonlari hisoblanadi; bu funksiyalar hali amalda ishlab chiqilgan yoki real qurilmada sinovdan o‘tgan deb hisoblanmaydi.

## 7. Versiyalash

- Umumiy NEX va har bir studiya versiyasi alohida yuritiladi.
- Mustaqil studiya o‘zgarishi faqat o‘sha studiya versiyasini oshiradi.
- SemVer: PATCH — tuzatish; MINOR — mos yangi funksiya; MAJOR — mos kelmaydigan arxitektura o‘zgarishi.
- TA va FM himoyalangan; ular bo‘yicha har qanday o‘zgarish uchun alohida ruxsat kerak.

- QF v0.15.5: yakuniy 5,2 soniyalik outro FM bilan bir xil qilindi — suyuq xrom to‘lqini, NEX logotipi, orbital chiziq va slogan. FM manba fayllari o‘zgartirilmagan.


## 8. 2026-11-22 — TA/FM/QF audit va xavfsiz tozalash

- Audit zaxirasi: `backup/nex-before-dead-code-cleanup-2026-11-22` (auditdan oldingi `main` holati).
- TA 0.10.2: faqat chaqirilmaydigan `getToneVisual()` yordamchisi olib tashlandi; render, forma, sahna va dizayn oqimi saqlandi.
- FM 0.9.7: kodga o‘zgartirish kiritilmadi. Statik tekshiruvda aniq chaqirilmaydigan funksiya topilmadi; FM muhofazasi saqlandi.
- QF 0.15.6: chaqirilmaydigan `showNext()`/`sceneControls()`, foydalanilmaydigan holat o‘zgaruvchilari va o‘qilmaydigan yashirin DOM maydonlari olib tashlandi. `motionSpeed` doim 1 bo‘lgani sababli ko‘paytuvchini olib tashlash animatsiya tezligini o‘zgartirmaydi.
- Statik tekshiruvlar real brauzer, WebGL, Android qurilma va ekran yozish sinovining o‘rnini bosmaydi.


## 9. QF 0.16.0 — sahna renderi va vaqt arxitekturasi

- Asosiy davomiylik `mainDuration()` bilan besh sahnaning yig‘indisi sifatida hisoblanadi. Yakuniy davomiylik `fullDuration()` = asosiy davomiylik + 5200 ms. Outro faqat asosiy besh sahna tugagandan keyin chiziladi.
- Timeline, preview playback, pause/resume, recording overlay va yozuv davomiyligi to‘liq davomiylikni ishlatadi.
- 3D renderer beshta alohida sahna guruhini yaratadi. Har bir guruhda mavzu modeli va o‘ziga xos sahna dekorlari mavjud; faol guruh sahna indeksiga qarab ko‘rsatiladi.
- Vizual til: cinematic, kinetic, editorial va future rejimlari alohida 2D frame va 3D dekor/camera profillariga ega.
- Bayon profili: sakkiz ohang uchun tipografika, satr oralig‘i, stagger, reveal va yo‘nalish parametrlari.
- Palitra: sahna fonidan tashqari material ranglari, emissive va uchta yoritish manbasiga tatbiq etiladi.
- Kamera: sahna bo‘yicha masofa va pozitsiya profillari, silliq interpolatsiya va pointer parallax.
- Fakt yorlig‘i `window.qfSceneCue` dan olinadi; Beshinchi asosiy YAKUN sahnasida manba, dalil, tasnif va tekshiruv holati ko‘rsatiladi; undan keyin NEX outro boshlanadi.
- Semantik moslashtirish so‘z/ibora normalizatsiyasi va oldindan belgilangan sinonimlar bilan ishlaydi; bu deterministik qoidaviy tizim, AI yoki mustaqil ilmiy tekshiruv emas.
- Audio va musiqa tashqi ilovada; telefon native screen recorder ishlatiladi, ichki MP4 eksporti yo‘q.


## PA — Postulat va aksioma (0.1.0)

PA mustaqil modul bo‘lib, QF’ning yetti bosqichli Reels Studio mexanizmi va NEX outro qatlamini qayta ishlatadi. Mazmun modeli fakt tekshiruvidan tamoyil/aksioma turi, bilim sohasi, nazariy asos, qo‘llanish doirasi va cheklovga o‘zgartirilgan. Besh sahna: HOOK, TAMOYIL, MA’NO, QO‘LLANISH, CHEGARA VA XULOSA. 3D sahnalar abstrakt geometrik va mantiqiy kompozitsiyalardan foydalanadi; QF’ning faktga xos obyektlari PA ichida chaqirilmaydi.


### 6.11 MI v0.11.0 — birinchi to‘liq tipografik Reels studiyasi (2026-11-29)

Ushbu band 6.2–6.10 dagi dastlabki besh sahnali konsepsiyani amalga oshirish uchun yangilaydi. MI endi olti asosiy sahnadan foydalanadi:

1. HOOK
2. IBORA
3. MUALLIF
4. MA’NO
5. KONTEKST
6. YAKUN

**Muallif ma’lumotlari:** to‘liq ism, yashagan yillari, faoliyat sohasi, mamlakat/davr, qisqa tarjimayi hol, mashhur asarlar va ibora muallifligining tasdiqlanish holati. Muallif noma’lum yoki nisbat tekshirilmagan bo‘lsa, bu holat videoda ochiq aytiladi; tizim muallifni taxmin bilan to‘ldirmaydi.

**Ishchi oqim:** besh bosqichli mustaqil wizard: 1) ibora va muallif ma’lumotlari, 2) olti sahnali tahrirlanadigan ssenariy, 3) bayon ohangi va auditoriya, 4) qoidaviy avtomatik vizual profil, 5) NEX Reels Studio.

**Render:** 9:16 preview ichida 2D Canvas fon va tipografika qatlamlari, shaffof Three.js/WebGL metall dekor qatlami mavjud. Three.js CDN yuklanmasa, 2D preview ishlashda davom etadi. 1080×1920 kompozitsiya telefon ekran yozuvi uchun mo‘ljallangan; ichki MP4 eksporti yo‘q.

**Avtomatik vizual profil:** Kinetic Reveal, Chrome/Liquid Metal, Editorial Composition, Cinematic Light va Minimal Typography profillari kategoriya, ibora matni, kalit so‘zlar va uzunlikka asoslangan deterministik qoidalar bilan tanlanadi. Profil sababi interfeysda ko‘rsatiladi. Bu AI semantik tahlili yoki iqtibos muallifligini tekshirish xizmati emas.

**Studio boshqaruvi:** olti sahna timeline’i, har bir sahna matni va davomiyligini tahrirlash, ijro/pauza/qayta boshlash, umumiy vaqt indikatori va 5,2 soniyalik alohida NEX outro. Audio tashqi ilovada qo‘shiladi.

**Sessiya:** forma, sahnalar, profil va bosqich `sessionStorage` da modulga xos kalit bilan vaqtincha tiklanadi. «Yangi Reels» faqat tasdiqdan keyin MI sessiyasini tozalaydi.

**Cheklov:** mualliflik holati foydalanuvchi kiritgan qiymat sifatida ko‘rsatiladi; MI internetdan manba qidirmaydi va iqtibosning tarixiy haqiqiyligini mustaqil tekshirmaydi. Real Android/desktop brauzer va WebGL sinovi hali bajarilishi kerak.


### MI v0.11.1 — ibora-markazli tahrir

MI da asosiy vizual va mazmuniy obyekt — ibora. Muallif ma’lumoti ikkilamchi va ixcham: ism hamda ixtiyoriy yashagan yillari; tarjimayi hol, kasb, mamlakat va asarlar maydonlari ishlatilmaydi. Muallif nomi majburiy emas. IBORA sahnasi 6,5 soniya va yirikroq tipografik urg‘u oladi; MUALLIF sahnasi 2,5 soniyalik qisqa atributsiya. MA’NO va KONTEKST iborani ochib beruvchi yordamchi sahnalardir.


### 6.12 MI v0.12.0 — studiya sozlamalari va yetti bosqichli yakuniy oqim

MI wizard avvalgi NEX studiyalarining boshqaruv tartibiga moslashtirildi:
1. **IBORA:** ibora, majburiy qo‘lda yoziladigan HOOK, ixcham muallif atributsiyasi va talqin.
2. **SSENARIY:** olti sahna; HOOK foydalanuvchi matnidan olinadi, qolgan sahnalar boshlang‘ich shaklda tuziladi va tahrirlanadi.
3. **OHANG:** bayon uslubi va auditoriya.
4. **VIZUAL USLUB:** Gibrid (standart), Cinematic 3D, Kinetic Typography, Editorial/Magazine yoki Futuristic Motion.
5. **RANG PALETRASI:** NEX studiyalaridagi sakkiz rang to‘plamidan tanlash.
6. **ANIMATSIYA:** Aqlli avtomatik (standart), Silliq, Dinamik, Kinematik, Ijodiy yoki Aralash; intensivlik va tezlik slayderlari qo‘shimcha boshqaruv beradi.
7. **STUDIO:** olti sahnali timeline, faol sahna matni/vaqt tahriri, 9:16 jonli preview, umumiy davomiylik va 5,2 soniyalik NEX outro.

HOOK uchun avtomatik fallback qat’iy olib tashlangan. HOOK bo‘sh bo‘lsa, ssenariy va yakuniy studiyaga o‘tish bloklanadi. Ssenariyni qayta yig‘ish foydalanuvchi yozgan HOOK matnini saqlaydi. Visual style, palette va animation qiymatlari modulga xos `sessionStorage` holatida saqlanadi. MI 0.11.1 sessiyasida oldingi `page=4` studio holati yangi yetti bosqichli oqimdagi `page=6` ga ko‘chiriladi; yangi sessiya sxemasi bu migratsiyani faqat eski saqlangan ma’lumotga qo‘llaydi.

Aqlli avtomatik animatsiya tanlangan vizual profilga qarab reveal va 3D aylanish tezligini moslaydi; qolgan rejimlar harakat ritmini belgilaydi. Rang palitrasi 2D fon, tipografika urg‘usi va yorug‘lik aksentlariga tatbiq etiladi. Gibrid yo‘nalish 2D matn/fon va shaffof WebGL dekor qatlamini saqlaydi. Real Android/desktop brauzer va WebGL sinovi hali bajarilishi kerak.


## MI 0.13.0 — Yakuniy studio va liquid-metal outro

- MI yakuniy Studio sahifasi TA/FM namunasidagi ikki ustunli ish maydonidan foydalanadi: chapda xulosa, timeline va faol sahna boshqaruvi; o‘ngda 9:16 preview. Mobil ekranlarda bloklar bitta ustunda joylashadi.
- Timeline’dagi `NEX LIQUID METAL OUTRO` bandi 5,2 soniyalik yakuniy segmentga bevosita olib boradi.
- Outro Three.js qatlamida xrom materialli egri tubular lentalar va metall knot geometriyasi oqim kompozitsiyasini hosil qiladi; NEX yozuvi oqim ustida paydo bo‘ladi.
- Asosiy sahna markaziy 3D obyekti deterministik vizual profil va ibora hash qiymatiga qarab tanlanadi. Bu presetlar asosidagi farqlash; generativ AI emas.
- MI o‘z CSS/JS/HTML chegarasida qoladi. TA va FM etalon fayllariga o‘zgartirish kiritilmaydi.


## Yagona studiya vizual qatlami
Barcha faol studiyalar (TA, FM, PA, MI) `assets/css/studio-theme.css` umumiy qatlamidan foydalanadi. Modulning o‘z CSS fayli komponentlar va maxsus joylashuvni boshqaradi; umumiy qatlam esa ranglar, yuqori panel, kartalar, formalar, tugmalar, bosqich indikatorlari va mobil o‘lchamlarni bir xilda ushlab turadi. Umumiy tema funksional JavaScript yoki bosqichlar ketma-ketligini o‘zgartirmasligi kerak.
