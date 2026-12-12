# Domain

Alan özeti kaynak: [sirket-karnesi-domain-brief.pdf](../sirket-karnesi-domain-brief.pdf). Ürün bir CRM veya muhasebe sistemi değildir.

## Ubiquitous language
| Term | Meaning | Notes / not to be confused with |
|---|---|---|
| Company Scorecard / Şirket Karnesi | Yönetim karnesi ve hesaplanan görünüm | CRM veya muhasebe yerine geçen yönetim katmanı |
| Quote / Teklif | Sürümlü satış teklifidir | Revizyon aynı teklif kaydı üzerinde R0, R1... sürümleridir |
| Job / İş | Kazanılmış teklifin veya teklifsiz sözleşmenin iş kaydı | Müşteri iletişim kaydı değildir |
| Revenue Line / Gelir Planı Satırı | İşin aylara dağıtılmış planlı tutarı | Muhasebe faturası değildir |
| Collection / Tahsilat | Gelir satırında gerçekleşen nakit tahsilat | KDV/fatura tahsilatı değil |
| Target / Actual / Hedef Gerçekleşme | Dönem hedefi ve tahsilattan hesaplanan gerçekleşme | Gerçekleşme elle girilmez |
| Expense / Gider | Tarihli veya tekrarlı gider | Muhasebe resmi kaydı değildir |
| Overdue / Geciken Tahsilat | BEKLİYOR iken vadesi geçmiş satırdır | Ayrı varlık/satır değildir |

## Business rules
BR-1: Target actual = tahsil edilen RevenueLine tutarlarının dönem roll-up toplamıdır.
BR-2: Kazanılan Quote son sürüm tutarıyla Job'a dönüşür ve Job gelir planı satırlarını üretir.
BR-3: RevenueLine durumu BEKLİYOR iken vadesi geçmişse GECİKTİ hesaplanır; KAYDEDİLMİŞ ayrı durum değildir.
BR-4: Geçmiş EventLog ve QuoteRevision kayıtları silinmez ve yalnız salt ekleme ile tutulur.
BR-5: Target değişikliği kim, ne zaman ve eski değeriyle tarihçelenir.
BR-6: Aylar tek para birimiyle KDV hariç nakit esasında planlanır ve kapanış kilitlenmez.
BR-7: V1 tahakkuk esasına değil tahsilat esasına göre çalışır.
BR-8: Kısmi tahsilat ve hedef metrikleri açık belirsizlikler olarak backlog'a gider.

## Key domain invariants
Kurumlar arası tam veri izolasyonu sağlanır. Gerçekleşme çift veri girişinden türetilmez. Hesaplanan karneler ayrı varlık olarak saklanmaz.

## Sensitive areas
Çok kiracılı veri izolasyonu, kimlik/rol yetkileri, tahsilat, hedef değişiklikleri ve EventLog bu alanın hassas alanlarıdır.