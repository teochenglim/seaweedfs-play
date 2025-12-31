# SeaweedFS Deployment

## Installation

1. Create the S3 secret with IAM identities (includes "List" action for bucket listing):
```bash
kubectl apply -f s3-secret.yaml
```

2. Install or upgrade SeaweedFS with Helm:
```bash
helm upgrade --install seaweedfs seaweedfs/seaweedfs -f seaweedfs-values.yaml
```

**Note:** The default Helm chart creates a secret without the "List" action, which breaks bucket listing. That's why we create a custom secret with the "List" action included.

## S3 Access

The S3 API is available at port 8333. Two identities are configured:

### Admin User (Full Access)
- Access Key: `ioWO9dcyuUaecCDOb0ga`
- Secret Key: `HRuWFL1NnDgGFRf5281v9veWEHgjbDyusgYEJPNf`
- Permissions: Admin, Read, Write, List

### Read-Only User
- Access Key: `ZSsXl5Jeti3R8HJC6lxi`
- Secret Key: `UfsUo6ethRXwxtdaAVHG4uO6QC6aKKmHYVlATLVR`
- Permissions: Read, List

## Testing S3 Access

1. Port-forward the S3 service:
```bash
kubectl port-forward svc/seaweedfs-s3 8333:8333 &
```

2. Export AWS credentials (Admin):
```bash
export AWS_ACCESS_KEY_ID=ioWO9dcyuUaecCDOb0ga
export AWS_SECRET_ACCESS_KEY=HRuWFL1NnDgGFRf5281v9veWEHgjbDyusgYEJPNf
```

3. Test S3 operations:
```bash
# List buckets
aws --endpoint-url http://localhost:8333 s3 ls

# Create a bucket
aws --endpoint-url http://localhost:8333 s3 mb s3://test-bucket

# List files in bucket
aws --endpoint-url http://localhost:8333 s3 ls s3://test-bucket

# Upload a file
echo "Hello SeaweedFS" > test.txt
aws --endpoint-url http://localhost:8333 s3 cp test.txt s3://test-bucket/
```

### Using Read-Only Credentials

```bash
export AWS_ACCESS_KEY_ID=ZSsXl5Jeti3R8HJC6lxi
export AWS_SECRET_ACCESS_KEY=UfsUo6ethRXwxtdaAVHG4uO6QC6aKKmHYVlATLVR

# List buckets (works)
aws --endpoint-url http://localhost:8333 s3 ls

# Read files (works)
aws --endpoint-url http://localhost:8333 s3 cp s3://test-bucket/test.txt -

# Write will fail (read-only)
aws --endpoint-url http://localhost:8333 s3 cp test.txt s3://test-bucket/test2.txt
```