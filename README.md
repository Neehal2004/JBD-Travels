# JBD Travels - AI-Assisted Travel Planning and Management System

A full-stack, enterprise-grade web application prototype designed and developed for **JBD Travels**. The platform simplifies global travel planning by allowing users to explore world destinations, receive personalized AI recommendations, dynamically generate budget-constrained day-by-day itineraries, compare flight and hotel pricing across providers, and consult destination entry/visa rules. Additionally, it features an executive administrative dashboard for managing partner hotels, negotiated rates, commission earnings, and customer travel bookings.

---

## 🌟 Key Highlights & Module Coverage

| Module | Features & Capabilities | Spec Compliance |
| :--- | :--- | :---: |
| **Module 1: User Interface & Authentication** | Responsive modern UI with Tailwind CSS; user registration and login with secure password hashing & JWT; role-based access control for **Customer**, **Employee**, and **Administrator**; 1-click demo switcher. | ✅ Complete |
| **Module 2: Budget-Based Travel Planning** | Dynamic sliders for total budget ($500 - $15,000) and duration (1 - 21 days); travel style selection; algorithmic budget allocation into flights (35%), hotel (32%), activities (16%), dining (12%), and contingency (5%); budget feasibility analysis. | ✅ Complete |
| **Module 3: AI-Assisted Recommendations** | Scikit-learn cosine similarity preference matcher; multi-attribute interest vectorization; match percentage scoring (e.g. 96% Match); natural language reasoning; sequenced day-by-day itineraries (Morning/Afternoon/Evening). | ✅ Complete |
| **Module 4: Flight & Hotel Price Comparison** | Multi-carrier flight search with Cheapest/Fastest/Best Value badges; clearly labeled simulated data engine; cross-provider hotel comparison (Direct Hotel Rate vs Booking.com vs Expedia vs **JBD Partner Club Rate** with savings indicator). | ✅ Complete |
| **Module 5: Hotel Information Management** | Comprehensive catalog with amenities, room types, high-resolution imagery, standard rates, negotiated partner discounts, and nearby tourist attractions with walking/driving distances. | ✅ Complete |
| **Module 6: Travel Documentation** | Destination-specific passport validity requirements (6-month rule), visa type evaluation (Visa-Free, eVisa, VoA, Consular), mandatory health guidelines, and direct official immigration portal links. | ✅ Complete |
| **Module 7: Administrative Dashboard** | Executive KPIs (Booked Revenue, Agency Commission, Active Partner Hotels); interactive **Chart.js** revenue trends and travel style distribution; partner hotel CRUD; booking management; commission & discount configurator. | ✅ Complete |

---

## 🏗️ Architecture & Technology Stack

- **Frontend**: [React 18](https://react.dev/) Single Page Application with JSX, Tailwind CSS, FontAwesome 6, and [Chart.js 4](https://www.chartjs.org/) for executive data visualization.
- **Backend**: [Python 3 Flask](https://flask.palletsprojects.com/) RESTful Web Service architecture with blueprint modularity and CORS support.
- **Database**: Relational [SQLite](https://www.sqlite.org/) with [SQLAlchemy ORM](https://www.sqlalchemy.org/) and automated database seeding.
- **AI Recommendation Engine**: Python [scikit-learn](https://scikit-learn.org/) & [NumPy](https://numpy.org/) cosine similarity vector matching combined with budget feasibility weighting.
- **Security**: PBKDF2 password hashing via `Werkzeug`, JWT token authentication with role-based decorators (`@token_required`, `@roles_required`).

---

## 🚀 Quick Start Guide

### 1. Prerequisites
- Python 3.10+ (Tested on Python 3.14)
- Web browser (Chrome, Firefox, Edge, Safari)

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Initialize & Seed Database
```bash
python seeds/seed_data.py
```
*Seeds 12+ world destinations, 20+ tourist attractions, 9+ partner hotels, 10+ flight routes, and sample customer inquiries.*

### 4. Start the Application Server
```bash
python run.py
```
Open your browser and navigate to:
```
http://127.0.0.1:5000
```

---

## 🔑 Pre-Seeded Demo Accounts (1-Click Login)

The application includes pre-configured demo credentials accessible via the UI **Quick Demo** buttons:

| Role | Email | Password | Access Level |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@jbdtravels.com` | `Admin123!` | Full control: Hotel CRUD, commissions, revenue metrics, global policies. |
| **Employee / Agent** | `agent@jbdtravels.com` | `Agent123!` | Customer itinerary management, booking inquiries, quotes. |
| **Customer** | `customer@jbdtravels.com` | `Customer123!` | AI travel planning, budget optimization, price comparison, saving trips. |

---

## 🧪 Automated Test Suite

Run the full automated test suite (100% passing):
```bash
python -m unittest discover tests
```

Individual test modules:
```bash
python -m unittest tests/test_auth.py             # Auth & RBAC access control
python -m unittest tests/test_budget_planner.py   # Budget allocation mathematics
python -m unittest tests/test_recommender.py      # AI cosine similarity matching
python -m unittest tests/test_price_comparison.py # Flight & hotel price comparison
python -m unittest tests/test_travel_docs.py      # Visa & passport rules engine
python -m unittest tests/test_admin.py            # Admin CRUD & analytics
python -m unittest tests/test_endpoints.py        # End-to-end integration smoke tests
```

---

## 📁 Repository Structure

```
├── app/
│   ├── __init__.py            # Flask app factory, blueprint registration & CORS
│   ├── config.py              # Environment configurations (Dev, Test, Prod)
│   ├── models/                # SQLAlchemy models (User, Hotel, Flight, Destination, etc.)
│   ├── routes/                # REST API blueprints (Auth, Planner, Compare, Admin, etc.)
│   ├── services/              # AI recommendation, budget allocator, pricing engines
│   ├── static/                # Frontend assets (React app.js, custom.css, api.js)
│   └── templates/
│       └── index.html         # HTML5 shell loading React, Tailwind, Chart.js
├── seeds/
│   └── seed_data.py           # Comprehensive seed script for demo data
├── tests/                     # Automated unit and integration test suite
├── docs/                      # Technical documentation
│   ├── SYSTEM_ARCHITECTURE.md # Architecture, ER diagram & AI algorithm design
│   ├── API_DOCUMENTATION.md   # Postman-compatible REST API specification
│   ├── TECH_STACK.md          # Technical stack selection & justification
│   └── USER_MANUAL.md         # Role-based user guide
├── run.py                     # Server entry point
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation









<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Shrine - Faith In Action</title>

    <link rel="stylesheet" href="css/style.css">

    <link
        href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap"
        rel="stylesheet">
</head>

<body>

    <!-- HEADER -->
    <header class="header">

        <nav class="navbar">

            <div class="nav-left">
                <a href="#">HOME</a>
                <a href="#">PAGES</a>
                <a href="#">BLOG</a>
                <a href="#">DONATION</a>
            </div>

            <div class="logo">
                <img src="assets/logo.svg" alt="Shrine Logo">
            </div>

            <div class="nav-right">
                <a href="#">SHOP</a>
                <a href="#">CONTACTS</a>

                <span class="search-icon">⌕</span>

                <div class="bag">
                    ♧
                    <span class="bag-count">2</span>
                </div>
            </div>

        </nav>

    </header>


    <!-- MAIN HERO SECTION -->
    <main class="hero">

        <!-- Background decorative star -->
        <div class="star">✦</div>

        <!-- TOP LEFT CARD -->
        <section class="top-left">

            <div class="woman-image">
                <img src="assets/woman.png" alt="Woman praying">
            </div>

            <div class="small-content">
                <h3>Energise Your Life</h3>
                <p>Long established fact that</p>
            </div>

        </section>


        <!-- TOP RIGHT CARD -->
        <section class="top-right">

            <div class="story-text">
                VIEW STORY
            </div>

            <div class="statue-image">
                <img src="assets/statue.png" alt="Religious statue">
            </div>

            <a href="#" class="play-button">▶</a>

        </section>


        <!-- BOTTOM LEFT CARD -->
        <section class="bottom-left">

            <div class="flower-image">
                <img src="assets/flower.png" alt="Flower">
            </div>

            <div class="flower-content">
                <h4>Faith in Action,<br>Love in Motion</h4>
            </div>

            <a href="#" class="arrow-button">↗</a>

        </section>


        <!-- BOTTOM RIGHT CARD -->
        <section class="bottom-right">

            <h1>
                Spirituality<br>
                Souls
            </h1>

            <p>
                Long established fact that a reader will be
                distracted by the readable content of a page.
            </p>

        </section>


        <!-- CENTER HERO IMAGE -->
        <div class="main-image">

            <img src="assets/jesus.png" alt="Jesus on the cross">

        </div>


        <!-- DONATE BUTTON -->
        <a href="#" class="donate-button">

            <span class="donate-icon">♡</span>

            <span>DONATE</span>

        </a>


    </main>


    <!-- BOTTOM INFORMATION PANEL -->
    <section class="info-panel">

        <div class="info-title">

            <h2>
                <em>Faith</em> In Action,<br>
                Love In Motion
            </h2>

        </div>


        <div class="info-description">

            <p>
                Long established fact that a reader will be
                distracted by the readable content of a page
                when looking at its layout. Long established
                fact that a reader will be distracted by the
                readable content.
            </p>

        </div>


        <div class="info-rating">

            <h2>4.8/4</h2>

            <p>
                Explore our trust<br>
                score & customer.
            </p>

        </div>

    </section>


</body>
</html>







$primary-bg: #f4eee6;
$white: #ffffff;
$black: #202020;
$text-color: #77736f;
$border-color: #e5ddd4;

$heading-font: 'Playfair Display', serif;
$body-font: 'DM Sans', sans-serif;

$container-width: 1200px;








.header {
    width: 100%;
    height: 55px;
    border-bottom: 1px solid $border-color;
    position: relative;
    z-index: 10;
}

.navbar {
    max-width: $container-width;
    height: 100%;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 20px;
}

.nav-left,
.nav-right {
    display: flex;
    align-items: center;
    gap: 27px;

    a {
        text-decoration: none;
        color: $black;
        font-family: $body-font;
        font-size: 10px;
        font-weight: 700;
        letter-spacing: 0.5px;
    }
}

.nav-left a:first-child {
    border-bottom: 1px solid $black;
    padding-bottom: 5px;
}

.logo {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);

    img {
        width: 125px;
        height: auto;
        display: block;
    }
}

.search-icon {
    font-size: 24px;
    cursor: pointer;
}

.bag {
    position: relative;
    font-size: 19px;
    cursor: pointer;
}

.bag-count {
    position: absolute;
    top: -8px;
    right: -10px;
    background: #a93b55;
    color: white;
    border-radius: 50%;
    width: 14px;
    height: 14px;
    font-size: 9px;
    display: flex;
    align-items: center;
    justify-content: center;
}










.hero {
    width: 100%;
    height: 710px;
    background: $primary-bg;
    position: relative;
    overflow: hidden;

    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 305px 405px;
}

/* Decorative star */

.star {
    position: absolute;
    top: 55px;
    left: 6%;
    font-size: 35px;
    z-index: 2;
}

/* TOP LEFT */

.top-left {
    grid-column: 1;
    grid-row: 1;

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    border-bottom: 1px solid $border-color;
    border-right: 1px solid $border-color;

    position: relative;
}

.woman-image {
    width: 90px;
    height: 125px;
    overflow: hidden;
    border-radius: 50px;
    background: #dfc49b;

    img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
}

.small-content {
    margin-top: 10px;
    text-align: center;

    h3 {
        font-family: $heading-font;
        font-size: 16px;
        margin-bottom: 5px;
    }

    p {
        font-family: $body-font;
        color: $text-color;
        font-size: 10px;
    }
}


/* TOP RIGHT */

.top-right {
    grid-column: 3;
    grid-row: 1;

    display: flex;
    align-items: center;
    justify-content: center;

    position: relative;
    border-bottom: 1px solid $border-color;
    border-left: 1px solid $border-color;
}

.story-text {
    position: absolute;
    top: 65px;
    left: 15%;
    font-family: $body-font;
    font-size: 12px;
    letter-spacing: 7px;
    transform: rotate(-55deg);
}

.statue-image {
    height: 190px;
    width: 125px;
    margin-top: 100px;
    overflow: hidden;

    img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
}

.play-button {
    position: absolute;
    bottom: 18px;
    right: 35%;
    width: 36px;
    height: 36px;
    background: #ae3653;
    color: white;
    border-radius: 50%;

    display: flex;
    align-items: center;
    justify-content: center;

    text-decoration: none;
    font-size: 12px;
}


/* BOTTOM LEFT */

.bottom-left {
    grid-column: 1;
    grid-row: 2;

    position: relative;
    padding: 45px 0 0 18%;
}

.flower-image {
    width: 145px;
    height: 135px;

    img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
}

.flower-content {
    margin-top: 5px;

    h4 {
        font-family: $body-font;
        font-size: 12px;
        line-height: 1.5;
    }
}

.arrow-button {
    position: absolute;
    bottom: 155px;
    left: 72%;

    width: 38px;
    height: 38px;
    border-radius: 50%;
    background: $black;
    color: white;

    display: flex;
    align-items: center;
    justify-content: center;

    text-decoration: none;
    font-size: 18px;
}


/* BOTTOM RIGHT */

.bottom-right {
    grid-column: 3;
    grid-row: 2;

    display: flex;
    flex-direction: column;
    justify-content: center;

    padding: 30px 12%;

    h1 {
        font-family: $heading-font;
        font-size: 30px;
        line-height: 1.1;
        margin-bottom: 25px;
    }

    p {
        font-family: $body-font;
        color: $text-color;
        font-size: 11px;
        line-height: 1.7;
        max-width: 260px;
    }
}


/* CENTER IMAGE */

.main-image {
    position: absolute;

    width: 410px;
    height: 535px;

    top: 55px;
    left: 50%;

    transform: translateX(-50%);

    z-index: 3;

    img {
        width: 100%;
        height: 100%;
        object-fit: contain;
        object-position: center;
    }
}


/* DONATE BUTTON */

.donate-button {
    position: absolute;

    top: 555px;
    left: 50%;

    transform: translateX(-50%);

    width: 90px;
    height: 90px;

    border-radius: 50%;
    background: #202020;
    color: white;

    border: 4px double #777;

    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    text-decoration: none;
    z-index: 5;

    font-family: $body-font;
    font-size: 12px;

    .donate-icon {
        color: #bd506a;
        font-size: 25px;
        margin-bottom: 3px;
    }
}







@media (max-width: 900px) {

    .navbar {
        padding: 0 15px;
    }

    .nav-left,
    .nav-right {
        gap: 12px;

        a {
            font-size: 8px;
        }
    }

    .logo img {
        width: 100px;
    }

    .hero {
        height: 650px;
    }

    .main-image {
        width: 330px;
        height: 470px;
        top: 75px;
    }

    .bottom-right {
        padding: 20px 8%;

        h1 {
            font-size: 25px;
        }
    }

    .flower-image {
        width: 115px;
    }
}


@media (max-width: 600px) {

    .header {
        height: 65px;
    }

    .navbar {
        justify-content: center;
    }

    .nav-left,
    .nav-right {
        display: none;
    }

    .logo {
        position: static;
        transform: none;
    }

    .logo img {
        width: 125px;
    }

    .hero {
        height: auto;
        min-height: 900px;

        grid-template-columns: 1fr 1fr;
        grid-template-rows: 230px 230px 230px 210px;
    }

    .top-left {
        grid-column: 1;
        grid-row: 1;
    }

    .top-right {
        grid-column: 2;
        grid-row: 1;
    }

    .bottom-left {
        grid-column: 1;
        grid-row: 3;
        padding: 25px 10px;
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .bottom-right {
        grid-column: 2;
        grid-row: 3;
        padding: 20px;

        h1 {
            font-size: 22px;
        }
    }

    .main-image {
        width: 240px;
        height: 340px;
        top: 215px;
        left: 50%;
    }

    .donate-button {
        top: 510px;
        width: 75px;
        height: 75px;
        font-size: 10px;
    }

    .star {
        font-size: 25px;
    }

    .story-text {
        font-size: 9px;
        letter-spacing: 4px;
    }

    .statue-image {
        width: 90px;
        height: 140px;
    }

    .woman-image {
        width: 70px;
        height: 100px;
    }

    .flower-image {
        width: 110px;
        height: 100px;
    }

    .arrow-button {
        display: none;
    }

    .info-panel {
        position: relative !important;
        margin: 20px 15px !important;
        width: auto !important;
        flex-direction: column;
        gap: 20px;
        padding: 25px !important;
    }

    .info-title,
    .info-description,
    .info-rating {
        width: 100% !important;
        border: none !important;
        padding: 0 !important;
    }

}









@import 'variables';
@import 'header';
@import 'hero';

/* Global styling */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: $primary-bg;
    color: $black;
    font-family: $body-font;
}

/* INFORMATION PANEL */

.info-panel {
    position: relative;
    z-index: 6;

    width: 90%;
    min-height: 155px;

    margin: -155px auto 30px;

    background: $white;
    border-radius: 8px;

    padding: 35px 40px;

    display: flex;
    align-items: center;
    justify-content: space-between;

    box-shadow: 0 3px 20px rgba(0, 0, 0, 0.02);
}

.info-title {
    width: 30%;

    h2 {
        font-family: $heading-font;
        font-size: 25px;
        line-height: 1.3;
        font-weight: 500;

        em {
            font-size: 30px;
        }
    }
}

.info-description {
    width: 48%;

    padding: 0 45px;

    border-left: 1px solid #eee;
    border-right: 1px solid #eee;

    p {
        font-family: $body-font;
        color: $text-color;
        font-size: 10px;
        line-height: 1.7;
    }
}

.info-rating {
    width: 22%;
    padding-left: 50px;

    h2 {
        font-family: $heading-font;
        font-size: 25px;
        margin-bottom: 5px;
    }

    p {
        font-family: $body-font;
        font-size: 10px;
        color: $text-color;
        line-height: 1.6;
    }
}

@import 'responsive';

