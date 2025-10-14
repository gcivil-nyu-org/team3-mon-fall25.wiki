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



