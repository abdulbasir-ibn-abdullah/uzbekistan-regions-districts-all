# uzbekistan-regions-districts-all

`tumanlar.json` — Oʻzbekistonning 14 ta yuqori darajadagi hududiy birligi (12 viloyat, Qoraqalpogʻiston Respublikasi, Toshkent shahri) va ularning tarkibidagi barcha tuman va shaharlari, **rasmiy SOATO (MHOBT) kodlari** bilan.

- Maʼlumot sanasi: **2026-12-05** (`version` maydoni)
- Jami: 14 hudud, 206 birlik — 175 tuman, 31 shahar (viloyatga boʻysunuvchi shaharlar)
- Tillar: oʻzbek (lotin), oʻzbek (kirill), rus, ingliz

## Manbalar

| Nima | Manba |
|---|---|
| SOATO kodlari (4 va 7 xonali) va tuman/shahar roʻyxati | Oʻzbekiston Respublikasi Milliy statistika qoʻmitasi, SIAT ochiq maʼlumotlari, klassifikator "Maʼmuriy-hududiy tuzilmalarni (obyektlarni) belgilash tizimi" — <https://api.siat.stat.uz/media/uploads/sdmx/sdmx_data_2404.json> (oxirgi oʻzgartirish 2026-11-12) |
| ISO 3166-2 kodlari | ISO 3166-2:UZ — <https://www.iso.org/obp/ui/#iso:code:3166:UZ>, <https://en.wikipedia.org/wiki/ISO_3166-2:UZ> |
| Davlatobod tumani — Namangan shahri tarkibida | lex.uz: "Namangan viloyatining Namangan shahri tarkibida Davlatobod tumanini tashkil etish bilan bogʻliq tashkiliy masalalar…" — <https://lex.uz/docs/-5096171> |
| Yangi Namangan tumani — Namangan shahri tarkibida | <https://yuz.uz/uz/news/namangan-shahri-tarkibida-yangi-tuman-tashkil-etilmoqda> ("Namangan shahar boʻysunuvida Yangi Namangan tumanini tashkil etish"), lex.uz: <https://lex.uz/docs/-5414257> |

## Sxema

```json
{
  "version": "2026-12-05",
  "source": "…",
  "regions": [
    {
      "soato": "1703",
      "iso": "UZ-AN",
      "type": "viloyat",
      "name": {"uz": "Andijon viloyati", "uz_cyrl": "Андижон вилояти", "ru": "Андижанская область", "en": "Andijan Region"},
      "districts": [
        {"soato": "1703202", "type": "tuman",
         "name": {"uz": "Oltinkoʻl tumani", "uz_cyrl": "Олтинкўл тумани", "ru": "Алтынкульский район", "en": "Oltinkol District"}}
      ]
    }
  ]
}
```

- `regions[].type`: `viloyat` | `respublika` (Qoraqalpogʻiston) | `shahar` (Toshkent shahri)
- `districts[].type`: `tuman` | `shahar`
- `soato`: hudud — 4 xona, tuman/shahar — 7 xona va doim hudud kodi bilan boshlanadi (SOATOda 5-xona `2` = tuman, `4` = shahar)
- Hududlar va tumanlar SOATO kodi boʻyicha tartiblangan.

Namangan shahri ichidagi **Davlatobod** va **Yangi Namangan** tumanlari shahar ichidagi tumanlardir (Namangan shahri `1714401` tarkibida), shuning uchun ular viloyat darajasidagi roʻyxatga alohida qoʻshilmaydi (aks holda aholi/hudud ikki marta sanaladi). Toshkent shahri tumanlari esa Toshkent shahri (`1726`) hududi ostida beriladi.

## Yozuv qoidalari

- **Oʻzbek lotin**: rasmiy alifbo belgilari — `oʻ`, `gʻ` uchun U+02BB (`ʻ`), tutuq belgisi uchun U+02BC (`ʼ`); oddiy `'` ishlatilmaydi. Barcha matn Unicode NFC.
- **Kirill/rus** matnlarda lotin harflari yoʻq (va aksincha) — tekshirilgan.
- **Ingliz nomlari (yagona qoida)**:
  - hududlar va **keng tarqalgan inglizcha nomi bor shaharlar** uchun shu nom: Tashkent, Samarkand, Bukhara, Fergana, Khorezm, Karakalpakstan, Namangan, Andijan, Navoiy, Jizzakh, Kashkadarya, Surkhandarya, Syrdarya; shaharlar: Kokand, Khiva, Urgench, Karshi, Termez, Margilan, Nukus. Qoʻshimcha: ` Region`, ` City`, Qoraqalpogʻiston — `Republic of Karakalpakstan`.
  - qolgan shaharlar va **barcha tumanlar** uchun — oʻzbek lotin nomi `ʻ`/`ʼ` belgilarisiz + ` City` / ` District` (masalan, `Qoʻshtepa tumani` → `Qoshtepa District`, `Andijon tumani` → `Andijon District`).

## Oʻzgarishlar (2026-12-05)

- Koordinatalar (`lat`, `lon`) **olib tashlandi**: ular AI yordamida taxminiy hisoblangan va haqiqiy joylashuvdan farq qilardi. Shu sababli `check_coords.py` va `xarita_tekshiruv.html` ham olib tashlandi. Oʻrniga rasmiy SOATO va ISO 3166-2 kodlari qoʻshildi.
- `type` maydoni qoʻshildi (tuman/shahar aralash edi).
- Davlatobod va Yangi Namangan tumanlari (Namangan shahri ichidagi tumanlar) viloyat darajasidan olindi; roʻyxatda yoʻq boʻlgan Gʻozgʻon shahri (Navoiy, `1712412`) qoʻshildi.
- Imlo tuzatishlari: Xavast → Xovos, Xazorasp → Hazorasp (Ҳазорасп), Besharik → Beshariq, Toʻproqqalʼa → Tuproqqalʼa, Toyloq → Tayloq, Qonlikoʻl → Qanlikoʻl (Қанликўл, Канлыкульский), Мирзаобoд (lotin `o`) → Мирзаобод, Учкудуқ → Учқудуқ, Янги ҳаёт → Янгиҳаёт, Кушчинский → Куштепинский район; ingliz nomlari yagona qoidaga keltirildi.

## Litsenziya

MIT — `LICENSE` faylga qarang.
