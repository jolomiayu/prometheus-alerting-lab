# Prometheus Alerting Lab 🚀

## Project Overview

This project demonstrates a complete monitoring and alerting stack deployed on AWS.

Using Terraform, an EC2 instance and security group are provisioned automatically. Prometheus is installed to collect metrics, Node Exporter exposes system metrics, Grafana visualizes the data, and Alertmanager sends email notifications when alerts are triggered.

The project showcases a real-world monitoring workflow from infrastructure provisioning to automated alert notifications.

---

## Architecture

Terraform
↓
AWS EC2 Instance + Security Group
↓
Prometheus
↓
Node Exporter
↓
Grafana Dashboard
↓
Alert Rules
↓
Alertmanager
↓
Email Notifications

---

## Technologies Used

- AWS EC2
- Terraform
- Prometheus
- Node Exporter
- Grafana
- Alertmanager
- Gmail SMTP
- Linux
- SSH

---

## Features

- Infrastructure provisioning with Terraform
- Security group automation
- Prometheus metrics collection
- Node Exporter system monitoring
- Grafana dashboard visualization
- Custom Prometheus alert rules
- Alertmanager integration
- Email notification automation
- End-to-end monitoring workflow

---

## Project Structure

text
terraform/
├── provider.tf
├── main.tf
├── outputs.tf
└── variables.tf

monitoring/
├── prometheus.yml
├── alert_rules.yml
└── alertmanager.yml

screenshots/
├── terraform-output.png
├── prometheus-targets.png
├── node-exporter-metrics.png
├── grafana-datasource.png
├── grafana-dashboard.png
├── alert-rule.png
├── alertmanager-ui.png
└── email-alert.png


---

## Deployment Workflow

### 1. Provision Infrastructure

bash
terraform init
terraform apply


### 2. Access Monitoring Server

bash
ssh -i ansible-key.pem ubuntu@<public-ip>


### 3. Install Prometheus

- Download Prometheus
- Configure Prometheus service
- Verify Prometheus UI

### 4. Install Node Exporter

- Download Node Exporter
- Configure systemd service
- Verify metrics endpoint

### 5. Install Grafana

- Add Grafana repository
- Install Grafana
- Configure Prometheus datasource
- Import Node Exporter dashboard

### 6. Configure Alert Rules

Create alert rules for:

- High CPU usage
- System monitoring

### 7. Install Alertmanager

- Configure Alertmanager
- Connect Prometheus to Alertmanager
- Configure Gmail SMTP notifications

### 8. Test Alerting

Generate CPU load:

bash
yes > /dev/null &
yes > /dev/null &


Verify:

- Alert enters Pending state
- Alert enters Firing state
- Email notification is received

Stop test load:

bash
pkill yes


---

## Screenshots

### Terraform Output

![Terraform Output](screenshots/terraform-output.png)

### Prometheus Targets

![Prometheus Targets](screenshots/prometheus-targets.png)

### Node Exporter Metrics

![Node Exporter Metrics](screenshots/node-exporter-metrics.png)

### Grafana Datasource

![Grafana Datasource](screenshots/grafana-datasource.png)

### Grafana Dashboard

![Grafana Dashboard](screenshots/grafana-dashboard.png)

### Alert Rule

![Alert Rule](screenshots/alert-rule.png)

### Alertmanager UI

![Alertmanager UI](screenshots/alertmanager-ui.png)

### Email Alert

![Email Alert](screenshots/email-alert.png)

---

## Lessons Learned

During implementation, several practical monitoring concepts were explored:

- Prometheus service installation and management
- Node Exporter integration
- Grafana datasource configuration
- Dashboard visualization techniques
- Prometheus alert rule creation
- Alert lifecycle states (Inactive, Pending, Firing)
- Alertmanager configuration
- Gmail SMTP integration
- End-to-end monitoring and notification workflows

This project provided hands-on experience with modern cloud monitoring, observability, and alerting practices commonly used in production environments.
