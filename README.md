# 🔐 Django REST API with JWT Authentication

A clean, production-ready Django REST API demonstrating **JWT-based authentication** using `djangorestframework-simplejwt`. Perfect for learning token-based auth patterns or as a starting point for your next API project.

---

## ✨ Features

- 🎫 **JWT Token Authentication** - Secure access/refresh token flow
- 🔓 **Public & Protected Routes** - Examples of both auth patterns
- 🚀 **Ready to Deploy** - Minimal, well-structured codebase
- 📚 **Fully Documented** - Clear examples with Postman screenshots

---

## 🛠️ Tech Stack

- **Django 5.x** - High-level Python web framework
- **Django REST Framework** - Powerful toolkit for building Web APIs
- **Simple JWT** - JSON Web Token authentication plugin

---

## 📦 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/django-jwt-auth.git
cd django-jwt-auth
```

### 2️⃣ Create Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install django djangorestframework djangorestframework-simplejwt
```

### 4️⃣ Apply Migrations

```bash
python manage.py migrate
```

### 5️⃣ Create a Superuser (for testing)

```bash
python manage.py createsuperuser
```

Follow the prompts to set username and password.

### 6️⃣ Run the Development Server

```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`

---

## 🧪 API Endpoints

### 🔑 Obtain JWT Tokens

**Endpoint:** `POST /api/token/`

Get access and refresh tokens by providing valid credentials.

**Request Body:**
```json
{
  "username": "your_username",
  "password": "your_password"
}
```

**Response:**
```json
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Screenshot:**

![Obtain Token](screenshots/token_request.gif)

---

### 🔄 Refresh Access Token

**Endpoint:** `POST /api/token/refresh/`

Get a new access token using your refresh token.

**Request Body:**
```json
{
  "refresh": "YOUR_REFRESH_TOKEN"
}
```

**Response:**
```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

**Screenshot:**

![Refresh Token](screenshots/refresh_token.gif)

---

### 🌍 Public Route (No Auth Required)

**Endpoint:** `GET /api/public/`

This endpoint is accessible without authentication.

**Response:**
```json
{
  "message": "Hello from a public endpoint!"
}
```

**Screenshot:**

![Public Route](screenshots/public_route.gif)

---

### 🔒 Protected Route (Auth Required)

**Endpoint:** `GET /api/private/`

This endpoint requires a valid JWT access token.

**Headers:**
```
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Response:**
```json
{
  "message": "Hello admin, you accessed a protected route!"
}
```

**Screenshot:**

![Protected Route](screenshots/private_route.gif)

---

## 💻 API Views Code

Here's the actual implementation of the public and protected endpoints:

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

@api_view(['GET'])
def public(request):
    return Response({"message": "Hello from a public endpoint!"})

@api_view(['GET'])
@permission_classes([IsAuthenticated])
def private(request):
    user = request.user.username
    return Response({"message": f"Hello {user}, you accessed a protected route!"})
```

**Key Points:**
- `@api_view(['GET'])` - Makes the function a REST API endpoint
- `@permission_classes([IsAuthenticated])` - Requires valid JWT token
- `request.user.username` - Accesses the authenticated user's username

---

## 📁 Project Structure

```
django-jwt-auth/
├── screenshots/              # API testing screenshots
│   ├── token_request.gif
│   ├── refresh_token.gif
│   ├── public_route.gif
│   └── private_route.gif
├── jwt_project/             # Main Django project
│   ├── jwt_project/         # Project settings
│   │   ├── __init__.py
│   │   ├── settings.py      # Django settings & JWT config
│   │   ├── urls.py          # URL routing
│   │   ├── asgi.py
│   │   └── wsgi.py
│   ├── api/                 # API app
│   │   ├── __init__.py
│   │   ├── views.py         # API endpoints
│   │   ├── urls.py          # API routing
│   │   └── apps.py
│   ├── manage.py            # Django management script
│   └── db.sqlite3           # SQLite database
├── venv/                    # Virtual environment (not in git)
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 🔧 Key Configuration

### Installed Apps in `settings.py`

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',           # Django REST Framework
    'api',                      # Your API app
]
```

### REST Framework Settings

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ),
}
```

**Note:** This configuration uses Simple JWT's default token lifetime settings:
- **Access Token**: 5 minutes (default)
- **Refresh Token**: 1 day (default)

You can customize these by adding a `SIMPLE_JWT` configuration block if needed.

---

## 🧑‍💻 Testing with Postman

1. **Get Tokens**: Send POST request to `/api/token/` with username and password
2. **Copy Access Token**: Save the `access` token from response
3. **Test Protected Route**: Add `Authorization: Bearer <token>` header
4. **Refresh When Expired**: Use `/api/token/refresh/` with refresh token

---

## 🚀 Deployment Tips

- Set `DEBUG = False` in production
- Use environment variables for `SECRET_KEY`
- Configure proper CORS settings
- Use PostgreSQL instead of SQLite
- Set appropriate `ACCESS_TOKEN_LIFETIME` values

---

## 📚 Learning Resources

- [Django REST Framework Docs](https://www.django-rest-framework.org/)
- [Simple JWT Documentation](https://django-rest-framework-simplejwt.readthedocs.io/)
- [JWT Introduction](https://jwt.io/introduction)

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Ibrahim Ahmed**

A minimal REST API built for learning JWT authentication patterns in Django. Perfect for beginners understanding token-based authentication!

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/django-jwt-auth/issues).

---

## ⭐ Show Your Support

Give a ⭐️ if this project helped you learn JWT authentication in Django!