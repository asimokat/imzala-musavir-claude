# imzala: Mali Müşavir & Vergi — Claude Eklentisi

![imzala Mali Müşavir](assets/musavir-icon-512.png)

**GÜNLÜK GÜNCELLENİR, HEP TAZE:** yeni GİB özelgeleri, Danıştay vergi kararları, Resmî Gazete ve resmî vergi verileri her gün arşive eklenir.

Bu eklenti, **SMMM, YMM, bağımsız denetçiler ve muhasebe büroları** için `https://mcp.imzala.net/musavir/mcp` özel Mali Müşavir hattını Claude'a bağlar. Aramalarda **18.437 Gelir İdaresi Başkanlığı (GİB) özelgesi**, GİB sirküleri ve **Danıştay vergi dava daireleri / VDDK** kararları otomatik önceliklendirilir; madde madde yürürlükteki vergi ve sosyal güvenlik mevzuatı (`VUK`, `KDVK`, `GVK`, `KVK`, `6183`, `5510`, `3568`, `TTK`), deterministik KDV tevkifat / SMM / adat / KKEG / kümülatif maaş-SGK bordro / VUK 370 süre hesaplayıcıları, GİB vergi takvimi ve 22 resmî rakam cetveli tek bağlantıda sunulur.

> **Mesleki Çerçeve (3568 s. Kanun):** Araç kaynağı getirir; değerlendirme meslek mensubunundur. Muhasebe programının yerine geçmez.

*(Hukukçular ve arabulucular için ayrı eklenti deposu: [asimokat/imzala-claude-eklenti](https://github.com/asimokat/imzala-claude-eklenti))*

## Eklentide Yer Alan Mali Müşavir Becerileri (`skills/`)

| Beceri | Kapsam |
|---|---|
| `fis-fatura-mutabakat-anomali` | Yüklenen fiş/fatura (PDF, görsel, UBL-TR `.xml` e-Fatura) okuma çıktılarının resmî KDV ve kısmi tevkifat oranlarıyla kontrolü, `191-391` KDV ve `120-320` cari hesap mutabakatı, mizan üzerinde finansal anomali ve hata tespiti (ters bakiye, tevsik haddi, binek oto gider kısıtı, `100/131` adat faizi, KKEG). |
| `vergi-takvimi-nakit-akisi` | Resmî GİB beyanname/ödeme/e-Defter takvimi, mali tatil kaydırmaları, maaş/SGK bordro yükü, geçici/kurumlar vergisi ve `6183` gecikme/tecil oranlarıyla 30–90 günlük nakit akışı tahmini. |
| `ozelge-denetim-izaha-davet` | 18.437 GİB özelgesi ve Danıştay vergi içtihadı araştırma yöntemi, VUK m.370 izaha davet ve uzlaşma süre hesabı, izaha davet yanıtı ile mali bilirkişi raporlarında künye ve tırnak içi alıntı doğrulaması. |

## Kurulum

### claude.ai ve Claude Masaüstü Uygulaması

1. **Customize → Plugins → Add → Add marketplace** ekranına `asimokat/imzala-musavir-claude` yazın.
2. **Discover** listesinde **imzala: Mali Müşavir & Vergi** eklentisini seçip kurun.
3. Eklentinin **Connectors** sekmesinde bağlayıcıya bağlanın; açılan `imzala.net` sayfasında e-postanızı ve gelen 6 haneli doğrulama kodunu girip izin verin.

### Claude Code

```bash
claude plugin marketplace add asimokat/imzala-musavir-claude
claude plugin install imzala-musavir@imzala-musavir
```

## Veri Güvenliği ve Gizlilik

- Eklenti yalnız `https://mcp.imzala.net/musavir/mcp` adresine HTTPS üzerinden bağlanır; yerel sunucu veya kanca içermez.
- Arama, okuma ve hesaplama aletleri salt okunurdur; arşive veri yazılmaz ve arama sorgularının metni sunucuda saklanmaz.
- Örnek anlatımlarda yalnız kurgusal `Mavikoru Ambalaj A.Ş.` (VKN `0000000001`) verisi kullanılır.
- Ayrıntı: [API gizlilik bildirimi](https://imzala.net/api-gizlilik) · [API kullanım koşulları](https://imzala.net/api-kosullar) · [Mali Müşavir Rehberi](https://musavir.imzala.net/mali-musavir)

## English Summary

`imzala: Mali Müşavir & Vergi` connects Claude to the `imzala.net` Turkish CPA, tax, accounting, reconciliation, and audit engine via `https://mcp.imzala.net/musavir/mcp` (26 MCP tools in CPA mode, prioritizing 18,437 Turkish Revenue Administration `GİB` tax rulings and Council of State tax chambers). Includes three dedicated CPA skills: receipt/e-Invoice & VAT/ledger reconciliation with trial-balance financial-anomaly detection, official GİB tax-calendar 30–90 day cash-flow projection, and VUK Art. 370 invitation-to-explain research & citation verification.

## Lisans

MIT, bkz. [LICENSE](LICENSE).
