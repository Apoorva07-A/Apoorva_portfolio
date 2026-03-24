# 📦 Task 1 — Static Website (HTML + CSS + JS)
## Deploy on: AWS S3 + CloudFront

A personal portfolio site with no backend — pure HTML, CSS, and JavaScript.

---

## 📁 Files
```
static-website/
├── index.html   ← Main page
├── style.css    ← Styles
└── script.js    ← Interactions
```

---

## 🚀 Deployment Steps — AWS S3 Static Hosting

### Step 1: Create an S3 Bucket
1. Go to **AWS Console → S3 → Create Bucket**
2. Enter a **unique bucket name** (e.g., `my-portfolio-2025`)
3. Choose a **region** (e.g., `us-east-1`)
4. ❗ **Uncheck** "Block all public access"
5. Click **Create Bucket**

### Step 2: Enable Static Website Hosting
1. Click your bucket → go to **Properties** tab
2. Scroll to **Static website hosting** → click **Edit**
3. Enable it → set **Index document** to `index.html`
4. Click **Save changes**
5. Note the **Bucket website endpoint URL** at the bottom

### Step 3: Upload Files
1. Go to the **Objects** tab → click **Upload**
2. Upload: `index.html`, `style.css`, `script.js`
3. Click **Upload**

### Step 4: Set Bucket Policy (Make Public)
1. Go to the **Permissions** tab → **Bucket Policy** → **Edit**
2. Paste this policy (replace `YOUR-BUCKET-NAME`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

3. Click **Save changes**

### Step 5: Access Your Site
- Go back to **Properties → Static website hosting**
- Click the **Bucket website endpoint** link
- Your site is live! 🎉

---

## ⚡ Optional: Add CloudFront (CDN)
1. Go to **CloudFront → Create Distribution**
2. Origin domain → select your **S3 bucket website endpoint**
3. Default root object → `index.html`
4. Click **Create Distribution**
5. Wait ~5 mins → use the CloudFront URL (ends in `.cloudfront.net`)

---

## 💡 Key AWS Concepts Used
| Concept | Description |
|---|---|
| **S3 Bucket** | Object storage to hold your files |
| **Static Website Hosting** | Serve HTML/CSS/JS directly from S3 |
| **Bucket Policy** | JSON rules to control access |
| **CloudFront** | CDN to serve your site faster globally |
