# RKO — Kuran Okulu Kayıt Takip

Dönem bazlı kayıt takip dashboard'u.

## Canlı Site

- **Dashboard:** [https://www.rqsregistry.quranstudyportal.com/index.html](https://www.rqsregistry.quranstudyportal.com/index.html)
- **2026 Bahar:** [https://www.rqsregistry.quranstudyportal.com/2026-bahar/index.html](https://www.rqsregistry.quranstudyportal.com/2026-bahar/index.html)
- **2026 Yaz:** [https://www.rqsregistry.quranstudyportal.com/2026-yaz/index.html](https://www.rqsregistry.quranstudyportal.com/2026-yaz/index.html)
- **2026 Güz:** [https://www.rqsregistry.quranstudyportal.com/2026-guz/index.html](https://www.rqsregistry.quranstudyportal.com/2026-guz/index.html)
- **2027 Bahar:** [https://www.rqsregistry.quranstudyportal.com/2027-bahar/index.html](https://www.rqsregistry.quranstudyportal.com/2027-bahar/index.html)

## Veri Şeması (`kayit.json`)

`teachers[]` alanları:

| Alan | Anlamı |
| --- | --- |
| `name` | Öğretmen adı |
| `arrived` | Kayıt döneminde gelen öğrenci |
| `total` | Toplam öğrenci (burslu ve mezunlar dahil) |
| `burslu` | Burslu öğrenci — yüzdenin paydasına girmez, ayrı notla gösterilir |
| `mezun` | Mezun öğrenci — burslu gibi paydaya girmez, yalnızca mezunu olan satırda gösterilir |
| `ongoing` | Dersi hâlâ süren öğrenci — kayıt açamadığı için "gelmedi" sayılmaz |

`ongoing` barda gri dilim olarak gelenin yanına yığılır; sağdaki çatı yüzde
`(arrived + ongoing) / (total - burslu - mezun)` değeridir ve eşik rengi de bu yüzdeden hesaplanır.
Alan yoksa 0 kabul edilir.

Üst düzey alan `otherArrived` (isteğe bağlı): kaydını yenileyen ama listedeki bir hocaya sayılmayan öğrenci sayısı.
Hoca tablosunda satırı olmaz; genel toplama ve ana sayfadaki kayıt yineleme oranına (hem gelene hem toplama) eklenir.
