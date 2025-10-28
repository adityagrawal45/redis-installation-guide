🧠 Redis Installation Guide
📘 Overview

Redis (Remote Dictionary Server) is an open-source, in-memory key–value data store used as a database, cache, and message broker.

This guide explains how to install and run Redis on:

Windows

macOS

Linux (Ubuntu/Debian)

Docker

⚙️ 1. Install Redis on Windows

Redis doesn’t have an official native Windows version, but you can run it using WSL (Windows Subsystem for Linux) or Docker.

Option 1: Using WSL (Recommended)

Enable WSL

wsl --install


Restart your system if prompted.

Install Ubuntu

Open Microsoft Store → Search for Ubuntu → Click Install

Open Ubuntu terminal and run:

sudo apt update
sudo apt install redis-server -y


Start Redis

sudo service redis-server start


Verify installation

redis-cli ping


Expected output:

PONG

Option 2: Using Docker (Cross-platform)

If you have Docker installed:

Pull Redis image

docker pull redis


Run Redis container

docker run -d --name redis -p 6379:6379 redis


Access Redis CLI

docker exec -it redis redis-cli


Test Redis

set name "Aditya"
get name


Output:

"Aditya"

🍎 2. Install Redis on macOS
Using Homebrew

Install Homebrew (if not already)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"


Install Redis

brew install redis


Start Redis

brew services start redis


Test

redis-cli ping


Output:

PONG

🐧 3. Install Redis on Linux (Ubuntu/Debian)

Update packages

sudo apt update


Install Redis

sudo apt install redis-server -y


Enable Redis to start on boot

sudo systemctl enable redis-server


Start Redis

sudo systemctl start redis-server


Check status

sudo systemctl status redis-server


Verify

redis-cli ping


Output:

PONG

🧩 4. Redis Configuration (Optional)

Configuration file:

/etc/redis/redis.conf


To edit:

sudo nano /etc/redis/redis.conf


Common options:

bind 127.0.0.1 → Change to 0.0.0.0 for external access (not recommended for production without auth)

protected-mode yes

port 6379

After editing:

sudo systemctl restart redis-server

🧪 5. Test Basic Commands
redis-cli
> set name "Redis"
> get name
"Redis"
> keys *
1) "name"

🔒 6. Uninstall Redis
On Ubuntu/Debian
sudo apt purge redis-server
sudo apt autoremove

On macOS
brew uninstall redis

On Docker
docker stop redis
docker rm redis

🧰 Troubleshooting
Issue	Possible Fix
redis-cli: command not found	Add Redis path to $PATH or reinstall
Redis not starting	Check logs: sudo journalctl -u redis-server
Can’t connect from another machine	Update bind in redis.conf and open port 6379 in firewall
🧾 References

Redis Official Docs

Docker Hub – Redis Image

Homebrew Redis Formula

Author: Aditya Agrawal
Repository Purpose: Personal Redis installation reference guide

