# AWS-static-website-hosting
Hosting a static website using Amazon S3 and Amazon CloudFront for scalable and secure content delivery.

## Project Overview

This project demonstrates how to deploy and host a static website using **Amazon S3 and Amazon CloudFront** with Origin Access Control (OAC).

The website is built using HTML and CSS, stored in a private Amazon S3 bucket, and delivered globally through Amazon CloudFront over HTTPS.

The main objective of this project is to understand secure static website hosting, CDN configuration, origin access control, and content delivery using AWS services.

## Architecture Diagram

 AWS Static Website Architecture
<img width="1672" height="716" alt="WhatsApp Image 2026-12-18 at 8 43 26 PM" src="https://github.com/user-attachments/assets/c0c7495f-4882-4fa5-9b7b-b5ba802ef647" />


### Architecture Workflow

1. A user accesses the website through a web browser.
2. Amazon CloudFront receives the HTTPS request.
3. CloudFront retrieves website content from the private S3 bucket.
4. Origin Access Control (OAC) securely authenticates requests between CloudFront and S3.
5. Amazon S3 provides the requested HTML, CSS, and other static files.
6. CloudFront delivers the content to the user.

## AWS Services and Technologies Used

| Technology | Purpose |
|---|---|
| Amazon S3 | Stores website files |
| Amazon CloudFront | Global content delivery network |
| Origin Access Control (OAC) | Secures access to the private S3 origin |
| AWS Bucket Policy | Grants CloudFront permission to read S3 objects |
| HTTPS | Secures communication |
| HTML5 | Website structure |
| CSS3 | Website styling |

## Project Features

- Static website developed using HTML and CSS.
- Website files stored in Amazon S3.
- Private S3 bucket configuration.
- CloudFront distribution for global content delivery.
- Origin Access Control (OAC) for secure S3 access.
- HTTPS redirection through CloudFront.
- Default root object configuration (`index.html`).
- CloudFront cache invalidation for website updates.

## Project Implementation

### Step 1: Create Static Website

Created a static website using HTML5 and CSS3.

Files:
- `index.html`
- `style.css`

### Step 2: Create Amazon S3 Bucket

- Created an S3 general purpose bucket.
- Selected the Asia Pacific (Mumbai) region.
- Kept Block Public Access enabled.
- Configured bucket ownership with ACLs disabled.
- Used default S3-managed encryption (SSE-S3).

### Step 3: Upload Website Files

Uploaded the following files to the S3 bucket:

- `index.html`
- `style.css`

The bucket was kept private.

### Step 4: Configure Amazon CloudFront

- Created a CloudFront distribution.
- Configured the Amazon S3 bucket as the origin.
- Configured the default root object as `index.html`.
- Configured the viewer protocol policy to redirect HTTP to HTTPS.

### Step 5: Configure Origin Access Control (OAC)

- Configured Origin Access Control for the S3 origin.
- Used signed requests to authenticate CloudFront origin requests.
- Updated the S3 bucket policy to allow the CloudFront distribution to access website objects.
- Kept S3 Block Public Access enabled.

### Step 6: Test Website Deployment

Verified website accessibility using the CloudFront distribution domain name.

Tested:
- Website loading.
- HTML content.
- CSS styling.
- HTTPS connectivity.
- CloudFront-to-S3 access.

### Step 7: CloudFront Cache Invalidation

Used CloudFront invalidation to refresh cached website content after updating website files.

## Screenshots

### 1. Website Homepage

  Website Homepage
<img width="1916" height="987" alt="Screenshot 2026-12-18 145108" src="https://github.com/user-attachments/assets/8129d298-9cb7-49f7-80c8-4f4dfd452588" />
<img width="1917" height="973" alt="Screenshot 2026-12-18 145135" src="https://github.com/user-attachments/assets/3ac1206a-2d66-4e23-bd4f-2ab2b41ba2cf" />


### 2. Amazon S3 Bucket

  S3 Bucket
<img width="1743" height="633" alt="Screenshot 2026-12-18 144450" src="https://github.com/user-attachments/assets/568ea93c-dbe0-4ff6-a6f9-e1dbca578443" />


### 3. Uploaded Website Files

  S3 Uploaded Files
<img width="1890" height="961" alt="Screenshot 2026-12-18 132106" src="https://github.com/user-attachments/assets/be299162-3925-40ff-8d21-145f489b13ac" />
  


### 4. S3 Bucket Permissions

  S3 Permissions
<img width="1691" height="948" alt="Screenshot 2026-12-18 144549" src="https://github.com/user-attachments/assets/d98aa803-9fba-475f-a322-ca59c28138d1" />


### 5. CloudFront Distribution

  CloudFront Distribution
<img width="1753" height="385" alt="Screenshot 2026-12-18 144638" src="https://github.com/user-attachments/assets/a4ea68fb-3826-4fa9-9816-da425c3c9089" />


### 6. CloudFront Origin and OAC Configuration

  CloudFront OAC
<img width="1753" height="385" alt="Screenshot 2026-12-18 144638" src="https://github.com/user-attachments/assets/667c62dd-df94-4a3e-ab3f-7c912541e4bb" />
  

### AWS CloudFront Distribution & Origin Configuration
<img width="1917" height="967" alt="Screenshot 2026-12-18 144845" src="https://github.com/user-attachments/assets/597c838d-3fc9-46d2-8146-cf102b6c695e" />
<img width="1856" height="848" alt="Screenshot 2026-12-18 144938" src="https://github.com/user-attachments/assets/1aaa368e-468d-4970-8e3d-ff9ff3f4d1d8" />


## Key Learnings

Through this hands-on project, I gained practical experience in:

- Creating and configuring Amazon S3 buckets.
- Understanding private object storage.
- Configuring Amazon CloudFront distributions.
- Implementing Origin Access Control (OAC).
- Managing S3 bucket policies.
- Understanding CDN and caching concepts.
- Configuring HTTPS redirection.
- Performing CloudFront cache invalidation.
- Deploying static websites using AWS services.

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| S3 bucket access permissions | Configured the correct CloudFront OAC bucket policy |
| Invalid bucket policy resource | Corrected the S3 bucket ARN |
| Secure origin access | Used CloudFront Origin Access Control |
| Website content updates | Used CloudFront cache invalidation |

## Project Cleanup

After completing the deployment and testing:

- Disabled and deleted the CloudFront distribution when no longer needed.
- Removed uploaded S3 objects.
- Deleted the S3 bucket when no longer required.
- Checked AWS Billing and Cost Explorer for remaining charges.

## Future Improvements

- Automate website deployment using GitHub Actions.
- Configure a custom domain using Amazon Route 53.
- Add an SSL/TLS certificate using AWS Certificate Manager.
- Implement automated cache invalidation through CI/CD.

## Author

**Omkar Mane**

Aspiring Cloud & DevOps Engineer


⭐ If you find this project useful, consider giving this repository a star.
