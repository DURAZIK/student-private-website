# Student Private S3 + CloudFront Project  
**Author:** Isaac Elijah  
**Date:** October 2025  
**AWS Services Used:** Amazon S3, CloudFront, ACM (SSL), Route 53 (optional)  

---

## Project Overview
This project demonstrates how to **securely serve private content stored in Amazon S3 using Amazon CloudFront**.  
Instead of making the S3 bucket public, CloudFront is configured to act as a secure intermediary, ensuring users can only access the content via CloudFront while the S3 bucket remains private.

---

## Objectives
By completing this project, you will have learned how to:
- Create and configure a **private Amazon S3 bucket**.  
- Upload objects (HTML and image files).  
- Configure a **CloudFront distribution** linked to the private S3 bucket.  
- Securely view bucket objects through the **CloudFront URL**.

---

##  Step-by-Step Implementation

### **Task 1: Create a Private S3 Bucket**
- **Bucket Name:** `student-private-bucket-isaacelijah`  
- **Region:** `us-east-1 (N. Virginia)`  
- **Public Access:** All public access **blocked**  
- **Uploaded Objects:**
  - `index.html` – main page  
  - `images.png` – logo or image file  

 *Verification:*  
When trying to open the S3 object link directly (`https://student-private-bucket-isaacelijah.s3.amazonaws.com/images.png`), it returned an **AccessDenied** XML error — confirming that the bucket is private.

---

### **Task 2: Configure CloudFront Distribution**
- **Distribution Name:** `student-private-distribution`  
- **Distribution ID:** `EZTVV4RLNUES5`  
- **Domain Name:** `d30qterbc95zk8.cloudfront.net`  
- **Origin Domain:** `student-private-bucket-isaacelijah.s3.us-east-1.amazonaws.com`  
- **Origin Access:** Configured via **Origin Access Identity (OAI)** to allow CloudFront-only access  
- **Default Root Object:** `index.html`  
- **Supported HTTP Versions:** HTTP/1.1, HTTP/2, HTTP/3  
- **Price Class:** North America & Europe  
- **IPv6:** Enabled  
- **Description:** `static website for student-private-bucket-isaacelijah`  

*Result:*  
After deployment, CloudFront successfully served the files from the private bucket.

---

### **Task 3: Test CloudFront Access**
| Test | URL | Result |
|------|------|--------|
| CloudFront HTML | `https://d30qterbc95zk8.cloudfront.net/index.html` | ✅ Successfully loaded |
| CloudFront Image | `https://d30qterbc95zk8.cloudfront.net/images.png` | ✅ Successfully loaded |
| Direct S3 Link | `https://student-private-bucket-isaacelijah.s3.amazonaws.com/images.png` | ❌ Access Denied (Private Bucket) |

 *Explanation:*  
The files were loaded correctly via CloudFront but blocked when accessed directly from S3, proving that CloudFront acts as a **secure content gateway**.

---


## 🧱 Screenshots
1. `s3_bucket_private.png` – Proof of private S3 bucket (Public access blocked)  
2. `s3_uploaded_objects.png` – Uploaded files (index.html and images.png)  
3. `cloudfront_distribution.png` – CloudFront configuration summary  
4. `cloudfront_oai_config.png` – Origin Access Identity settings  
5. `cloudfront_access_success.png` – Object accessed successfully via CloudFront  
6. `s3_access_denied.png` – Access denied when trying to open S3 object directly   

---


## Issues & Troubleshooting
| Issue | Cause | Solution |
|--------|--------|-----------|
| **AccessDenied error** | Tried accessing object directly from S3 | Access objects only via CloudFront URL |
| **SSL Certificate Pending** | DNS records not propagated | Wait 30–60 minutes or verify DNS setup |
| **CloudFront Cache Not Updating** | Cached older content | Created an invalidation request (`/*`) to refresh cache |

---

##  Conclusion
This project successfully demonstrates how to:
- Securely store and serve files using **Amazon S3 (private)** and **CloudFront**.  
- Restrict public access using **Origin Access Identity (OAI)**.  
- Optionally configure **SSL certificates and custom domains** for HTTPS.  

Final Verification: 
All required tasks — S3 setup, CloudFront distribution, secure access test — have been completed successfully.  

---

**© 2025 Isaac Elijah — AWS Private S3 + CloudFront Project**
