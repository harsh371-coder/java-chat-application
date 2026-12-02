# Vartalaap | Java Chat Application

A desktop messaging application demonstrating Java networking, concurrent client handling and graphical user interface development.

![Java](https://img.shields.io/badge/Java-ED8B00) ![Networking](https://img.shields.io/badge/TCP-Sockets-0078D4)

## Architecture

```mermaid
flowchart LR
  A[Swing client] <--> B[TCP chat server]
  C[Swing client] <--> B
  B --> D[Message and file handling]
```

## Source files

| File | Responsibility |
| --- | --- |
| [ChatServer.java](ChatServer.java) | Server-side requests and message routing |
| [ChatClient.java](ChatClient.java) | Client networking |
| [ChatClientGUI.java](ChatClientGUI.java) | Swing user interface |

## Getting started

Install a JDK, clone this repository and inspect the client/server configuration and entry points. Compile the Java sources with your IDE or javac, start the server, then launch clients using matching host and port settings.

## Original project notes

# java-chat-application
I’m excited to share my latest project – a Java-based Chat Application developed as part of my second-semester coursework! This full-featured messaging system is built using Java Socket Programming and Swing for the GUI, and it includes a range of real-time communication features.
🔧 Tech Stack:
Java (Core + OOP)
Java Swing (for modern GUI)
Socket Programming (Client-Server Communication)
Multithreading
File Handling
💡 Features:
✅ User Login & Registration
 ✅ One-to-One Private Chat
 ✅ Group Chat with Group Management Panel
 ✅ File Sharing (PDF, Word, JPG, etc.)
 ✅ Emojis Palette & Typing Indicator
 ✅ Online/Offline Status
 ✅ Chat History Storage
 ✅ Attractive & User-Friendly Swing GUI
What started as a basic messaging system evolved into a robust communication platform with features inspired by modern chat apps like WhatsApp and Discord. I focused on building both functional and visually appealing components, including gradient themes, rounded buttons, and a custom emoji picker to enhance the user experience.
📁 Project Structure:
ChatServer.java – Handles all client requests, routing, and data storage.
ChatClient.java – Manages backend functionality of client operations.
ChatClientGUI.java – A polished GUI interface with all interaction elements.
🎯 This project helped me master real-world Java programming, understand network protocols, and explore UI/UX principles — all while working with concurrency and multi-user environments.
