# Brunei Prayer Times Data (MORA Official)

Official prayer time schedules for Negara Brunei Darussalam sourced from Kementerian Hal Ehwal Ugama (KHEU / MORA) Brunei Darussalam.

## Zones
- **`BRN01`**: Brunei-Muara & Temburong (Base time)
- **`BRN02`**: Tutong (+1 minute adjustment)
- **`BRN03`**: Belait (+3 minutes adjustment)

## Structure
```text
.
├── BRN01/
│   ├── 2025.json
│   ├── 2026.json
│   └── 2027.json
├── BRN02/
│   ├── 2025.json
│   ├── 2026.json
│   └── 2027.json
└── BRN03/
    ├── 2025.json
    ├── 2026.json
    └── 2027.json
```

## CDN Endpoint
Served via jsDelivr:
`https://cdn.jsdelivr.net/gh/waktu-solat/brunei@main/{ZONE}/{YEAR}.json`

## Sources
- **2027**: [Taqwim 2027](https://www.mora.gov.bn/wp-content/uploads/2026/12/Taqwim-2027.pdf), KHEU. Hijri dates are the printed ones, as `yyyy-MM-dd`.
