# Transferio — showcase

Windows desktop app that moves accounting data from Zirve to Luca, two widely used Turkish accounting systems: it prepares voucher and chart-of-accounts files, transfers them to Luca automatically and checks the result against Zirve.

**Website:** [skynonlabs.com/transferio](https://skynonlabs.com/transferio.html) · [Türkçe](README.tr.md)

> Showcase only; source code is private. One company is free; transferring several companies at once needs a Pro licence (contact hello@skynonlabs.com).

| | |
|---|---|
| ![Welcome and trust screen](images/00-guven.webp) | ![Company and period](images/01-firma-ve-donem.webp) |
| ![Automatic transfer](images/03-otomatik-aktarim.webp) | ![Connected to Luca](images/02-luca-baglan.webp) |
| ![Edit your list](images/04-liste-duzenle.webp) | ![Settings](images/05-ayarlar.webp) |

Screenshots use fictional company names.

## How it works

```mermaid
flowchart LR
  Z[(Zirve SQL, read-only)] --> T[Transferio 3-step flow]
  T --> L[Luca: chart of accounts + vouchers]
  L --> C[Trial balance and voucher check against Zirve]
```

- **3 steps:** connect to Luca, pick companies and period, then watch the automatic transfer with a per-company result.
- **Read-only on Zirve:** never writes to the database or touches Zirve files; output goes to a separate folder.
- **Zirve ↔ Luca check:** the trial balance and voucher summary are compared account by account; a difference shows the account code, name and both amounts. Unbalanced vouchers stop the transfer with a clear reason.
- **Your own list:** remove companies you do not want from the transfer list, search them and bring them back later; nothing is deleted in Zirve or Luca.
- **Safe packaging:** vouchers split into 50-voucher packages with debit/credit balance checks.
- **Licensing:** one company is free and unlimited; several companies at once need a Pro licence, contact hello@skynonlabs.com.
- **Trust first:** the app opens with a screen that explains it never deletes or changes Zirve data and never touches the SQL database.

© 2026 Skynon Labs Ltd. All rights reserved. · hello@skynonlabs.com
