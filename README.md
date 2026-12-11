TCP-Based Client-Server File Transfer Using Python

1. Project Overview

This project implements a TCP-based client-server application using Python socket programming. It allows one computer to send text files to another computer through a network connection.

The client sends a file, and the server receives and stores it in a designated folder. TCP ensures reliable and ordered data delivery.

2. Aim

To develop a TCP-based client-server application to transfer text or files reliably between two systems, simulating file sharing within an organization.

3. Technologies Used

- Python
- Socket Programming
- TCP Protocol
- File Handling
- Visual Studio Code
- Windows Command Prompt

4. Project Architecture

The project uses two systems:

- Server (Varshini): Receives files from the client and saves them.
- Client (Kavya): Selects a file and sends it to the server.

Communication Flow

Client Laptop → TCP Connection → Server Laptop → Received File

5. Project Folder Structure

TCP_FILE_TRANSFER/
│
├── server.py
├── client.py
├── README.md
│
├── received_files/
│   └── notes.txt
│
└── screenshots/

6. Features

- Establishes a TCP connection between two laptops.
- Transfers text files over a network.
- Sends filename and file size.
- Transfers file data in chunks.
- Receives and stores files on the server.
- Displays a confirmation message after successful transfer.

7. Requirements

- Python 3 installed on both laptops.
- Two laptops connected to the same accessible network.
- VS Code or any Python editor.
- TCP port 12345 available for communication.

8. How to Run the Project

Step 1: Configure the Server

Open "server.py" on the server laptop.

The server listens on:

server.bind(("0.0.0.0", 12345))

Find the server laptop's IPv4 address using:

ipconfig

Step 2: Start the Server

Run:

python server.py

Expected output:

TCP SERVER STARTED
Waiting for client...

Step 3: Configure the Client

Open "client.py" on the client laptop.

Enter the server laptop's IPv4 address:

server_address = ("SERVER_IP_ADDRESS", 12345)

Replace "SERVER_IP_ADDRESS" with the actual server IP address.

Step 4: Create a Test File

Create a file named "notes.txt" on the client laptop.

Example content:

Hello!
This is my TCP file transfer practical.
TCP provides reliable communication.

Step 5: Run the Client

Run:

python client.py

Enter the filename:

notes.txt

Step 6: Verify the Transfer

The server receives the file and saves it inside the "received_files" folder.

9. Sample Output

Server Output

TCP SERVER STARTED
Waiting for client...
Connected to: (Client IP Address)
File received successfully!

Client Output

Connected to TCP server!
Enter file name: notes.txt
File sent successfully!
Server: File received successfully

10. Concepts Used

- TCP (Transmission Control Protocol)
- Client-Server Architecture
- Socket Programming
- IP Address and Port Number
- Reliable Data Transmission
- File Handling
- Sending and Receiving Data

11. Advantages

- Reliable data transmission.
- Maintains the order of transmitted bytes.
- Suitable for file-sharing applications.
- Supports communication between different computers.

12. Conclusion

This project successfully demonstrates file transfer between two computers using TCP socket programming in Python. The client sends a file to the server, and the server receives and stores it. This practical helps us understand TCP communication and its role in reliable file sharing within an organization.

---

Course: Computer Networks
Practical: Session 4 – TCP-Based Client-Server Application
Protocol: TCP
Programming Language: Python
