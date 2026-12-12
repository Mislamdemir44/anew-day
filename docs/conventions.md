# Conventions

## Language
- Chat language (interviews, sessions): Turkish
- Document language (docs/, specs, plans, ADRs, review and verify reports): Turkish
- Always English (protocol, not prose): ANEW core files, template headings and field labels, `Status:` values, `Approved by / on:`, `Source:`.
- Code identifiers, branch names, commit messages: English
- Agent messages: Turkish; command names, file paths and protocol fields remain verbatim.

## Language & framework versions
.NET 10 LTS, React 19.x ve PostgreSQL 17/18 kararlı sürümlerinden CI ile sabitlenecek sürüm. Node 24 mevcut VS Code uzantı aracılığı için gereklidir.

## Naming
API rotaları ve kod sınıf isimleri English; alan sözlüğü TR→EN eşlemesini kullanır. Branch'ler `feature/`, `fix/`, `refactor/`, `trivial/`, `chore/` pattern'ini takip eder. Testler davranış odaklıdır.

## Error handling
API hata gövdesi tutarlı `code`, `message`, `details?`, `traceId` alanlarını verir. İç hata, stack trace veya gizli yapılandırma kullanıcıya yansıtılmaz.

## Data rules
Tarihler UTC saklanır ve kullanıcı tz/locale'ında gösterilir. Para `decimal` veya güvenli para birimi gösterimiyle saklanır; kuruşsuz giriş varsayılan, KDV hariç. Organization/tenant kimliği tüm sorgulara uygulanır.

## Known traps
Belirsiz .NET/React sürümü seçimi — sürümler kurulup check.conf ve CI'da sabitlenmelidir.

## Enforced by tooling
Pylance/TypeScript, xUnit, Vitest/Testing Library ve ASP.NET analyzers uygulanır. Kuralların mümkün olduğu yerde `scripts/check` adımlarına bağlanması gerekir.