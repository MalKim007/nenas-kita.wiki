# Roadmap

## Implementation Status

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        IMPLEMENTATION STATUS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   FULLY IMPLEMENTED                      BACKEND READY (not yet integrated) │
│   ────────────────────                   ─────────────────────────          │
│   ✅ User Authentication                 🔧 LPNM Admin Web Portal          │
│   ✅ Farm Profile Management             🔧 Weather Integration            │
│   ✅ Product Catalog (CRUD)              🔧 Push Notifications             │
│   ✅ Harvest Planner & Calendar                                            │
│   ✅ Buyer Farm Discovery                FUTURE PLANNING                   │
│   ✅ Interactive Map View                ─────────────────────             │
│   ✅ Product Search & Filters            📋 Inter-Farmer Network           │
│   ✅ Price History & Charts              📋 Regional Expansion             │
│   ✅ Product Comparison                                                    │
│   ✅ WhatsApp Integration                                                  │
│   ✅ Firestore Security Rules                                              │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Future Improvements

### 1. LPNM Admin Web Portal

A comprehensive web-based dashboard for LPNM administrators:

| Feature | Description |
|---------|-------------|
| **Farm Verification Dashboard** | Review pending farm registrations, approve/reject with notes |
| **Audit Log Viewer** | Searchable, filterable log of all administrative actions |
| **Announcement Management** | Create, schedule, and target announcements |
| **User Management** | View all users, manage roles, handle account issues |
| **Platform Analytics** | Dashboard showing active farmers, product listings, engagement |

### 2. Weather Integration

| Feature | Description |
|---------|-------------|
| **Dashboard Weather Widget** | 7-day forecast on farmer home screen |
| **Harvest Weather Alerts** | Notifications for severe weather |
| **Weather-Aware Suggestions** | Recommendations based on conditions |
| **Historical Weather Data** | Past patterns for crop cycle analysis |

### 3. Inter-Farmer Harvest Network (Rangkaian Petani)

**Vision**: Create an interconnected network where Melaka's pineapple farmers can coordinate supply to prevent market oversaturation.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INTER-FARMER HARVEST NETWORK                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   FARMER A          FARMER B          FARMER C          FARMER D            │
│   ┌────────┐        ┌────────┐        ┌────────┐        ┌────────┐          │
│   │ Morris │        │ MD2    │        │Josapine│        │ Morris │          │
│   │ Jan 25 │        │ Feb 25 │        │ Jan 25 │        │ Mar 25 │          │
│   │ 500kg  │        │ 300kg  │        │ 400kg  │        │ 600kg  │          │
│   └────┬───┘        └────┬───┘        └────┬───┘        └────┬───┘          │
│        │                 │                 │                 │              │
│        └─────────────────┴─────────────────┴─────────────────┘              │
│                                   │                                         │
│                    ┌──────────────▼──────────────┐                          │
│                    │   AGGREGATED SUPPLY VIEW    │                          │
│                    │                             │                          │
│                    │  Jan 2025: 900kg Morris     │                          │
│                    │            400kg Josapine   │                          │
│                    │  Feb 2025: 300kg MD2        │                          │
│                    │  Mar 2025: 600kg Morris     │                          │
│                    └─────────────────────────────┘                          │
│                                                                             │
│   Benefits:                                                                 │
│   • Farmers see when others are harvesting same varieties                   │
│   • Prevents oversupply of single variety in same period                    │
│   • LPNM gains visibility into total Melaka supply                          │
│   • Buyers can plan purchases based on expected availability                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

| Feature | Description |
|---------|-------------|
| **Shared Harvest Calendar** | Opt-in view of other farmers' expected harvest dates |
| **Supply Aggregation** | Total expected supply per variety per month |
| **Market Coordination** | Alerts when multiple farmers plan same variety harvest |
| **District View** | Filter by Melaka Tengah, Alor Gajah, or Jasin |
| **Privacy Controls** | Farmers choose what to share |
