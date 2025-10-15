BACKEND , FRONTEND, MEDIA UPLOAD, CI / CD (GITHUB)

# 🏗️ BACKEND (Django REST API on Elastic Beanstalk)
**Step 1: Prepare your Django project for production**
* Ensure DEBUG=False in settings.py.
* Add the Elastic Beanstalk URL to ALLOWED_HOSTS (e.g. [".elasticbeanstalk.com"]).
**Make sure SECRET_KEY and all sensitive info will come from environment variables (not hard-coded).**
* Create a requirements.txt including:
  * gunicorn
  * django-cors-headers
  * django-storages
  * psycopg2-binary (for PostgreSQL)

**Step 2: Initialize Elastic Beanstalk**
1. Install EB CLI
2. In your Django project root, run
3. Create an environment :
  * Choose “Load balanced” environment.
  * Elastic Beanstalk automatically provisions EC2, ELB, Security Groups, etc

**Step 3: Configure Environment Variables**
In the AWS Console → Elastic Beanstalk → Your Environment → Configuration → Software → Environment properties

Set the following (as examples):

<img width="609" height="508" alt="image" src="https://github.com/user-attachments/assets/41aad6e3-3238-4671-9dba-6ac9ed4cdb30" />

**Step 4: Database Setup**
From EB Console → Configuration → Database, enable a database.
* EB automatically injects RDS environment variables (RDS_*).
* Run python manage.py migrate using eb ssh to apply migrations after deployment.

**Step 5: Configure CORS**
* Install django-cors-headers.
* Add to middleware (so your frontend hosted on S3/CloudFront can call the API).
* Example allowed origins:
`https://your-cloudfront-id.cloudfront.net`

**Step 6: Deploy to Elastic Beanstalk**
1. Commit all code to Git.
2. Run: `eb deploy`
3. Once deployed, open: `eb open`
4. This opens your live API at something like: `http://myapp-env.elasticbeanstalk.com/`

**Step 7: HTTPS Setup**
* Elastic Beanstalk creates a Load Balancer (ELB).
* In the AWS Console → EC2 → Load Balancers → Listeners, add HTTPS (443) and attach a certificate from AWS Certificate Manager (if desired).
* In Django settings, enable:
`SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_SSL_REDIRECT = True
`

# 😎 FRONTEND (React + S3 + CloudFront)
**Step 1: Build the React App**
* Set environment variable for API endpoint:
`REACT_APP_API_BASE_URL=https://myapp-env.elasticbeanstalk.com/api/`
* Then npm run build to verify this url 

**Step 2: Create an S3 Bucket for Frontend**
* Bucket name: myapp-frontend
* Enable Static website hosting.
* Upload everything from the React build/ folder to this bucket.

**Step 3: Make Bucket Public (or via CloudFront)**
* Add a bucket policy to allow GetObject for everyone or just CloudFront.
* Example policy (for public S3 hosting):
 `{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::team3-marketplace-frontend/*"
    }
  ]
}
`
**Step 4: Configure CloudFront**
* Create a CloudFront distribution with:
  * Origin domain: your S3 bucket
  * Viewer protocol policy: Redirect HTTP → HTTPS 
  * Default root object: index.html
* CloudFront gives you a domain like dxxxxx.cloudfront.net for your app.

# ☁️ MEDIA UPLOADS (Django + S3)
**Step 1: Create an S3 Bucket**
* Go to AWS S3 Console → Create bucket
  * Bucket name: nyu-marketplace
  * Region: same as EB
  * Uncheck Block all public access (if you want images viewable via public URLs).
**Step 2: Configure Permissions**
* Go to the Permissions tab → Bucket Policy, add a policy allowing GetObject access for public reads.
* Example : 
`{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::nyu-marketplace-media/*"
  }]
}
`
**Step 3: Configure CORS on S3**
* Under Permissions → CORS Configuration, add:
`<CORSConfiguration>
  <CORSRule>
    <AllowedOrigin>https://your-cloudfront-id.cloudfront.net</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <AllowedMethod>POST</AllowedMethod>
    <AllowedHeader>*</AllowedHeader>
  </CORSRule>
</CORSConfiguration>
`
* This allows your frontend to upload/fetch images.

**Step 4: IAM Permissions for Elastic Beanstalk**
* Go to IAM → Roles → [Your EB EC2 Role] → Add permissions → Attach policy
* Attach :
  * AmazonS3FullAccess (or a restricted custom policy for your media bucket)
* This allows Django to upload files to S3 automatically.

# ⚙️ CI/CD PIPELINES (GitHub Actions)
**Step 1: For Backend**
Create a GitHub Action workflow .github/workflows/deploy_backend.yml to:
* Run tests
* Package code
* Deploy using: `eb deploy`
* Store AWS credentials in GitHub Secrets (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, etc.)

**Step 2: For Frontend**
Create .github/workflows/deploy_frontend.yml:
* Install dependencies
* Build React app
* Upload to S3: `aws s3 sync build/ s3://myapp-frontend/ --delete`
* Use GitHub Secrets for AWS credentials and CloudFront distribution ID.

---

# DEPLOYMENT GUIDE
## BACKEND (Django + Frontend Build) ON AWS ELASTIC BEANSTALK

This project uses a **monolithic deployment approach** where the Django backend serves both the REST API and the React frontend static files.

---

## 📖 DEPLOYMENT WORKFLOW OVERVIEW

### Initial Backend Deployment (Without Frontend)

The initial backend deployment was done following the tutorial from **[TestDriven.io - Deploying a Django App to AWS Elastic Beanstalk](https://testdriven.io/blog/django-elastic-beanstalk/)**.

**Steps Completed:**
1. Created Django application with REST API endpoints
2. Configured `requirements.txt`, `Procfile`, and `.ebextensions/django.config`
3. Set `ALLOWED_HOSTS = ['*']` in `core/settings.py` for initial deployment
4. Deployed backend-only application to Elastic Beanstalk
5. Obtained the Elastic Beanstalk URL: `http://your-django-env.us-west-2.elasticbeanstalk.com`
6. Verified API endpoints were accessible

**Result:** Backend API was successfully deployed and accessible at the Elastic Beanstalk URL.

### Frontend Configuration to Use Backend API

After the initial backend deployment, the frontend was configured to use the deployed backend API:

**Frontend API Client Configuration (frontend/src/api/client.js):**
```javascript
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000/api/v1',
  timeout: 8000,
});
```

**Environment Variable Setup:**
- Created `.env.production` in the `frontend/` directory
- Set `VITE_API_BASE_URL` to the deployed backend URL:
  ```
  VITE_API_BASE_URL=http://your-django-env.us-west-2.elasticbeanstalk.com/api/v1
  ```

This allows the frontend to make API calls to the deployed backend during development and after building for production.

---

## 🎨 FRONTEND (React + Vite)

### Step 1: Frontend Configuration Changes

The frontend (`frontend/` directory) is a React application built with Vite. Key configuration changes made for deployment:

**vite.config.js Configuration:**
```javascript
export default defineConfig({
  plugins: [react()],
  base: './',  // ✅ Use relative paths for assets (important for Django serving)
  build: {
    outDir: 'dist',      // Build output directory
    assetsDir: 'assets', // Assets subdirectory within dist
  },
  server: {
    port: 5173,
  },
})
```

**Why `base: './'` is Important:**
- Ensures all asset references in `index.html` use relative paths (e.g., `./assets/main.js`)
- Allows Django to serve the frontend from any URL path without issues
- Without this, assets would try to load from absolute paths like `/assets/main.js`

### Step 2: Generate the Frontend Build

From the `frontend/` directory, run:

```bash
npm install           # Install dependencies
npm run build        # Creates production build
```

This executes `vite build` which:
- Bundles all React components, CSS, and JavaScript
- Minifies and optimizes assets
- Outputs everything to `frontend/dist/` directory

**Build Output Structure:**
```
frontend/dist/
├── index.html          # Main HTML file
├── vite.svg           # Favicon/logo
└── assets/            # All JS, CSS, and static assets
    ├── index-[hash].js
    ├── index-[hash].css
    └── [other hashed assets]
```

### Step 3: Copy Frontend Build to Backend

**Manual Process (Current Approach):**

After building the frontend, the `frontend/dist/` folder is manually copied to `backend/dist/`:

```bash
# From project root
cp -r frontend/dist backend/
```

**Result:**
```
backend/dist/
├── index.html
├── vite.svg
└── assets/
    └── [all frontend assets]
```

**Note:** This is currently a manual step. Consider automating this with a build script or CI/CD pipeline.

---

## 🔗 BACKEND INTEGRATION WITH FRONTEND BUILD

The Django backend is configured to serve the frontend build files as static content.

### Step 1: Django Settings Configuration

**Template Configuration (core/settings.py):**
```python
TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [BASE_DIR / "dist"],  # ✅ Django looks for index.html in backend/dist/
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [...],
        },
    },
]
```

**Static Files Configuration (core/settings.py):**
```python
STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"

# Frontend build files configuration
FRONTEND_BUILD_DIR = BASE_DIR / "dist"
STATICFILES_DIRS = [
    FRONTEND_BUILD_DIR / "assets",  # ✅ Serve frontend assets from backend/dist/assets/
] if (FRONTEND_BUILD_DIR / "assets").exists() else []
```

### Step 2: URL Routing Configuration

**URL Patterns (core/urls.py):**
```python
urlpatterns = [
    path('api/v1/', include('apps.listings.urls')),  # API endpoints (Here it is just a sample for listing but other can add up)
    path("admin/", admin.site.urls),                 # Django admin
]

# ✅ Serve assets from frontend dist folder
urlpatterns += [
    re_path(r'^assets/(?P<path>.*)$', serve, {
        'document_root': settings.FRONTEND_BUILD_DIR / 'assets',
    }),
]

# ✅ Serve static files in development
if settings.DEBUG:
    urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)

# ✅ Serve the frontend for all other routes (must be last)(This is the link to build folder with django)
urlpatterns += [
    re_path(r'^.*$', TemplateView.as_view(template_name='index.html'), name='frontend'),
]
```

**How URL Routing Works:**

1. `/api/v1/*` → Django REST API endpoints
2. `/admin/*` → Django admin panel
3. `/assets/*` → Frontend static assets (JS, CSS, images)
4. `/*` (all other routes) → Serves `index.html` for React Router (SPA routing)

**Example Request Flow:**
```
User visits: http://your-domain.com/
└─> Django serves: backend/dist/index.html

User visits: http://your-domain.com/products
└─> Django serves: backend/dist/index.html (React Router handles /products)

Browser loads: http://your-domain.com/assets/index-abc123.js
└─> Django serves: backend/dist/assets/index-abc123.js

User calls: http://your-domain.com/api/v1/listings
└─> Django REST API responds with JSON
```

### Step 3: CORS Configuration

**CORS Settings (core/settings.py):**
```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",      # Frontend dev server
    "http://127.0.0.1:5173",
    "http://localhost:8000",      # Django dev server
    "http://127.0.0.1:8000",
    "http://your-django-env.us-west-2.elasticbeanstalk.com"  # Production
]

CSRF_TRUSTED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
    "http://localhost:8000",
    "http://127.0.0.1:8000",
    "http://your-django-env.us-west-2.elasticbeanstalk.com"
]
```

**Note:** Since the frontend is served by Django in production, CORS is only needed for development when frontend and backend run on different ports.

---

## 🚀 DEPLOYMENT TO AWS ELASTIC BEANSTALK (Followed from the assignment-1 just a remention if we need to make changes)

The entire `backend/` folder (including the frontend build in `backend/dist/`) is deployed to Elastic Beanstalk.

### Step 1: Elastic Beanstalk Configuration

**.ebextensions/django.config:**
```yaml
option_settings:
    aws:elasticbeanstalk:application:environment:
        DJANGO_SETTINGS_MODULE: "core.settings"
        PYTHONPATH: "/var/app/current:$PYTHONPATH"
    aws:elasticbeanstalk:container:python:
        WSGIPath: core.wsgi:application
```

This configuration:
- Sets Django settings module
- Configures Python path
- Points to the WSGI application entry point

### Step 2: Procfile Configuration

**Procfile:**
```
web: gunicorn core.wsgi:application --bind 0.0.0.0:8000
```

This tells Elastic Beanstalk to:
- Use Gunicorn as the WSGI server
- Bind to port 8000
- Run the Django application

### Step 3: Deployment Process

**Initial Backend Setup (Assignment 1):**

The initial backend deployment was completed by following the tutorial at **[TestDriven.io - Deploying a Django App to AWS Elastic Beanstalk](https://testdriven.io/blog/django-elastic-beanstalk/)**.


**Subsequent Deployments (Backend + Frontend):**

After the initial setup, subsequent deployments only require:

```bash
cd backend/
eb deploy
```

**What Happens During Deployment:**

1. EB CLI packages the entire `backend/` folder (including `backend/dist/` with frontend build)
2. Uploads to AWS S3
3. Elastic Beanstalk updates the environment:
   - Updates EC2 instances
   - Installs/updates Python dependencies from `requirements.txt`
   - Restarts Gunicorn with the Django application
4. Application becomes available at: `http://your-django-env.us-west-2.elasticbeanstalk.com`

**Note:** The initial `eb init` and `eb create` commands are only needed once. After that, use `eb deploy` for all subsequent deployments.

### Step 4: Environment Variables (Production)

Configure in AWS Console → Elastic Beanstalk → Your Environment → Configuration → Software → Environment properties:

**Required Environment Variables:**
```
DJANGO_SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=['127.0.0.1', 'http://your-django-env.us-west-2.elasticbeanstalk.com']
DATABASE_URL=your-database-url (if using external DB)
```

### Step 5: Database Setup

**Current Configuration:**
- Using SQLite database (`db.sqlite3`)
- Located in `backend/` directory

**Planned Production Setup (MySQL):**

The project plans to use MySQL for production. There are two options:

**Option 1: Self-Managed MySQL Database**
1. Set up a MySQL database on a separate server or instance
2. Install MySQL client library:
   ```bash
   pip install mysqlclient
   # or
   pip install pymysql
   ```
3. Update `requirements.txt` to include the MySQL client library
4. Update `DATABASES` setting in `core/settings.py`:
```python
import os

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.environ.get('DB_NAME', 'your_database_name'),
        'USER': os.environ.get('DB_USER', 'your_username'),
        'PASSWORD': os.environ.get('DB_PASSWORD', 'your_password'),
        'HOST': os.environ.get('DB_HOST', 'your_mysql_host'),
        'PORT': os.environ.get('DB_PORT', '3306'),
        'OPTIONS': {
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
        },
    }
}
```
5. Set environment variables in EB Console or use `.env` file for local development
6. Run migrations: `python manage.py migrate`
7. Create superuser if needed: `python manage.py createsuperuser`

**Option 2: AWS RDS MySQL (Optional)**
1. Enable RDS MySQL from EB Console → Configuration → Database
   - Select MySQL as the database engine
   - Choose appropriate instance class (e.g., db.t3.micro for development)
   - Set master username and password
2. Install MySQL client library (same as Option 1)
3. Update `DATABASES` setting in `core/settings.py` to use RDS environment variables:
```python
import os

# Check if RDS environment variables exist
if 'RDS_DB_NAME' in os.environ:
    # AWS RDS MySQL Configuration
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': os.environ['RDS_DB_NAME'],
            'USER': os.environ['RDS_USERNAME'],
            'PASSWORD': os.environ['RDS_PASSWORD'],
            'HOST': os.environ['RDS_HOSTNAME'],
            'PORT': os.environ['RDS_PORT'],
            'OPTIONS': {
                'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
            },
        }
    }
elif 'DB_NAME' in os.environ:
    # Custom MySQL Configuration
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': os.environ['DB_NAME'],
            'USER': os.environ['DB_USER'],
            'PASSWORD': os.environ['DB_PASSWORD'],
            'HOST': os.environ['DB_HOST'],
            'PORT': os.environ.get('DB_PORT', '3306'),
            'OPTIONS': {
                'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
            },
        }
    }
else:
    # Fallback to SQLite for local development
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.sqlite3',
            'NAME': BASE_DIR / 'db.sqlite3',
        }
    }
```
4. After deployment, run migrations: `eb ssh` then `python manage.py migrate`
5. Create superuser if needed: `python manage.py createsuperuser`

**Note:** The decision between self-managed MySQL and AWS RDS will be made based on requirements and budget considerations.

---

## 📋 DEPLOYMENT CHECKLIST

### Initial Setup (One-Time):

- [ ] **Complete Assignment 1**: Follow [TestDriven.io tutorial](https://testdriven.io/blog/django-elastic-beanstalk/) for initial backend deployment
- [ ] Install AWS EB CLI: `pip install awsebcli`
- [ ] Initialize EB: `eb init` in `backend/` directory
- [ ] Create environment: `eb create django-env`
- [ ] Deploy backend: `eb deploy`
- [ ] Verify API is accessible at Elastic Beanstalk URL
- [ ] Copy Elastic Beanstalk URL for frontend configuration

### Frontend Integration:

- [ ] Configure `VITE_API_BASE_URL` in `frontend/src/api/client.js`
- [ ] Create `.env.production` with:
  ```
  VITE_API_BASE_URL=http://your-django-env.us-west-2.elasticbeanstalk.com/api/v1
  ```
- [ ] Set `base: './'` in `vite.config.js`
- [ ] Configure Django `TEMPLATES['DIRS']` to include `[BASE_DIR / "dist"]`
- [ ] Configure Django `STATICFILES_DIRS` to include frontend assets
- [ ] Add catch-all URL route in `core/urls.py` for SPA routing
- [ ] Update CORS_ALLOWED_ORIGINS with Elastic Beanstalk URL

### Database Setup (When Moving to MySQL):

**Choose one option:**

**Option A: Self-Managed MySQL**
- [ ] Set up MySQL database on a separate server/instance
- [ ] Install MySQL client: `pip install mysqlclient` or `pip install pymysql`
- [ ] Update `requirements.txt` with MySQL client library
- [ ] Configure environment variables (DB_NAME, DB_USER, DB_PASSWORD, DB_HOST, DB_PORT)
- [ ] Update Django `DATABASES` setting in `core/settings.py`
- [ ] Deploy with database configuration
- [ ] Run migrations: `python manage.py migrate`
- [ ] Create superuser if needed: `python manage.py createsuperuser`

**Option B: AWS RDS MySQL (Optional)**
- [ ] Enable RDS MySQL from EB Console → Configuration → Database
- [ ] Install MySQL client: `pip install mysqlclient` or `pip install pymysql`
- [ ] Update `requirements.txt` with MySQL client library
- [ ] Update Django `DATABASES` setting to use RDS environment variables
- [ ] Deploy with database configuration
- [ ] SSH into instance and run migrations: `eb ssh` → `python manage.py migrate`
- [ ] Create superuser if needed: `python manage.py createsuperuser`

### Before Each Deployment:

- [ ] Build frontend: `cd frontend && npm run build`
- [ ] Copy build to backend: `cp -r frontend/dist backend/`
- [ ] Verify `backend/dist/` contains `index.html` and `assets/`
- [ ] Test locally if needed: `cd backend && python manage.py runserver`
- [ ] Ensure `requirements.txt` includes all dependencies (including MySQL client if using RDS)

### Deploy:

```bash
cd backend/
eb deploy
```

### After Deployment:

- [ ] Verify API endpoints: `http://your-django-env.us-west-2.elasticbeanstalk.com/api/v1/`
- [ ] Verify frontend loads: `http://your-django-env.us-west-2.elasticbeanstalk.com/`
- [ ] Check static assets load correctly (inspect network tab)
- [ ] Test frontend-backend integration
- [ ] Monitor EB logs: `eb logs`

---

## 🔧 DEVELOPMENT VS PRODUCTION

### Development Setup:

**Run Frontend (Vite Dev Server):**
```bash
cd frontend/
npm run dev
# Runs on http://localhost:5173
```

**Run Backend:**
```bash
cd backend/
python manage.py runserver
# Runs on http://localhost:8000
```

Frontend makes API calls to `http://localhost:8000/api/v1/`

### Production Setup:

**Single Server (Elastic Beanstalk):**
- Gunicorn serves Django application
- Django serves both API and frontend static files
- All requests go to: `http://your-django-env.us-west-2.elasticbeanstalk.com`

---

## 🔄 COMPLETE DEPLOYMENT WORKFLOW

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           PHASE 1: INITIAL BACKEND DEPLOYMENT              │
│                        (Following TestDriven.io Tutorial)                  │
└────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ eb init, eb create, eb deploy
                                    ▼
            ┌─────────────────────────────────────────┐
            │   AWS Elastic Beanstalk (Backend Only)  │
            │   your-django-env...            │
            │   - API Endpoints: /api/v1/*            │
            │   - Django Admin: /admin/*              │
            └─────────────────────────────────────────┘
                                    │
                      Obtained Backend URL: http://your-django-env...
                                    │
┌────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: FRONTEND INTEGRATION                           │
└────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ Configure VITE_API_BASE_URL
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                         DEVELOPMENT                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Frontend (React + Vite)          Backend (Django)              │
│  ├── src/                         ├── apps/                     │
│  │   └── api/client.js            ├── core/                     │
│  │       (VITE_API_BASE_URL)      └── manage.py                 │
│  ├── .env.production               ↓                            │
│  │   VITE_API_BASE_URL=           Serves API                    │
│  │   http://django-env...         at /api/v1/*                  │
│  └── vite.config.js                                             │
│      (base: './')                                               │
│       │                                                          │
│       │ npm run build                                           │
│       ▼                                                          │
│  frontend/dist/                                                 │
│  ├── index.html                                                 │
│  └── assets/                                                    │
│       │                                                          │
│       │ Manual Copy: cp -r frontend/dist backend/               │
│       └─────────────────────────────────────────────────────────>
│                                                                   │
│                                   backend/dist/                  │
│                                   ├── index.html                 │
│                                   └── assets/                    │
│                                        │                         │
└────────────────────────────────────────┼─────────────────────────┘
                                         │
                                         │ eb deploy (subsequent)
                                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AWS ELASTIC BEANSTALK                         │
│                   (Backend + Frontend Together)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐    │
│  │              Load Balancer (ELB)                       │    │
│  └────────────────────┬───────────────────────────────────┘    │
│                       │                                         │
│  ┌────────────────────▼───────────────────────────────────┐    │
│  │         EC2 Instance(s) - Auto Scaling Group           │    │
│  │  ┌──────────────────────────────────────────────────┐  │    │
│  │  │          Gunicorn WSGI Server                    │  │    │
│  │  │  ┌────────────────────────────────────────────┐  │  │    │
│  │  │  │        Django Application                  │  │  │    │
│  │  │  │                                            │  │  │    │
│  │  │  │  API Endpoints: /api/v1/*                  │  │  │    │
│  │  │  │  Admin Panel: /admin/*                     │  │  │    │
│  │  │  │  Static Assets: /assets/* → dist/assets/   │  │  │    │
│  │  │  │  SPA Routes: /* → dist/index.html          │  │  │    │
│  │  │  │                                            │  │  │    │
│  │  │  │  backend/dist/                             │  │  │    │
│  │  │  │  ├── index.html (React app)                │  │  │    │
│  │  │  │  └── assets/ (JS, CSS, images)             │  │  │    │
│  │  │  │      Frontend calls API via                │  │  │    │
│  │  │  │      VITE_API_BASE_URL config              │  │  │    │
│  │  │  └────────────────────────────────────────────┘  │  │    │
│  │  └──────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                   │
│  Database: SQLite (current) → MySQL (planned)                    │
│  ⚠️  Production will use MySQL (Self-managed or AWS RDS)          │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    Public URL (HTTP)
    http://your-django-env.us-west-2.elasticbeanstalk.com
```

---

## 🆘 TROUBLESHOOTING

### Frontend Assets Not Loading:
- Verify `base: './'` in `vite.config.js`
- Check `backend/dist/assets/` exists
- Verify `STATICFILES_DIRS` in settings.py

### API Calls Failing:
- Check CORS_ALLOWED_ORIGINS includes your domain
- Verify API endpoints in Django urls.py
- Check network tab in browser DevTools

### Deployment Fails:
- Check EB logs: `eb logs`
- Verify `requirements.txt` is up to date
- Ensure `Procfile` is in `backend/` directory

### Frontend Routes 404:
- Ensure catch-all route is last in `urls.py`
- Verify `backend/dist/index.html` exists

---

## 📚 USEFUL COMMANDS

```bash
# Frontend
cd frontend/
npm install              # Install dependencies
npm run dev             # Run dev server
npm run build           # Build for production

# Backend
cd backend/
python manage.py runserver                 # Run dev server
python manage.py migrate                   # Apply migrations
python manage.py collectstatic --noinput  # Collect static files

# Elastic Beanstalk
eb init                 # Initialize EB
eb create               # Create environment
eb deploy               # Deploy application
eb open                 # Open in browser
eb logs                 # View logs
eb ssh                  # SSH into EC2 instance
eb status               # Check environment status
eb terminate            # Terminate environment
```