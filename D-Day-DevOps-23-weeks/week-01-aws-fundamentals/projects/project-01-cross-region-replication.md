# Project: Cross-Region S3 Replication

## Objective

Build a production-grade cross-region replication setup for disaster recovery:
- Source bucket in primary region (us-east-1)
- Destination bucket in DR region (us-west-2)
- Versioning enabled on both buckets
- Replication of all objects including delete markers
- Lifecycle policies for cost optimization
- Monitoring and alerting

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                         PRIMARY REGION (us-east-1)                           │
│                                                                              │
│    ┌─────────────────────────────────────────────────────────────────────┐  │
│    │                     Source Bucket                                    │  │
│    │                     app-data-primary                                 │  │
│    │                                                                      │  │
│    │  Features:                                                           │  │
│    │  - Versioning enabled                                               │  │
│    │  - Server-side encryption (SSE-S3)                                  │  │
│    │  - Lifecycle policy for old versions                                │  │
│    │  - Replication rule enabled                                         │  │
│    │                                                                      │  │
│    └──────────────────────────────┬──────────────────────────────────────┘  │
│                                   │                                          │
│                                   │ Cross-Region Replication                 │
│                                   │ (Asynchronous)                           │
│                                   │                                          │
└───────────────────────────────────┼──────────────────────────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────┼──────────────────────────────────────────┐
│                                   │                                          │
│                         DR REGION (us-west-2)                                │
│                                   │                                          │
│    ┌──────────────────────────────▼──────────────────────────────────────┐  │
│    │                     Destination Bucket                               │  │
│    │                     app-data-dr                                      │  │
│    │                                                                      │  │
│    │  Features:                                                           │  │
│    │  - Versioning enabled                                               │  │
│    │  - Server-side encryption (SSE-S3)                                  │  │
│    │  - Lifecycle policy (transition to cheaper storage)                 │  │
│    │  - Read-only replica for DR                                         │  │
│    │                                                                      │  │
│    └─────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────────────┐
                    │         IAM Replication Role         │
                    │                                      │
                    │  - Read from source bucket          │
                    │  - Write to destination bucket      │
                    │  - Replicate object tags            │
                    │  - Replicate delete markers         │
                    └─────────────────────────────────────┘
```

---

## Prerequisites

- AWS Account with permissions for S3, IAM
- AWS CLI configured
- Completed Week 1 theory and labs

---

## Part 1: Create Source Bucket (Primary Region)

### Step 1.1: Create the Bucket

```bash
# Set variables
export PRIMARY_REGION="us-east-1"
export DR_REGION="us-west-2"
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export SOURCE_BUCKET="app-data-primary-${ACCOUNT_ID}"
export DEST_BUCKET="app-data-dr-${ACCOUNT_ID}"

# Create source bucket
aws s3api create-bucket \
    --bucket $SOURCE_BUCKET \
    --region $PRIMARY_REGION

echo "Created source bucket: $SOURCE_BUCKET"
```

### Step 1.2: Enable Versioning

```bash
aws s3api put-bucket-versioning \
    --bucket $SOURCE_BUCKET \
    --versioning-configuration Status=Enabled

# Verify
aws s3api get-bucket-versioning --bucket $SOURCE_BUCKET
```

### Step 1.3: Enable Server-Side Encryption

```bash
aws s3api put-bucket-encryption \
    --bucket $SOURCE_BUCKET \
    --server-side-encryption-configuration '{
        "Rules": [
            {
                "ApplyServerSideEncryptionByDefault": {
                    "SSEAlgorithm": "AES256"
                },
                "BucketKeyEnabled": true
            }
        ]
    }'
```

### Step 1.4: Block Public Access

```bash
aws s3api put-public-access-block \
    --bucket $SOURCE_BUCKET \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

---

## Part 2: Create Destination Bucket (DR Region)

### Step 2.1: Create the Bucket

```bash
# Create destination bucket in DR region
aws s3api create-bucket \
    --bucket $DEST_BUCKET \
    --region $DR_REGION \
    --create-bucket-configuration LocationConstraint=$DR_REGION

echo "Created destination bucket: $DEST_BUCKET"
```

### Step 2.2: Enable Versioning (Required for Replication)

```bash
aws s3api put-bucket-versioning \
    --bucket $DEST_BUCKET \
    --region $DR_REGION \
    --versioning-configuration Status=Enabled
```

### Step 2.3: Enable Encryption and Block Public Access

```bash
# Encryption
aws s3api put-bucket-encryption \
    --bucket $DEST_BUCKET \
    --region $DR_REGION \
    --server-side-encryption-configuration '{
        "Rules": [
            {
                "ApplyServerSideEncryptionByDefault": {
                    "SSEAlgorithm": "AES256"
                },
                "BucketKeyEnabled": true
            }
        ]
    }'

# Block public access
aws s3api put-public-access-block \
    --bucket $DEST_BUCKET \
    --region $DR_REGION \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

---

## Part 3: Create IAM Role for Replication

### Step 3.1: Create Trust Policy

```bash
cat > replication-trust-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "s3.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
EOF
```

### Step 3.2: Create Permission Policy

```bash
cat > replication-permission-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "SourceBucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:GetReplicationConfiguration",
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::${SOURCE_BUCKET}"
        },
        {
            "Sid": "SourceObjectPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:GetObjectVersionForReplication",
                "s3:GetObjectVersionAcl",
                "s3:GetObjectVersionTagging"
            ],
            "Resource": "arn:aws:s3:::${SOURCE_BUCKET}/*"
        },
        {
            "Sid": "DestinationBucketPermissions",
            "Effect": "Allow",
            "Action": [
                "s3:ReplicateObject",
                "s3:ReplicateDelete",
                "s3:ReplicateTags"
            ],
            "Resource": "arn:aws:s3:::${DEST_BUCKET}/*"
        }
    ]
}
EOF
```

### Step 3.3: Create the IAM Role

```bash
# Create role
aws iam create-role \
    --role-name S3ReplicationRole \
    --assume-role-policy-document file://replication-trust-policy.json

# Attach permission policy
aws iam put-role-policy \
    --role-name S3ReplicationRole \
    --policy-name S3ReplicationPolicy \
    --policy-document file://replication-permission-policy.json

# Get role ARN
export REPLICATION_ROLE_ARN=$(aws iam get-role --role-name S3ReplicationRole --query 'Role.Arn' --output text)
echo "Replication Role ARN: $REPLICATION_ROLE_ARN"
```

---

## Part 4: Configure Replication Rule

### Step 4.1: Create Replication Configuration

```bash
cat > replication-config.json << EOF
{
    "Role": "${REPLICATION_ROLE_ARN}",
    "Rules": [
        {
            "ID": "ReplicateEverything",
            "Status": "Enabled",
            "Priority": 1,
            "Filter": {},
            "Destination": {
                "Bucket": "arn:aws:s3:::${DEST_BUCKET}",
                "StorageClass": "STANDARD"
            },
            "DeleteMarkerReplication": {
                "Status": "Enabled"
            }
        }
    ]
}
EOF
```

### Step 4.2: Apply Replication Configuration

```bash
aws s3api put-bucket-replication \
    --bucket $SOURCE_BUCKET \
    --replication-configuration file://replication-config.json

# Verify
aws s3api get-bucket-replication --bucket $SOURCE_BUCKET
```

---

## Part 5: Configure Lifecycle Policies

### Step 5.1: Source Bucket Lifecycle (Clean Up Old Versions)

```bash
cat > source-lifecycle.json << EOF
{
    "Rules": [
        {
            "ID": "CleanupOldVersions",
            "Status": "Enabled",
            "Filter": {},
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
            "AbortIncompleteMultipartUpload": {
                "DaysAfterInitiation": 7
            }
        }
    ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
    --bucket $SOURCE_BUCKET \
    --lifecycle-configuration file://source-lifecycle.json
```

### Step 5.2: Destination Bucket Lifecycle (Cost Optimization for DR)

```bash
cat > dest-lifecycle.json << EOF
{
    "Rules": [
        {
            "ID": "DRCostOptimization",
            "Status": "Enabled",
            "Filter": {},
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
            "NoncurrentVersionTransitions": [
                {
                    "NoncurrentDays": 7,
                    "StorageClass": "GLACIER"
                }
            ],
            "NoncurrentVersionExpiration": {
                "NoncurrentDays": 180
            }
        }
    ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
    --bucket $DEST_BUCKET \
    --region $DR_REGION \
    --lifecycle-configuration file://dest-lifecycle.json
```

---

## Part 6: Test Replication

### Step 6.1: Create Test Files

```bash
# Create test directory
mkdir -p ~/replication-test
cd ~/replication-test

# Create test files
echo "Test file 1 - $(date)" > test1.txt
echo "Test file 2 - $(date)" > test2.txt
echo '{"key": "value", "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"}' > data.json

# Create a subdirectory with files
mkdir -p logs
echo "Log entry 1" > logs/app.log
echo "Log entry 2" > logs/error.log
```

### Step 6.2: Upload to Source Bucket

```bash
# Upload files
aws s3 sync ~/replication-test s3://$SOURCE_BUCKET/

# List source bucket
echo "Source bucket contents:"
aws s3 ls s3://$SOURCE_BUCKET/ --recursive
```

### Step 6.3: Verify Replication

```bash
# Wait a few seconds for replication
echo "Waiting for replication..."
sleep 10

# List destination bucket
echo "Destination bucket contents:"
aws s3 ls s3://$DEST_BUCKET/ --recursive --region $DR_REGION

# Compare file counts
SOURCE_COUNT=$(aws s3 ls s3://$SOURCE_BUCKET/ --recursive | wc -l)
DEST_COUNT=$(aws s3 ls s3://$DEST_BUCKET/ --recursive --region $DR_REGION | wc -l)

echo "Source bucket objects: $SOURCE_COUNT"
echo "Destination bucket objects: $DEST_COUNT"
```

### Step 6.4: Test Version Replication

```bash
# Update a file (creates new version)
echo "Updated content - $(date)" > ~/replication-test/test1.txt
aws s3 cp ~/replication-test/test1.txt s3://$SOURCE_BUCKET/test1.txt

# Wait for replication
sleep 10

# Check versions in source
echo "Source bucket versions:"
aws s3api list-object-versions --bucket $SOURCE_BUCKET --prefix test1.txt \
    --query 'Versions[*].[Key,VersionId,LastModified]' --output table

# Check versions in destination
echo "Destination bucket versions:"
aws s3api list-object-versions --bucket $DEST_BUCKET --prefix test1.txt \
    --region $DR_REGION \
    --query 'Versions[*].[Key,VersionId,LastModified]' --output table
```

### Step 6.5: Test Delete Marker Replication

```bash
# Delete a file (creates delete marker)
aws s3 rm s3://$SOURCE_BUCKET/test2.txt

# Wait for replication
sleep 10

# Check delete markers in source
echo "Source bucket delete markers:"
aws s3api list-object-versions --bucket $SOURCE_BUCKET --prefix test2.txt \
    --query 'DeleteMarkers[*].[Key,VersionId,LastModified]' --output table

# Check delete markers in destination
echo "Destination bucket delete markers:"
aws s3api list-object-versions --bucket $DEST_BUCKET --prefix test2.txt \
    --region $DR_REGION \
    --query 'DeleteMarkers[*].[Key,VersionId,LastModified]' --output table
```

---

## Part 7: Monitor Replication

### Step 7.1: Check Replication Metrics

```bash
# Get replication metrics (requires S3 Replication Time Control for detailed metrics)
aws s3api head-object \
    --bucket $SOURCE_BUCKET \
    --key test1.txt \
    --query 'ReplicationStatus'
```

### Step 7.2: Create CloudWatch Alarm for Replication Failures

```bash
# Create SNS topic for alerts
aws sns create-topic --name s3-replication-alerts --region $PRIMARY_REGION
export SNS_TOPIC_ARN=$(aws sns list-topics --query "Topics[?contains(TopicArn, 's3-replication-alerts')].TopicArn" --output text)

# Subscribe your email
aws sns subscribe \
    --topic-arn $SNS_TOPIC_ARN \
    --protocol email \
    --notification-endpoint your-email@example.com

# Note: You'll need to confirm the subscription via email
```

---

## Part 8: Disaster Recovery Simulation

### Step 8.1: Simulate Primary Region Failure

```bash
echo "=== Simulating Primary Region Failure ==="
echo "In a real DR scenario, you would:"
echo "1. Detect the failure (monitoring/alerting)"
echo "2. Update DNS to point to DR region"
echo "3. Promote DR bucket to primary"
echo ""

# Verify DR bucket has all data
echo "DR Bucket Contents:"
aws s3 ls s3://$DEST_BUCKET/ --recursive --region $DR_REGION

# Verify data integrity
echo ""
echo "Verifying data integrity..."
aws s3 cp s3://$DEST_BUCKET/data.json - --region $DR_REGION
```

### Step 8.2: Access Data from DR Region

```bash
# Download file from DR bucket
aws s3 cp s3://$DEST_BUCKET/test1.txt ~/dr-recovery-test.txt --region $DR_REGION

# Verify content
echo "Recovered file content:"
cat ~/dr-recovery-test.txt
```

---

## Part 9: Replication Metrics Dashboard (Optional)

### Step 9.1: Enable S3 Replication Metrics

For detailed replication metrics, you can enable S3 Replication Time Control (RTC):

```bash
# Update replication configuration with metrics
cat > replication-config-with-metrics.json << EOF
{
    "Role": "${REPLICATION_ROLE_ARN}",
    "Rules": [
        {
            "ID": "ReplicateEverythingWithMetrics",
            "Status": "Enabled",
            "Priority": 1,
            "Filter": {},
            "Destination": {
                "Bucket": "arn:aws:s3:::${DEST_BUCKET}",
                "StorageClass": "STANDARD",
                "Metrics": {
                    "Status": "Enabled",
                    "EventThreshold": {
                        "Minutes": 15
                    }
                }
            },
            "DeleteMarkerReplication": {
                "Status": "Enabled"
            }
        }
    ]
}
EOF

# Note: Replication Time Control has additional costs
# Only enable if you need SLA guarantees
```

---

## Verification Checklist

- [ ] Source bucket created with versioning enabled
- [ ] Destination bucket created with versioning enabled
- [ ] Both buckets have encryption enabled
- [ ] Both buckets have public access blocked
- [ ] IAM replication role created with correct permissions
- [ ] Replication rule configured and enabled
- [ ] Lifecycle policies configured on both buckets
- [ ] Test files uploaded to source bucket
- [ ] Files replicated to destination bucket
- [ ] New versions replicated correctly
- [ ] Delete markers replicated correctly
- [ ] DR bucket accessible and data intact

---

## Cost Analysis

### Replication Costs

| Component | Cost |
|-----------|------|
| S3 Replication | $0.015 per GB replicated |
| PUT requests (destination) | $0.005 per 1,000 requests |
| Storage (destination) | Same as source storage class |
| Data transfer (cross-region) | $0.02 per GB |

### Cost Optimization Tips

1. **Use lifecycle policies** to transition old versions to cheaper storage
2. **Filter replication** to only replicate critical data
3. **Use S3 Intelligent-Tiering** for unpredictable access patterns
4. **Monitor replication metrics** to avoid unnecessary data transfer

### Example Monthly Cost (10 GB data, 1000 objects)

```
Initial replication: 10 GB × $0.015 = $0.15
Data transfer: 10 GB × $0.02 = $0.20
Storage (destination): 10 GB × $0.023 = $0.23
PUT requests: 1000 × $0.005/1000 = $0.005

Total initial: ~$0.59
Monthly ongoing (storage only): ~$0.46
```

---

## Cleanup

```bash
# 1. Delete replication configuration
aws s3api delete-bucket-replication --bucket $SOURCE_BUCKET

# 2. Delete all objects and versions from source bucket
aws s3api list-object-versions --bucket $SOURCE_BUCKET --output json | \
    jq -r '.Versions[]? | "--key \"\(.Key)\" --version-id \(.VersionId)"' | \
    xargs -L1 aws s3api delete-object --bucket $SOURCE_BUCKET

aws s3api list-object-versions --bucket $SOURCE_BUCKET --output json | \
    jq -r '.DeleteMarkers[]? | "--key \"\(.Key)\" --version-id \(.VersionId)"' | \
    xargs -L1 aws s3api delete-object --bucket $SOURCE_BUCKET

# 3. Delete all objects and versions from destination bucket
aws s3api list-object-versions --bucket $DEST_BUCKET --region $DR_REGION --output json | \
    jq -r '.Versions[]? | "--key \"\(.Key)\" --version-id \(.VersionId)"' | \
    xargs -L1 aws s3api delete-object --bucket $DEST_BUCKET --region $DR_REGION

aws s3api list-object-versions --bucket $DEST_BUCKET --region $DR_REGION --output json | \
    jq -r '.DeleteMarkers[]? | "--key \"\(.Key)\" --version-id \(.VersionId)"' | \
    xargs -L1 aws s3api delete-object --bucket $DEST_BUCKET --region $DR_REGION

# 4. Delete buckets
aws s3api delete-bucket --bucket $SOURCE_BUCKET
aws s3api delete-bucket --bucket $DEST_BUCKET --region $DR_REGION

# 5. Delete IAM role
aws iam delete-role-policy --role-name S3ReplicationRole --policy-name S3ReplicationPolicy
aws iam delete-role --role-name S3ReplicationRole

# 6. Delete SNS topic (if created)
aws sns delete-topic --topic-arn $SNS_TOPIC_ARN

# 7. Clean up local files
rm -rf ~/replication-test
rm -f replication-*.json source-lifecycle.json dest-lifecycle.json
```

---

## Key Takeaways

1. **Versioning is required** for both source and destination buckets
2. **Replication is asynchronous** - there's a delay (usually seconds to minutes)
3. **Existing objects are NOT replicated** - only new objects after enabling replication
4. **Delete markers can be replicated** - enable this for true DR
5. **Lifecycle policies** help manage costs in both buckets
6. **IAM role permissions** must be precise for security
7. **Cross-region data transfer costs** can add up - plan accordingly

---

## Next Steps

Congratulations! You've completed Week 1. You now understand:
- VPC architecture and networking
- IAM roles, policies, and security
- S3 storage classes, lifecycle policies, and replication
- CloudFront CDN configuration

Continue to: [Week 2 - Running 2-Tier Apps on AWS](../../week-02-two-tier-apps/README.md)
