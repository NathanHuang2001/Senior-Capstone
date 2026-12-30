# Senior-Capstone

A multi-vendor e-commerce web application built with Django as a senior capstone project at the University of Wisconsin-Milwaukee. The platform includes user accounts, vendor storefronts, product browsing, shopping carts, checkout, PayPal payments, reviews, favorites, order history, and PDF invoices.

## Features

- User registration, login, logout, and account management
- Custom user profiles with email and phone number support
- Vendor storefronts with editable names, descriptions, logos, and banners
- Product creation, editing, deletion, categories, and multiple product images
- Product search and category filtering
- Shopping carts with quantity management
- Product ratings and customer reviews
- Saved/favorite products
- Shipping address collection
- PayPal sandbox checkout and payment status handling
- Completed-order history
- Downloadable PDF invoices
- Django admin interface for platform data

## Technology

- Python
- Django 5
- SQLite
- HTML, CSS, and JavaScript
- Bootstrap
- django-paypal
- django-verify-email
- django-environ
- ReportLab
- Pillow

## Project Structure

```text
BackendWork/
  models.py                 Application models
  views.py                  Page and API views
  forms.py                  Django forms
  unitTests/                Unit test modules
  acceptanceTest/           Acceptance test modules
EcommercePlatform/
  settings.py               Django settings
  urls.py                   Application routes
media/                      Uploaded product and storefront images
static/                     CSS and JavaScript assets
templates/                  Django HTML templates
manage.py                   Django management entry point
```

## Prerequisites

- Python 3.10 or newer
- `pip`
- A virtual environment tool such as `venv`

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/NathanHuang2001/Senior-Capstone.git
   cd Senior-Capstone
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

   On Windows, activate the environment with:

   ```bash
   .venv\Scripts\activate
   ```

3. Install the required packages:

   ```bash
   pip install django==5.0.1 django-environ django-paypal django-verify-email reportlab Pillow
   ```

   If Django reports a missing package, install it and then retry the project setup.

## Environment Configuration

Create a `.env` file in the project root for SMTP and email settings:

```dotenv
EMAIL_HOST=smtp.example.com
EMAIL_HOST_USER=your-email@example.com
EMAIL_HOST_PASSWORD=your-email-password
RECIPIENT_ADDRESS=recipient@example.com
```

The application reads these values through `django-environ` in `EcommercePlatform/settings.py`. Email verification should also be configured through the `django-verify-email` integration.

## Database Setup

Apply migrations before running the application:

```bash
python manage.py migrate
```

Create an optional administrator account:

```bash
python manage.py createsuperuser
```

## Run the Application

Start the Django development server:

```bash
python manage.py runserver
```

Open:

- Storefront: http://127.0.0.1:8000/
- Admin: http://127.0.0.1:8000/admin/

## PayPal Configuration

The checkout flow uses PayPal in test mode by default. The sandbox receiver is configured in `EcommercePlatform/settings.py`:

```python
PAYPAL_TEST = True
```

Replace `PAYPAL_RECEIVER_EMAIL` with a sandbox business account before testing payments. Production use requires a real PayPal receiver, a public HTTPS callback URL, and review of the payment-confirmation logic.

## Testing

Run the Django unit test suite:

```bash
python manage.py test BackendWork.unitTests
```

The repository also contains acceptance-test modules under `BackendWork/acceptanceTest/`.

## Development Notes

- SQLite is used by default and stores data in `db.sqlite3`.
- Uploaded media is stored under `media/`.
- Static assets are served from `static/` during development.
- Debug mode and the development secret key are enabled in the repository; both should be replaced before deployment.
- `ALLOWED_HOSTS` is currently empty and should be configured for a non-local deployment.
