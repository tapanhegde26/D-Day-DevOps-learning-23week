# Lab 2: S3 Static Website with CloudFront

## Objective

Deploy a production-ready static website with:
- S3 bucket for hosting static files
- CloudFront CDN for global distribution
- Origin Access Control (OAC) for security
- Custom domain with SSL/TLS (optional)
- Proper caching configuration

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│    Users (Global)                                                            │
│         │                                                                    │
│         ▼                                                                    │
│    ┌─────────────────────────────────────────────────────────────────────┐  │
│    │                     CloudFront Distribution                          │  │
│    │                                                                      │  │
│    │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │  │
│    │  │  Edge   │  │  Edge   │  │  Edge   │  │  Edge   │  │  Edge   │   │  │
│    │  │ (Tokyo) │  │(London) │  │ (N.VA)  │  │(Sydney) │  │(Mumbai) │   │  │
│    │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │  │
│    │                                                                      │  │
│    │  Features:                                                           │  │
│    │  - HTTPS with ACM certificate                                        │  │
│    │  - HTTP to HTTPS redirect                                            │  │
│    │  - Caching at edge locations                                         │  │
│    │  - Origin Access Control                                             │  │
│    └──────────────────────────────┬──────────────────────────────────────┘  │
│                                   │                                          │
│                                   ▼                                          │
│    ┌─────────────────────────────────────────────────────────────────────┐  │
│    │                         S3 Bucket                                    │  │
│    │                                                                      │  │
│    │  - Static website files (HTML, CSS, JS, images)                     │  │
│    │  - Private bucket (no public access)                                │  │
│    │  - Only CloudFront can access via OAC                               │  │
│    │  - Versioning enabled                                               │  │
│    └─────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 1: Create Sample Website

### Step 1.1: Create Project Structure

```bash
mkdir -p ~/static-website/{css,js,images}
cd ~/static-website
```

### Step 1.2: Create index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevOps Learning Platform</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <nav>
            <div class="logo">DevOps Academy</div>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#courses">Courses</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="hero">
            <h1>Master DevOps & Cloud Engineering</h1>
            <p>Production-grade skills for the modern engineer</p>
            <button onclick="showAlert()">Start Learning</button>
        </section>

        <section id="courses">
            <h2>Our Curriculum</h2>
            <div class="course-grid">
                <div class="course-card">
                    <h3>AWS Fundamentals</h3>
                    <p>VPC, IAM, EC2, S3, and more</p>
                </div>
                <div class="course-card">
                    <h3>Containers & ECS</h3>
                    <p>Docker, ECS Fargate, ECR</p>
                </div>
                <div class="course-card">
                    <h3>Kubernetes</h3>
                    <p>EKS, Helm, GitOps, Service Mesh</p>
                </div>
                <div class="course-card">
                    <h3>CI/CD & IaC</h3>
                    <p>GitHub Actions, Terraform, ArgoCD</p>
                </div>
            </div>
        </section>

        <section id="stats">
            <div class="stat">
                <span class="number">25</span>
                <span class="label">Weeks</span>
            </div>
            <div class="stat">
                <span class="number">50+</span>
                <span class="label">Projects</span>
            </div>
            <div class="stat">
                <span class="number">100%</span>
                <span class="label">Hands-on</span>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 DevOps Academy. Hosted on AWS S3 + CloudFront</p>
        <p>Region: <span id="region">Loading...</span></p>
    </footer>

    <script src="js/main.js"></script>
</body>
</html>
```

### Step 1.3: Create CSS (css/style.css)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
    line-height: 1.6;
    color: #333;
}

/* Navigation */
header {
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
    padding: 1rem 2rem;
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 1000;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
}

.logo {
    color: #00d9ff;
    font-size: 1.5rem;
    font-weight: bold;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 2rem;
}

nav a {
    color: #fff;
    text-decoration: none;
    transition: color 0.3s;
}

nav a:hover {
    color: #00d9ff;
}

/* Hero Section */
#hero {
    background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 50%, #16213e 100%);
    color: #fff;
    padding: 150px 2rem 100px;
    text-align: center;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

#hero h1 {
    font-size: 3rem;
    margin-bottom: 1rem;
    background: linear-gradient(90deg, #00d9ff, #00ff88);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

#hero p {
    font-size: 1.25rem;
    margin-bottom: 2rem;
    color: #a0a0a0;
}

button {
    background: linear-gradient(90deg, #00d9ff, #00ff88);
    color: #1a1a2e;
    border: none;
    padding: 1rem 2rem;
    font-size: 1rem;
    font-weight: bold;
    border-radius: 50px;
    cursor: pointer;
    transition: transform 0.3s, box-shadow 0.3s;
}

button:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(0, 217, 255, 0.3);
}

/* Courses Section */
#courses {
    padding: 100px 2rem;
    background: #f8f9fa;
}

#courses h2 {
    text-align: center;
    font-size: 2.5rem;
    margin-bottom: 3rem;
    color: #1a1a2e;
}

.course-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    max-width: 1200px;
    margin: 0 auto;
}

.course-card {
    background: #fff;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s;
}

.course-card:hover {
    transform: translateY(-5px);
}

.course-card h3 {
    color: #1a1a2e;
    margin-bottom: 0.5rem;
}

.course-card p {
    color: #666;
}

/* Stats Section */
#stats {
    display: flex;
    justify-content: center;
    gap: 4rem;
    padding: 80px 2rem;
    background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
}

.stat {
    text-align: center;
    color: #fff;
}

.stat .number {
    display: block;
    font-size: 3rem;
    font-weight: bold;
    color: #00d9ff;
}

.stat .label {
    font-size: 1rem;
    color: #a0a0a0;
}

/* Footer */
footer {
    background: #0f0f23;
    color: #a0a0a0;
    text-align: center;
    padding: 2rem;
}

footer p {
    margin: 0.5rem 0;
}

/* Responsive */
@media (max-width: 768px) {
    #hero h1 {
        font-size: 2rem;
    }
    
    nav ul {
        display: none;
    }
    
    #stats {
        flex-direction: column;
        gap: 2rem;
    }
}
```

### Step 1.4: Create JavaScript (js/main.js)

```javascript
// Simple interactivity
function showAlert() {
    alert('Welcome to DevOps Academy! This site is hosted on S3 + CloudFront.');
}

// Display CloudFront edge location (simulated)
document.addEventListener('DOMContentLoaded', function() {
    // In production, you could use CloudFront headers to detect edge location
    const regionElement = document.getElementById('region');
    if (regionElement) {
        regionElement.textContent = 'Served via CloudFront CDN';
    }
    
    // Add smooth scrolling
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                target.scrollIntoView({
                    behavior: 'smooth'
                });
            }
        });
    });
});

// Log page load time
window.addEventListener('load', function() {
    const loadTime = performance.now();
    console.log(`Page loaded in ${loadTime.toFixed(2)}ms`);
});
```

### Step 1.5: Create Error Page (error.html)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Not Found - DevOps Academy</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0;
        }
        .error-container {
            text-align: center;
            padding: 2rem;
        }
        h1 {
            font-size: 6rem;
            margin: 0;
            background: linear-gradient(90deg, #00d9ff, #00ff88);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        p {
            font-size: 1.5rem;
            color: #a0a0a0;
            margin: 1rem 0 2rem;
        }
        a {
            display: inline-block;
            background: linear-gradient(90deg, #00d9ff, #00ff88);
            color: #1a1a2e;
            text-decoration: none;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="error-container">
        <h1>404</h1>
        <p>Oops! The page you're looking for doesn't exist.</p>
        <a href="/">Go Home</a>
    </div>
</body>
</html>
```

---

## Part 2: Create S3 Bucket

### Step 2.1: Create Bucket

**AWS Console:**
1. S3 Dashboard → Create bucket
2. Bucket name: `devops-academy-website-UNIQUE-ID` (must be globally unique)
3. Region: us-east-1 (required for CloudFront with ACM)
4. Object Ownership: ACLs disabled
5. Block Public Access: Keep ALL checked (we'll use CloudFront OAC)
6. Versioning: Enable
7. Encryption: SSE-S3
8. Create bucket

**AWS CLI:**
```bash
# Create bucket (replace UNIQUE-ID with something unique)
BUCKET_NAME="devops-academy-website-$(date +%s)"

aws s3api create-bucket \
    --bucket $BUCKET_NAME \
    --region us-east-1

# Enable versioning
aws s3api put-bucket-versioning \
    --bucket $BUCKET_NAME \
    --versioning-configuration Status=Enabled

# Block all public access
aws s3api put-public-access-block \
    --bucket $BUCKET_NAME \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

echo "Bucket created: $BUCKET_NAME"
```

### Step 2.2: Upload Website Files

**AWS Console:**
1. Open the bucket
2. Click "Upload"
3. Add files: index.html, error.html
4. Add folders: css/, js/
5. Upload

**AWS CLI:**
```bash
cd ~/static-website

# Upload all files with correct content types
aws s3 sync . s3://$BUCKET_NAME/ \
    --exclude ".git/*" \
    --exclude ".DS_Store"

# Verify upload
aws s3 ls s3://$BUCKET_NAME/ --recursive
```

---

## Part 3: Create CloudFront Distribution

### Step 3.1: Create Origin Access Control

**AWS Console:**
1. CloudFront Dashboard → Origin access → Create control setting
2. Name: `devops-academy-oac`
3. Signing behavior: Sign requests
4. Origin type: S3
5. Create

**AWS CLI:**
```bash
aws cloudfront create-origin-access-control \
    --origin-access-control-config \
    "Name=devops-academy-oac,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3"

# Note the Id from output
export OAC_ID=EXXXXXXXXXX
```

### Step 3.2: Create CloudFront Distribution

**AWS Console:**
1. CloudFront Dashboard → Create distribution
2. Origin settings:
   - Origin domain: Select your S3 bucket
   - Origin access: Origin access control settings
   - Select the OAC you created
   - Click "Copy policy" (we'll need this for S3)
3. Default cache behavior:
   - Viewer protocol policy: Redirect HTTP to HTTPS
   - Allowed HTTP methods: GET, HEAD
   - Cache policy: CachingOptimized
4. Settings:
   - Price class: Use all edge locations (or choose based on your audience)
   - Default root object: index.html
5. Create distribution

**AWS CLI:**
```bash
# Create distribution configuration file
cat > cloudfront-config.json << EOF
{
    "CallerReference": "devops-academy-$(date +%s)",
    "Comment": "DevOps Academy Static Website",
    "DefaultRootObject": "index.html",
    "Origins": {
        "Quantity": 1,
        "Items": [
            {
                "Id": "S3-$BUCKET_NAME",
                "DomainName": "$BUCKET_NAME.s3.us-east-1.amazonaws.com",
                "S3OriginConfig": {
                    "OriginAccessIdentity": ""
                },
                "OriginAccessControlId": "$OAC_ID"
            }
        ]
    },
    "DefaultCacheBehavior": {
        "TargetOriginId": "S3-$BUCKET_NAME",
        "ViewerProtocolPolicy": "redirect-to-https",
        "AllowedMethods": {
            "Quantity": 2,
            "Items": ["GET", "HEAD"],
            "CachedMethods": {
                "Quantity": 2,
                "Items": ["GET", "HEAD"]
            }
        },
        "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
        "Compress": true
    },
    "CustomErrorResponses": {
        "Quantity": 1,
        "Items": [
            {
                "ErrorCode": 404,
                "ResponsePagePath": "/error.html",
                "ResponseCode": "404",
                "ErrorCachingMinTTL": 300
            }
        ]
    },
    "Enabled": true,
    "PriceClass": "PriceClass_All"
}
EOF

# Create distribution
aws cloudfront create-distribution \
    --distribution-config file://cloudfront-config.json

# Note the Distribution ID and Domain Name from output
export DISTRIBUTION_ID=EXXXXXXXXXX
export CF_DOMAIN=dxxxxxxxxxx.cloudfront.net
```

### Step 3.3: Update S3 Bucket Policy

After creating the CloudFront distribution, you need to allow CloudFront to access the S3 bucket.

**AWS Console:**
1. Go to S3 → Your bucket → Permissions → Bucket policy
2. Paste the policy that CloudFront provided (or create one below)

**Bucket Policy:**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::YOUR-ACCOUNT-ID:distribution/YOUR-DISTRIBUTION-ID"
                }
            }
        }
    ]
}
```

**AWS CLI:**
```bash
# Get your AWS account ID
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Create bucket policy
cat > bucket-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::$BUCKET_NAME/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::$ACCOUNT_ID:distribution/$DISTRIBUTION_ID"
                }
            }
        }
    ]
}
EOF

# Apply bucket policy
aws s3api put-bucket-policy \
    --bucket $BUCKET_NAME \
    --policy file://bucket-policy.json
```

---

## Part 4: Configure Custom Error Pages

### Step 4.1: Add Custom Error Response

**AWS Console:**
1. CloudFront → Your distribution → Error pages
2. Create custom error response:
   - HTTP error code: 404
   - Customize error response: Yes
   - Response page path: /error.html
   - HTTP response code: 404
3. Create another for 403 (access denied):
   - HTTP error code: 403
   - Response page path: /error.html
   - HTTP response code: 404

---

## Part 5: Test the Website

### Step 5.1: Wait for Distribution Deployment

CloudFront distributions take 5-15 minutes to deploy globally.

```bash
# Check distribution status
aws cloudfront get-distribution --id $DISTRIBUTION_ID \
    --query 'Distribution.Status'

# Wait until status is "Deployed"
```

### Step 5.2: Access the Website

```bash
# Open in browser
echo "https://$CF_DOMAIN"

# Test with curl
curl -I https://$CF_DOMAIN

# Check headers
curl -I https://$CF_DOMAIN | grep -E "(x-cache|x-amz|age)"
```

### Step 5.3: Verify Security

```bash
# Try to access S3 directly (should fail)
curl -I https://$BUCKET_NAME.s3.us-east-1.amazonaws.com/index.html
# Should return 403 Forbidden

# Access via CloudFront (should work)
curl -I https://$CF_DOMAIN/index.html
# Should return 200 OK
```

---

## Part 6: Optional - Custom Domain with SSL

### Step 6.1: Request ACM Certificate

**Important:** Certificate MUST be in us-east-1 for CloudFront.

**AWS Console:**
1. ACM Dashboard (in us-east-1) → Request certificate
2. Request a public certificate
3. Domain name: `www.yourdomain.com`
4. Add another name: `yourdomain.com`
5. Validation method: DNS validation
6. Request

### Step 6.2: Validate Certificate

1. In ACM, click on the certificate
2. Click "Create records in Route 53" (if using Route 53)
3. Or add the CNAME records to your DNS provider
4. Wait for validation (can take up to 30 minutes)

### Step 6.3: Update CloudFront Distribution

**AWS Console:**
1. CloudFront → Your distribution → Edit
2. Alternate domain names (CNAMEs): Add your domain(s)
3. Custom SSL certificate: Select your ACM certificate
4. Save changes

### Step 6.4: Create Route 53 Records

**AWS Console:**
1. Route 53 → Hosted zones → Your domain
2. Create record:
   - Record name: www (or leave blank for apex)
   - Record type: A
   - Alias: Yes
   - Route traffic to: CloudFront distribution
   - Select your distribution
3. Create record

---

## Part 7: Cache Invalidation

When you update your website, you may need to invalidate the cache.

### Step 7.1: Update a File

```bash
# Make a change to index.html
echo "<!-- Updated: $(date) -->" >> ~/static-website/index.html

# Upload the updated file
aws s3 cp ~/static-website/index.html s3://$BUCKET_NAME/index.html
```

### Step 7.2: Create Invalidation

**AWS Console:**
1. CloudFront → Your distribution → Invalidations
2. Create invalidation
3. Object paths: `/index.html` or `/*` for all files
4. Create invalidation

**AWS CLI:**
```bash
# Invalidate specific file
aws cloudfront create-invalidation \
    --distribution-id $DISTRIBUTION_ID \
    --paths "/index.html"

# Invalidate all files
aws cloudfront create-invalidation \
    --distribution-id $DISTRIBUTION_ID \
    --paths "/*"

# Check invalidation status
aws cloudfront list-invalidations --distribution-id $DISTRIBUTION_ID
```

---

## Verification Checklist

- [ ] S3 bucket created with versioning enabled
- [ ] Public access blocked on S3 bucket
- [ ] Website files uploaded to S3
- [ ] CloudFront distribution created with OAC
- [ ] S3 bucket policy allows CloudFront access
- [ ] Website accessible via CloudFront URL
- [ ] HTTP redirects to HTTPS
- [ ] Direct S3 access is blocked (403)
- [ ] Custom error page works for 404
- [ ] Cache invalidation tested

---

## Cost Awareness

**CloudFront Pricing:**
- First 1 TB/month: $0.085/GB (varies by region)
- First 10 million requests/month: $0.0075/10,000 requests
- Free tier: 1 TB data transfer + 10 million requests for 12 months

**S3 Pricing:**
- Storage: $0.023/GB/month (Standard)
- Requests: $0.0004/1,000 GET requests

**For a small static website:**
- Expect < $1/month for low traffic
- CloudFront free tier covers most learning scenarios

---

## Cleanup

```bash
# 1. Disable CloudFront distribution
aws cloudfront get-distribution-config --id $DISTRIBUTION_ID > dist-config.json
# Edit dist-config.json: set "Enabled": false
# Update distribution with disabled config

# 2. Wait for distribution to deploy (disabled state)

# 3. Delete CloudFront distribution
aws cloudfront delete-distribution --id $DISTRIBUTION_ID --if-match ETAG

# 4. Delete S3 bucket contents
aws s3 rm s3://$BUCKET_NAME --recursive

# 5. Delete S3 bucket
aws s3api delete-bucket --bucket $BUCKET_NAME

# 6. Delete OAC
aws cloudfront delete-origin-access-control --id $OAC_ID
```

---

## Next Lab

Continue to: [Project - Cross-Region S3 Replication](../projects/project-01-cross-region-replication.md)
