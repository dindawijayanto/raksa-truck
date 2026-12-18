<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:023e8a,50:0077b6,100:90e0ef&height=160&section=header&text=Raksa%20Truck&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Is%20my%20truck%20ready%20to%20roll%3F%20%F0%9F%9A%9B&descAlignY=60&descSize=16" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/COMPFEST-UI-0077b6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

## 🚛 The problem

Before a trip, a truck driver has to juggle three questions at once: *Is my load within the limit? Will this route wear out my truck? Is my vehicle healthy enough?* The answers usually live in different places, or only in the driver's head.

**Raksa Truck** puts all three on one dashboard. We designed it after going on-site to truck logistics companies to learn how drivers and fleet managers actually work.

> Built by a 5-person team for **COMPFEST UI**.

## ✨ What's inside

| | Page | What the driver sees |
|:-:|---|---|
| 🏠 | **Dashboard** | A greeting, load status, route details, and one clear **trip readiness** verdict |
| 🗺️ | **Rute (Route)** | Map view, route comparison, road surface projection, and the trip plan |
| 🩺 | **Kesehatan (Health)** | Vehicle health details so issues are caught before the trip, not during it |

Under the hood: 3 modules built from **13 reusable components**.

## 🚀 Run it locally

```bash
git clone https://github.com/dindawijayanto/raksa-truck.git
cd raksa-truck
npm install
npm run dev
```

## 📁 Structure

```
src/
├── components/
│   ├── dashboard/   # Greeting, LoadStatus, RouteDetails, TripReadiness
│   ├── route/       # MapVisualization, RouteComparison, SurfaceProjection, TripPlan
│   ├── health/      # HealthDetails, HealthSidebar, HealthBottom
│   ├── layout/      # Header
│   └── ui/          # Card
└── pages/           # Dashboard, Rute, Kesehatan
```

## 🛠️ Tech stack

<p align="left"><img src="https://skillicons.dev/icons?i=react,vite,tailwind" /></p>

React 19 · Vite · Tailwind CSS · React Router

<p align="center">Made with 💙 by <a href="https://github.com/dindawijayanto">Dinda</a> and team</p>
