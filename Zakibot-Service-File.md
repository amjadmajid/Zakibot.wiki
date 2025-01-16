The service file is a configuration file for systemd, used to manage the `Zakibot` application as a service. Here's a step-by-step breakdown:


### **Step 1: File Location**
- Save the file as `zakibot.service` under `/etc/systemd/system/`.
  - This location ensures systemd recognizes and can control the service.

---

### **Step 2: File Sections**

#### **[Unit]**
This section provides metadata about the service.

- **`Description=Zakibot Service - Manages CameraFeed and RobotMain`**
  - A brief description of the service.
- **`After=network.target`**
  - Indicates the service should start only after the network is up.

---

#### **[Service]**
This section defines how the service operates.

- **`ExecStart=/usr/bin/python3 /home/amjpi/Zakibot/start_bot.py`**
  - Specifies the command to run the service. It points to the Python interpreter and the main script.
- **`WorkingDirectory=/home/amjpi/`**
  - The directory in which the service will run.
- **Environment Variables (Optional)**
  - Uncomment and modify `Environment=PATH=...` if the service requires a virtual environment or specific binaries.
- **`StandardOutput=journal`**
  - Redirects the service's standard output to the system journal for easy log management.
- **`StandardError=journal`**
  - Redirects errors to the same system journal.
- **Restart Policy**
  - **`Restart=always`**
    - Automatically restarts the service if it fails.
  - **`RestartSec=5`**
    - Waits 5 seconds before restarting the service.
- **Run as Specific User and Group**
  - **`User=amjpi`**
  - **`Group=amjpi`**
    - Ensures the service runs with the specified user's permissions.
- **`KillMode=process`**
  - Specifies that only the main process and its children should be killed when stopping the service.
- **`KillSignal=SIGTERM`**
  - Sends the `SIGTERM` signal to gracefully stop the service.

---

#### **[Install]**
This section defines when the service should start.

- **`WantedBy=multi-user.target`**
  - Ensures the service starts in a multi-user environment (typical for most Linux systems).

---

### **Step 3: Managing the Service**

#### **Enable the Service**
Run the following command to enable the service on boot:
```bash
sudo systemctl enable zakibot.service
```

#### **Start the Service**
To start the service manually:
```bash
sudo systemctl start zakibot.service
```

#### **Check the Status**
To check the service status:
```bash
sudo systemctl status zakibot.service
```

#### **Stop the Service**
To stop the service manually:
```bash
sudo systemctl stop zakibot.service
```

#### **View Logs**
To view the service logs:
```bash
journalctl -u zakibot.service
```
