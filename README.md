# 🍽️ Food Paradox

> Bridging the gap between surplus food and people who need it most.

Food Paradox is a modern B2B food rescue platform that connects institutional food donors such as university messes, hotels, restaurants, and corporate cafeterias with verified NGOs and volunteer groups for real-time surplus food redistribution.

Instead of allowing perfectly edible food to become waste, the platform enables organizations to safely redistribute it within its freshness window while tracking measurable social and environmental impact.

---

## 🌍 The Problem

Every day, institutional kitchens prepare more food than required.

This surplus is often discarded despite being completely safe for consumption, while nearby communities continue to face food insecurity.

Food Paradox was built to solve this disconnect by creating a live logistics network that enables food to move from kitchens to communities quickly, safely, and transparently.

---

# ✨ Features

## 🏢 Donor Portal

Institutional donors can:

- Register surplus food within seconds
- Estimate quantity automatically
- Track remaining shelf life
- Complete an FSSAI-inspired digital hygiene checklist
- Publish food availability in real time

---

## 🚚 Volunteer & NGO Dashboard

Verified redistribution partners can:

- View nearby food donations
- Filter donations by delivery radius
- Claim food before other volunteers
- Track freshness countdowns
- Prevent duplicate pickups

---

## 🗺 Interactive Logistics Map

- Live SVG-based logistics visualization
- Distance filtering (2–15 km)
- Real-time food availability
- Geofencing support
- Route visualization

---

## ⏱ Freshness Monitoring

Every food listing includes:

- Live countdown timer
- Automatic expiry detection
- Safety alerts
- Automatic delisting after freshness threshold

---

## 📊 Impact Dashboard

Track impact in real time:

- Total food rescued
- Meals served
- Carbon emissions prevented
- Active donors
- Active volunteers
- Monthly rescue trends

---

## 🌱 Carbon Impact

Food Paradox estimates environmental impact using EPA WARM methodology.

The platform calculates:

- Food rescued (kg)
- CO₂ equivalent prevented
- Estimated meals served
- Community hunger reduction

---

# 🏗 Architecture

```
Institution
      │
      ▼
 Food Donation Portal
      │
      ▼
 Safety Validation
(FSSAI Checklist)
      │
      ▼
 Live Donation Database
      │
 ┌────┴────┐
 ▼         ▼
NGO     Volunteer
Dashboard Dashboard
      │
      ▼
 Food Pickup
      │
      ▼
 Impact Analytics
```

---

# ⚙ Tech Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- Motion

### Backend

- Firebase / Supabase
- REST APIs

### Utilities

- Haversine Distance Calculation
- SVG Mapping
- Real-time Timers
- Geofencing
- Carbon Impact Calculations

---

# 📁 Project Structure

```
Food-Paradox/
│
├── src/
│   ├── components/
│   │   ├── DonorPanel.tsx
│   │   ├── ReceiverPanel.tsx
│   │   ├── InteractiveMap.tsx
│   │   └── ImpactDashboard.tsx
│   │
│   ├── data/
│   ├── utils/
│   ├── types.ts
│   ├── App.tsx
│   └── main.tsx
│
├── public/
├── package.json
├── vite.config.ts
└── README.md
```

---

# 📈 Operational Metrics

Food Paradox estimates impact using standard conversion models.

### Food Weight

```
Weight Saved (kg) = Servings × 0.4
```

---

### Carbon Savings

```
CO₂e Prevented = Weight Saved × 2.5
```

Based on EPA WARM landfill methane avoidance estimates.

---

### Distance Filtering

Nearby food listings are calculated using the Haversine Formula to ensure accurate geospatial filtering and volunteer matching.

---

# 🚀 Getting Started

## Clone

```bash
git clone https://github.com/yajushivudatha/food-paradox.git

cd food-paradox
```

## Install

```bash
npm install
```

## Start Development

```bash
npm run dev
```

---

# 🎯 Use Cases

- University Hostel Messes
- Corporate Cafeterias
- Restaurants
- Hotels
- NGOs
- Student Volunteer Organizations
- Food Rescue Campaigns
- Disaster Relief Coordination

---

# 🔮 Future Roadmap

- AI-powered food demand prediction
- Route optimization using Maps API
- Volunteer reward system
- QR-based pickup verification
- IoT temperature monitoring
- Push notifications
- Mobile application
- Government integration
- Carbon credit reporting

---

# 🌟 Key Highlights

- Real-time food rescue platform
- Institutional donor management
- NGO & volunteer coordination
- Interactive logistics mapping
- FSSAI-inspired food safety workflow
- Carbon footprint analytics
- Impact measurement dashboard
- Geofencing & freshness monitoring
- Modern React + TypeScript architecture

---

# 👩‍💻 Author

Yajushi Vudatha

GitHub: https://github.com/yajushivudatha
