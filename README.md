# Bookstore

The project was built while following *Django for Professionals* by William S. Vincent.

---

## Initial Set Up

### Install Python

### Install Django

### Create a Virtual Environment

### Install Git

---

## Chapter 4: Bookstore Project

### Figure 4-1 Django welcome page

![Django welcome page](screenshots/figure_4_1.png)

<p>Figure 4-1 Django welcome page</p>

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
```

### Docker

## Deactivate Virtual Environment

## Dockerfile

## docker-compose.yml

### .dockerignore

```text
.venv
.git
.gitignore
```

### .gitignore

```text
.venv
__pycache__/
db.sqlite3
.DS_Store # Mac only
```

### PostgreSQL

### Custom User Model

### Custom User Forms

### Custom User Admin

### Superuser

### Figure 4-2 Django admin homepage

![Django admin homepage](screenshots/figure_4_2.png)

<p>Figure 4-2 Django admin homepage</p>

### Figure 4-3 Django admin users page

![Django admin users page](screenshots/figure_4_3.png)

<p>Figure 4-3 Django admin users page</p>

### Tests

### Unit Tests

### Git

---

## Chapter 5: Pages App

### Templates

### URLs and Views

### Figure 5-1 Django welcome page

![Django welcome page](screenshots/figure_5_1.png)

<p>Figure 5-1 Django welcome page</p>

### Figure 5-2 Refresh the homepage now and it will work

![Refresh the homepage now and it will work](screenshots/figure_5_2.png)

<p>Figure 5-2 Refresh the homepage now and it will work</p>

### Tests

### Testing Templates

### Testing HTML

### setUp()

### Resolve

### Git

---

## Chapter 6: User Registration

### Auth App

### Auth URLs and Views

### Homepage

### Figure 6-1 Homepage with greeting

![Homepage with greeting](screenshots/figure_6_1.png)

<p>Figure 6-1 Homepage with greeting</p>

### Figure 6-2 Admin logout link

![Admin logout link](screenshots/figure_6_2.png)

<p>Figure 6-2 Admin logout link</p>

### Django Source Code

### Log In

### Figure 6-3 TemplateDoesNotExist error

![TemplateDoesNotExist error](screenshots/figure_6_3.png)

<p>Figure 6-3 TemplateDoesNotExist error</p>

### Figure 6-4 Log in page

![Log in page](screenshots/figure_6_4.png)

<p>Figure 6-4 Log in page</p>

### Redirects

### Figure 6-5 Page not found error

![Page not found error](screenshots/figure_6_5.png)

<p>Figure 6-5 Page not found error</p>

### Figure 6-6 Homepage logged out

![Homepage logged out](screenshots/figure_6_6.png)

<p>Figure 6-6 Homepage logged out</p>

### Log Out

### Figure 6-7 Homepage with logout link

![Homepage with logout link](screenshots/figure_6_7.png)

<p>Figure 6-7 Homepage with logout link</p>

### Figure 6-8 Homepage with login link

![Homepage with login link](screenshots/figure_6_8.png)

<p>Figure 6-8 Homepage with login link</p>

### Sign Up

### Figure 6-9 Homepage with Signup

![Homepage with Signup](screenshots/figure_6_9.png)

<p>Figure 6-9 Homepage with Signup</p>

### Figure 6-10 Signup page

![Signup page](screenshots/figure_6_10.png)

<p>Figure 6-10 Signup page</p>

### Figure 6-11 Homepage with testuser greeting

![Homepage with testuser greeting](screenshots/figure_6_11.png)

<p>Figure 6-11 Homepage with testuser greeting</p>

### Tests

### Git

---

## Chapter 7: Static Assets

### Local Development

### STATICFILES_DIRS

### CSS

### Figure 7-1 Homepage with red text

![Homepage with red text](screenshots/figure_7_1.png)

<p>Figure 7-1 Homepage with red text</p>

### Images

### Figure 7-2 Homepage with Book Cover

![Homepage with Book Cover](screenshots/figure_7_2.png)

<p>Figure 7-2 Homepage with Book Cover</p>

### JavaScript

### Figure 7-3 Homepage JavaScript console view

![Homepage JavaScript console view](screenshots/figure_7_3.png)

<p>Figure 7-3 Homepage JavaScript console view</p>

### Production

### Bootstrap

### Figure 7-4 Homepage with Bootstrap

![Homepage with Bootstrap](screenshots/figure_7_4.png)

<p>Figure 7-4 Homepage with Bootstrap</p>

### Figure 7-5 Homepage with Bootstrap Logged Out

![Homepage with Bootstrap Logged Out](screenshots/figure_7_5.png)

<p>Figure 7-5 Homepage with Bootstrap Logged Out</p>

### About Page

### Figure 7-6 About Page

![About Page](screenshots/figure_7_6.png)

<p>Figure 7-6 About Page</p>

### Figure 7-7 About Navbar Link

![About Navbar Link](screenshots/figure_7_7.png)

<p>Figure 7-7 About Navbar Link</p>

### About Page Tests

### Django Crispy Forms

### Figure 7-8 Sign Up Page with Crispy Forms

![Sign Up Page with Crispy Forms](screenshots/figure_7_8.png)

<p>Figure 7-8 Sign Up Page with Crispy Forms</p>

### Figure 7-9 Log In Page with Crispy Forms

![Log In Page with Crispy Forms](screenshots/figure_7_9.png)

<p>Figure 7-9 Log In Page with Crispy Forms</p>

### Git

---

## Chapter 8: Advanced User Registration

### django-allauth

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
django-crispy-forms==1.14.0
crispy-bootstrap5==0.6
django-allauth==0.50.0
```

### AUTHENTICATION_BACKENDS

### EMAIL_BACKEND

### ACCOUNT_LOGOUT_REDIRECT

### URLs

### Templates

### Log In

### Figure 8-1 Log In Page

![Log In Page](screenshots/figure_8_1.png)

<p>Figure 8-1 Log In Page</p>

### Figure 8-2 Log In Page No Box

![Log In Page No Box](screenshots/figure_8_2.png)

<p>Figure 8-2 Log In Page No Box</p>

### Figure 8-3 Log Out Page

![Log Out Page](screenshots/figure_8_3.png)

<p>Figure 8-3 Log Out Page</p>

### Log Out

### Figure 8-4 Custom Log Out Page

![Custom Log Out Page](screenshots/figure_8_4.png)

<p>Figure 8-4 Custom Log Out Page</p>

### Figure 8-5 Sign Up Page

![Sign Up Page](screenshots/figure_8_5.png)

<p>Figure 8-5 Sign Up Page</p>

### Figure 8-6 Sign Up with Single Password

![Sign Up with Single Password](screenshots/figure_8_6.png)

<p>Figure 8-6 Sign Up with Single Password</p>

### Admin

### Figure 8-7 Admin Homepage

![Admin Homepage](screenshots/figure_8_7.png)

<p>Figure 8-7 Admin Homepage</p>

### Figure 8-8 Admin Users

![Admin Users](screenshots/figure_8_8.png)

<p>Figure 8-8 Admin Users</p>

### Figure 8-9 Admin Sites

![Admin Sites](screenshots/figure_8_9.png)

<p>Figure 8-9 Admin Sites</p>

### Email Only Login

### Figure 8-10 Admin Users

![Admin Users](screenshots/figure_8_10.png)

<p>Figure 8-10 Admin Users</p>

### Figure 8-11 Sign Up Form

![Sign Up Form](screenshots/figure_8_11.png)

<p>Figure 8-11 Sign Up Form</p>

### Figure 8-12 Admin Users

![Admin Users](screenshots/figure_8_12.png)

<p>Figure 8-12 Admin Users</p>

### Tests

### Social

### Git

---

## Chapter 9: Environment Variables

### Environs

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
django-crispy-forms==1.14.0
crispy-bootstrap5==0.6
django-allauth==0.50.0
environs[django]==9.5.0
```

### SECRET_KEY

### DEBUG and ALLOWED_HOSTS

### Figure 9-1 Debug Page

![Debug Page](screenshots/figure_9_1.png)

<p>Figure 9-1 Debug Page</p>

### Figure 9-2 Debug Page Not Found

![Debug Page Not Found](screenshots/figure_9_2.png)

<p>Figure 9-2 Debug Page Not Found</p>

### DATABASES

### Git

---

## Chapter 10: Email

### Custom Confirmation Emails

### Figure 10-1 testuser3 Sign Up

![testuser3 Sign Up](screenshots/figure_10_1.png)

<p>Figure 10-1 testuser3 Sign Up</p>

### Figure 10-2 Admin Sites

![Admin Sites](screenshots/figure_10_2.png)

<p>Figure 10-2 Admin Sites</p>

### Figure 10-3 Admin Sites - DjangoBookstore.com

![Admin Sites - DjangoBookstore.com](screenshots/figure_10_3.png)

<p>Figure 10-3 Admin Sites - DjangoBookstore.com</p>

### Figure 10-4 Sign Up testuser4

![Sign Up testuser4](screenshots/figure_10_4.png)

<p>Figure 10-4 Sign Up testuser4</p>

### Email Confirmation Page

### Figure 10-5 Confirm Email Page

![Confirm Email Page](screenshots/figure_10_5.png)

<p>Figure 10-5 Confirm Email Page</p>

### Figure 10-6 Confirm Email Page Updated

![Confirm Email Page Updated](screenshots/figure_10_6.png)

<p>Figure 10-6 Confirm Email Page Updated</p>

### Password Reset and Password Change

### Email Service

### Git

---

## Chapter 11: Books App

### Models

### Admin

### Figure 11-1 Admin Homepage

![Admin Homepage](screenshots/figure_11_1.png)

<p>Figure 11-1 Admin Homepage</p>

### Figure 11-2 Admin - Django for Professionals book

![Admin - Django for Professionals book](screenshots/figure_11_2.png)

<p>Figure 11-2 Admin - Django for Professionals book</p>

### Figure 11-3 Admin - Admin Books Page

![Admin - Admin Books Page](screenshots/figure_11_3.png)

<p>Figure 11-3 Admin - Admin Books Page</p>

### Figure 11-4 Admin - Admin Books List Page

![Admin - Admin Books List Page](screenshots/figure_11_4.png)

<p>Figure 11-4 Admin - Admin Books List Page</p>

### URLs

### Views

### Templates

### Figure 11-5 Books Page

![Books Page](screenshots/figure_11_5.png)

<p>Figure 11-5 Books Page</p>

### object_list

### Figure 11-6 Three Books

![Three Books](screenshots/figure_11_6.png)

<p>Figure 11-6 Three Books</p>

### Individual Book Page

### Figure 11-7 Book Detail Page

![Book Detail Page](screenshots/figure_11_7.png)

<p>Figure 11-7 Book Detail Page</p>

### Adding URLs

### Figure 11-8 Book Navbar Link

![Book Navbar Link](screenshots/figure_11_8.png)

<p>Figure 11-8 Book Navbar Link</p>

### get_absolute_url

### Primary Keys vs. IDs

### Slugs vs. UUIDs

### Figure 11-9 Django for Professionals book UUID

![Django for Professionals book UUID](screenshots/figure_11_9.png)

<p>Figure 11-9 Django for Professionals book UUID</p>

### Tests

### Git

---

## Chapter 12: Reviews App

### Foreign Keys

### Reviews model

### Admin

### Figure 12-1 Django for Professionals Admin Reviews

![Django for Professionals Admin Reviews](screenshots/figure_12_1.png)

<p>Figure 12-1 Django for Professionals Admin Reviews</p>

### Figure 12-2 Admin testuser

![Admin testuser](screenshots/figure_12_2.png)

<p>Figure 12-2 Admin testuser</p>

### Figure 12-3 Admin testuser

![Admin testuser](screenshots/figure_12_3.png)

<p>Figure 12-3 Admin testuser</p>

### Figure 12-4 Add Two Reviews

![Add Two Reviews](screenshots/figure_12_4.png)

<p>Figure 12-4 Add Two Reviews</p>

### Templates

### Figure 12-5 Reviews on Detail Page

![Reviews on Detail Page](screenshots/figure_12_5.png)

<p>Figure 12-5 Reviews on Detail Page</p>

### Tests

### Git

---

## Chapter 13: File/Image Uploads

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
django-crispy-forms==1.14.0
crispy-bootstrap5==0.6
django-allauth==0.50.0
environs[django]==9.5.0
pillow==9.0.1
```

### Media Files

### Models

### Admin

### Figure 13-1 Admin add cover

![Admin add cover](screenshots/figure_13_1.png)

<p>Figure 13-1 Admin add cover</p>

### Figure 13-2 Admin with cover

![Admin with cover](screenshots/figure_13_2.png)

<p>Figure 13-2 Admin with cover</p>

### Template

### Figure 13-3 Cover image

![Cover image](screenshots/figure_13_3.png)

<p>Figure 13-3 Cover image</p>

### Figure 13-4 Cover image error

![Cover image error](screenshots/figure_13_4.png)

<p>Figure 13-4 Cover image error</p>

### Figure 13-5 DFA No Error

![DFA No Error](screenshots/figure_13_5.png)

<p>Figure 13-5 DFA No Error</p>

### django-storages

### Next Steps

### Git

---

## Chapter 14: Permissions

### Logged-In Users Only

### Permissions

### Custom Permissions

### User Permissions

### Figure 14-1 Special User

![Special User](screenshots/figure_14_1.png)

<p>Figure 14-1 Special User</p>

### Figure 14-2 Can read all books

![Can read all books](screenshots/figure_14_2.png)

<p>Figure 14-2 Can read all books</p>

### Figure 14-3 Add Permissions

![Add Permissions](screenshots/figure_14_3.png)

<p>Figure 14-3 Add Permissions</p>

### PermissionRequiredMixin

### Figure 14-4 403 Error Page

![403 Error Page](screenshots/figure_14_4.png)

<p>Figure 14-4 403 Error Page</p>

### Groups & UserPassesTestMixin

### Tests

### Git

---

## Chapter 15: Search

### Search Results Page

### Figure 15-1 Search page

![Search page](screenshots/figure_15_1.png)

<p>Figure 15-1 Search page</p>

### Basic Filtering

### Figure 15-2 Search page for "beginners"

![Search page for beginners](screenshots/figure_15_2.png)

<p>Figure 15-2 Search page for "beginners"</p>

### Q Objects

### Figure 15-3 Search with Q objects

![Search with Q objects](screenshots/figure_15_3.png)

<p>Figure 15-3 Search with Q objects</p>

### Forms

### Search Form

### Figure 15-4 Homepage with search box

![Homepage with search box](screenshots/figure_15_4.png)

<p>Figure 15-4 Homepage with search box</p>

### Figure 15-5 URL with query string

![URL with query string](screenshots/figure_15_5.png)

<p>Figure 15-5 URL with query string</p>

### Git

---

## Chapter 16: Performance

### django-debug-toolbar

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
django-crispy-forms==1.14.0
crispy-bootstrap5==0.6
django-allauth==0.50.0
environs[django]==9.5.0
pillow==9.0.1
django-debug-toolbar==3.4.0
```

### Figure 16-1 Debug Toolbar

![Debug Toolbar](screenshots/figure_16_1.png)

<p>Figure 16-1 Debug Toolbar</p>

### Analyzing Pages

### Figure 16-2 Debug Toolbar SQL Queries

![Debug Toolbar SQL Queries](screenshots/figure_16_2.png)

<p>Figure 16-2 Debug Toolbar SQL Queries</p>

### Figure 16-3 Admin Ten Reviews

![Admin Ten Reviews](screenshots/figure_16_3.png)

<p>Figure 16-3 Admin Ten Reviews</p>

### Figure 16-4 Books Page Ten Reviews

![Books Page Ten Reviews](screenshots/figure_16_4.png)

<p>Figure 16-4 Books Page Ten Reviews</p>

### Figure 16-5 11 Similar Queries

![11 Similar Queries](screenshots/figure_16_5.png)

<p>Figure 16-5 11 Similar Queries</p>

### select_related and prefetch_related

### Figure 16-6 Five Queries

![Five Queries](screenshots/figure_16_6.png)

<p>Figure 16-6 Five Queries</p>

### Indexes

### Caching

### Front-end Assets

### Next Steps

### Git

---

## Chapter 17: Security

### Social Engineering

### Django updates

### Deployment Checklist

### docker-compose-prod.yml

```text
.gitignore
.venv
__pycache__/
db.sqlite3
.DS_Store # Mac only
docker-compose-prod.yml
```

### DEBUG

### Figure 17-1 Debug Page Not Found

![Debug Page Not Found](screenshots/figure_17_1.png)

<p>Figure 17-1 Debug Page Not Found</p>

### Defaults

### SECRET_KEY

### Web Security

### SQL injection

### XSS (Cross Site Scripting)

### Cross-Site Request Forgery (CSRF)

### Clickjacking Protection

### HTTPS/SSL

### SSL Error

### Figure 17-2 SSL Error

![SSL Error](screenshots/figure_17_2.png)

<p>Figure 17-2 SSL Error</p>

### HTTP Strict Transport Security (HSTS)

### Secure Cookies

### Admin Hardening

### Git

---

## Chapter 18: Deployment

### PaaS vs IaaS

### WhiteNoise

### requirements.txt

```text
asgiref==3.5.2
Django==4.0.4
psycopg2-binary==2.9.3
sqlparse==0.4.2
django-crispy-forms==1.14.0
crispy-bootstrap5==0.6
django-allauth==0.50.0
environs[django]==9.5.0
pillow==9.0.1
django-debug-toolbar==3.4.0
whitenoise==6.1.0
```

### Media Files

### Gunicorn

### Heroku

### Deploying with Docker

### Heroku Deployment

### Figure 18-1 Heroku Overview Page

![Heroku Overview Page](screenshots/figure_18_1.png)

<p>Figure 18-1 Heroku Overview Page</p>

### Figure 18-2 Heroku Config Vars

![Heroku Config Vars](screenshots/figure_18_2.png)

<p>Figure 18-2 Heroku Config Vars</p>

### Figure 18-3 Heroku Stack

![Heroku Stack](screenshots/figure_18_3.png)

<p>Figure 18-3 Heroku Stack</p>

### ALLOWED_HOSTS

### Doing It Live!

### Figure 18-4 Heroku Activity

![Heroku Activity](screenshots/figure_18_4.png)

<p>Figure 18-4 Heroku Activity</p>

### Figure 18-5 Heroku Redirects

![Heroku Redirects](screenshots/figure_18_5.png)

<p>Figure 18-5 Heroku Redirects</p>

### SECURE_PROXY_SSL_HEADER

### Figure 18-6 Heroku Live Site

![Heroku Live Site](screenshots/figure_18_6.png)

<p>Figure 18-6 Heroku Live Site</p>

### Production Database

### Heroku Logs

---

## Download Code link

https://github.com/jeanmarc-webdev/Bookstore