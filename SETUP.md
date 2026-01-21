# Quick Setup Guide

## What You Have

I've created a demo in `/Users/ikshadub/wildcard-subdomain-demo/` with:

1. **index.html** - Simple subdomain detection demo
2. **advanced-demo.html** - Full healthcare SaaS simulation with tenant isolation
3. **README.md** - Complete explanation

## How to Test Right Now

You already have a working Amplify app with wildcard subdomains enabled!

**App:** `amplify-auto-subdomain-demo` (d1l0s3v2rc653d)
**Domain:** `test.ikshadub.people.aws.dev`
**Wildcard:** ✅ Enabled

### Option 1: Quick Test (No Deployment)

Just open the HTML files locally:
```bash
cd /Users/ikshadub/wildcard-subdomain-demo
open advanced-demo.html
```

Change the URL in your browser to simulate different subdomains (it will show "default" locally).

### Option 2: Deploy to Your Amplify App

1. **Create a new GitHub repo:**
   ```bash
   cd /Users/ikshadub/wildcard-subdomain-demo
   git init
   git add .
   git commit -m "Wildcard subdomain demo"
   gh repo create wildcard-subdomain-demo --public --source=. --remote=origin --push
   ```

2. **Connect to Amplify:**
   - Go to AWS Amplify Console
   - Select your `amplify-auto-subdomain-demo` app
   - Update the repository to point to your new repo
   - Deploy

3. **Test with different subdomains:**
   ```
   https://hospital-a.test.ikshadub.people.aws.dev/advanced-demo.html
   https://clinic-b.test.ikshadub.people.aws.dev/advanced-demo.html
   https://medical-center-c.test.ikshadub.people.aws.dev/advanced-demo.html
   https://any-name.test.ikshadub.people.aws.dev/advanced-demo.html
   ```

Each URL will show different data based on the subdomain!

## What You'll See

- **Different tenant names** in the header
- **Different patient counts** and data
- **Different configurations** per tenant
- **Same application code** serving all tenants

## Key Takeaway

With wildcard subdomains:
- ✅ One DNS record = unlimited subdomains
- ✅ One SSL certificate = all subdomains secured
- ✅ One application = serves all tenants
- ✅ Zero configuration per new client
- ✅ Scales to 1000+ clients easily

## For Your Customer

This is exactly what they need for their healthcare SaaS platform. Instead of hitting the 50 subdomain limit, they can:

1. Set up ONE wildcard subdomain
2. Onboard unlimited hospitals/clinics
3. Each gets their own subdomain automatically
4. All HIPAA compliance maintained
5. Single deployment, infinite scale

The application code handles tenant isolation through the subdomain, ensuring each hospital only sees their own data.
