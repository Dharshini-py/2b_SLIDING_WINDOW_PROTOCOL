# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
# server.py
```py
import socket
s=socket.socket()
s.bind(('localhost',6000))
s.listen(5)
c,addr=s.accept()
while True:
    ClientMessage=c.recv(1024).decode()
    print("Client > ",ClientMessage)
    msg=input("Server > ")
    c.send(msg.encode())
```
# client.py
```py
import socket
s=socket.socket()
s.connect(('localhost',6000))
while True:
    msg=input("Client > ")
    s.send(msg.encode())
    print("Server > ",s.recv(1024).decode())
```
## OUPUT
<img width="1845" height="992" alt="image" src="https://github.com/user-attachments/assets/839d26eb-8c59-4d95-9e72-c5d9ab552fc1" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
