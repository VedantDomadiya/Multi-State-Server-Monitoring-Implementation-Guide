# Multi-State Server Monitoring Implementation Guide

## Overview
This repository contains all necessary tools and configurations to implement Prometheus + Grafana monitoring across multiple state deployments. Each state typically has 7-9 servers with various configurations.

## 📋 Prerequisites
- No internet connectivity required on target servers
- All installation files available in this repository
- Administrative/sudo access on target servers

---

## 🗂️ Repository Structure
```
├── Exporters/
│   ├── node_exporter-1.10.2.linux-amd64.tar.gz
│   ├── windows_exporter-0.31.3-amd64.msi
│   ├── rabbitmq_exporter_1.0.0_linux_amd64.tar.gz
│   ├── kafka_exporter-1.7.0.linux-amd64.tar.gz
│   └── mysqld_exporter-0.18.0.windows-amd64.zip
├── Prometheus/
│   ├── prometheus-3.7.3.windows-amd64.zip
│   └── prometheus.yml (template)
├── Grafana/
│   ├── grafana-enterprise_12.3.0.windows-amd64.msi
│   └── dashboards/
├── NSSM/
│   └── nssm-2.24.zip
└── README.md
```

---

## 🏗️ PB Infrastructure Reference

### Server Overview (8 Servers Total)
| Server Name | OS | Services | Ports |
|-------------|----|---------|----|
| D-Broker-PB | CentOS 7 | Kafka, RabbitMQ, Node Exporter | 9308, 15692, 9100 |
| I-Broker-PB | CentOS 7 | Kafka, RabbitMQ, Node Exporter | 9308, 15692, 9100 |
| E-Broker/Webserver-PB | Windows 2016 | RabbitMQ, Node Exporter | 15692, 9182 |
| EXTRA_PB (Monitoring) | Windows 2019 | Prometheus, Node Exporter | 9090, 9182 |
| BIGQUERY_PB |  Windows 2019 | Node Exporter | 9182 |
| Historian_PB | Windows 2019 | Node Exporter | 9182 |
| DATABASE2 | Windows 2016 | MySQL, Mysqld Exporter, Node Exporter | 3306, 9104, 9182 |
| DATABASE1 | Windows 2019 | MySQL, Mysqld Exporter, Node Exporter | 3306, 9104, 9182 |

### Key Notes:
- **D-Broker & I-Broker**: Always Linux (CentOS 7), run both Kafka + RabbitMQ
- **E-Broker**: Typically Linux, but in Punjab it's Windows (due to E-Broker downtime)
- **RabbitMQ Deployment**: Normally D, I, E Brokers. Punjab: D, I, and Webserver
- **Kafka Deployment**: Always on 2 Linux machines (D-Broker and I-Broker)
- **Windows Exporters**: Port 9182
- **Linux Exporters**: Port 9100
- **RabbitMQ Plugin Port**: 15692
- **Kafka Exporter Port**: 9308
- **MySQL Exporter Port**: 9104

---

## 🚀 Quick Start Guide

### Step 1: Identify Your Server Type
Choose your operating system:

<details>
<summary><b>🐧 LINUX (CentOS 7)</b></summary>

## Linux Server Setup

### Applicable to:
- **D-Broker** servers (e.g., D-Broker-PB, D-Broker-HR, etc.)
- **I-Broker** servers (e.g., I-Broker-PB, I-Broker-UP, etc.)
- Any Linux-based E-Broker or application servers

---

### 1️⃣ Install Node Exporter (Required for ALL Linux Servers)

#### Transfer Files
Copy `node_exporter-1.10.2.linux-amd64.tar.gz` to `/tmp/` on the target server

#### Installation Steps
```bash
# Navigate to tmp directory
cd /tmp

# Extract the archive
tar -xvf node_exporter-1.10.2.linux-amd64.tar.gz

# Move binary to system path
sudo mv node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/

# Make it executable
sudo chmod +x /usr/local/bin/node_exporter

# Create service user
sudo useradd --no-create-home --shell /sbin/nologin node_exporter
```

#### Create Systemd Service
```bash
# Create service file
sudo nano /etc/systemd/system/node_exporter.service
```

Paste the following configuration:
```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
Type=simple
User=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --collector.sysctl \
  --collector.sysctl.include=kernel.threads-max \
  --collector.sysctl.include=kernel.pid_max \
  --collector.sysctl.include=fs.file-nr \
  --collector.sysctl.include=fs.file-max \
  --collector.sysctl.include=fs.inode-nr \
  --collector.sysctl.include=fs.inode-free \
  --collector.sysctl.include=net.ipv4.tcp_max_syn_backlog \
  --collector.sysctl.include=net.core.somaxconn \
  --collector.sysctl.include=net.core.netdev_max_backlog \
  --collector.sysctl.include=vm.swappiness \
  --collector.sysctl.include=vm.dirty_ratio \
  --collector.sysctl.include=vm.dirty_background_ratio \
  --collector.sysctl.include=vm.overcommit_memory \
  --collector.sysctl.include=vm.max_map_count

Restart=always

[Install]
WantedBy=multi-user.target
```

#### Start and Enable Service
```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable node_exporter

# Start the service
sudo systemctl start node_exporter

# Verify status
sudo systemctl status node_exporter
```

#### Verify Installation
```bash
# Check metrics endpoint
curl http://localhost:9100/metrics

# Monitor resource usage (optional)
ps -o pid,%cpu,%mem,cmd -p $(pidof node_exporter)
```

---

### 2️⃣ Install Kafka Exporter (For D-Broker & I-Broker ONLY)

#### Transfer Files
Copy `kafka_exporter-1.7.0.linux-amd64.tar.gz` to `/tmp/`

#### Installation Steps
```bash
# Navigate to tmp
cd /tmp

# Extract archive
tar -xvf kafka_exporter-1.7.0.linux-amd64.tar.gz

# Move binary to system path
sudo mv kafka_exporter-1.7.0.linux-amd64/kafka_exporter /usr/local/bin/

# Make it executable
sudo chmod +x /usr/local/bin/kafka_exporter

# Create service user
sudo useradd --no-create-home --shell /sbin/nologin kafka-exporter

# Create directories
sudo mkdir -p /etc/kafka-exporter
sudo mkdir -p /var/lib/kafka-exporter
```

#### Create Systemd Service
```bash
sudo nano /etc/systemd/system/kafka-exporter.service
```

Paste:
```ini
[Unit]
Description=Kafka Exporter
After=network.target

[Service]
User=kafka-exporter
Group=kafka-exporter
Type=simple
ExecStart=/usr/local/bin/kafka_exporter \
  --kafka.server=127.0.0.1:9092

Restart=always

[Install]
WantedBy=multi-user.target
```

#### Start Service
```bash
sudo systemctl daemon-reload
sudo systemctl enable kafka-exporter
sudo systemctl start kafka-exporter
sudo systemctl status kafka-exporter
```

#### Verify Installation
```bash
# Test metrics endpoint
curl http://localhost:9308/metrics
```

---

### 3️⃣ Enable RabbitMQ Prometheus Plugin (For Servers with RabbitMQ)

#### Enable Plugin
```bash
# Enable the prometheus plugin
sudo rabbitmq-plugins enable rabbitmq_prometheus
```

#### Troubleshooting: Permission Issues

If you encounter errors like `cannot_read_enabled_plugins_file`, run:

```bash
# Check file ownership
ls -l /etc/rabbitmq/enabled_plugins

# Fix ownership
sudo chown rabbitmq:rabbitmq /etc/rabbitmq/enabled_plugins

# Fix permissions
sudo chmod 644 /etc/rabbitmq/enabled_plugins

# If file doesn't exist, create it
sudo bash -c "echo '[].' > /etc/rabbitmq/enabled_plugins"
sudo chown rabbitmq:rabbitmq /etc/rabbitmq/enabled_plugins
sudo chmod 644 /etc/rabbitmq/enabled_plugins
```

#### SELinux Fix (CentOS 7 Specific)
```bash
# Check SELinux status
getenforce

# If Enforcing, apply context
sudo chcon -t etc_t /etc/rabbitmq/enabled_plugins
sudo restorecon -v /etc/rabbitmq/enabled_plugins
sudo chmod 644 /etc/rabbitmq/enabled_plugins
```

#### Restart RabbitMQ
```bash
sudo systemctl restart rabbitmq-server
```

#### Verify Plugin
```bash
# Check metrics endpoint
curl -s localhost:15692/metrics | head -n 10
```

---

### ✅ Linux Server Setup Complete
Your Linux server is now ready for Prometheus scraping on:
- **Node Exporter**: Port 9100
- **Kafka Exporter**: Port 9308 (if applicable)
- **RabbitMQ Metrics**: Port 15692 (if applicable)

</details>

<details>
<summary><b>🪟 WINDOWS</b></summary>

## Windows Server Setup

### Applicable to:
- **E-Broker/Webserver** (when configured on Windows)
- **EXTRA** (Prometheus hosting server)
- **BIGQUERY** servers
- **Historian** servers
- **DATABASE** servers
- Any Windows application servers

---

### 1️⃣ Create Directory Structure

Open PowerShell as Administrator and run:

```powershell
# Create main monitoring directory
New-Item -Path "C:\Monitoring" -ItemType Directory -Force

# Create subdirectories
New-Item -Path "C:\Monitoring\prometheus" -ItemType Directory -Force
New-Item -Path "C:\Monitoring\prometheus\data" -ItemType Directory -Force
New-Item -Path "C:\Monitoring\grafana" -ItemType Directory -Force
New-Item -Path "C:\Monitoring\exporters" -ItemType Directory -Force
New-Item -Path "C:\Monitoring\nssm" -ItemType Directory -Force
New-Item -Path "C:\Monitoring\logs" -ItemType Directory -Force
```

---

### 2️⃣ Install Windows Exporter (Required for ALL Windows Servers)

#### Installation
```powershell
# Copy windows_exporter-0.31.3-amd64.msi to the server
# Run installation with minimal collectors for efficiency

msiexec /i windows_exporter-0.31.3-amd64.msi ENABLED_COLLECTORS="cpu,cs,logical_disk,net,os,service,system" LISTEN_PORT="9182"
```

#### Verify Installation
```powershell
# Check if service is running
Get-Service windows_exporter

# Test metrics endpoint
Start-Process "http://localhost:9182/metrics"
```

---

### 3️⃣ Install NSSM (Windows Service Manager)

```powershell
# Extract nssm-2.24.zip to C:\Monitoring\nssm
# Ensure nssm.exe is in C:\Monitoring\nssm\win64 folder
```

---

### 4️⃣ Install Prometheus (ONLY on designated monitoring server - e.g., EXTRA_PB)

#### Extract Prometheus
```powershell
# Extract prometheus-3.7.3.windows-amd64.zip to C:\Monitoring\prometheus
# Copy your configured prometheus.yml to C:\Monitoring\prometheus
```

#### Configure Prometheus Service
```powershell
# Navigate to NSSM directory
cd C:\Monitoring\nssm\win64

# Install Prometheus as a Windows service
.\nssm.exe install Prometheus "C:\Monitoring\prometheus\prometheus.exe"

# Set application parameters
.\nssm.exe set Prometheus AppParameters "--config.file=C:\Monitoring\prometheus\prometheus.yml --storage.tsdb.path=C:\Monitoring\prometheus\data --storage.tsdb.retention.time=15d --web.enable-remote-write-receiver --web.enable-lifecycle --web.listen-address=0.0.0.0:9090"

# Set working directory
.\nssm.exe set Prometheus AppDirectory "C:\Monitoring\prometheus"

# Set display name and description
.\nssm.exe set Prometheus DisplayName "Prometheus Monitoring"
.\nssm.exe set Prometheus Description "Prometheus time-series database for monitoring"

# Set startup type (automatic)
.\nssm.exe set Prometheus Start SERVICE_AUTO_START

# Configure logging
.\nssm.exe set Prometheus AppStdout "C:\Monitoring\logs\prometheus_stdout.log"
.\nssm.exe set Prometheus AppStderr "C:\Monitoring\logs\prometheus_stderr.log"
.\nssm.exe set Prometheus AppRotateFiles 1
.\nssm.exe set Prometheus AppRotateOnline 1
.\nssm.exe set Prometheus AppRotateBytes 10485760

# Set restart policy
.\nssm.exe set Prometheus AppExit Default Restart
.\nssm.exe set Prometheus AppRestartDelay 5000
```

#### Start Prometheus
```powershell
# Start the service
Start-Service Prometheus

# Wait for service to initialize
Start-Sleep -Seconds 10

# Check service status
Get-Service Prometheus | Format-Table Name, Status, StartType, DisplayName
```

#### Verify Prometheus
```powershell
# Access Prometheus UI
Start-Process "http://localhost:9090"

# Verify remote write receiver
Invoke-RestMethod -Uri "http://localhost:9090/api/v1/status/flags"
```

---

### 5️⃣ Install Grafana (ONLY on monitoring server - e.g., EXTRA_PB)

#### Install Grafana
```powershell
# Run the MSI installer
msiexec /i grafana-enterprise_12.3.0.windows-amd64.msi /quiet

# Or extract grafana zip to C:\Monitoring\grafana if using zip version
```

#### Test Grafana Manually First
```powershell
cd C:\Monitoring\grafana\bin
.\grafana-server.exe

# Verify access at http://localhost:3000
# Default login: admin / admin (change on first login)
# Press Ctrl+C to stop
```

#### Create Grafana Service
```powershell
cd C:\Monitoring\nssm\win64

.\nssm.exe install Grafana "C:\Monitoring\grafana\bin\grafana-server.exe"
.\nssm.exe set Grafana AppDirectory "C:\Monitoring\grafana\bin"
.\nssm.exe set Grafana DisplayName "Grafana Dashboard"
.\nssm.exe set Grafana Description "Grafana metrics dashboard and visualization"
.\nssm.exe set Grafana Start SERVICE_AUTO_START
.\nssm.exe set Grafana AppStdout "C:\Monitoring\logs\grafana_stdout.log"
.\nssm.exe set Grafana AppStderr "C:\Monitoring\logs\grafana_stderr.log"

# Start service
Start-Service Grafana

# Verify
Get-Service Grafana
```

#### Configure Prometheus Data Source in Grafana
1. Login to Grafana at `http://localhost:3000`
2. Navigate to **Configuration → Data Sources → Add data source**
3. Select **Prometheus**
4. Configure:
   - **Name**: Prometheus-Local
   - **URL**: `http://localhost:9090`
   - **Access**: Server (default)
   - **Scrape interval**: 15s
5. Click **Save & Test** (should see "Data source is working")

---

### 6️⃣ Install RabbitMQ Exporter (For servers with RabbitMQ - Windows version)

#### Create Directory
```powershell
New-Item -Path "C:\Monitoring\exporters\rabbitmq_exporter" -ItemType Directory -Force

# Extract rabbitmq_exporter to this directory
```

#### Create Configuration File
```powershell
# Create config.json in C:\Monitoring\exporters\rabbitmq_exporter\
```

**config.json content:**
```json
{
  "rabbit_url": "http://localhost:15672",
  "rabbit_user": "admin",
  "rabbit_password": "your_rabbitmq_password",
  "publish_port": "9419",
  "output_format": "JSON",
  "insecure_skip_verify": false,
  "rabbit_capabilities": "bert,no_sort",
  "enabled_exporters": [
    "exchange",
    "node",
    "overview",
    "queue"
  ]
}
```

#### Test RabbitMQ Exporter
```powershell
cd C:\Monitoring\exporters\rabbitmq_exporter
.\rabbitmq_exporter.exe --config-file=config.json

# Verify at http://localhost:9419/metrics
# Press Ctrl+C to stop
```

#### Create RabbitMQ Exporter Service
```powershell
cd C:\Monitoring\nssm\win64

.\nssm.exe install RabbitMQ_Exporter "C:\Monitoring\exporters\rabbitmq_exporter\rabbitmq_exporter.exe"
.\nssm.exe set RabbitMQ_Exporter AppParameters "--config-file=C:\Monitoring\exporters\rabbitmq_exporter\config.json"
.\nssm.exe set RabbitMQ_Exporter AppDirectory "C:\Monitoring\exporters\rabbitmq_exporter"
.\nssm.exe set RabbitMQ_Exporter DisplayName "RabbitMQ Exporter"
.\nssm.exe set RabbitMQ_Exporter Start SERVICE_AUTO_START
.\nssm.exe set RabbitMQ_Exporter AppStdout "C:\Monitoring\logs\rabbitmq_exporter_stdout.log"
.\nssm.exe set RabbitMQ_Exporter AppStderr "C:\Monitoring\logs\rabbitmq_exporter_stderr.log"

Start-Service RabbitMQ_Exporter
Get-Service RabbitMQ_Exporter
```

---

### 7️⃣ Install MySQL Exporter (For DATABASE servers ONLY)

#### Create Directory
```powershell
New-Item -Path "C:\Monitoring\exporters\mysqld_exporter" -ItemType Directory -Force

# Extract mysqld_exporter-0.18.0.windows-amd64.zip to this directory
```

#### Create MySQL Monitoring User
Connect to MySQL and run:
```sql
CREATE USER 'exporter'@'%' IDENTIFIED BY 'StrongPass123!';
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
```

#### Create Credentials File
Create file: `C:\Monitoring\exporters\mysqld_exporter\.my.cnf`

Content:
```ini
[client]
user=exporter
password=StrongPass123!
```

#### Test MySQL Exporter
```powershell
cd C:\Monitoring\exporters\mysqld_exporter
.\mysqld_exporter.exe --config.my-cnf=".my.cnf"

# Verify at http://localhost:9104/metrics
# Press Ctrl+C to stop
```

#### Create MySQL Exporter Service
```powershell
cd C:\Monitoring\nssm\win64

.\nssm.exe install MySQL_Exporter "C:\Monitoring\exporters\mysqld_exporter\mysqld_exporter.exe"
.\nssm.exe set MySQL_Exporter AppParameters "--config.my-cnf=C:\Monitoring\exporters\mysqld_exporter\.my.cnf"
.\nssm.exe set MySQL_Exporter AppDirectory "C:\Monitoring\exporters\mysqld_exporter"
.\nssm.exe set MySQL_Exporter DisplayName "MySQL Exporter"
.\nssm.exe set MySQL_Exporter Start SERVICE_AUTO_START
.\nssm.exe set MySQL_Exporter AppStdout "C:\Monitoring\logs\mysqld_exporter_stdout.log"
.\nssm.exe set MySQL_Exporter AppStderr "C:\Monitoring\logs\mysqld_exporter_stderr.log"

Start-Service MySQL_Exporter
Get-Service MySQL_Exporter
```

---

### ✅ Windows Server Setup Complete
Your Windows server is now ready for monitoring with appropriate exporters running on:
- **Windows Exporter**: Port 9182
- **RabbitMQ Exporter**: Port 9419 (if applicable)
- **MySQL Exporter**: Port 9104 (if applicable)
- **Prometheus**: Port 9090 (if monitoring server)
- **Grafana**: Port 3000 (if monitoring server)

</details>

---

## 📝 Prometheus Configuration

### Sample prometheus.yml for a State

Create/update `prometheus.yml` on your monitoring server (EXTRA server) with all server IPs:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # D-Broker (Linux)
  - job_name: 'd-broker'
    static_configs:
      - targets: ['<IP>:9100']  # Node Exporter
        labels:
          server: 'd-broker'
          state: 'punjab'
      - targets: ['<IP>:9308']  # Kafka Exporter
        labels:
          server: 'd-broker'
          state: 'punjab'
          service: 'kafka'
      - targets: ['<IP>:15692']  # RabbitMQ
        labels:
          server: 'd-broker'
          state: 'punjab'
          service: 'rabbitmq'

  # I-Broker (Linux)
  - job_name: 'i-broker'
    static_configs:
      - targets: ['<IP>:9100']  # Node Exporter
        labels:
          server: 'i-broker'
          state: 'punjab'
      - targets: ['<IP>:9308']  # Kafka Exporter
        labels:
          server: 'i-broker'
          state: 'punjab'
          service: 'kafka'
      - targets: ['<IP>:15692']  # RabbitMQ
        labels:
          server: 'i-broker'
          state: 'punjab'
          service: 'rabbitmq'

  # E-Broker/Webserver (Windows)
  - job_name: 'e-broker'
    static_configs:
      - targets: ['<IP>:9182']  # Windows Exporter
        labels:
          server: 'e-broker'
          state: 'punjab'
      - targets: ['<IP>:15692']  # RabbitMQ
        labels:
          server: 'e-broker'
          state: 'punjab'
          service: 'rabbitmq'

  # BIGQUERY (Windows)
  - job_name: 'bigquery'
    static_configs:
      - targets: ['<IP>:9182']
        labels:
          server: 'bigquery'
          state: 'punjab'

  # Historian (Windows)
  - job_name: 'historian'
    static_configs:
      - targets: ['<IP>:9182']
        labels:
          server: 'historian'
          state: 'punjab'

  # DATABASE1 (Windows)
  - job_name: 'database1'
    static_configs:
      - targets: ['<IP>:9182']  # Windows Exporter
        labels:
          server: 'database1'
          state: 'punjab'
      - targets: ['<IP>:9104']  # MySQL Exporter
        labels:
          server: 'database1'
          state: 'punjab'
          service: 'mysql'

  # DATABASE2 (Windows)
  - job_name: 'database2'
    static_configs:
      - targets: ['<IP>:9182']  # Windows Exporter
        labels:
          server: 'database2'
          state: 'punjab'
      - targets: ['<IP>:9104']  # MySQL Exporter
        labels:
          server: 'database2'
          state: 'punjab'
          service: 'mysql'

  # Self-monitoring
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

### Reload Prometheus Configuration
```powershell
# Windows (via lifecycle API)
Invoke-WebRequest -Uri "http://localhost:9090/-/reload" -Method POST

# Or restart the service
Restart-Service Prometheus
```

---

## 📊 Grafana Dashboard Setup

### Import RabbitMQ Dashboard
1. Login to Grafana (`http://<monitoring-server-ip>:3000`)
2. Navigate to **Dashboards → Import**
3. Upload the JSON file from `Dashboards/RabbitMQ_Grafana10991_rev15.json`
4. Select your Prometheus data source
5. Click **Import**

### Create Custom Dashboards
Use the Grafana UI to create dashboards for:
- State Overview (all servers health)
- Individual Server Metrics
- Service-specific metrics (Kafka, RabbitMQ, MySQL)

---

## 🔍 Verification Checklist

After installation, verify each component:

### Linux Servers
```bash
# Node Exporter
curl http://localhost:9100/metrics
systemctl status node_exporter

# Kafka Exporter (if applicable)
curl http://localhost:9308/metrics
systemctl status kafka-exporter

# RabbitMQ Prometheus Plugin (if applicable)
curl http://localhost:15692/metrics
```

### Windows Servers
```powershell
# Windows Exporter
Invoke-WebRequest -Uri "http://localhost:9182/metrics"
Get-Service windows_exporter

# RabbitMQ Exporter (if applicable)
Invoke-WebRequest -Uri "http://localhost:9419/metrics"
Get-Service RabbitMQ_Exporter

# MySQL Exporter (if applicable)
Invoke-WebRequest -Uri "http://localhost:9104/metrics"
Get-Service MySQL_Exporter
```

### Prometheus Targets
1. Open `http://<monitoring-server-ip>:9090`
2. Navigate to **Status → Targets**
3. Verify all targets show **UP** status

---

## 🐛 Common Issues & Troubleshooting

### Linux: RabbitMQ Plugin Permission Denied

**Error**: `cannot_read_enabled_plugins_file: :eacces`

**Solution**:
```bash
sudo chown rabbitmq:rabbitmq /etc/rabbitmq/enabled_plugins
sudo chmod 644 /etc/rabbitmq/enabled_plugins

# For SELinux (CentOS 7)
sudo chcon -t etc_t /etc/rabbitmq/enabled_plugins
sudo restorecon -v /etc/rabbitmq/enabled_plugins
```

### Windows: Service Won't Start

**Check logs**:
```powershell
Get-Content "C:\Monitoring\logs\<service>_stderr.log" -Tail 50
```

**Restart service**:
```powershell
Restart-Service <ServiceName>
```

### Prometheus Not Scraping Targets

1. Check firewall rules on target servers
2. Verify correct IP addresses in prometheus.yml
3. Ensure exporters are running on correct ports
4. Check Prometheus logs: `C:\Monitoring\logs\prometheus_stderr.log`

---

## 🔐 Security Recommendations

1. Change default Grafana admin password immediately
2. Use strong passwords for MySQL exporter user
3. Restrict Prometheus UI access with firewall rules
4. Use HTTPS for Grafana in production
5. Regularly update exporters and monitoring tools

---

## 📚 Additional Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Node Exporter Collectors](https://github.com/prometheus/node_exporter)
- [RabbitMQ Prometheus Plugin](https://www.rabbitmq.com/prometheus.html)

---

## 🤝 Contributing

For issues or improvements, please:
1. Document your findings
2. Update this README
3. Share with the team
   
---

**Version**: 1.0  
**Last Updated**: 11th December 2024  
