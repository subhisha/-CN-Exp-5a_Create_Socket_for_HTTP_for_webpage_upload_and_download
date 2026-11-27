# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
## Server.py
```
import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```
## Client.py
```
import socket
s = socket. socket()
s.connect(("localhost",8081))
ch = input("1.Download 2.Upload : ")
if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())
    data = s.recv(4096)
    print(data.decode())
else:
    msg = input("Enter data to upload: ")
    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s. send(req.encode())
    data = s.recv(1024)
    print(data.decode())
s.close()
```
## index.py
```
<!DOCTYPE html>
<html>
<head>
    <title>Computer Networks</title>
</head>

<body>

    <h1>Welcome to My HTTP Server</h1>

    <p>This webpage is transferred using Python socket programming.</p>

    <h2>HTTP Webpage Upload and Download</h2>

    <p>Computer Networks Laboratory</p>

</body>
</html>
```

## OUTPUT
## Server.py
<img width="1417" height="107" alt="Screenshot 2026-11-27 084727" src="https://github.com/user-attachments/assets/bb4023cf-562b-4f64-9784-6b2ff1e98ac3" />
## Client.py
<img width="1412" height="415" alt="Screenshot 2026-11-27 085114" src="https://github.com/user-attachments/assets/97bf9ae7-7e24-4427-9151-d9a9128b4258" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
