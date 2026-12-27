# CodeAlpha E-commerce Store

A simple e-commerce web app built with Django as part of my CodeAlpha Full Stack Development internship (Task 1).

## Features

- Product listing page
- Product detail page
- Admin panel to add and manage products
- Database models for products, orders and order items
- User Registration, login and logout
- Shopping cart (add and remove items)
- Checkout and Order saving

## Tech Stack

- Python, Django
- SQLite
- HTML, CSS

## How to run locally

1. Clone the repo
   git clone https://github.com/dee-codes-dev/CodeAlpha_EcommerceStore.git
2. Create and activate a virtual environment
   python -m venv venv
   venv\Scripts\activate
3. Install dependencies
   pip install django pillow
4. Run migrations
   python manage.py migrate
5. Create an admin user
   python manage.py createsuperuser
6. Start the server
   python manage.py runserver
7. Open http://127.0.0.1:8000/

## Author

Deepika (dee-codes-dev)
