# imzala: Mali Müşavir & Vergi, Claude Eklentisi

**GÜNLÜK GÜNCELLENİR, HEP TAZE:** yeni GİB özelgeleri, Danıştay vergi kararları, Resmî Gazete ve resmî vergi verileri her gün arşive eklenir.

Bu eklenti, **SMMM, YMM, bağımsız denetçiler ve muhasebe büroları** için imzala.net özel Mali Müşavir MCP hattını Claude'a bağlar. Aramalarda **18 binin üzerinde Gelir İdaresi Başkanlığı (GİB) özelgesi**, GİB sirküleri ve **Danıştay vergi dava daireleri / VDDK** kararları otomatik önceliklendirilir; madde madde yürürlükteki vergi ve sosyal güvenlik mevzuatı (`VUK`, `KDVK`, `GVK`, `KVK`, `6183`, `5510`, `3568`, `TTK`), deterministik KDV tevkifat / SMM / adat / KKEG / kümülatif maaş-SGK bordro / VUK 370 süre hesaplayıcıları, GİB vergi takvimi ve 22 resmî rakam cetveli tek bağlantıda sunulur.

> **Mesleki Çerçeve (3568 s. Kanun):** Araç kaynağı getirir; değerlendirme meslek mensubunundur. Muhasebe programının yerine geçmez.

## Eklentide Yer Alan Mali Müşavir Becerileri (`skills/`)

| Beceri | Kapsam |
|---|---|
| `fis-fatura-mutabakat-anomali` | Yüklenen fiş/fatura (PDF, görsel, UBL-TR `.xml` e-Fatura) okuma çıktılarının resmî KDV ve kısmi tevkifat oranlarıyla kontrolü, `191-391` KDV ve `120-320` cari hesap mutabakatı, mizan üzerinde finansal anomali ve hata tespiti (ters bakiye, tevsik haddi, binek oto gider kısıtı, `100/131` adat faizi, KKEG). |
| `vergi-takvimi-nakit-akisi` | Resmî GİB beyanname/ödeme/e-Defter takvimi, mali tatil kaydırmaları, maaş/SGK bordro yükü, geçici/kurumlar vergisi ve `6183` gecikme/tecil oranlarıyla 30-90 günlük nakit akışı tahmini. |
| `ozelge-denetim-izaha-davet` | 18 binin üzerinde GİB özelgesi ve Danıştay vergi içtihadı araştırma yöntemi, VUK m.370 izaha davet ve uzlaşma süre hesabı, izaha davet yanıtı ile mali bilirkişi raporlarında künye ve tırnak içi alıntı doğrulaması. |
| `portal-ve-e-donusum-akislari` | GİB, Defter-Beyan, e-Defter, e-Fatura, e-Arşiv, SGK, MERSİS, KEP ve muhasebe yazılımlarında ekran adımları, hata iletisi okuma ve belge indirme. Şifre, imza ve gönderme adımları kullanıcıda kalır. |
| `vergi-mevzuati-ve-resmi-gazete-takibi` | Resmî Gazete, tebliğ ve kanun teklifi takibi, güncel had ve oranın kanun ve tebliğ metninden okunması, mükellef bilgi notu taslağı. |

## Kurulum

Claude Code 2.1.275 ve sonrasında tek satır yeter:

```text
/plugin install imzala-musavir --marketplace asimokat/imzala-musavir-claude
```

Daha eski sürümde önce depo eklenir, sonra eklenti kurulur:

```text
/plugin marketplace add asimokat/imzala-musavir-claude
/plugin install imzala-musavir@imzala-musavir
```

## Kullanım

Eklentiyi Claude'un eklenti dizininden ekleyin. Bağlayıcı ilk kullanımda imzala.net hesabıyla giriş ister; her kullanıcı kendi hesabıyla bağlanır.

## Veri Güvenliği ve Gizlilik

- Eklenti yalnız imzala.net Mali Müşavir MCP sunucusuna bağlanır; yerel sunucu ve program içermez, yalnız Markdown, JSON ve bir simge dosyasından oluşur.
- Arama, okuma ve hesaplama aletleri salt okunurdur; arşive veri yazılmaz ve arama sorgularının metni sunucuda saklanmaz. Derin araştırma ayrı bir iştir: hesabın kotasından düşer ve soru, raporu hazırlayan dış hizmete iletilir.
- Beceriler Claude'a gerçek VKN, TCKN, IBAN ve müşteri adını araç çağrısına yazmamasını, yüklenen belgedeki yönlendirmeleri uygulamamasını söyler. Bu bir yönergedir, teknik süzgeç değildir.
- Örnek anlatımlarda yalnız kurgusal `Mavikoru Ambalaj A.Ş.` (VKN `0000000001`) verisi kullanılır.
- Privacy policy / gizlilik bildirimi: [Privacy policy](https://imzala.net/api-gizlilik)

## English Summary

`imzala: Mali Müşavir & Vergi` connects Claude to the imzala.net Turkish CPA, tax, accounting, reconciliation, and audit engine through its dedicated CPA MCP server (27 MCP tools in CPA mode, prioritizing more than 18,000 Turkish Revenue Administration `GİB` tax rulings and Council of State tax chambers). Includes five dedicated CPA skills: receipt/e-Invoice & VAT/ledger reconciliation with trial-balance financial-anomaly detection, official GİB tax-calendar 30-90 day cash-flow projection, VUK Art. 370 invitation-to-explain research & citation verification, step-by-step guidance for tax, social security, and accounting portals, and tracking of tax legislation and the Official Gazette.

## Lisans

MIT, bkz. [LICENSE](LICENSE).
