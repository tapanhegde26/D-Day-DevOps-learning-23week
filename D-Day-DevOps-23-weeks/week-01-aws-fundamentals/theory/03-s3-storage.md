# Week 1: S3 and Storage Deep Dive

## Introduction to Amazon S3

**Simple Storage Service (S3)** is AWS's object storage service. It's one of the oldest and most widely used AWS services.

### Key Characteristics

- **Object Storage**: Store files (objects) up to 5TB each
- **Unlimited Storage**: No capacity planning needed
- **11 9's Durability**: 99.999999999% durability (designed to sustain loss of 2 facilities)
- **Global Namespace**: Bucket names must be globally unique
- **Regional Service**: Data stored in a specific region (unless replicated)

---

## S3 Storage Classes

Choosing the right storage class can save significant costs.

| Storage Class | Use Case | Availability | Min Duration | Retrieval Fee |
|---------------|----------|--------------|--------------|---------------|
| S3 Standard | Frequently accessed data | 99.99% | None | None |
| S3 Intelligent-Tiering | Unknown access patterns | 99.9% | None | None |
| S3 Standard-IA | Infrequent access (>30 days) | 99.9% | 30 days | Per GB |
| S3 One Zone-IA | Non-critical infrequent data | 99.5% | 30 days | Per GB |
| S3 Glacier Instant | Archive with instant access | 99.9% | 90 days | Per GB |
| S3 Glacier Flexible | Archive (minutes to hours) | 99.99% | 90 days | Per GB + request |
| S3 Glacier Deep Archive | Long-term archive (12+ hours) | 99.99% | 180 days | Per GB + request |

### Cost Comparison (us-east-1, approximate)

```
Storage Cost per GB/month:
├── S3 Standard:           $0.023
├── S3 Intelligent-Tiering: $0.023 (frequent) / $0.0125 (infrequent)
├── S3 Standard-IA:        $0.0125
├── S3 One Zone-IA:        $0.01
├── S3 Glacier Instant:    $0.004
├── S3 Glacier Flexible:   $0.0036
└── S3 Glacier Deep Archive: $0.00099
```

### When to Use Each Class

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        S3 Storage Class Decision Tree                    │
└─────────────────────────────────────────────────────────────────────────┘

Is the data accessed frequently?
├── YES → S3 Standard
└── NO → Is access pattern predictable?
         ├── NO → S3 Intelligent-Tiering
         └── YES → Is data critical (need multi-AZ)?
                   ├── NO → S3 One Zone-IA
                   └── YES → How quickly do you need access?
                             ├── Milliseconds → S3 Standard-IA or Glacier Instant
                             ├── Minutes to hours → S3 Glacier Flexible
                             └── 12+ hours OK → S3 Glacier Deep Archive
```

---

## S3 Lifecycle Policies

Automatically transition objects between storage classes or delete them.

### Example: Log Retention Policy

```json
{
    "Rules": [
        {
            "ID": "LogRetentionPolicy",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "logs/"
            },
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER"
                }
            ],
            "Expiration": {
                "Days": 365
            }
        }
    ]
}
```

**What This Does:**
- Day 0-30: Objects in S3 Standard
- Day 30-90: Automatically moved to Standard-IA
- Day 90-365: Automatically moved to Glacier
- Day 365+: Automatically deleted

### Production Lifecycle Patterns

**Pattern 1: Application Logs**
```
logs/
├── Day 0-7:    S3 Standard (active debugging)
├── Day 7-30:   S3 Standard-IA (occasional access)
├── Day 30-90:  S3 Glacier Instant (compliance)
└── Day 90+:    Delete (unless compliance requires longer)
```

**Pattern 2: User Uploads**
```
uploads/
├── Day 0-30:   S3 Standard (active use)
├── Day 30-180: S3 Intelligent-Tiering (varies by user)
└── Day 180+:   S3 Glacier Flexible (archive)
```

**Pattern 3: Backups**
```
backups/
├── Day 0-7:    S3 Standard (quick restore)
├── Day 7-30:   S3 Standard-IA
├── Day 30-365: S3 Glacier Flexible
└── Day 365+:   S3 Glacier Deep Archive (7 year retention)
```

---

## S3 Versioning

Versioning keeps multiple versions of an object in the same bucket.

### Why Use Versioning?

1. **Accidental deletion protection**: Deleted objects become "delete markers"
2. **Accidental overwrite protection**: Previous versions preserved
3. **Compliance**: Required for many regulatory frameworks
4. **Replication prerequisite**: Required for cross-region replication

### How Versioning Works

```
Bucket: my-app-data (versioning enabled)

Object: config.json
├── Version ID: abc123 (current)
│   └── Content: {"env": "prod", "debug": false}
├── Version ID: xyz789
│   └── Content: {"env": "prod", "debug": true}
└── Version ID: def456
    └── Content: {"env": "staging"}

When you GET config.json → Returns abc123 (current version)
When you GET config.json?versionId=xyz789 → Returns that specific version
```

### Delete Behavior with Versioning

```
Before Delete:
├── config.json (version abc123) ← current

After DELETE config.json:
├── config.json (Delete Marker) ← current
└── config.json (version abc123) ← still exists!

To permanently delete:
DELETE config.json?versionId=abc123
```

### Lifecycle with Versioning

```json
{
    "Rules": [
        {
            "ID": "CleanupOldVersions",
            "Status": "Enabled",
            "NoncurrentVersionTransitions": [
                {
                    "NoncurrentDays": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "NoncurrentDays": 90,
                    "StorageClass": "GLACIER"
                }
            ],
            "NoncurrentVersionExpiration": {
                "NoncurrentDays": 365
            },
            "ExpiredObjectDeleteMarker": {
                "ExpiredObjectDeleteMarker": true
            }
        }
    ]
}
```

---

## S3 Bucket Policies

Bucket policies are resource-based policies attached to S3 buckets.

### Basic Structure

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "StatementId",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::bucket-name/*",
            "Condition": {}
        }
    ]
}
```

### Common Bucket Policy Patterns

**Pattern 1: Public Read (Static Website)**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::my-website-bucket/*"
        }
    ]
}
```

**Pattern 2: CloudFront Only Access (OAC)**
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
            "Resource": "arn:aws:s3:::my-website-bucket/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
                }
            }
        }
    ]
}
```

**Pattern 3: Cross-Account Access**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CrossAccountAccess",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::OTHER-ACCOUNT-ID:root"
            },
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::shared-bucket/*"
        }
    ]
}
```

**Pattern 4: Enforce HTTPS Only**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyInsecureTransport",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::my-bucket",
                "arn:aws:s3:::my-bucket/*"
            ],
            "Condition": {
                "Bool": {
                    "aws:SecureTransport": "false"
                }
            }
        }
    ]
}
```

**Pattern 5: VPC Endpoint Only Access**
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyNonVPCAccess",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::internal-bucket",
                "arn:aws:s3:::internal-bucket/*"
            ],
            "Condition": {
                "StringNotEquals": {
                    "aws:SourceVpce": "vpce-1234567890abcdef0"
                }
            }
        }
    ]
}
```

---

## S3 Static Website Hosting

S3 can host static websites (HTML, CSS, JS, images).

### Configuration

1. Enable static website hosting
2. Set index document (e.g., `index.html`)
3. Set error document (e.g., `error.html`)
4. Configure bucket policy for public access (or use CloudFront)

### Limitations

- HTTP only (no HTTPS) - use CloudFront for HTTPS
- No server-side processing
- No custom headers
- Limited redirect rules

### Website Endpoint Format

```
http://bucket-name.s3-website-region.amazonaws.com
http://bucket-name.s3-website.region.amazonaws.com
```

---

## CloudFront CDN

CloudFront is AWS's Content Delivery Network.

### Why Use CloudFront with S3?

1. **HTTPS Support**: SSL/TLS termination
2. **Global Distribution**: Edge locations worldwide
3. **Caching**: Reduce S3 requests and costs
4. **Security**: Origin Access Control, WAF integration
5. **Custom Domains**: Use your own domain name
6. **Performance**: Lower latency for users

### Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              USERS                                       │
│                                                                          │
│    User A          User B          User C          User D               │
│    (Tokyo)         (London)        (New York)      (Sydney)             │
│       │               │               │               │                  │
│       ▼               ▼               ▼               ▼                  │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐              │
│  │  Edge   │    │  Edge   │    │  Edge   │    │  Edge   │              │
│  │ Location│    │ Location│    │ Location│    │ Location│              │
│  │ (Tokyo) │    │(London) │    │(N. VA)  │    │(Sydney) │              │
│  └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘              │
│       │               │               │               │                  │
│       └───────────────┴───────┬───────┴───────────────┘                  │
│                               │                                          │
│                               ▼                                          │
│                    ┌─────────────────────┐                              │
│                    │    CloudFront       │                              │
│                    │    Distribution     │                              │
│                    └──────────┬──────────┘                              │
│                               │                                          │
│                               ▼                                          │
│                    ┌─────────────────────┐                              │
│                    │    S3 Bucket        │                              │
│                    │    (Origin)         │                              │
│                    │    us-east-1        │                              │
│                    └─────────────────────┘                              │
└─────────────────────────────────────────────────────────────────────────┘
```

### Origin Access Control (OAC)

OAC is the modern way to secure S3 origins (replaces OAI).

**Benefits:**
- S3 bucket can remain private
- Only CloudFront can access the bucket
- Supports all S3 features (SSE-KMS, etc.)

### CloudFront Configuration

```yaml
Distribution Settings:
  Origin:
    - Domain: my-bucket.s3.us-east-1.amazonaws.com
    - Origin Access: Origin Access Control
    - OAC: Create new OAC
  
  Default Cache Behavior:
    - Viewer Protocol Policy: Redirect HTTP to HTTPS
    - Allowed HTTP Methods: GET, HEAD
    - Cache Policy: CachingOptimized
    
  Settings:
    - Price Class: Use All Edge Locations (or specific regions)
    - Alternate Domain Names: www.example.com
    - SSL Certificate: ACM certificate (us-east-1)
    - Default Root Object: index.html
```

### Cache Invalidation

When you update content, you may need to invalidate the cache:

```bash
# Invalidate specific file
aws cloudfront create-invalidation \
    --distribution-id EDFDVBD6EXAMPLE \
    --paths "/index.html"

# Invalidate all files
aws cloudfront create-invalidation \
    --distribution-id EDFDVBD6EXAMPLE \
    --paths "/*"
```

**Cost Note:** First 1,000 invalidation paths per month are free, then $0.005 per path.

**Best Practice:** Use versioned file names (e.g., `app.v2.js`) instead of invalidations.

---

## S3 Replication

### Cross-Region Replication (CRR)

Replicate objects to a bucket in a different region.

**Use Cases:**
- Disaster recovery
- Compliance (data in multiple regions)
- Latency reduction for global users

### Same-Region Replication (SRR)

Replicate objects to a bucket in the same region.

**Use Cases:**
- Log aggregation from multiple buckets
- Data sovereignty (keep copies in same region)
- Test/prod environment sync

### Replication Requirements

1. **Versioning enabled** on both source and destination
2. **IAM role** with permissions to replicate
3. **Bucket policy** on destination allowing replication

### Replication Configuration

```json
{
    "Role": "arn:aws:iam::123456789012:role/s3-replication-role",
    "Rules": [
        {
            "ID": "ReplicateAll",
            "Status": "Enabled",
            "Priority": 1,
            "Filter": {},
            "Destination": {
                "Bucket": "arn:aws:s3:::destination-bucket",
                "StorageClass": "STANDARD_IA"
            },
            "DeleteMarkerReplication": {
                "Status": "Enabled"
            }
        }
    ]
}
```

### What Gets Replicated?

| Replicated | Not Replicated |
|------------|----------------|
| New objects after enabling | Existing objects (use S3 Batch) |
| Object metadata | Objects in Glacier |
| Object tags | SSE-C encrypted objects |
| Object ACL updates | Lifecycle actions |
| Delete markers (if enabled) | Objects from other replication |

### Replication IAM Role

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetReplicationConfiguration",
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::source-bucket"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObjectVersionForReplication",
                "s3:GetObjectVersionAcl",
                "s3:GetObjectVersionTagging"
            ],
            "Resource": "arn:aws:s3:::source-bucket/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ReplicateObject",
                "s3:ReplicateDelete",
                "s3:ReplicateTags"
            ],
            "Resource": "arn:aws:s3:::destination-bucket/*"
        }
    ]
}
```

---

## Pre-Signed URLs

Pre-signed URLs grant temporary access to private S3 objects.

### Use Cases

- Allow users to download private files
- Allow users to upload files directly to S3
- Time-limited access to content

### Generate Pre-Signed URL (Python)

```python
import boto3
from botocore.config import Config

s3_client = boto3.client('s3', config=Config(signature_version='s3v4'))

# Generate download URL (valid for 1 hour)
url = s3_client.generate_presigned_url(
    'get_object',
    Params={
        'Bucket': 'my-bucket',
        'Key': 'private/document.pdf'
    },
    ExpiresIn=3600
)

# Generate upload URL
upload_url = s3_client.generate_presigned_url(
    'put_object',
    Params={
        'Bucket': 'my-bucket',
        'Key': 'uploads/user-file.jpg',
        'ContentType': 'image/jpeg'
    },
    ExpiresIn=3600
)
```

### Pre-Signed URL Security

- URL inherits permissions of the IAM entity that created it
- If the entity loses permissions, URL stops working
- Set appropriate expiration times
- Use HTTPS

---

## S3 Event Notifications

Trigger actions when objects are created, deleted, or modified.

### Supported Destinations

- **Lambda**: Process files, generate thumbnails
- **SQS**: Queue for processing
- **SNS**: Fan-out to multiple subscribers
- **EventBridge**: Complex event routing

### Event Types

```
s3:ObjectCreated:*
s3:ObjectCreated:Put
s3:ObjectCreated:Post
s3:ObjectCreated:Copy
s3:ObjectCreated:CompleteMultipartUpload

s3:ObjectRemoved:*
s3:ObjectRemoved:Delete
s3:ObjectRemoved:DeleteMarkerCreated

s3:ObjectRestore:*
s3:ReducedRedundancyLostObject
s3:Replication:*
```

### Example: Lambda Trigger for Image Processing

```json
{
    "LambdaFunctionConfigurations": [
        {
            "Id": "ProcessUploadedImages",
            "LambdaFunctionArn": "arn:aws:lambda:us-east-1:123456789012:function:ProcessImage",
            "Events": ["s3:ObjectCreated:*"],
            "Filter": {
                "Key": {
                    "FilterRules": [
                        {
                            "Name": "prefix",
                            "Value": "uploads/"
                        },
                        {
                            "Name": "suffix",
                            "Value": ".jpg"
                        }
                    ]
                }
            }
        }
    ]
}
```

---

## S3 Security Best Practices

### 1. Block Public Access (Default)

```json
{
    "BlockPublicAcls": true,
    "IgnorePublicAcls": true,
    "BlockPublicPolicy": true,
    "RestrictPublicBuckets": true
}
```

### 2. Enable Encryption

**Server-Side Encryption Options:**
- **SSE-S3**: AWS managed keys (default)
- **SSE-KMS**: Customer managed KMS keys
- **SSE-C**: Customer provided keys

```json
{
    "Rules": [
        {
            "ApplyServerSideEncryptionByDefault": {
                "SSEAlgorithm": "aws:kms",
                "KMSMasterKeyID": "arn:aws:kms:us-east-1:123456789012:key/xxx"
            },
            "BucketKeyEnabled": true
        }
    ]
}
```

### 3. Enable Access Logging

```json
{
    "LoggingEnabled": {
        "TargetBucket": "my-logs-bucket",
        "TargetPrefix": "s3-access-logs/my-bucket/"
    }
}
```

### 4. Use VPC Endpoints

Access S3 from private subnets without internet.

---

## Key Takeaways

1. **Choose storage class wisely** - Can save 70%+ on storage costs
2. **Use lifecycle policies** - Automate transitions and deletions
3. **Enable versioning** - Required for replication, protects against accidents
4. **CloudFront for websites** - HTTPS, caching, global distribution
5. **Pre-signed URLs** - Secure temporary access
6. **Event notifications** - Trigger serverless workflows
7. **Block public access** - Unless explicitly needed
8. **VPC Endpoints** - Save money, improve security

---

## Next Steps

Continue to: [Lab 1 - Production VPC](../labs/lab-01-production-vpc.md)
