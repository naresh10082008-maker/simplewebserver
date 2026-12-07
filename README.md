# EX01 Developing a Simple Webserver
## Date:

## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:

from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<html>
<head><title>TCP/IP Protocol Suite</title></head>
<body>
<h1>List of Protocols in TCP/IP Protocol Suite</h1>
<h2>Application Layer</h2>
<ul><li>HTTP</li><li>FTP</li><li>SMTP</li><li>DNS</li><li>Telnet</li></ul>
<h2>Transport Layer</h2>
<ul><li>TCP</li><li>UDP</li></ul>
<h2>Internet Layer</h2>
<ul><li>IP</li><li>ICMP</li><li>ARP</li></ul>
<h2>Network Access Layer</h2>
<ul><li>Ethernet</li><li>Wi-Fi</li></ul>
</body>
</html>
"""

class MyServer(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyServer)
print("My webserver is running...")
httpd.serve_forever()

## OUTPUT:

https://photos.app.goo.gl/xXCgUiTj6QnAFhf36

## RESULT:
The program for implementing simple webserver is executed successfully.
