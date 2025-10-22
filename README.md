<!-- Banner -->
<p align="center">
  <img src="https://github.com/NeerajSinghProjects/distributed-gfs/blob/main/assets/banner.gif" width="100%" alt="Distributed File System Banner">
</p>

<h1 align="center">🗂️ Distributed File Storage System (GFS-Inspired)</h1>

<p align="center">
  <b>Java | TCP/IP | MySQL | Fault Tolerant | Replication | Leader Election</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Java-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Database-MySQL-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Protocol-TCP/IP-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge">
</p>

---

## ✨ Overview

A **Google File System (GFS)** inspired distributed storage system built using **Java**, **TCP/IP sockets**, and **MySQL**.  
It efficiently stores large files by breaking them into **chunks**, replicating across multiple servers, and ensuring **fault tolerance** with **leader election** and **heartbeat monitoring**.

<p align="center">
  <img src="https://github.com/NeerajSinghProjects/distributed-gfs/blob/main/assets/architecture.gif" width="85%" alt="System Architecture Animation">
</p>

---

## 🏗️ System Architecture


**Components:**
- **Client:** Sends upload/download requests  
- **Master Node:** Controls metadata, chunk mapping, leader election  
- **Chunk Servers:** Store and replicate file chunks  
- **MySQL:** Stores metadata like file-chunk mapping and server status  

---

## ⚙️ Core Features

| Feature | Description |
|----------|-------------|
| 🧩 File Chunking | Splits large files into smaller chunks |
| 💾 Replication | Maintains multiple copies for fault tolerance |
| 🧠 Leader Election | Uses Bully/Raft algorithm for master failover |
| 💓 Heartbeat | Monitors server health for failure detection |
| 🗃️ MySQL Metadata | Tracks chunks, replicas, and node status |

---

## 🗂️ Folder Structure

📁 distributed-gfs/
┣ 📂 master/ # Master server logic
┣ 📂 chunkserver/ # Chunk servers handling storage
┣ 📂 client/ # Client for upload/download
┣ 📂 common/ # Shared classes (models, utils)
┣ 📂 sql/
┃ ┗ schema.sql # MySQL metadata schema
┣ 📄 compile.sh # Quick compile script
┣ 📄 sample.txt # Test file
┗ 📄 README.md # You are here 😎


---

## 🛠️ Setup & Run (VS Code / Terminal)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/NeerajSinghProjects/distributed-gfs.git
cd distributed-gfs
2️⃣ Compile
sh compile.sh

3️⃣ Run the Master Node
java -cp out master.MasterNode

4️⃣ Run Chunk Servers (in new terminals)
java -cp out chunkserver.ChunkServer

5️⃣ Run the Client
java -cp out client.Client

🧮 Database Setup (MySQL)
CREATE DATABASE gfs;
USE gfs;

CREATE TABLE servers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  ip VARCHAR(255),
  port INT,
  last_heartbeat TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE files (
  id INT AUTO_INCREMENT PRIMARY KEY,
  filename VARCHAR(255),
  chunks INT
);

CREATE TABLE chunks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  file_id INT,
  server_id INT,
  chunk_index INT,
  FOREIGN KEY (file_id) REFERENCES files(id),
  FOREIGN KEY (server_id) REFERENCES servers(id)
);

🧠 How It Works (In Simple Steps)

Client → Master: Sends file upload request

Master: Splits file into chunks, assigns servers

ChunkServers: Store chunks & replicas

Master: Tracks all metadata in MySQL

Heartbeat: Ensures servers are active

Failure Recovery: Auto re-replicates lost chunks

<p align="center"> <img src="https://github.com/NeerajSinghProjects/distributed-gfs/blob/main/assets/workflow.gif" width="80%" alt="Workflow Animation"> </p>
💡 Future Enhancements

🌐 Add REST API for web-based client

🧬 Implement full Raft leader election

🔐 Add authentication layer for clients

📦 Add dynamic load balancing

👨‍💻 Developer

Neeraj Singh
🚀 CS Student | Java & Flutter Developer | Full-Stack Learner
📍 Bhopal, India
🌐 LinkedIn
 • GitHub

📸 Preview
<p align="center"> <img src="https://github.com/NeerajSinghProjects/distributed-gfs/blob/main/assets/ui-demo.gif" width="80%" alt="Demo Animation"> </p>
🧾 License

This project is licensed under the MIT License – feel free to use and modify with credit.

<p align="center"> <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&duration=3000&pause=1000&color=00C2FF&center=true&vCenter=true&width=600&lines=Distributed+File+System+Project+✨;Built+with+Java+%2B+TCP%2FIP+%2B+MySQL+🚀;By+Neeraj+Singh+💻"> </p> ```
🎨 To Make It Fully Aesthetic

Create a folder in your project:

assets/
 ┣ banner.gif
 ┣ architecture.gif
 ┣ workflow.gif
 ┗ ui-demo.gif


You can use:

Free animation from https://undraw.co/illustrations

GIF maker: https://ezgif.com/

Typing banner generator: https://readme-typing-svg.herokuapp.com
