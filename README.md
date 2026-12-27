<div align="center">

# GOGO | جوجو

**Ride booking built for El Arish and North Sinai.**

A rider app, a driver app and admin screens that check every driver. Built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?logo=googlemaps&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Downloads](https://img.shields.io/badge/Google_Play-1K%2B_downloads-FFCF0A)

</div>

> **This is a showcase repository.** GOGO is a commercial product, so its source code is private. This page shows what the system does and the part I built.

<img src="images/cover.png" alt="GOGO rider app and driver app over a yellow city map" />

## Get the apps

| App | For | Download |
| --- | --- | --- |
| **GOGO** | Riders | [Google Play](https://play.google.com/store/apps/details?id=com.eyad.gogo) · [App Store](https://apps.apple.com/eg/app/gogo/id6752616214) |
| **gogo driver** | Drivers | [App Store](https://apps.apple.com/eg/app/gogo-driver/id6761009189) |

## The problem

Getting a ride in a smaller city often means knowing the right driver's phone number. Riders cannot compare prices or see who is coming, and drivers wait for calls instead of seeing who is nearby.

GOGO brings both sides together. The rider chooses the trip and the price, nearby drivers see the request, and both follow the same ride until it ends.

| System | Used by | What it is for |
| --- | --- | --- |
| **Rider app** | Passengers | Rides, deliveries, scheduled trips and places to visit |
| **Driver app** | Drivers | Nearby orders, active trips, wallet and history |
| **Admin screens** | The operations team | Driver approval and wallet recharges |

## A look inside

### One ride, two apps
<img src="images/ride-journey.png" alt="A ride from request to rating, seen from the rider and driver apps" />

### Rides and pricing
<img src="images/rider.png" alt="Rider home and vehicle selection with price" />

### Scheduled trips
<img src="images/schedule.png" alt="Choosing a date and time for a future trip" />

### Pink Mode
<img src="images/pink-mode.png" alt="Pink Mode, a ride mode made for women" />

### Explore North Sinai
<img src="images/explore.png" alt="Places to visit in North Sinai with a button to book the ride" />

### Driver app
<img src="images/driver.png" alt="Nearby orders, active trip and driver wallet" />

### Admin screens
<img src="images/admin.png" alt="Driver waiting list, document check and recharge requests" />

*These images are illustrations designed around the real apps, with demo data. They are not screenshots.*

## Features

### Rider app

| Area | What it does |
| --- | --- |
| **Trips** | Inside El Arish, to other cities, shared or private |
| **Vehicles** | Car, taxi, Lada and scooter |
| **Pricing** | A suggested price for the route, which the rider can change |
| **Delivery** | Send a package with a driver |
| **Scheduling** | Book a trip for a later date and time |
| **Tracking** | Live order status, driver details and the route on the map |
| **Pink Mode** | A separate ride mode made for women |
| **Explore** | Beaches, resorts, cafés and landmarks in North Sinai |
| **Account** | Saved places, trip history, reorder, points and notifications |

### Driver app

| Area | What it does |
| --- | --- |
| **Orders** | Immediate and scheduled requests, with the distance to each rider |
| **Active trip** | Accept, arrive, start and end, with navigation on the map |
| **Wallet** | Daily income, balance, points and recharge requests |
| **Registration** | Driver, license and vehicle details with photos |

### Admin screens

| Area | What it does |
| --- | --- |
| **Driver approval** | A waiting list with every document, to approve or reject |
| **Recharges** | Review payment proof and confirm the balance |

The apps work in Arabic and English, in light and dark mode.

## Architecture

```mermaid
flowchart LR
    U[Rider app<br/>Flutter] <-->|orders and status| API[Backend API]
    D[Driver app<br/>Flutter] <-->|orders and trip stages| API
    A[Admin screens<br/>Flutter] <-->|approvals and recharges| API
    U --> M[Google Maps]
    D --> M
    API -->|push| N[Firebase Cloud Messaging]
    N --> U
    N --> D
```

## Engineering highlights

- **From one app to two.** The rider and driver sides started in one codebase. I separated them into two apps with their own releases.
- **Pricing with tests.** The suggested price depends on the distance, the vehicle and the kind of trip, and unit tests protect the rules.
- **Addresses that work locally.** The app reads an address from the device first and uses Google as a backup.
- **A trip that survives interruptions.** Closing the app does not lose the ride. The active order comes back with its current stage.
- **Sessions that stay open.** Expired tokens refresh in the background, so riders are not signed out in the middle of a trip.
- **Right-to-left from the start.** Arabic and English share the same screens, with light and dark themes.

## My role

I took over GOGO from an early version by another developer and became its main Flutter developer. Since then I have:

- Separated the driver app from the rider app and developed both
- Redesigned the screens, with Arabic, English and dark mode
- Added scheduled trips, saved places, order tracking, ratings, points, Explore and push notifications
- Prepared and released updates for Android and iOS

**Tech:** Flutter, Dart, Cubit, REST APIs, Google Maps, Firebase Cloud Messaging

## بالعربي

جوجو تطبيق مشاوير معمول مخصوص للعريش وشمال سيناء: تطبيق للراكب يطلب منه عربية أو تاكسي أو لادا أو سكوتر ويحدد السعر، وتطبيق للسواق يشوف منه أقرب الطلبات ويتابع محفظته، وشاشات أدمن لمراجعة السواقين. استلمت المشروع من نسخة أولى عملها مطور تاني، وبقيت المطور الأساسي ليه، وفصلت تطبيق السواق عن الراكب وطورت الاتنين. الكود خاص، والصفحة دي لعرض المشروع ودوري فيه.

## Contact

**Shady Mohamed**, Flutter Developer

[LinkedIn](https://www.linkedin.com/in/shady-steha-182311230/) · [GitHub](https://github.com/shadymohamed532001) · [Email](mailto:shadysteha571@gmail.com)

---

GOGO belongs to its owners. This page only describes my work on the project.
