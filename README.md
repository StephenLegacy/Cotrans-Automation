# n8n Automation – VPS Deployment Guide

This document explains how to deploy and run the provided n8n automation on a Virtual Private Server (VPS) using Docker.

---

## Overview

This setup runs **n8n** in a Docker container and executes an automation that:

* Monitors a Gmail inbox for unread emails with attachments
* Extracts contact details from email content
* Appends the extracted data into a Google Sheets document

The automation logic is provided as an **n8n workflow JSON file**, while the runtime environment is defined using **Docker Compose**.

---

## Prerequisites

Before deployment, ensure the following are available:

* A VPS running **Ubuntu 20.04 or newer**
* A public IP address
* (Recommended) A domain or subdomain pointing to the VPS
* Docker and Docker Compose installed
* Access to Google Cloud Console for OAuth credentials
* Access to a Gmail account and a Google Sheets document

---

## Files Provided

* `docker-compose.yml` – Defines the n8n container
* `.env` – Environment variables for n8n (to be created by client)
* `workflow.json` – Exported n8n workflow to import

---

## Step 1: Install Docker and Docker Compose

On the VPS, run:

```
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker
```

---

## Step 2: Prepare Environment Variables

Create a file named `.env` in the same directory as `docker-compose.yml`.

Example:

```
N8N_LICENSE_KEY=YOUR_N8N_LICENSE_KEY
N8N_HOST=your-domain-or-server-ip
N8N_PORT=5678
WEBHOOK_URL=http://your-domain-or-server-ip:5678
```

Notes:

* Replace values with your actual domain or IP
* If using HTTPS behind a reverse proxy, `WEBHOOK_URL` must use `https`
* Do **not** commit real secrets to version control

---

## Step 3: Start n8n

From the project directory, run:

```
docker-compose up -d
```

Verify the container is running:

```
docker ps
```

Access n8n in a browser:

```
http://your-domain-or-ip:5678
```

---

## Step 4: Import the Workflow

1. Log in to the n8n web interface
2. Navigate to **Workflows**
3. Click **Import from file**
4. Select the provided `workflow.json`
5. Save the workflow

The workflow is imported in an **inactive** state by default.

---

## Step 5: Configure Credentials

The workflow requires the following credentials to be created manually inside n8n:

### Gmail OAuth2

* Used by the Gmail Trigger node
* Must have permission to read inbox messages

### Google Sheets OAuth2

* Used by the Google Sheets node
* Must have access to the target spreadsheet

Steps:

1. Use OAuth credentials in Google credentials file
2. Add them in **n8n → Credentials**
3. Assign the credentials to the corresponding nodes

Credential IDs in the workflow JSON are placeholders and will be re-mapped automatically.

---

## Step 6: Activate the Workflow

Once credentials are configured:

1. Open the workflow
2. Click **Activate**

The automation will begin polling Gmail every minute.

---

## Data Persistence and Backups

Workflow data, executions, and credentials are stored in:

```
./.n8n
```

Recommendations:

* Ensure this directory is backed up regularly
* Do not delete this directory unless you intend to reset n8n

---

## Production Recommendations

For a production environment:

* Use a reverse proxy (Nginx or Traefik)
* Enable HTTPS (Let’s Encrypt)
* Do not expose port 5678 publicly
* Restrict server access using a firewall

---

## Common Issues

* **Webhooks not firing**: Check `WEBHOOK_URL` and protocol
* **Authentication errors**: Re-check OAuth scopes and credentials
* **Workflow not running**: Ensure it is activated

---

## Ownership and Responsibility

* The client owns the VPS, domain, credentials, and runtime
* The automation logic is portable and containerized
* No live access or secrets are shared by default

---

## Support Notes

This deployment is reproducible and self-hosted. Future updates can be applied by:

* Updating the workflow JSON
* Pulling a newer n8n image
* Restarting the container

---

End of document.
