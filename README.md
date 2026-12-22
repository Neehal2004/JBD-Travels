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

    <title>SHRINE - Church Website</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- HEADER -->
    <header class="header">
        <div class="container navbar">

            <a href="#" class="logo">
                <span class="logo-icon">✝</span>
                <span>SHRINE<small>CHURCH</small></span>
            </a>

            <nav class="navigation">
                <a href="#">Home</a>
                <a href="#faith">Faith</a>
                <a href="#blog">Blog</a>
                <a href="#events">Sermons</a>
            </nav>

            <nav class="right-nav">
                <a href="#about">About</a>
                <a href="#contact">Contact</a>
                <a href="#">●</a>
            </nav>

            <a href="#menu" class="menu-button">☰</a>

        </div>
    </header>


    <!-- HERO SECTION -->
    <section class="hero">

        <div class="hero-overlay"></div>

        <div class="container hero-content">

            <div class="hero-left">
                <span class="star">✦</span>

                <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=300" alt="Church member">

                <h3>Enlighten Your Life</h3>
            </div>

            <div class="hero-right">
                <span class="eyebrow">OUR STORY</span>

                <img src="https://images.unsplash.com/photo-1531058020387-3be344556be6?w=300" alt="Church gathering">

                <h2>Spirituality<br>Souls</h2>

                <p>Find peace, purpose and a community that walks with you.</p>
            </div>

        </div>

        <div class="cross-scene">
            <div class="cross-vertical"></div>
            <div class="cross-horizontal"></div>
            <span class="cross-symbol">✝</span>
        </div>

        <div class="container hero-bottom">

            <div class="hero-caption">
                <img src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=300" alt="Flowers">
                <h3>Faith in Action,<br>Love in Motion</h3>
            </div>

            <a href="#donate" class="donate-button">DONATE</a>

        </div>

    </section>


    <!-- INTRODUCTION -->
    <section class="intro container" id="faith">

        <h1>Faith in Action,<br><em>Love in Motion</em></h1>

        <p>
            Our congregation is united by a simple belief:
            love is at the heart of everything. Join us as
            we grow in faith, serve our neighbours and
            make a lasting difference.
        </p>

        <div class="rating">
            <h2>4.8/5</h2>
            <span>★★★★★</span>
            <small>Community rating</small>
        </div>

    </section>


    <!-- WELCOME SECTION -->
    <section class="welcome container" id="about">

        <div class="welcome-images">
            <img src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=600" alt="Church architecture">

            <img src="https://images.unsplash.com/photo-1548625361-ec853f9c7f3d?w=600" alt="Church interior">
        </div>

        <div class="welcome-content">

            <span class="eyebrow">WELCOME</span>

            <h2>We Call Praise<br>The Lord</h2>

            <div class="feature">
                <h3>Place Of Heaven Church In Earth</h3>
                <p>A welcoming home for worship, reflection and fellowship.</p>
            </div>

            <div class="feature">
                <h3>You Can Become A Volunteer</h3>
                <p>Share your gifts and help our community flourish.</p>
            </div>

        </div>

    </section>


    <!-- PINK BANNER -->
    <section class="banner container">

        <div class="avatar-stack">
            <span>✦</span>
            <span>✝</span>
            <span>♡</span>
        </div>

        <h3>
            Building Bridge Of Faith, Reaching<br>
            Hearts With Love.
        </h3>

        <a href="#contact" class="button dark-button">JOIN US</a>

    </section>


    <!-- FAITHFUL HEARTS -->
    <section class="split-section container">

        <div class="split-content">

            <h2>Faithful Hearts,<br>Compassionate Hands</h2>

            <p>
                We are called to serve with kindness,
                care for one another and bring hope
                to those who need it most.
            </p>

            <a href="#about" class="button outline-button">READ MORE</a>

            <small>Love one another as I have loved you.</small>

            <strong>— Martin Luther</strong>

        </div>

        <img
            src="https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=800"
            alt="Bible and rosary"
        >

    </section>


    <!-- ABOUT US -->
    <section class="about-section container">

        <div class="about-content">

            <h2>Unleash The Potential<br>Of About Us</h2>

            <p>
                Discover a community where every person
                is valued and every story matters.
                Together, we make room for faith to grow.
            </p>

            <a href="#about" class="button dark-button">READ MORE</a>

            <img
                src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=700"
                alt="Historic church"
            >

        </div>

        <div class="about-image">

            <img
                src="https://images.unsplash.com/photo-1603006905003-be475563bc59?w=700"
                alt="Communion elements"
            >

            <p>
                Gather in faith, celebrate in hope,
                and find strength in our shared traditions.
            </p>

        </div>

    </section>


    <!-- MISSION -->
    <section class="mission container">

        <h2>Your Satisfaction Is<br>Our Mission</h2>

        <div class="mission-grid">

            <article>
                <span>♧</span>
                <h3>Our Churches</h3>
                <p>A place to belong and believe.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article>
                <span>♙</span>
                <h3>Our Worship</h3>
                <p>Come together in prayer.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article>
                <span>♡</span>
                <h3>Our Counseling</h3>
                <p>Care and support for all.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article>
                <span>✧</span>
                <h3>Our Ministry</h3>
                <p>Serve with an open heart.</p>
                <a href="#">READ MORE ↗</a>
            </article>

        </div>

    </section>


    <!-- GROWTH -->
    <section class="growth container">

        <div class="growth-content">

            <h2>Growing Stronger In<br>God's Our Work</h2>

            <p>
                Our mission is to inspire meaningful
                connections and create a stronger
                community through service, worship
                and compassion.
            </p>

            <ul>
                <li>Grow together through faith</li>
                <li>Support families and neighbours</li>
                <li>Make a difference in our community</li>
            </ul>

            <a href="#contact" class="button dark-button">LEARN MORE</a>

        </div>

        <div class="growth-images">

            <img
                src="https://images.unsplash.com/photo-1509099836639-18ba1795216d?w=600"
                alt="Community prayer"
            >

            <img
                src="https://images.unsplash.com/photo-1511632765486-a01980e01a18?w=500"
                alt="People joining hands"
            >

        </div>

    </section>


    <!-- TEAM MEMBERS -->
    <section class="members container">

        <div class="section-heading">

            <h2>Feel God Closer To<br>Your Members</h2>

            <p>
                Meet the people who guide, support
                and inspire our church family every day.
            </p>

        </div>

        <div class="member-grid">

            <article>
                <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=400" alt="Pastor">
                <h3>Yonda Sanders</h3>
                <small>Senior Pastor</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=400" alt="Pastor">
                <h3>Konane Ferret</h3>
                <small>Church Minister</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400" alt="Pastor">
                <h3>Lari Vaga</h3>
                <small>Community Leader</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=400" alt="Pastor">
                <h3>Jasna Trentino</h3>
                <small>Church Minister</small>
            </article>

        </div>

        <a href="#" class="button dark-button centered">ALL TEAM MEMBERS</a>

    </section>


    <!-- EVENTS -->
    <section class="events container" id="events">

        <div class="section-heading">

            <h2>See Our All<br>Events</h2>

            <p>
                Stay connected with upcoming gatherings,
                worship services and opportunities
                to grow together.
            </p>

        </div>

        <div class="event-grid">

            <article>
                <img src="https://images.unsplash.com/photo-1544427920-c49ccfb85579?w=500" alt="Church service">

                <div>
                    <small>COMMUNITY · 10:00 AM</small>
                    <h3>Mindfulness Meditation</h3>
                    <p>Find calm and renew your spirit.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1507692049790-de58290a4334?w=500" alt="Bible study">

                <div>
                    <small>WORKSHOP · 11:30 AM</small>
                    <h3>The Positive Aura Seminar</h3>
                    <p>Discover a brighter way forward.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>
            </article>

        </div>

    </section>


    <!-- LATEST ARTICLES -->
    <section class="articles container" id="blog">

        <div class="section-heading">

            <h2>Our Latest<br>Articles</h2>

            <p>
                Read reflections, stories and thoughtful
                insights from our church community.
            </p>

        </div>

        <div class="featured-article">

            <img
                src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=800"
                alt="Church interior"
            >

            <div class="subscribe">
                <h3>Subscribe To Church</h3>
                <p>Receive updates, stories and inspiration in your inbox.</p>
                <a href="#" class="button dark-button">SUBSCRIBE</a>
            </div>

        </div>

        <div class="article-grid">

            <article>
                <img src="https://images.unsplash.com/photo-1519491050282-cf00c82424b4?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>A special day of faith, hope and new beginnings.</p>
                <small>Church Journal</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1520637836862-4d197d17c34a?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>Celebrating a beautiful journey of faith.</p>
                <small>Church Journal</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1548625361-ec853f9c7f3d?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>Moments that bring our community closer.</p>
                <small>Church Journal</small>
            </article>

        </div>

    </section>


    <!-- FOOTER -->
    <footer class="footer" id="contact">

        <div class="container">

            <div class="footer-top">

                <a href="#" class="logo footer-logo">
                    <span class="logo-icon">✝</span>
                    <span>SHRINE<small>CHURCH</small></span>
                </a>

                <p>
                    A community of faith, love and service.<br>
                    Growing together, walking together.
                </p>

            </div>

            <div class="footer-grid">

                <div>
                    <h3>Quick Links</h3>
                    <a href="#">Home</a>
                    <a href="#about">About Us</a>
                    <a href="#events">Events</a>
                </div>

                <div>
                    <h3>Our Church</h3>
                    <a href="#">Our Mission</a>
                    <a href="#">Our Team</a>
                    <a href="#">Donate</a>
                </div>

                <div>
                    <h3>Support</h3>
                    <a href="#">Contact</a>
                    <a href="#">FAQs</a>
                    <a href="#">Privacy Policy</a>
                </div>

                <div>
                    <h3>Newsletter For Inspiration</h3>
                    <p>Get uplifting notes from our community.</p>
                    <input type="email" placeholder="Your email address">
                    <a href="#" class="button pink-button">SUBSCRIBE</a>
                </div>

            </div>

            <div class="footer-bottom">
                <span>© 2024 SHRINE CHURCH. ALL RIGHTS RESERVED.</span>
                <span>◎　f　𝕏　◎</span>
            </div>

        </div>

    </footer>

</body>
</html>













<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>SHRINE | Church Website</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- HEADER -->
    <header class="header">
        <div class="container navbar">

            <a href="#" class="logo">
                <span class="logo-icon">✝</span>
                <span>SHRINE</span>
            </a>

            <nav class="navigation">
                <a href="#">Home</a>
                <a href="#faith">Faith</a>
                <a href="#blog">Blog</a>
                <a href="#events">Sermons</a>
            </nav>

            <nav class="right-nav">
                <a href="#about">About</a>
                <a href="#contact">Contact</a>
                <a href="#">⌕</a>
                <a href="#">●</a>
            </nav>

            <a href="#menu" class="menu-button">☰</a>

        </div>
    </header>


    <!-- HERO -->
    <section class="hero">

        <div class="hero-inner container">

            <div class="hero-left">

                <span class="hero-star">✦</span>

                <img
                    src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=300"
                    alt="Church member"
                >

                <h3>Exegize Your Life</h3>

                <p>Find your connection with faith.</p>

                <div class="flower">
                    <img
                        src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=300"
                        alt="Flower"
                    >
                </div>

                <h4>Faith in Action,<br>Love in Motion</h4>

            </div>


            <div class="hero-center">

                <img
                    src="https://images.unsplash.com/photo-1603006905003-be475563bc59?w=600"
                    alt="Religious cross"
                    class="hero-cross-image"
                >

                <a href="#donate" class="donate-button">
                    DONATE
                </a>

            </div>


            <div class="hero-right">

                <span class="story-label">OUR STORY</span>

                <img
                    src="https://images.unsplash.com/photo-1531058020387-3be344556be6?w=300"
                    alt="Church gathering"
                >

                <h2>Spirituality<br>Souls</h2>

                <p>
                    Experience spirituality and
                    discover your inner peace.
                </p>

            </div>

        </div>

    </section>


    <!-- INTRO -->
    <section class="intro container" id="faith">

        <div class="intro-heading">
            <h2>Faith in Action,<br>Love in Motion</h2>
        </div>

        <p>
            Congregation united by a simple belief:
            love is at the heart of everything.
            Join us as we grow in faith and serve
            our neighbours.
        </p>

        <div class="rating">
            <h2>4.8/5</h2>
            <span>★★★★★</span>
            <small>Community rating</small>
        </div>

    </section>


    <!-- WELCOME -->
    <section class="welcome container">

        <div class="welcome-images">

            <img
                src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=600"
                alt="Church building"
            >

            <img
                src="https://images.unsplash.com/photo-1548625361-ec853f9c7f3d?w=600"
                alt="Religious artwork"
            >

        </div>

        <div class="welcome-content">

            <h2>We Call Praise<br>The Lord</h2>

            <div class="feature">
                <span>♧</span>
                <div>
                    <h3>Place Of Heaven Church In Earth</h3>
                    <p>A place to find peace and worship.</p>
                </div>
            </div>

            <div class="feature">
                <span>♧</span>
                <div>
                    <h3>You Can Become A Volunteer</h3>
                    <p>Join our community and make a difference.</p>
                </div>
            </div>

        </div>

    </section>


    <!-- PINK BANNER -->
    <section class="banner container">

        <div class="avatar-stack">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=100" alt="Member">
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=100" alt="Member">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=100" alt="Member">
        </div>

        <h3>
            Building Bridges Of Faith, Reaching<br>
            Hearts With Love.
        </h3>

        <a href="#contact" class="button dark-button">JOIN US</a>

    </section>


    <!-- FAITHFUL HEARTS -->
    <section class="split-section container">

        <div class="split-content">

            <h2>Faithful Hearts,<br>Compassionate Hands</h2>

            <p>
                We are called to serve with kindness,
                care for one another and bring hope
                to those who need it most.
            </p>

            <a href="#" class="button outline-button">READ MORE</a>

            <p class="quote">
                Love one another as I have loved you.
            </p>

            <strong>— Martin Luther</strong>

        </div>

        <img
            src="https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=700"
            alt="Bible and rosary"
        >

    </section>


    <!-- ABOUT -->
    <section class="about-section container">

        <div class="about-content">

            <h2>Unleash The Potential<br>Of About Us</h2>

            <p>
                Discover a community where everyone
                is valued and every story matters.
            </p>

            <img
                src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=700"
                alt="Historic church"
            >

            <p>
                Together we create a place where
                faith, hope and love come alive.
            </p>

            <a href="#" class="button dark-button">READ MORE</a>

        </div>

        <div class="about-image">

            <img
                src="https://images.unsplash.com/photo-1603006905003-be475563bc59?w=700"
                alt="Communion items"
            >

            <p>
                Celebrate faith and find strength
                through our shared traditions.
            </p>

        </div>

    </section>


    <!-- MISSION -->
    <section class="mission container">

        <h2>Your Satisfaction Is<br>Our Mission</h2>

        <div class="mission-grid">

            <article>
                <span>♧</span>
                <h3>Our Churches</h3>
                <p>A place to belong.</p>
                <a href="#">READ MORE →</a>
            </article>

            <article>
                <span>♙</span>
                <h3>Our Worship</h3>
                <p>Come together in prayer.</p>
                <a href="#">READ MORE →</a>
            </article>

            <article>
                <span>♡</span>
                <h3>Our Counseling</h3>
                <p>Care and support.</p>
                <a href="#">READ MORE →</a>
            </article>

            <article>
                <span>✧</span>
                <h3>Our Ministry</h3>
                <p>Serve with love.</p>
                <a href="#">READ MORE →</a>
            </article>

        </div>

    </section>


    <!-- GROWTH -->
    <section class="growth container">

        <div class="growth-content">

            <h2>Growing Stronger In<br>God's Our Work</h2>

            <p>
                Our mission is to inspire meaningful
                connections and create a stronger
                community through faith and compassion.
            </p>

            <ul>
                <li>Grow together through faith</li>
                <li>Support families and neighbours</li>
                <li>Make a difference in our community</li>
            </ul>

            <a href="#" class="button dark-button">LEARN MORE</a>

        </div>

        <div class="growth-images">

            <img
                src="https://images.unsplash.com/photo-1509099836639-18ba1795216d?w=500"
                alt="Community prayer"
                class="growth-main"
            >

            <img
                src="https://images.unsplash.com/photo-1511632765486-a01980e01a18?w=400"
                alt="Helping hands"
                class="growth-small"
            >

        </div>

    </section>


    <!-- PASTORS -->
    <section class="members container">

        <div class="section-heading">
            <h2>Feel God Closer To<br>Your Members</h2>

            <p>
                Meet the people who guide and
                inspire our church family.
            </p>
        </div>

        <div class="member-grid">

            <article>
                <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=300" alt="Pastor">
                <h3>Yonda Sanders</h3>
                <small>Senior Pastor</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=300" alt="Pastor">
                <h3>Konane Ferret</h3>
                <small>Church Minister</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300" alt="Pastor">
                <h3>Lari Vaga</h3>
                <small>Community Leader</small>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=300" alt="Pastor">
                <h3>Jasna Trentino</h3>
                <small>Church Minister</small>
            </article>

        </div>

        <a href="#" class="button dark-button centered">
            ALL TEAM MEMBERS
        </a>

    </section>


    <!-- EVENTS -->
    <section class="events container" id="events">

        <div class="section-heading">
            <h2>See Our All<br>Events</h2>

            <p>
                Explore our upcoming gatherings,
                worship services and community events.
            </p>
        </div>

        <div class="event-grid">

            <article>
                <img
                    src="https://images.unsplash.com/photo-1544427920-c49ccfb85579?w=400"
                    alt="Meditation"
                >

                <div>
                    <small>COMMUNITY · 10:00 AM</small>
                    <h3>Mindfulness Meditation</h3>
                    <p>Find calm and renew your spirit.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>
            </article>

            <article>
                <img
                    src="https://images.unsplash.com/photo-1507692049790-de58290a4334?w=400"
                    alt="Seminar"
                >

                <div>
                    <small>WORKSHOP · 11:30 AM</small>
                    <h3>The Positive Aura Seminar</h3>
                    <p>Discover a brighter way forward.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>
            </article>

        </div>

    </section>


    <!-- ARTICLES -->
    <section class="articles container" id="blog">

        <div class="section-heading">
            <h2>Our Latest<br>Articles</h2>

            <p>
                Read stories, reflections and
                inspirational articles from our church.
            </p>
        </div>

        <div class="featured-article">

            <div class="featured-image">
                <img
                    src="https://images.unsplash.com/photo-1438032005730-c779502df39b?w=700"
                    alt="Church interior"
                >

                <div class="image-caption">
                    <small>INSPIRATION</small>
                    <h3>Growing Together<br>In God's Word</h3>
                    <p>Faith grows when we grow together.</p>
                </div>
            </div>

            <div class="subscribe">
                <h3>Subscribe To Church</h3>
                <p>Get updates and inspiration from our community.</p>
                <a href="#" class="button dark-button">SUBSCRIBE</a>
            </div>

        </div>

        <div class="article-grid">

            <article>
                <img src="https://images.unsplash.com/photo-1519491050282-cf00c82424b4?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>A special day of faith and new beginnings.</p>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1520637836862-4d197d17c34a?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>Celebrating a beautiful journey of faith.</p>
            </article>

            <article>
                <img src="https://images.unsplash.com/photo-1548625361-ec853f9c7f3d?w=500" alt="Church">
                <h3>Baptism Sunday Of Church</h3>
                <p>Moments that bring our community closer.</p>
            </article>

        </div>

    </section>


    <!-- FOOTER -->
    <footer class="footer" id="contact">

        <div class="container">

            <div class="footer-top">

                <a href="#" class="logo footer-logo">
                    <span class="logo-icon">✝</span>
                    SHRINE
                </a>

                <p>
                    A community of faith, love and service.
                    Growing together, walking together.
                </p>

            </div>

            <div class="footer-grid">

                <div>
                    <h3>Quick Links</h3>
                    <a href="#">Home</a>
                    <a href="#about">About</a>
                    <a href="#events">Events</a>
                </div>

                <div>
                    <h3>Company</h3>
                    <a href="#">Our Mission</a>
                    <a href="#">Our Team</a>
                    <a href="#">Our Church</a>
                </div>

                <div>
                    <h3>Support</h3>
                    <a href="#">Contact</a>
                    <a href="#">FAQs</a>
                    <a href="#">Privacy Policy</a>
                </div>

                <div>
                    <h3>Subscribe To Our Newsletter</h3>
                    <p>Receive updates from our church.</p>
                    <input type="email" placeholder="Your email address">
                    <a href="#" class="button pink-button">SUBSCRIBE</a>
                </div>

            </div>

            <div class="footer-bottom">
                <span>© 2024 SHRINE CHURCH. ALL RIGHTS RESERVED.</span>
                <span>◎　f　𝕏　◎</span>
            </div>

        </div>

    </footer>

</body>
</html>












$primary: #282622;
$secondary: #77736d;
$cream: #f5f1e9;
$white: #ffffff;
$pink: #f9e5e1;
$accent: #b83c5a;
$dark: #171817;

$heading-font: "Playfair Display", Georgia, serif;
$body-font: "DM Sans", Arial, sans-serif;

$container-width: 1120px;













@use "variables" as *;

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: $body-font;
    color: $primary;
    background: $white;
    line-height: 1.6;
}

a {
    text-decoration: none;
    color: inherit;
}

img {
    display: block;
    max-width: 100%;
    object-fit: cover;
}

.container {
    width: min($container-width, calc(100% - 64px));
    margin: auto;
}

h1, h2, h3 {
    font-family: $heading-font;
    font-weight: 600;
    line-height: 1.2;
}

h2 {
    font-size: clamp(25px, 3vw, 32px);
    margin-bottom: 18px;
}

p {
    color: $secondary;
    font-size: 11px;
}

.button {
    display: inline-block;
    padding: 10px 20px;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
}

.dark-button {
    background: $dark;
    color: $white;
}

.outline-button {
    border: 1px solid #dedbd5;
}

.pink-button {
    background: $accent;
    color: $white;
}

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 30px;

    p {
        width: 38%;
    }
}

.centered {
    display: block;
    width: max-content;
    margin: 30px auto;
}









@use "variables" as *;

/* HEADER */

.header {
    height: 75px;
    background: $white;
}

.navbar {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    display: flex;
    align-items: center;
    gap: 7px;
    font-family: $heading-font;
    font-size: 17px;
    font-weight: 600;
}

.logo-icon {
    width: 28px;
    height: 28px;
    border: 1px solid $primary;
    border-radius: 50%;
    display: grid;
    place-items: center;
}

.navigation,
.right-nav {
    display: flex;
    gap: 25px;
    align-items: center;
    font-size: 9px;
    text-transform: uppercase;
    letter-spacing: .7px;
}

.right-nav a:last-child {
    color: $accent;
}

.menu-button {
    display: none;
}


/* HERO */

.hero {
    height: 600px;
    position: relative;
    background: #f5f1e9;
    overflow: hidden;
}

.hero-inner {
    height: 100%;
    position: relative;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
}

.hero-left {
    position: relative;
    z-index: 2;
    width: 180px;
    padding-top: 45px;

    > img {
        width: 85px;
        height: 100px;
        margin: 15px 0 8px;
        border-radius: 50% 50% 10px 10px;
    }

    h3 {
        font-size: 13px;
    }

    p {
        font-size: 9px;
    }

    .hero-star {
        font-size: 23px;
    }
}

.flower {
    margin-top: 35px;

    img {
        width: 100px;
        height: 85px;
        border-radius: 50%;
    }
}

.hero-left h4 {
    font: 600 13px $heading-font;
    margin-top: 5px;
}

.hero-center {
    position: absolute;
    width: 48%;
    height: 100%;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    justify-content: center;
    align-items: center;
}

.hero-cross-image {
    width: 100%;
    height: 100%;
    object-fit: contain;
    mix-blend-mode: multiply;
}

.donate-button {
    position: absolute;
    bottom: 90px;
    left: 50%;
    transform: translateX(-50%);
    width: 65px;
    height: 65px;
    display: grid;
    place-items: center;
    border-radius: 50%;
    background: $dark;
    color: $white;
    font-size: 9px;
}

.hero-right {
    position: relative;
    z-index: 2;
    width: 180px;
    padding-top: 70px;

    img {
        width: 80px;
        height: 115px;
        margin: 10px 0;
        margin-left: auto;
        border-radius: 45% 45% 5px 5px;
    }

    h2 {
        font-size: 25px;
        margin: 12px 0;
    }

    p {
        font-size: 10px;
    }
}

.story-label {
    font-size: 9px;
    letter-spacing: 3px;
}















<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>SHRINE - Church Website</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <!-- HEADER -->
    <header class="header">
        <div class="container navbar">

            <nav class="nav-left">
                <a href="#">Home</a>
                <a href="#">Pages</a>
                <a href="#">Blog</a>
                <a href="#">Sermons</a>
            </nav>

            <!-- CENTRE LOGO IMAGE PLACEHOLDER -->
            <a href="#" class="nav-logo">
                <!-- Insert logo image here -->
                <img src="" alt="SHRINE Logo">
            </a>

            <nav class="nav-right">
                <a href="#">Shop</a>
                <a href="#">Contact</a>
                <a href="#">Search</a>
                <a href="#">Cart</a>
            </nav>

            <button class="mobile-menu">☰</button>

        </div>
    </header>


    <!-- HERO SECTION -->
    <section class="hero">

        <div class="container hero-container">

            <!-- LEFT HERO CONTENT -->
            <div class="hero-left">

                <span class="hero-star">✦</span>

                <div class="hero-small-image image-placeholder">
                    <!-- Insert image -->
                </div>

                <h3>Energize Your Life</h3>
                <p>Find inspiration through faith.</p>

                <div class="hero-flower image-placeholder">
                    <!-- Insert flower image -->
                </div>

                <div class="hero-bottom-text">
                    <h4>Faith in Action,<br>Love in Motion</h4>
                    <span class="round-arrow">↗</span>
                </div>

            </div>


            <!-- CENTRE HERO IMAGE -->
            <div class="hero-center">

                <div class="hero-arch"></div>

                <div class="hero-main-image image-placeholder">
                    <!-- Insert central crucifix image -->
                </div>

                <a href="#" class="donate-button">
                    DONATE
                </a>

            </div>


            <!-- RIGHT HERO CONTENT -->
            <div class="hero-right">

                <span class="story-text">OUR STORY</span>

                <div class="hero-right-image image-placeholder">
                    <!-- Insert image -->
                </div>

                <h2>Spirituality<br>Souls</h2>

                <p>
                    Discover your spiritual journey
                    and find peace in your life.
                </p>

            </div>

        </div>

    </section>


    <!-- INTRODUCTION -->
    <section class="intro container">

        <div class="intro-title">
            <h2>Faith in Action,<br>Love in Motion</h2>
        </div>

        <div class="intro-description">
            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. Together we grow in faith,
                spread love and create a stronger community.
            </p>
        </div>

        <div class="intro-rating">
            <h2>4.8/5</h2>
            <span>★★★★★</span>
            <small>Community Rating</small>
        </div>

    </section>


    <!-- WELCOME SECTION -->
    <section class="welcome container">

        <div class="welcome-images">

            <div class="welcome-img-one image-placeholder">
                <!-- Insert first church image -->
            </div>

            <div class="welcome-img-two image-placeholder">
                <!-- Insert second image -->
            </div>

        </div>

        <div class="welcome-content">

            <h2>We Call Praise<br>The Lord</h2>

            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. Discover the beauty of
                faith and worship.
            </p>

            <div class="welcome-feature">
                <span class="feature-icon">♧</span>
                <div>
                    <h3>Place Of Heaven Church In Earth</h3>
                    <p>Find peace and belonging in our church.</p>
                </div>
            </div>

            <div class="welcome-feature">
                <span class="feature-icon">♧</span>
                <div>
                    <h3>You Can Become A Volunteer</h3>
                    <p>Join us and make a difference.</p>
                </div>
            </div>

        </div>

    </section>


    <!-- PINK BANNER -->
    <section class="banner container">

        <div class="banner-profiles">
            <div class="profile-placeholder image-placeholder"></div>
            <div class="profile-placeholder image-placeholder"></div>
            <div class="profile-placeholder image-placeholder"></div>
            <div class="profile-placeholder image-placeholder"></div>
        </div>

        <h3>
            Building Bridges Of Faith, Reaching<br>
            Hearts With Love.
        </h3>

        <a href="#" class="button dark-button">JOIN US</a>

    </section>


    <!-- FAITHFUL HEARTS -->
    <section class="faithful container">

        <div class="faithful-content">

            <h2>Faithful Hearts,<br>Compassionate Hands</h2>

            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. We believe in helping
                others and spreading kindness.
            </p>

            <a href="#" class="button outline-button">READ MORE</a>

            <p class="faithful-quote">
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. Love is the foundation
                of everything we do.
            </p>

            <strong>✦ Martin Luther</strong>

        </div>

        <div class="faithful-image image-placeholder">
            <!-- Insert Bible / rosary image -->
        </div>

    </section>


    <!-- ABOUT SECTION -->
    <section class="about container">

        <div class="about-left">

            <div class="about-decoration image-placeholder">
                <!-- Optional decorative image -->
            </div>

            <h2>Unleash The Potential<br>Of About Us</h2>

            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. We create a community
                where everyone belongs.
            </p>

            <div class="about-main-image image-placeholder">
                <!-- Insert church building image -->
            </div>

            <p>
                Discover our journey and the values
                that make our community special.
            </p>

            <a href="#" class="button dark-button">READ MORE</a>

        </div>

        <div class="about-right">

            <div class="about-second-image image-placeholder">
                <!-- Insert communion image -->
            </div>

            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. Together we celebrate
                faith, hope and love.
            </p>

        </div>

    </section>


    <!-- MISSION SECTION -->
    <section class="mission container">

        <div class="mission-heading">

            <h2>Your Satisfaction Is<br>Our Mission</h2>

            <p>
                We are dedicated to serving our community
                through faith, love and compassion.
            </p>

        </div>

        <div class="mission-grid">

            <article class="mission-card active">
                <span class="mission-icon">♧</span>
                <h3>Our Churches</h3>
                <p>Find a place to belong.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article class="mission-card">
                <span class="mission-icon">♙</span>
                <h3>Our Worship</h3>
                <p>Come together in prayer.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article class="mission-card">
                <span class="mission-icon">♡</span>
                <h3>Our Counselling</h3>
                <p>Care and support for all.</p>
                <a href="#">READ MORE ↗</a>
            </article>

            <article class="mission-card">
                <span class="mission-icon">✧</span>
                <h3>Our Ministry</h3>
                <p>Serve with an open heart.</p>
                <a href="#">READ MORE ↗</a>
            </article>

        </div>

    </section>


    <!-- GROWTH SECTION -->
    <section class="growth container">

        <div class="growth-content">

            <h2>Growing Stronger In<br>God's Our Work</h2>

            <p>
                Lorem ipsum dolor sit amet, consectetur
                adipiscing elit. We believe that together
                we can make the world a better place.
            </p>

            <ul>
                <li>Grow together through faith</li>
                <li>Support families and neighbours</li>
                <li>Make a difference in our community</li>
            </ul>

            <a href="#" class="button dark-button">LEARN MORE</a>

        </div>

        <div class="growth-images">

            <div class="growth-main-image image-placeholder">
                <!-- Insert main image -->
            </div>

            <div class="growth-small-image image-placeholder">
                <!-- Insert smaller image -->
            </div>

        </div>

    </section>


    <!-- MEMBERS SECTION -->
    <section class="members container">

        <div class="section-heading">

            <h2>Feel God Closer To<br>Your Members</h2>

            <p>
                Meet our dedicated members who inspire
                and guide our church community.
            </p>

        </div>

        <div class="member-grid">

            <article class="member-card">
                <div class="member-image image-placeholder">
                    <!-- Pastor image -->
                </div>
                <h3>Yonda Sanders</h3>
                <small>Senior Pastor</small>
            </article>

            <article class="member-card">
                <div class="member-image image-placeholder">
                    <!-- Pastor image -->
                </div>
                <h3>Ronnie Ferrell</h3>
                <small>Church Minister</small>
            </article>

            <article class="member-card">
                <div class="member-image image-placeholder">
                    <!-- Pastor image -->
                </div>
                <h3>Lari Vega</h3>
                <small>Community Leader</small>
            </article>

            <article class="member-card">
                <div class="member-image image-placeholder">
                    <!-- Pastor image -->
                </div>
                <h3>Annie Trevino</h3>
                <small>Church Minister</small>
            </article>

        </div>

        <a href="#" class="button dark-button centered">
            ALL TEAM MEMBERS
        </a>

        <div class="member-decoration image-placeholder">
            <!-- Optional decorative image -->
        </div>

    </section>


    <!-- EVENTS SECTION -->
    <section class="events container">

        <div class="section-heading">

            <h2>See Our All<br>Events</h2>

            <p>
                Stay updated with our upcoming events
                and community gatherings.
            </p>

        </div>

        <div class="event-grid">

            <article class="event-card">

                <div class="event-image image-placeholder">
                    <!-- Event image -->
                </div>

                <div class="event-content">
                    <small>◷ UPCOMING EVENT</small>
                    <h3>Mindfulness Meditation</h3>
                    <p>Discover peace and inner happiness.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>

            </article>

            <article class="event-card">

                <div class="event-image image-placeholder">
                    <!-- Event image -->
                </div>

                <div class="event-content">
                    <small>◷ UPCOMING EVENT</small>
                    <h3>The Positive Aura Seminar</h3>
                    <p>Find inspiration and positivity.</p>
                    <a href="#" class="button dark-button">JOIN NOW</a>
                </div>

            </article>

        </div>

        <div class="slider-dots">
            <span class="active-dot"></span>
            <span></span>
            <span></span>
        </div>

    </section>


    <!-- ARTICLES SECTION -->
    <section class="articles container">

        <div class="section-heading">

            <h2>Our Latest<br>Articles</h2>

            <p>
                Explore our latest stories, insights
                and inspirational articles.
            </p>

        </div>

        <div class="featured-articles">

            <div class="featured-image image-placeholder">

                <div class="featured-text">
                    <small>FEATURED</small>
                    <h3>Growing Together<br>In God's Word</h3>
                    <p>Discover the power of faith.</p>
                </div>

            </div>

            <div class="subscribe-card">

                <h3>Subscribe To Church</h3>

                <p>
                    Stay connected with our community
                    and receive inspiring updates.
                </p>

                <a href="#" class="button dark-button">SUBSCRIBE</a>

            </div>

        </div>


        <div class="article-grid">

            <article class="article-card">
                <div class="article-image image-placeholder"></div>
                <h3>Baptism Sunday Of Church</h3>
                <p>Celebrating a journey of faith.</p>
                <small>Church Journal</small>
            </article>

            <article class="article-card">
                <div class="article-image image-placeholder"></div>
                <h3>Baptism Sunday Of Church</h3>
                <p>Celebrating a journey of faith.</p>
                <small>Church Journal</small>
            </article>

            <article class="article-card">
                <div class="article-image image-placeholder"></div>
                <h3>Baptism Sunday Of Church</h3>
                <p>Celebrating a journey of faith.</p>
                <small>Church Journal</small>
            </article>

        </div>

        <div class="pagination">
            <span class="current-page">1</span>
            <span>2</span>
            <span>→</span>
        </div>

    </section>


    <!-- FOOTER -->
    <footer class="footer">

        <div class="container">

            <div class="footer-top">

                <div class="footer-logo">
                    <!-- Insert footer logo image -->
                    <img src="" alt="SHRINE Logo">
                </div>

                <p>
                    A community built on faith, hope
                    and love. Growing together every day.
                </p>

            </div>


            <div class="footer-grid">

                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <a href="#">Home</a>
                    <a href="#">About Us</a>
                    <a href="#">Our Events</a>
                    <a href="#">Contact</a>
                </div>

                <div class="footer-column">
                    <h3>Company</h3>
                    <a href="#">Our Mission</a>
                    <a href="#">Our Team</a>
                    <a href="#">Our Services</a>
                    <a href="#">Blog</a>
                </div>

                <div class="footer-column">
                    <h3>Support</h3>
                    <a href="#">Help Centre</a>
                    <a href="#">FAQs</a>
                    <a href="#">Privacy Policy</a>
                    <a href="#">Terms</a>
                </div>

                <div class="footer-column newsletter">
                    <h3>Subscribe To Our Newsletter</h3>
                    <p>Get updates and inspiration.</p>

                    <input type="email" placeholder="Your email address">

                    <a href="#" class="button pink-button">SUBSCRIBE</a>
                </div>

            </div>


            <div class="footer-bottom">

                <p>Copyright © 2024 SHRINE. All Rights Reserved.</p>

                <div class="social-links">
                    <a href="#">f</a>
                    <a href="#">◎</a>
                    <a href="#">𝕏</a>
                    <a href="#">in</a>
                </div>

            </div>

        </div>

    </footer>

</body>
</html>






$primary: #292624;
$secondary: #77716c;
$cream: #f5f0e9;
$white: #ffffff;
$pink: #fbe6e2;
$accent: #b83c5a;
$dark: #191919;
$placeholder: #c9c1bc;

$heading-font: "Playfair Display", Georgia, serif;
$body-font: "DM Sans", Arial, sans-serif;

$container-width: 1120px;







@use "variables" as *;

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: $body-font;
    color: $primary;
    background: $white;
    line-height: 1.6;
}

a {
    text-decoration: none;
    color: inherit;
}

img {
    display: block;
    max-width: 100%;
}

button {
    font-family: inherit;
}

.container {
    width: min($container-width, calc(100% - 60px));
    margin: 0 auto;
}

h1, h2, h3, h4 {
    font-family: $heading-font;
    font-weight: 600;
    line-height: 1.2;
}

h2 {
    font-size: 27px;
}

p {
    color: $secondary;
    font-size: 11px;
}

.image-placeholder {
    background: $placeholder;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
}

.button {
    display: inline-block;
    padding: 10px 18px;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: .6px;
}

.dark-button {
    background: $dark;
    color: $white;
}

.outline-button {
    border: 1px solid #dedbd5;
    color: $primary;
}

.pink-button {
    background: $accent;
    color: $white;
}

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 30px;

    h2 {
        font-size: 25px;
    }

    p {
        width: 40%;
        font-size: 10px;
    }
}

.centered {
    display: block;
    width: max-content;
    margin: 25px auto;
}







@use "variables" as *;

.header {
    height: 75px;
    background: $cream;
}

.navbar {
    height: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
}

.nav-left,
.nav-right {
    display: flex;
    align-items: center;
    gap: 22px;

    a {
        font-size: 9px;
        text-transform: uppercase;
        letter-spacing: .5px;
    }
}

.nav-logo {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    width: 120px;
    height: 55px;
    display: flex;
    align-items: center;
    justify-content: center;

    img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
}

.mobile-menu {
    display: none;
    background: none;
    border: none;
    font-size: 22px;
    cursor: pointer;
}





@use "variables" as *;

.hero {
    height: 560px;
    background: $cream;
    position: relative;
    overflow: hidden;
}

.hero-container {
    height: 100%;
    position: relative;
    display: flex;
    justify-content: space-between;
}

.hero-left {
    width: 190px;
    padding-top: 35px;
    position: relative;
    z-index: 2;

    .hero-star {
        display: block;
        font-size: 23px;
        margin-bottom: 12px;
    }

    .hero-small-image {
        width: 75px;
        height: 90px;
        border-radius: 30px;
        margin: 0 0 8px 20px;
    }

    h3 {
        font-size: 12px;
        margin-left: 10px;
    }

    p {
        font-size: 9px;
        margin-left: 10px;
    }
}

.hero-flower {
    width: 90px;
    height: 85px;
    margin: 35px 0 5px 15px;
    border-radius: 50%;
}

.hero-bottom-text {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-left: 10px;

    h4 {
        font-size: 12px;
    }
}

.round-arrow {
    width: 30px;
    height: 30px;
    background: $dark;
    color: $white;
    display: grid;
    place-items: center;
    border-radius: 50%;
}


/* CENTRE HERO */

.hero-center {
    width: 52%;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
}

.hero-arch {
    position: absolute;
    width: 330px;
    height: 400px;
    top: 30px;
    left: 50%;
    transform: translateX(-50%);
    background: #e8e6e2;
    border-radius: 170px 170px 0 0;
}

.hero-main-image {
    position: relative;
    z-index: 1;
    width: 280px;
    height: 285px;
    margin-top: 15px;
}

.donate-button {
    position: absolute;
    z-index: 3;
    bottom: 70px;
    left: 50%;
    transform: translateX(-50%);
    height: 68px;
    width: 68px;
    border-radius: 50%;
    background: $dark;
    color: $white;
    display: grid;
    place-items: center;
    font-size: 9px;
}


/* RIGHT HERO */

.hero-right {
    width: 180px;
    padding-top: 60px;
    position: relative;
    z-index: 2;

    .story-text {
        font-size: 9px;
        letter-spacing: 3px;
        display: block;
        text-align: center;
    }

    .hero-right-image {
        width: 90px;
        height: 100px;
        margin: 15px auto;
    }

    h2 {
        font-size: 24px;
        margin: 15px 0;
    }

    p {
        font-size: 9px;
    }
}








@use "variables" as *;


/* INTRO */

.intro {
    min-height: 115px;
    display: grid;
    grid-template-columns: 1fr 1.5fr .6fr;
    align-items: center;
    gap: 35px;
    padding: 20px 25px;
    background: $white;

    h2 {
        font-size: 22px;
    }

    p {
        font-size: 9px;
    }
}

.intro-rating {
    h2 {
        font-size: 23px;
    }

    span {
        color: #b89459;
        font-size: 12px;
    }

    small {
        display: block;
        font-size: 8px;
        color: $secondary;
    }
}


/* WELCOME */

.welcome {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 65px;
    align-items: center;
    padding: 45px 0;
}

.welcome-images {
    display: flex;
    gap: 12px;
    justify-content: center;
    align-items: center;
}

.welcome-img-one {
    width: 150px;
    height: 280px;
}

.welcome-img-two {
    width: 150px;
    height: 265px;
}

.welcome-content {
    h2 {
        font-size: 25px;
        margin-bottom: 18px;
    }

    > p {
        margin-bottom: 20px;
    }
}

.welcome-feature {
    display: flex;
    gap: 12px;
    align-items: flex-start;
    padding: 12px 0;

    .feature-icon {
        color: $accent;
        font-size: 18px;
    }

    h3 {
        font-size: 12px;
        margin-bottom: 5px;
    }

    p {
        font-size: 9px;
    }
}


/* BANNER */

.banner {
    min-height: 90px;
    background: $pink;
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 15px 25px;

    h3 {
        font-size: 13px;
    }
}

.banner-profiles {
    display: flex;
    align-items: center;

    .profile-placeholder {
        width: 30px;
        height: 30px;
        border: 2px solid $pink;
        border-radius: 50%;
        margin-left: -7px;
    }
}


/* FAITHFUL HEARTS */

.faithful {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 55px;
    padding: 65px 0;
}

.faithful-content {
    h2 {
        font-size: 25px;
        margin-bottom: 18px;
    }

    p {
        font-size: 9px;
        max-width: 350px;
        margin-bottom: 18px;
    }

    .faithful-quote {
        margin-top: 25px;
    }

    strong {
        font-size: 9px;
    }
}

.faithful-image {
    width: 280px;
    height: 280px;
    border-radius: 50%;
    justify-self: center;
}


/* ABOUT */

.about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 55px;
    padding: 30px 0 65px;
}

.about-left {
    position: relative;

    h2 {
        font-size: 24px;
        margin-bottom: 15px;
    }

    > p {
        max-width: 350px;
        margin-bottom: 15px;
    }

    .about-main-image {
        width: 275px;
        height: 320px;
        margin: 20px 0;
    }

    .about-decoration {
        position: absolute;
        width: 100px;
        height: 125px;
        left: -70px;
        top: -15px;
        z-index: -1;
        opacity: .5;
    }
}

.about-right {
    padding-top: 90px;

    .about-second-image {
        width: 100%;
        height: 250px;
        margin-bottom: 18px;
    }

    p {
        max-width: 320px;
        font-size: 9px;
    }
}


/* MISSION */

.mission {
    padding: 30px 0 70px;
}

.mission-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 25px;

    h2 {
        font-size: 24px;
    }

    p {
        width: 40%;
        font-size: 9px;
    }
}

.mission-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
}

.mission-card {
    padding: 20px 12px;
    text-align: center;

    .mission-icon {
        display: block;
        font-size: 22px;
        color: $accent;
        margin-bottom: 8px;
    }

    h3 {
        font-size: 12px;
        margin-bottom: 6px;
    }

    p {
        font-size: 8px;
        margin-bottom: 12px;
    }

    a {
        font-size: 8px;
        font-weight: 700;
    }

    &.active {
        background: $pink;
        border-radius: 12px;
    }
}


/* GROWTH */

.growth {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 55px;
    padding: 30px 0 75px;
}

.growth-content {
    h2 {
        font-size: 24px;
        margin-bottom: 15px;
    }

    p,
    li {
        font-size: 9px;
    }

    ul {
        padding-left: 15px;
        margin: 20px 0;
        color: $secondary;
    }
}

.growth-images {
    display: flex;
    align-items: flex-end;
    justify-content: center;
    gap: 12px;

    .growth-main-image {
        width: 190px;
        height: 320px;
    }

    .growth-small-image {
        width: 135px;
        height: 165px;
    }
}


/* MEMBERS */

.members {
    padding: 35px 0 65px;
}

.member-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 22px;
    text-align: center;
}

.member-image {
    width: 100%;
    aspect-ratio: 1;
    border-radius: 50%;
    margin-bottom: 12px;
}

.member-card {
    h3 {
        font-size: 12px;
        margin-bottom: 3px;
    }

    small {
        font-size: 8px;
        color: $secondary;
    }
}

.member-decoration {
    width: 180px;
    height: 90px;
    margin: 20px auto 0;
}


/* EVENTS */

.events {
    padding: 35px 0 65px;
}

.event-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}

.event-card {
    display: grid;
    grid-template-columns: 42% 1fr;
    align-items: center;
    background: #faf9f7;
}

.event-image {
    width: 100%;
    height: 175px;
}

.event-content {
    padding: 12px;

    small {
        font-size: 8px;
        color: $secondary;
    }

    h3 {
        font-size: 14px;
        margin: 10px 0;
    }

    p {
        font-size: 9px;
        margin-bottom: 12px;
    }
}

.slider-dots {
    display: flex;
    justify-content: center;
    gap: 9px;
    margin-top: 25px;

    span {
        width: 7px;
        height: 7px;
        background: #dedbd5;
        border-radius: 50%;
    }

    .active-dot {
        background: $accent;
        width: 11px;
        height: 11px;
    }
}


/* ARTICLES */

.articles {
    padding: 35px 0 75px;
}

.featured-articles {
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 20px;
}

.featured-image {
    position: relative;
    height: 235px;
    background: $placeholder;
}

.featured-text {
    position: absolute;
    left: 15px;
    top: 50%;
    transform: translateY(-50%);
    width: 170px;
    background: $white;
    padding: 15px;

    small {
        font-size: 8px;
    }

    h3 {
        font-size: 15px;
        margin: 8px 0;
    }

    p {
        font-size: 8px;
    }
}

.subscribe-card {
    padding: 20px;
    border: 1px solid #eee;

    h3 {
        font-size: 17px;
    }

    p {
        font-size: 9px;
        margin: 12px 0;
    }
}

.article-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
    margin-top: 25px;
}

.article-image {
    width: 100%;
    height: 150px;
}

.article-card {
    h3 {
        font-size: 12px;
        margin: 10px 0 5px;
    }

    p,
    small {
        font-size: 8px;
    }

    small {
        color: $secondary;
    }
}

.pagination {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    gap: 15px;
    margin-top: 30px;
    font-size: 10px;

    .current-page {
        background: $accent;
        color: $white;
        padding: 5px 9px;
    }
}









@use "variables" as *;

.footer {
    background: $dark;
    color: $white;
    padding: 45px 0 20px;
}

.footer-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 35px;

    p {
        color: #999;
        font-size: 9px;
    }
}

.footer-logo {
    width: 110px;
    height: 45px;

    img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }
}

.footer-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 25px;
    padding: 20px 0 35px;
}

.footer-column {
    h3 {
        font-size: 12px;
        margin-bottom: 15px;
    }

    a:not(.button) {
        display: block;
        color: #999;
        font-size: 9px;
        margin: 8px 0;
    }

    p {
        color: #999;
        font-size: 9px;
    }

    input {
        width: 100%;
        padding: 10px;
        margin: 12px 0;
        background: transparent;
        border: 1px solid #444;
        color: $white;
        font-family: $body-font;
        font-size: 9px;
    }
}

.footer-bottom {
    border-top: 1px solid #333;
    padding-top: 18px;
    display: flex;
    justify-content: space-between;
    align-items: center;

    p {
        color: #777;
        font-size: 8px;
    }
}

.social-links {
    display: flex;
    gap: 15px;

    a {
        font-size: 10px;
        color: #999;
    }
}

