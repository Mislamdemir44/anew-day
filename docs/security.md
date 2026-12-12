# Security

## Secrets
Secrets never enter the repo, specs, prompts or chat. `.env` is gitignored; `.env.example` has names only.

## Input & output
Tüm HTTP sınırlarında şema, uzunluk, enum ve tenant/rol yetkisi doğrulanır. Kişisel ve finans verisi yeniden gösterimlere/JSON/loglara sızdırılmaz; hata mesajları minimum bilgi verir.

## AuthN / AuthZ
Kimlik e-posta/parola ve Google/Microsoft girişidir. Rol seti sahip, satış, finans ve görüntüleyicidir. Kurum izolasyonu sunucu tarafında varsayılan-deny olarak uygulanır; görüntüleyici salt okunur.

## Dependencies
Yeni dependency: lisans, maintenance, CVE ve lockfile etkisi incelenir; kurum içi onay olmadan kritik production dependency eklenmez.

## Review lens
Security is a mandatory dimension of every independent review.