# Server Setup Documentation

This document outlines the setup process for configuring a laptop running Debian to host various software components that a crucial for the production *Every Heeart*. It includes the initial OS installation, package setup, application deployment, and service configuration.

---

## 1. Initial Setup: Debian Installation

### Steps:
1. Installed **Debian 12** with LVM enabled during the partitioning process.
2. Configured the logical volumes:
   - `/` (root): 23 GB
   - `/var`: 350 GB
   - `/home`: 100 GB
3. Set up a non-root user (`op`) for daily operations.

---

## 2. Essential Tools Installation

Installed the following essential tools:
- **git**: Version control system.
- **tmux**: Terminal multiplexer.
- **vim**: Text editor.
- **htop**: System monitoring tool.
- **curl**: HTTP client.
- **wget**: File retrieval tool.
- **rsync**: File synchronization and backup tool.
- **build-essential**: Compilation tools for building software.

Command:
```bash
sudo apt update
sudo apt install git tmux vim htop curl wget rsync build-essential
```

---

## 3. PostgreSQL Setup

### Steps:
1. Installed PostgreSQL:
   ```bash
   sudo apt install postgresql
   ```

2. Configured the database:
   - Created a new user (`bssuser`) with database creation privileges.
   - Verified connectivity using `psql`.

---

## 4. Mosquitto MQTT Broker Setup

### Steps:
1. Installed Mosquitto:
   ```bash
   sudo apt install mosquitto mosquitto-clients
   ```

2. Configured Mosquitto:
   - Created users (`everyuser`, `admin`) with specific ACL rules.
   - Enabled WebSocket support on port `8083`.

---

## 5. MinIO Object Storage Setup

### Steps:
1. Installed MinIO:
   - Downloaded the `.deb` package and installed it using `dpkg`.

2. Configured MinIO:
   - Set up MinIO to store data in `/var/minio`.
   - Created user (`staff` with CRUD access to `every-*` buckets) for web ui.
   - Created user (`bssuser` with CRUD access to `every-*` buckets) for blob-storage-service. 
   - Enabled the admin console on port `9001`.

---

## 6. Application Deployment: Blob Storage Service (`bss`)

### Steps:
1. Installed **Rust** for building the app:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

2. Cloned the application repository:
   ```bash
   git clone https://github.com/your-username/your-repo.git /home/op/Dokumente/everyheart/blob-storage-service
   ```

3. Installed dependencies for the app:
   - **OpenSSL** and **CMake** for Rust crates:
     ```bash
     sudo apt install libssl-dev pkg-config cmake
     ```

4. Ran database migrations:
   ```bash
   sqlx migrate run
   ```

5. Built the application:
   ```bash
   cargo build --release
   ```

6. Deployed the binary and configuration files:
   - Copied the compiled binary to `/opt/bss`:
     ```bash
     sudo cp ./target/release/your-app /opt/bss/blob-storage-service
     ```
   - Created the configuration directory `/opt/bss/config` and added `base.yaml` and `production.yaml`.

---

## 7. Systemd Service for Blob Storage Service

   - please see [blob storage service documentation](https://github.com/Every-Heart/blob-storage-service)

---

## 8. Adding Node-RED to the Server Setup

#### 1. **Node-RED Installation**
- Installed Node-RED on the server using the official Pi install script:
  ```bash
  bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
  ```
- Node.js version installed: `20.x` (or latest LTS recommended by the script).
- Note: `nvm` was removed to allow Node-RED to run as a system service.
- Resulting settings file location:
  - `/home/op/.node-red/settings.js`

---

#### 2. **Configuring Node-RED Projects**
- Created a new project through the Node-RED web UI named *Every-Heart*
- Specified an encryption key for the credentials file, stored securely in a password manager.

---

#### 3. **Associating the Project with GitHub**
- Generated a deploy key specific to the Node-RED project:
  ```bash
  ssh-keygen -t ed25519 -f ~/.ssh/nodered_deploy_key -C "nodered-deploy-key"
  ```
- Added the public key to the GitHub repository as a deploy key with **read/write** access.
- Updated the SSH config to handle multiple keys:
  ```plaintext
  Host github-nodered
      HostName github.com
      IdentityFile ~/.ssh/nodered_deploy_key
      User git
  ```
- Set the project’s remote URL to use the `github-nodered` alias:
  ```bash
  git remote set-url origin git@github-nodered:Every-Heart/nodered-project
  ```

---

#### 4. **Adjusting Workflow Mode**
- By default, Node-RED committed all changes automatically due to the global workflow setting.
- Updated the workflow mode to **manual** via the Node-RED web UI:
  - Navigated to **Menu (☰)** > **Settings** > **Git config** > **Workflow**.
  - Set workflow to **Manual** globally.

## 9. Install InfluxDB

## 10. Install Grafana

- following these instructions: https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/
- configuration: 
  - https://grafana.com/docs/grafana/latest/setup-grafana/start-restart-grafana/

## 11. Verification After Reboot

Restarted the laptop to ensure all services started automatically:
```bash
sudo reboot
```

Verified the following services were running:
- PostgreSQL (`postgresql.service`)
- MinIO (`minio.service`)
- Blob Storage Service (`blob-storage.service`)

---

### Notes
- Passwords and sensitive data in configuration files are encoded or escaped as required.
- All services are configured to start automatically on system boot.
```
