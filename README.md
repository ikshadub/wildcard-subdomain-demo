# Wildcard Subdomain Demo for Multi-Tenant SaaS

## What This Demonstrates

This is a simple example showing how wildcard subdomains work for multi-tenant applications like the healthcare SaaS use case.

## How It Works

### 1. DNS Configuration (Wildcard)
Instead of adding each subdomain individually:
```
hospital-a.yourdomain.com → CloudFront
hospital-b.yourdomain.com → CloudFront
hospital-c.yourdomain.com → CloudFront
... (hits 50 limit)
```

You add ONE wildcard record:
```
*.yourdomain.com → CloudFront
```

This covers **unlimited** subdomains automatically.

### 2. Application Logic
The app reads the subdomain from the URL and routes accordingly:

```javascript
// Extract tenant from subdomain
const hostname = window.location.hostname; // "hospital-a.yourdomain.com"
const tenant = hostname.split('.')[0];      // "hospital-a"

// Use tenant to load specific data
fetch(`/api/tenant/${tenant}/data`)
```

## Testing with Your Amplify App

You already have this set up! Your `amplify-auto-subdomain-demo` app has:

**Domain:** `test.ikshadub.people.aws.dev`
**Wildcard enabled:** ✅
**CloudFront:** `d17pdvdj2q0vjc.cloudfront.net`

### To Test:

1. **Deploy this demo to your Amplify app:**
   ```bash
   cd /Users/ikshadub/wildcard-subdomain-demo
   git init
   git add .
   git commit -m "Wildcard subdomain demo"
   git remote add origin <your-repo-url>
   git push -u origin main
   ```

2. **Access via different subdomains:**
   - `hospital-a.test.ikshadub.people.aws.dev`
   - `clinic-b.test.ikshadub.people.aws.dev`
   - `medical-center-c.test.ikshadub.people.aws.dev`
   - `any-name-you-want.test.ikshadub.people.aws.dev`

3. **Watch the page detect the subdomain automatically!**

## For Production Healthcare SaaS

### Backend Implementation (Example with Node.js/Express):

```javascript
app.use((req, res, next) => {
  // Extract tenant from subdomain
  const hostname = req.hostname;
  const tenant = hostname.split('.')[0];
  
  // Attach to request for use in routes
  req.tenant = tenant;
  next();
});

app.get('/api/patients', async (req, res) => {
  // Query only this tenant's data
  const patients = await db.patients.find({
    tenantId: req.tenant
  });
  res.json(patients);
});
```

### Database Schema:
```javascript
{
  tenantId: "hospital-a",
  patientId: "12345",
  name: "John Doe",
  // ... other fields
}
```

### Security Considerations:
1. **Always validate tenant exists** before serving data
2. **Use tenant ID in all database queries** to prevent data leakage
3. **Implement row-level security** in your database
4. **Log all tenant access** for HIPAA compliance
5. **Use separate encryption keys** per tenant if required

## Advantages Over Individual Subdomains

| Individual Subdomains | Wildcard Subdomain |
|----------------------|-------------------|
| 50 subdomain limit | Unlimited |
| Manual configuration for each client | Automatic |
| 50 SSL certificates to manage | 1 wildcard SSL |
| Doesn't scale | Scales infinitely |
| Need to update Amplify for each new client | Zero configuration per client |

## Next Steps

1. Deploy this demo to see it in action
2. Add backend API that reads `req.tenant`
3. Implement tenant-specific database queries
4. Add tenant configuration table
5. Implement tenant-specific branding/theming

## Questions?

This is the standard pattern for multi-tenant SaaS applications. Companies like Shopify, Slack, and GitHub all use this approach for their customer subdomains.
