# StudentAuthDRF

A compact Django REST Framework project for student management and JWT-based authentication.

## Diff-style overview

+ Student CRUD endpoints
+ User registration and login with JWT
+ Profile view, update, and delete support
+ MySQL-backed Django API setup
+ Django system checks ready for local verification

- No automated tests currently added
- JWT secret and DB credentials are currently hard-coded in the app

## Tech stack

- Django
- Django REST Framework
- MySQL
- JWT authentication

## Project structure

- `drf_project/` — project settings and root URLs
- `student_app/` — student model, serializer, views, and routes
- `auth_app/` — user registration/login/profile APIs
- `manage.py` — Django entry point

## Quick start

Clone the repository:

```bash
git clone https://github.com/uma2006-maheswari/StudentAuthDRF.git
cd StudentAuthDRF
```

1. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate      # Linux/macOS
   venv\Scripts\activate         # Windows
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Configure MySQL in `drf_project/settings.py`.

4. Apply migrations:

   ```bash
   python manage.py migrate
   ```

5. Run the server:

   ```bash
   python manage.py runserver
   ```

## API routes

### Student endpoints

- `GET /students/view_all/` — list all students
- `GET /students/view/<id>/` — get one student
- `POST /students/operations/` — create student
- `PUT /students/update/<id>/` — update student
- `DELETE /students/delete/<id>/` — delete student

### Auth endpoints

- `POST /auth_app/register/` — register a user
- `POST /auth_app/login/` — login and receive a JWT token
- `GET /auth_app/profile/` — get profile (requires Authorization header)
- `PUT /auth_app/update/` — update profile details
- `DELETE /auth_app/delete/` — delete profile

## Verification

Run the current checks:

```bash
python manage.py check
```

Run tests:

```bash
python manage.py test
```

## Notes

- For production, move the JWT secret to environment variables.
- For deployment, replace hard-coded database settings with secure environment-based configuration.
