# Testing

## The contract
- Every acceptance criterion maps to at least one test.
- Tests assert behavior, not implementation details.
- The whole suite runs inside `scripts/check`.

## Frameworks & layout
.NET backend için xUnit, React için Vitest/Testing Library, HTTP/integration testleri Testcontainers veya PostgreSQL test instance ile. Playwright yalnız kritik e2e yolunda. VS Code uzantısı mevcut Node 24 TypeScript test suite'ini korur; test dosyaları `test/*.test.ts`.

## What must be tested
BR-1..BR-8; tenant izolasyonu; Quote→Job; RevenueLine dağıtım ve tahsilat roll-up; hedef tarihçesi; geciken satır hesaplaması; rol yetkileri; Excel içe aktarım. Kritik e2e: teklif kazanma→iş/gelir planı, tahsilat→hedef gerçekleşmesi, karne/gelir-gider/gecikme görünümü. E2e bütçesi 3 yol, 10 dakika, tek worker.

## Test layers
1. Bir kriteri en düşük katmanda kanıtlayan test seçilir: unit, component, integration, kritik e2e sırası.
2. UI kriterleri component testleriyle kanıtlanır; Playwright yalnız 3 kritik yol için kullanılır.
3. UI kriteri için spec'te listelenen state'lere karşı screenshot evidence at SHIP gate gösterilir.
4. Tüm suite `scripts/check` içindedir; slow/full-only testler slow suite olarak ayrılır.

## Determinism
E2e animation, clock, locale, random seed ve third-party calls sabitlenir. Dış sistemler stub edilir.

## Protected-tests rule
Weakening asserts, deleting or skipping tests to get green is forbidden.

## Resource hygiene
Check run leaves no daemon, server, browser or worker behind. Data starts from known state; databases/files/queues/objects are cleaned in the same step keeping exit code.

## Two speeds, one contract
Fast profile quick compile/lint/unit/component; full profile integration/e2e/package verification. Fast is a working state, full green is evidence.