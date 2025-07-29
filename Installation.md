## Installation & Setup

### Flashing the Image
1. [Download the official image](https://github.com/mame82/P4wnP1-A.L.O.A.)
2. Flash the image to a microSD card (minimum 16 GB):
   - **Windows**: Use [Balena Etcher](https://etcher.io)
   - **Linux/macOS**:
     ```bash
     sudo dd if=image.img of=/dev/sdX bs=4M status=progress && sync
     ```

### First Access
| Connection Mode | IP Address        | Access Method                  |
|------------------|------------------|-------------------------------|
| USB/RNDIS        | http://172.16.0.1:8000 | Web UI via USB |
| Wi-Fi (AP Mode)  | http://172.24.0.1:8000 | SSID: `Ⓟ➃ⓌⓃ❶` |
| SSH              | `kali@172.16.0.1`, password: `kali` |


## Enabling Apache2 to Start Automatically (Persistent Web Server)

To serve payloads, loot files, or web-based scripts, you may want the Apache2 web server to run **automatically on every boot** of your P4wnP1 device.

Here’s how to set it up:

### Step-by-Step Instructions

1. **Start Apache2 now** (to verify it works):

   ```bash
   sudo systemctl start apache2
   ```
2. **Start at boot**

   ```bash
   sudo systemctl enable apache2
   ```
3. **Create filesystem**

   ```bash
   sudo mkdir /var/www/html/tools
   ```

4. **Copy your tools**

   ```bash
   scp -r tools/* root@172.24.0.1:/var/wwww/html/tools/
   ```


## Enabling Exfiltration-WebServer to Start Automatically

1. Create upload share

   ```bash
   sudo mkdir /var/www/html/uploads
   ```

2. Create python server

   ```bash
   sudo nano /var/www/html/tools/server.py
   ```
Add the code:

```python
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer
import urllib.parse
import html
import os
import datetime

PORT = 10000

class RequestHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed = urllib.parse.urlparse(self.path)
        params = urllib.parse.parse_qs(parsed.query)
        filename = os.path.basename(params.get('datei', ['default.html'])[0])
        data = params.get('data', [''])[0]

        filepath = os.path.join(os.getcwd(), filename)
        timestamp = datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        entry = f"""<div style="border:1px solid #ccc; padding:10px; margin:10px;">
<pre>{html.escape(data)}</pre>
<small>Empfangen am: {timestamp}</small>
</div>\n"""

        if not os.path.exists(filepath):
            with open(filepath, 'w') as f:
                f.write("<html><body>\n" + entry + "</body></html>")
            msg = f"Neue Datei erstellt: {filename}"
        else:
            with open(filepath, 'r') as f:
                content = f.read()
            content = content.replace("</body></html>", entry + "</body></html>")
            with open(filepath, 'w') as f:
                f.write(content)
            msg = f"Daten ergänzt in Datei: {filename}"

        self.send_response(200)
        self.end_headers()
        self.wfile.write(msg.encode('utf-8'))

if __name__ == '__main__':
    print(f"Starte Server auf Port {PORT}")
    HTTPServer(('', PORT), RequestHandler).serve_forever()
```
3. enable service server.py

   ```bash
   sudo nano /etc/systemd/system/exfilserver.service
   ``` 
Add the code:

```bash
[Unit]
Description=Exfiltration HTTP Server
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/exfil_server/server.py
WorkingDirectory=/opt/exfil_server
Restart=always
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```
4. Restart Service

   ```bash
   sudo systemctl daemon-reexec 
   sudo systemctl daemon-reload 
   sudo systemctl enable exfilserver.service 
   sudo systemctl start exfilserver.service
   ```
5. Check if service is running

   ```bash
   sudo systemctl status exfilserver.service 
   ```

## Now you are ready

Time to start ...