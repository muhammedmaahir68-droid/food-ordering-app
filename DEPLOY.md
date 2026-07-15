# Deploying Chaat Corner to AWS S3

Static HTML/CSS/JS, no build step, no backend — checkout works entirely
through a WhatsApp deep link, so there's nothing to host besides these files.

## Before you deploy

Open `index.html` and set your real WhatsApp business number near the top
of the `<script>` block:

```js
const WHATSAPP_NUMBER = "919999999999"; // country code + number, no + or spaces
```

Also update the menu items, prices, and shop name to match your actual business.

## Option A — S3 only (quick, HTTP)

```bash
BUCKET_NAME="chaat-corner-2026"   # must be globally unique
REGION="ap-south-1"                # Mumbai

aws s3api create-bucket \
  --bucket "$BUCKET_NAME" \
  --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION"

aws s3api put-public-access-block \
  --bucket "$BUCKET_NAME" \
  --public-access-block-configuration \
  "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

cat > bucket-policy.json <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::${BUCKET_NAME}/*"
  }]
}
POLICY
aws s3api put-bucket-policy --bucket "$BUCKET_NAME" --policy file://bucket-policy.json

aws s3 website "s3://$BUCKET_NAME/" \
  --index-document index.html \
  --error-document error.html

aws s3 sync . "s3://$BUCKET_NAME" \
  --exclude "*.md" --exclude "bucket-policy.json"

echo "http://$BUCKET_NAME.s3-website.$REGION.amazonaws.com"
```

## Option B — S3 + CloudFront (HTTPS + CDN + custom domain)

Keep the bucket private, then in the AWS Console:

1. **CloudFront → Create Distribution** — origin: your bucket (REST endpoint),
   Origin Access Control (OAC), default root object `index.html`,
   redirect HTTP to HTTPS.
2. **Custom error responses**: 403 → `/index.html` (200), 404 → `/error.html` (404).
3. Optional custom domain via ACM (us-east-1) + your DNS provider.

Redeploy after edits:

```bash
aws s3 sync . "s3://$BUCKET_NAME" --exclude "*.md"
aws cloudfront create-invalidation --distribution-id YOUR_DIST_ID --paths "/*"
```
