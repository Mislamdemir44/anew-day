# Architecture

Bu belge Şirket Karnesi'nin karar verilmiş mimarisini tanımlar.

## System overview
Ürün .NET backend, React SPA ve PostgreSQL ile çok kiracılı bir SaaS olarak kurulacaktır. MVP, operasyon ve dağıtım maliyetini düşük tutmak için modüler monolit mimariyle tek uygulama olarak dağıtılır. Bileşenler Teklif, İş/Gelir Planı, Tahsilat, Gider, Hedef, Kimlik ve Karne modüllerine ayrılır.

## Modules / components and ownership
| Module | Single responsibility | Owns |
|---|---|---|
| Teklif | Teklif sürümleri, durum geçişleri ve kazanma kayıp akışı | Quote, QuoteRevision |
| İş/Gelir | Kazanan teklifi işe dönüştürür ve gelir planı oluşturur | Job, RevenueLine |
| Tahsilat | Gelir satırı tahsilatını kaydeder ve gerçekleşmeye yansıtır | Collection/tahsilat tarihi |
| Gider | Gider ve tekrarlı gider planlarını yönetir | Expense |
| Hedef | Ay/çeyrek/yıl hedefleri ve tarihçeyi yönetir | Target |
| Karne | Hedef, gerçekleşme, açık hat, gecikme ve projeksiyon görünümünü hesaplar | Hesaplanan görünüm |
| Kimlik/Kurumsal izolasyon | Kullanıcıları, rollerini ve kurum sınırını uygular | Organization, User |

## Communication rules
Modüller tanımlı uygulama servisleri/arayüzler üzerinden iletişim kurar. React doğrudan PostgreSQL veya modül iç varlıklarına erişmez. Aynı işlemde senkron çağrı kullanılır; modüller arası geçişler kayıtlı domaine olaylarıyla izlenebilir. Karne görünümü varlık olarak değil sorgu/hesaplama olarak üretilir.

## Forbidden dependencies (make them testable)
Teklif modülü İş modülünün iç tablolarına/varlıklarına doğrudan erişemez; kazanım dönüşümü İş tarafından tanımlı arayüz üzerinden yapılır. Modüller diğerinin DbContext tablolarına sorgu atamaz. Karne modülü kaynak verileri dışındaki modüllerin özel saklama ayrıntıları yerine public sorgu/arayüzler üzerinden okur.

## Deliberately out of scope
Microservices, çoklu para birimi, muhasebe entegrasyonu, teklif PDF üretimi, aktivite/görev takibi, API paketi, SSO ve S3 benzeri dış veri eşlemesi v1 kapsamında değildir.