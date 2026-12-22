# 🛍️ Simple Store (Django E-Commerce Storefront)

[🇬🇧 English Version](#english) | [🇦🇲 Հայերեն Տարբերակ](#armenian)

---

<span id="english"></span>

## 🇬🇧 English

> A clean, lightweight e-commerce web application built with Python and the Django framework. It demonstrates core Django fundamentals including product models, category filtering, detail pages, static/media file handling, and Django Admin integration.

### 📌 About the Project

**Simple Store** is a foundational Django storefront project focused on clean MVC/MVT architecture and straightforward catalog browsing. Visitors can explore products, filter items by category, view product details, and navigate seamlessly through a responsive UI.

### ✨ Key Features

* **Product & Category Catalog:** Structured Django models for organizing store items across categories with dynamic routing.
* **Category Filtering:** Users can browse all products or filter items by specific categories.
* **Product Detail Pages:** Dedicated view for each item displaying title, description, price, and image.
* **Django Admin Panel:** Built-in administrative interface for creating, updating, and managing products and categories.
* **Responsive Storefront UI:** Styled with HTML5, CSS3, and reusable Django Template Language (`base.html`).

### 🛠 Tech Stack

* **Backend:** Python 3.x, Django
* **Database:** SQLite3 (Django ORM)
* **Frontend:** HTML5, CSS3, Django Templates (DTL)

### 📂 Project Structure

```text
simple-store/
│
├── store/                  # Core store application (Models, Views, URLs)
│   ├── models.py           # Product and Category schemas
│   ├── views.py            # Storefront, category, and detail views
│   ├── urls.py             # Application route definitions
│   ├── admin.py            # Admin panel configuration
│   └── templates/          # App-specific HTML templates
│
├── simple_store/           # Project settings and root URL configuration
├── templates/              # Base layout templates
├── static/                 # Static assets (CSS styles)
├── manage.py               # Django management script
└── .gitignore              # Git ignored files
```

### 🚀 Installation & Setup

1. **Clone the repository:**

```bash
git clone https://github.com/MarkosyanShooshan/simple-store.git
cd simple-store
```

2. **Create and activate a virtual environment:**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies:**

```bash
pip install django pillow
```

4. **Apply database migrations:**

```bash
python manage.py migrate
```

5. **Create a superuser (for Admin access):**

```bash
python manage.py createsuperuser
```

6. **Run the development server:**

```bash
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

---

<span id="armenian"></span>

## 🇦🇲 Հայերեն

> Պարզ և կոկիկ առցանց խանութի վեբ-հավելված՝ ստեղծված Python-ով և Django ֆրեյմվորքով։ Նախագիծը ներկայացնում է Django-ի հիմնական հնարավորությունները՝ մոդելներ, կատեգորիաներով ֆիլտրում, դետալային էջեր և ադմինիստրատիվ կառավարում։

### 📌 Նախագծի մասին

**Simple Store** նախագիծը կառուցված է մաքուր MVT ճարտարապետությամբ։ Այցելուները կարող են դիտել ապրանքների տեսականին, ֆիլտրել ըստ կատեգորիաների և ուսումնասիրել յուրաքանչյուր ապրանքի դետալային էջը։

### ✨ Հիմնական հնարավորությունները

* **Ապրանքների և կատեգորիաների կատալոգ** — Կազմակերպված տվյալների մոդելներ Django ORM-ով։
* **Ֆիլտրում ըստ կատեգորիաների** — Ապրանքների խմբավորում և արագ որոնում ըստ բաժինների։
* **Դետալային էջեր** — Յուրաքանչյուր ապրանքի անունը, նկարագրությունը, գինը և նկարը։
* **Django Admin վահանակ** — Ապրանքների և կատեգորիաների հարմար կառավարում ադմինիստրատորի կողմից։

### 🚀 Տեղադրում և գործարկում

1. **Կլոնավորեք պահոցը (repository).**

```bash
git clone https://github.com/MarkosyanShooshan/simple-store.git
cd simple-store
```

2. **Ստեղծեք և ակտիվացրեք վիրտուալ միջավայրը.**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Տեղադրեք անհրաժեշտ գրադարանները.**

```bash
pip install django pillow
```

4. **Կիրառեք բազայի միգրացիաները և գործարկեք սերվերը.**

```bash
python manage.py migrate
python manage.py runserver
```

Բացեք բրաուզերում՝ [http://127.0.0.1:8000/](http://127.0.0.1:8000/)։

---

* **Shooshan Markosyan** — [GitHub Profile](https://github.com/MarkosyanShooshan)