# AWS IAM & EC2 – Web Server Deployment

A hands-on learning project covering IAM fundamentals, EC2 provisioning, Security Groups, Linux administration, and static website hosting.

## Project status
This repository contains the website source and deployment guide. Update the evidence section only after you complete the corresponding AWS steps. Do not claim an EC2 deployment until you have tested the actual EC2 public IP.

## Technologies
- AWS IAM
- Amazon EC2
- Amazon Linux 2023
- EC2 Security Groups
- Apache HTTP Server
- HTML and CSS

## Files
- `index.html` – static project landing page
- `commands.txt` – example commands for the EC2 host
- `screenshots/` – add your own screenshots after completing the AWS setup

## EC2 deployment
1. Launch an Amazon Linux 2023 EC2 instance.
2. Create a Security Group with SSH (22) restricted to your IP and HTTP (80) open for the website.
3. Connect using EC2 Instance Connect or SSH.
4. Install and start Apache using the commands in `commands.txt`.
5. Copy `index.html` to `/var/www/html/index.html`.
6. Open `http://YOUR_EC2_PUBLIC_IPV4` and verify the page.

## GitHub Pages preview
You can also publish this static HTML as a GitHub Pages preview:
1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Use the URL GitHub Pages displays after deployment.

Note: GitHub Pages is a static preview and does not prove that the page is hosted on EC2. Keep the EC2 URL separate in your project evidence.

## Security
- Never commit `.pem` private keys, AWS access keys, passwords, or `.env` files.
- Restrict SSH access to your own IP.
- Use least-privilege IAM permissions.
- Check AWS billing and terminate resources when no longer needed.

## Evidence to add
Add genuine screenshots of:
- IAM user/group or policy configuration (hide sensitive information)
- EC2 instance in running state
- Security Group inbound rules
- Successfully opened website

## Author
G. Rama Krishna Reddy
