# Production PC Setup Guide (`pc_agent`)

This guide explains how to deploy `machine_status_agent.py` on the Windows PC connected to the production machine so it sends live **RUNNING / STOPPED** status over LAN to your server.

---

## 1. Prerequisites
* **Python 3.8+** installed on the production PC (no `pip install` needed—uses only Python standard library).
  Verify in PowerShell:
  ```powershell
  python --version
  ```
* `CFMapp.exe` log folder exists (default: `C:\pc_TCM\bin\Log`).
* LAN connectivity from the production PC to your server's IP and port (default `5000`).

---

## 2. Copy Files to the Production PC
Copy the entire `source_code\pc_agent` folder to the production PC, for example:
```text
C:\pc_TCM\status_agent\
  ├── machine_status_agent.py
  └── config.json
```

---

## 3. Configure `config.json`
Open `C:\pc_TCM\status_agent\config.json` in Notepad and update:

```json
{
  "machine_id": "TCM-01",
  "machine_name": "Crimping Machine 01",
  "server_url": "http://192.168.1.100:5000/api/machine-status",
  "log_dir": "C:\\pc_TCM\\bin\\Log",
  "process_name": "CFMapp.exe",
  "require_process": true,
  "heartbeat_interval_sec": 2.0,
  "poll_interval_sec": 0.5,
  "request_timeout_sec": 3.0
}
```

* **`machine_id`**: Unique ID for this machine (if you have multiple machines, use `TCM-01`, `TCM-02`, etc.).
* **`machine_name`**: Display name shown on the dashboard.
* **`server_url`**: Replace `192.168.1.100` with your **server's LAN IP address**.
* **`log_dir`**: Path to `CFMapp.exe`'s `Log` folder on the production PC (use double backslashes `\\` in JSON).
* **`require_process`**: Keep `true` in production so that if `CFMapp.exe` is closed, the dashboard light immediately turns **Red**.

---

## 4. Test Manually First
1. Make sure `server.py` is running on your server (and Windows Firewall on the server allows inbound TCP port `5000`).
2. On the production PC, open PowerShell and run:
   ```powershell
   cd C:\pc_TCM\status_agent
   python machine_status_agent.py
   ```
3. You should see:
   ```text
   [INFO] Starting status agent for TCM-01 -> http://192.168.1.100:5000/api/machine-status
   [INFO] Watching logs in: C:\pc_TCM\bin\Log
   ```
4. Open `http://<SERVER_IP>:5000/` in a browser and confirm:
   * Start the machine (`START`) → light turns **Green (`RUNNING`)** immediately.
   * Stop the machine (`STOP`) or close `CFMapp.exe` → light turns **Red (`STOPPED`)** immediately.
5. Press `Ctrl + C` to stop the manual test.

---

## 5. Run Automatically & Silently on Windows Startup (Task Scheduler)
To run the agent in the background with **no console window** every time the production PC boots:

1. Find the path to `pythonw.exe` on the production PC:
   ```powershell
   (Get-Command pythonw.exe).Source
   ```
2. Open **Task Scheduler** (`taskschd.msc`) → **Create Task...**:
   * **General** tab:
     * Name: `TCM Machine Status Agent`
     * Select **Run whether user is logged on or not** (or **Run only when user is logged on** if `pythonw.exe` is in user AppData).
     * Check **Run with highest privileges**.
   * **Triggers** tab → **New...**:
     * Begin the task: **At startup** (or **At log on**).
   * **Actions** tab → **New...**:
     * Action: **Start a program**
     * Program/script: `<full path to pythonw.exe>`
     * Add arguments: `"C:\pc_TCM\status_agent\machine_status_agent.py"`
     * Start in: `C:\pc_TCM\status_agent`
   * **Settings** tab:
     * Uncheck **Stop the task if it runs longer than 3 days**.
     * Check **If the task fails, restart every: 1 minute** (Attempts: `3`).
3. Right-click the new task → **Run** to start it immediately.

---

## 6. How the 3 States Are Determined
| Condition | Dashboard Color | Status |
| :--- | :--- | :--- |
| `CFMapp.exe` closed (`require_process: true`), controller offline (`state` `0`/`1`, `Link Offline`), or server loses PC heartbeat (> 15s) | **Gray** | `Power Off` (`POWER_OFF`) |
| `CFMapp.exe` running + controller online but stopped (`state` `2` `OnLineState` / `3` `PreloadState` or `STOP` received) | **Red** | `Idle` (`IDLE`) |
| `CFMapp.exe` running + actively running (`state` in `{4, 5, 6, 7}`: `Judge`, `Teach`, `GoodTeach`, `Bypass` or `START` received) | **Green** | `Running` (`RUNNING`) |
