# Secure Chat Application

A 2-user encrypted chat application with a GUI, built for an Information Security mini project. Messages are encrypted with **Fernet symmetric encryption**, and the encryption key is exchanged automatically between server and client — no manual copy-paste required.

👤 **GitHub:** [aneesatariq-1](https://github.com/aneesatariq-1)

---

## ✨ Features

- **Client/Server architecture** over TCP sockets (`socket` module)
- **Automatic key exchange** — the server generates a Fernet key and sends it to the client on connection
- **Fernet symmetric encryption** (via the [`cryptography`](https://cryptography.io/) library) for every message sent in either direction
- **GUI (Tkinter)** for both server and client, showing:
  - The raw encrypted bytes being transmitted
  - The decrypted, human-readable chat log
- **Threaded networking** — send and receive run concurrently so the GUI stays responsive

## 🛠️ Built With

- Python
- `socket` (networking)
- `threading`
- [`cryptography`](https://cryptography.io/) — `Fernet`
- `tkinter` — GUI

## 📂 Project Structure

```
Information-security/
├── Server-GUI.py   # run this first — starts the server and generates the encryption key
├── Client-GUI.py   # run this second — connects to the server and receives the key
└── project.py      # combined reference copy of both server and client logic
```

## 🚀 Getting Started

```bash
git clone https://github.com/aneesatariq-1/Information-security.git
cd Information-security

pip install cryptography
```

1. **Start the server** (in one terminal):
   ```bash
   python Server-GUI.py
   ```
   This opens the server GUI, generates a Fernet key, and waits for a client to connect on `127.0.0.1:9999`.

2. **Start the client** (in a second terminal):
   ```bash
   python Client-GUI.py
   ```
   This connects to the server, automatically receives the encryption key, and opens the client GUI.

3. Type a message in either window and click **Send** — the message is encrypted before it's transmitted, and both windows show the encrypted bytes alongside the decrypted chat.

## 🔐 How It Works

1. On startup, the server generates a random Fernet key and binds a TCP socket on `127.0.0.1:9999`.
2. When the client connects, the server sends the raw key over the socket — this is the automatic key exchange.
3. Every message typed by either side is encrypted with `Fernet.encrypt()` before being sent, and decrypted with `Fernet.decrypt()` on arrival.
4. Both GUIs display the encrypted payload and the decrypted conversation side by side, so the encryption is visible rather than hidden.

## ⚠️ Notes

- This demonstrates encryption in transit for a **local, trusted network / educational context**. The key exchange is sent in plaintext over the socket, so it is **not secure against a network eavesdropper** — a real-world system would use asymmetric key exchange (e.g. Diffie-Hellman or public-key encryption) to protect the symmetric key itself.
- Both `HOST` and `PORT` are hardcoded to `127.0.0.1:9999`; update these if running client and server on separate machines.

## 📋 Course Context

Built as a mini project for the **Information Security** course, demonstrating symmetric encryption, key exchange, and secure(ish) socket communication.

---

© 2026 Aneesa Tariq. All rights reserved.
