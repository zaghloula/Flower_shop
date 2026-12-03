# 🌸 Floward: Flower Shop

An online flower and gift shop built with PHP and MySQL.
Customers browse flowers and gifts, fill a cart and pay.
An admin panel manages flowers and customers.

## 📸 Screenshots

| Home | Flowers |
| --- | --- |
| ![Home page](screenshots/1-home.png) | ![Flower products](screenshots/2-products.png) |

| Gifts | Gift catalogue |
| --- | --- |
| ![Gifts page](screenshots/3-gifts.png) | ![Gift catalogue](screenshots/4-gifts-products.png) |

## ✨ Features

### 🛍️ Shop
- Browse flowers with photo, price and stock
- Gifts page with chocolates and gift items
- Add to cart, remove items, clear the cart
- Buy a single flower or the whole cart
- Stock goes down after a purchase
- Payment confirmation page
- Contact form saved to the database

### 👤 Accounts
- Register and log in
- Passwords are hashed
- Separate admin login

### 🛠️ Admin panel
- Add a flower with image, price, stock and status
- Edit or delete flowers
- View customers and their orders
- Delete customers

### 🔒 Security
- CSRF tokens on login, register and add to cart
- Hashed passwords
- Prepared statements for most queries
- Input sanitising and validation
- Google reCAPTCHA on login and register

## 🧰 Tech stack

- PHP
- MySQL
- HTML, CSS and JavaScript

## 🚀 Run it locally

1. Install [XAMPP](https://www.apachefriends.org/) or any other PHP + MySQL stack.
2. Copy this project into the web root (`htdocs` in XAMPP).
3. Create a database named `flower`.
4. Import `flower.sql` into it.
5. Set your database host, user and password in `config.php` and `connection.php`.
6. Open `http://localhost/<project-folder>/login_form.php`.

### reCAPTCHA

Login and register use Google reCAPTCHA.
Add your own site key and secret key in `login_form.php` and `register_form.php`.
Without them the form shows a reCAPTCHA error.

## 🗂️ Project structure

```
.
├── index.php            # home and flower listing
├── gifts.php            # gifts and chocolates
├── cart.php             # shopping cart
├── payment.php          # buy one flower
├── cart_payment.php     # buy the whole cart
├── success.php          # payment confirmation
├── contact.php          # contact form
├── login_form.php       # login
├── register_form.php    # register
├── user_page.php        # user page
├── admin_page.php       # admin home
├── flower.php           # add a flower
├── edit_flower.php      # review, edit and delete flowers
├── edit_flower_view.php # single flower view
├── manage_customers.php # customers and orders
├── config.php           # database connection
├── connection.php       # database connection
├── flower.sql           # database schema and sample data
├── *.css, *.js          # styles and scripts
├── images/              # site and product images
└── screenshots/         # README screenshots
```
