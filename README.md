# quay Installation Guide

quay is a free and open-source container registry. Red Hat Quay provides secure container image registry with scanning

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 4+ cores
  - RAM: 8GB minimum
  - Storage: 100GB+ for images
  - Network: HTTPS access
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 443 (default quay port)
  - Various service ports
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install quay
sudo dnf install -y quay

# Enable and start service
sudo systemctl enable --now quay

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
quay --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install quay
sudo apt install -y quay

# Enable and start service
sudo systemctl enable --now quay

# Configure firewall
sudo ufw allow 443

# Verify installation
quay --version
```

### Arch Linux

```bash
# Install quay
sudo pacman -S quay

# Enable and start service
sudo systemctl enable --now quay

# Verify installation
quay --version
```

### Alpine Linux

```bash
# Install quay
apk add --no-cache quay

# Enable and start service
rc-update add quay default
rc-service quay start

# Verify installation
quay --version
```

### openSUSE/SLES

```bash
# Install quay
sudo zypper install -y quay

# Enable and start service
sudo systemctl enable --now quay

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
quay --version
```

### macOS

```bash
# Using Homebrew
brew install quay

# Start service
brew services start quay

# Verify installation
quay --version
```

### FreeBSD

```bash
# Using pkg
pkg install quay

# Enable in rc.conf
echo 'quay_enable="YES"' >> /etc/rc.conf

# Start service
service quay start

# Verify installation
quay --version
```

### Windows

```bash
# Using Chocolatey
choco install quay

# Or using Scoop
scoop install quay

# Verify installation
quay --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/quay

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
quay --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable quay

# Start service
sudo systemctl start quay

# Stop service
sudo systemctl stop quay

# Restart service
sudo systemctl restart quay

# Check status
sudo systemctl status quay

# View logs
sudo journalctl -u quay -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add quay default

# Start service
rc-service quay start

# Stop service
rc-service quay stop

# Restart service
rc-service quay restart

# Check status
rc-service quay status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'quay_enable="YES"' >> /etc/rc.conf

# Start service
service quay start

# Stop service
service quay stop

# Restart service
service quay restart

# Check status
service quay status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start quay
brew services stop quay
brew services restart quay

# Check status
brew services list | grep quay
```

### Windows Service Manager

```powershell
# Start service
net start quay

# Stop service
net stop quay

# Using PowerShell
Start-Service quay
Stop-Service quay
Restart-Service quay

# Check status
Get-Service quay
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream quay_backend {
    server 127.0.0.1:443;
}

server {
    listen 80;
    server_name quay.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name quay.example.com;

    ssl_certificate /etc/ssl/certs/quay.example.com.crt;
    ssl_certificate_key /etc/ssl/private/quay.example.com.key;

    location / {
        proxy_pass http://quay_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName quay.example.com
    Redirect permanent / https://quay.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName quay.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/quay.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/quay.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:443/
    ProxyPassReverse / http://127.0.0.1:443/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend quay_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/quay.pem
    redirect scheme https if !{ ssl_fc }
    default_backend quay_backend

backend quay_backend
    balance roundrobin
    server quay1 127.0.0.1:443 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R quay:quay /etc/quay
sudo chmod 750 /etc/quay

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status quay

# View logs
sudo journalctl -u quay -f

# Monitor resource usage
top -p $(pgrep quay)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/quay"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/quay-backup-$DATE.tar.gz" /etc/quay /var/lib/quay

echo "Backup completed: $BACKUP_DIR/quay-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop quay

# Restore from backup
tar -xzf /backup/quay/quay-backup-*.tar.gz -C /

# Start service
sudo systemctl start quay
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u quay -n 100
sudo tail -f /var/log/quay/quay.log

# Check configuration
quay --version

# Check permissions
ls -la /etc/quay
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 443

# Test connectivity
telnet localhost 443

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep quay)

# Check disk I/O
iotop -p $(pgrep quay)

# Check connections
ss -an | grep 443
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  quay:
    image: quay:latest
    ports:
      - "443:443"
    volumes:
      - ./config:/etc/quay
      - ./data:/var/lib/quay
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update quay

# Debian/Ubuntu
sudo apt update && sudo apt upgrade quay

# Arch Linux
sudo pacman -Syu quay

# Alpine Linux
apk update && apk upgrade quay

# openSUSE
sudo zypper update quay

# FreeBSD
pkg update && pkg upgrade quay

# Always backup before updates
tar -czf /backup/quay-pre-update-$(date +%Y%m%d).tar.gz /etc/quay

# Restart after updates
sudo systemctl restart quay
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/quay

# Clean old logs
find /var/log/quay -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/quay
```

## Additional Resources

- Official Documentation: https://docs.quay.org/
- GitHub Repository: https://github.com/quay/quay
- Community Forum: https://forum.quay.org/
- Best Practices Guide: https://docs.quay.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
