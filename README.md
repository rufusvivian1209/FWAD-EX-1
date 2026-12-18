
EX-1 Developing a Simple Webserver

Date:

AIM:

To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

DESIGN STEPS:

Step 1:
HTML content creation.

Step 2:
Design of webserver workflow.

Step 3:
Implementation using Python code.

Step 4:
Import the necessary modules.

Step 5:
Define a custom request handler.

Step 6:
Start an HTTP server on a specific port.

Step 7:
Run the Python script to serve web pages.

Step 8:
Serve the HTML pages.

Step 9:
Start the server script and check for errors.

Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

PROGRAM:
server.py

from http.server import SimpleHTTPRequestHandler, HTTPServer
import platform
import socket
import ctypes
import os
import json

PORT = 8000

def get_ram():
    if os.name == "nt":
        class MEMORYSTATUSEX(ctypes.Structure):
            _fields_ = [
                ("dwLength", ctypes.c_ulong),
                ("dwMemoryLoad", ctypes.c_ulong),
                ("ullTotalPhys", ctypes.c_ulonglong),
                ("ullAvailPhys", ctypes.c_ulonglong),
                ("ullTotalPageFile", ctypes.c_ulonglong),
                ("ullAvailPageFile", ctypes.c_ulonglong),
                ("ullTotalVirtual", ctypes.c_ulonglong),
                ("ullAvailVirtual", ctypes.c_ulonglong),
                ("ullAvailExtendedVirtual", ctypes.c_ulonglong)
            ]

        memory = MEMORYSTATUSEX()
        memory.dwLength = ctypes.sizeof(memory)

        if ctypes.windll.kernel32.GlobalMemoryStatusEx(
            ctypes.byref(memory)
        ):
            return round(memory.ullTotalPhys / (1024 ** 3), 2)

    return "Not Available"


def get_specs():
    return {
        "Device Name": socket.gethostname(),
        "Operating System": platform.system(),
        "Windows Version": platform.version(),
        "OS Release": platform.release(),
        "Processor": platform.processor(),
        "System Type": platform.machine(),
        "Installed RAM": str(get_ram()) + " GB",
        "Python Version": platform.python_version()
    }


class MyHandler(SimpleHTTPRequestHandler):

    def do_GET(self):
        if self.path == "/api/specs":
            data = json.dumps(get_specs()).encode()

            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            self.wfile.write(data)

        else:
            if self.path == "/":
                self.path = "/index.html"

            super().do_GET()


server = HTTPServer(("127.0.0.1", PORT), MyHandler)

print("Server started at http://127.0.0.1:8000")

server.serve_forever()


index.html

<!DOCTYPE html>
<html>
<head>
    <title>Windows Laptop Specifications</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <h1>Windows Laptop Specifications</h1>
    <p>System Information Dashboard</p>

    <div class="container">
        <h2>My Laptop Details</h2>
        <div id="specs">Loading specifications...</div>
    </div>

    <script>
        fetch("/api/specs")
        .then(response => response.json())
        .then(data => {
            let output = "";

            for (let key in data) {
                output += `
                    <div class="card">
                        <h3>${key}</h3>
                        <p>${data[key]}</p>
                    </div>
                `;
            }

            document.getElementById("specs").innerHTML = output;
        })
        .catch(error => {
            document.getElementById("specs").innerHTML =
                "Unable to load system information.";
        });
    </script>

</body>
</html>


style.css


body {
    font-family: Arial, sans-serif;
    background-color: #101827;
    color: white;
    text-align: center;
    margin: 0;
    padding: 30px;
}

h1 {
    color: #53d6d0;
    font-size: 35px;
}

.container {
    background-color: #1e293b;
    padding: 25px;
    margin: 30px auto;
    max-width: 800px;
    border-radius: 12px;
}

#specs {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.card {
    background-color: #334155;
    padding: 15px;
    border-radius: 8px;
}

.card h3 {
    color: #53d6d0;
}

.card p {
    font-size: 16px;
}


OUTPUT:
<img width="1920" height="1080" alt="Screenshot (130)" src="https://github.com/user-attachments/assets/43fdaadd-294f-4593-acb8-9042b760839b" />


RESULT:

The program for implementing simple webserver is executed successfully.
