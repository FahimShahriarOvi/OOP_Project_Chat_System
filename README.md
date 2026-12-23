# OOP Chat System

A multi client group chat application written in Java. A central server accepts TCP connections, handles account registration and login, and broadcasts messages to connected users. Clients connect from the console, authenticate, and chat in real time.

## Features

- Account registration and login with usernames and passwords
- Real-time broadcast messaging across multiple concurrent clients
- Server-side notifications when users join or leave the chat
- Persistent user storage in a plain-text file
- Activity tracking log for account creation and login events
- Colored console output for server messages and user messages

## Project Structure

```text
project/
├── src/
│   ├── Access_Handler.java
│   ├── Client.java
│   ├── ClientInitalization.java
│   ├── Client_Handler.java
│   ├── DB_Handeler.java
│   ├── Extra.java
│   ├── Server.java
│   └── Server_Printer.java
├── data/
│   ├── User_info/          # Stores User_info.txt (registered accounts)
│   └── tracking/           # Stores tracking.txt (activity log)
└── out/
    └── run/                # Compiled classes
```

## Installation

### Prerequisites

- Java Development Kit (JDK) 8 or later
- A terminal or command prompt
- Network access to `127.0.0.1` on port `22223` (default, local)

Verify your Java installation:

```bash
java -version
javac -version
```

### Setup

Clone the repository (replace `your-username` with the repository owner's username), or download and extract the source files:

```bash
git clone https://github.com/your-username/group-chat-system.git
cd group-chat-system
```

Create the required data and output directories:

```bash
mkdir -p data/User_info data/tracking out/run
```

On Windows (Command Prompt):

```bat
mkdir data\User_info
mkdir data\tracking
mkdir out\run
```

Compile the source files into the run directory:

```bash
javac -d out/run src/*.java
```

On Windows (Command Prompt):

```bat
javac -d out\run src\*.java
```

## Usage

The server must be running before any client connects. Run the following commands from the project root. Keeping the project root as the working directory ensures that relative `data/` paths resolve correctly.

### 1. Start the Server

```bash
java -cp out/run Server
```

Expected output:

```text
Starting Server.
Please Wait..
Server Started Succesfully....
Waiting for clients.....
```

The server listens on port `22223` and accepts multiple clients simultaneously, each handled in its own thread.

### 2. Start a Client

Open a new terminal window for each user, navigate to the project root, and run:

```bash
java -cp out/run Client
```

You will see the welcome banner and a menu:

```text
1. Create a new account.
2. Log in a account.

Enter choise (1 or 2):
```

- **Option 1:** Create a new account. The username must not already exist.
- **Option 2:** Log in to an existing account with the correct password.

Enter your username and password when prompted. Usernames and passwords cannot contain spaces because input is read one token at a time.

### 3. Chat

After successful login or registration, you are placed in the chat:

```text
You have entered the chat.
```

Type a message and press Enter to send it. Messages are broadcast to all other connected clients and formatted as:

```text
alice: Hello everyone!
```

Server notifications (such as users joining or leaving) appear in red. Messages from other users appear in blue.

## Example Session

### Terminal 1 (Server)

```text
Starting Server.
Please Wait..
Server Started Succesfully....
Waiting for clients.....
alice has created a account in this chat at Monday Jan 15, 2024  10:32:05.
```

### Terminal 2 (Alice)

```text
Enter choise (1 or 2): 1
Enter Username: alice
Enter Password: secret123
You have entered the chat.
hi all!
```

### Terminal 3 (Bob)

```text
Enter choise (1 or 2): 2
Enter Username: bob
Enter Password: pass456
You have entered the chat.
alice: hi all!
```

## API

This application does not expose an HTTP API. Its interface is a custom protocol built on Java object serialization over TCP sockets.

### Network Configuration

| Setting | Value |
| Protocol | TCP |
| Server Port | 22223 |
| Client Target | 127.0.0.1 (localhost) |
| Serialization | `ObjectInputStream` / `ObjectOutputStream` |

### Protocol Flow

Authentication phase (repeats until successful):

| Step | Direction | Type | Content |
| 1 | Client → Server | Authentication request | Registration or login selection |
| 2 | Client → Server | Credentials | Username and password |
| 3 | Server → Client | Authentication response | Success or failure |
| 4 | Client ↔ Server | Chat | Messages after successful authentication |

The protocol table is a high-level overview; exact serialized object types and message ordering should be checked against the source code.

## Security Note

This project is intended for local learning and demonstration. Plain-text account storage and Java object deserialization are not suitable for an untrusted network. Before deploying publicly, use password hashing, encrypted transport, and a safer, validated message format.
