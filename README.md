Key Components
Virtual Machine: The compute resource that hosts your web server software (IIS, Apache, Nginx, etc.)
Virtual Network (VNet): Provides network isolation and connectivity for your VM
Network Security Group (NSG): Acts as a firewall to control inbound and outbound traffic
Public IP Address: Allows internet access to your web server
Storage: Managed disks for OS and data storage

Basic Setup Steps
First, create a resource group to organize your resources. Then provision a VM by selecting your preferred operating system (Windows Server or Linux),
size, and region. Configure the networking by assigning the VM to a VNet and subnet, then attach a public IP address and configure NSG rules to allow
HTTP (port 80) and HTTPS (port 443) traffic.

After deployment, connect to your VM via RDP (Windows) or SSH (Linux) and install your web server software.
Configure the server, deploy your web application, and test accessibility through the public IP address.

Best Practices
Consider using Azure Load Balancer or Application Gateway for distributing traffic across multiple VMs. Implement VM Scale Sets for automatic scaling based on demand. Enable Azure Backup for disaster recovery, 
use Azure Monitor for performance tracking, and keep your OS and web server software updated with security patches.

Cost Considerations
Costs vary based on VM size, storage type, bandwidth usage, and uptime. 
Consider using reserved instances for predictable workloads to reduce costs, and remember to stop or deallocate VMs when not in use for development/testing environments.

with Nginx
Nginx is a high-performance, lightweight web server and reverse proxy that's ideal for serving static content,
load balancing, and handling high concurrent connections on Azure Virtual Machines.

Prerequisites
Active Azure subscription
Basic understanding of Linux and command-line operations
SSH client for remote access

Architecture Components
Azure VM: Ubuntu or CentOS-based virtual machine to host Nginx
Public IP: Static IP address for consistent access to your web server
NSG Rules: Security rules allowing SSH (22), HTTP (80), and HTTPS (443)
Managed Disk: SSD storage for OS and web content


Deployment Steps
Create the Virtual Machine: In the Azure Portal, create a new Ubuntu Server VM (20.04 LTS or later recommended). Choose an appropriate size like Standard_B2s for basic workloads. Configure authentication using SSH keys for enhanced security, and ensure a public IP is assigned.

Configure Network Security: Set up NSG rules to allow inbound traffic on ports 22 (SSH), 80 (HTTP), and 443 (HTTPS). Restrict SSH access to your IP address for security.

Connect and Update System: SSH into your VM and update the package repository with sudo apt update && sudo apt upgrade -y.

Install Nginx: Install Nginx using sudo apt install nginx -y, then enable it to start on boot with sudo systemctl enable nginx and start the service with sudo systemctl start nginx.

Configure Nginx: Edit the default configuration file at /etc/nginx/sites-available/default or create custom server blocks for multiple sites. Place your web content in /var/www/html/ or create custom directories. Test your configuration with sudo nginx -t before reloading.

Deploy Your Application: Upload your website files via SCP, SFTP, or Git. Set appropriate permissions with sudo chown -R www-data:www-data /var/www/html/.

Test Access: Navigate to your VM's public IP address in a browser to verify Nginx is serving your content.

SSL/TLS Configuration
For production environments, secure your site with Let's Encrypt certificates. Install Certbot with sudo apt install certbot python3-certbot-nginx, then run sudo certbot --nginx -d yourdomain.com to automatically configure HTTPS.
Performance Optimization
Enable gzip compression in your Nginx configuration to reduce bandwidth usage. Configure caching headers for static assets and adjust worker processes based on your VM's CPU cores. Consider using Nginx as a reverse proxy for application servers running Node.js, Python, or other backends.
Monitoring and Maintenance
Use Azure Monitor to track VM performance metrics like CPU, memory, and disk usage. Enable Nginx access and error logs located at /var/log/nginx/ for troubleshooting. Set up automated backups using Azure Backup services and keep Nginx updated with sudo apt update && sudo apt upgrade nginx.

Common Nginx Commands
Check status: sudo systemctl status nginx
Restart: sudo systemctl restart nginx
Reload config: sudo systemctl reload nginx
Test configuration: sudo nginx -t 
test: https://20.117.169.20/
