# Arsitektur — Chalcopyrite

## Modul
```
:app
:core:usage         // MURNI Kotlin: BucketAllocator, Projection, (input dari UsageSource interface) — wajib test
:feature:onboarding :feature:usage :feature:buckets :feature:block :feature:settings
:widget             // Glance + TileService
```

## Alur pemakaian
```
NetworkStatsManager.queryDetailsForUid / querySummary (seluler, per interval)
 -> UsageSource -> UsageSample(uid, pkg, start, end, rxTx, network)
 -> BucketAllocator(rules jam/app/kedaluwarsa) -> BucketUsage
 -> Projection (rata-rata 3 hari terakhir, bobot hari) -> sisa, tanggal habis
```


## Test
