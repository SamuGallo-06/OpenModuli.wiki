# Getting Started
You can install OpenModuli on your computer or network server just like any other software.
However, we strongly recommend installing the software in a Docker container.

### Why Docker?
Docker provides an isolated and reproducible environment, independent of the host operating system.
This prevents conflicts between dependencies and greatly simplifies the management of updates.

## Standard Installation

### Linux
First of all, open a terminal and clone the repository:
```bash
git clone https://github.com/SamuGallo-06/OpenModuli.git
```
Move to the OpenModuli directory:
```bash
cd OpenModuli
```
Install all Python dependencies (it is recommended to use a virtual environment):
```bash
pip3 install -r requirements.txt
```
Now you are ready to run OpenModuli. Simply run:
```bash
python3 main.py
```
And continue with the system configuration.

### Windows
First of all, make sure you have [Python 3](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads) installed.

Open a terminal (Command Prompt or PowerShell) and clone the repository:
```bash
git clone https://github.com/SamuGallo-06/OpenModuli.git
```
Move to the OpenModuli directory:
```bash
cd OpenModuli
```
Install all Python dependencies (it is recommended to use a virtual environment):
```bash
pip install -r requirements.txt
```
Now you are ready to run OpenModuli. Simply run:
```bash
python main.py
```
And continue with the system configuration.

## Docker Installation

> **Note:** Make sure Docker Engine and Docker Compose are installed and running before proceeding.

Clone the repository:
```bash
git clone https://github.com/SamuGallo-06/OpenModuli.git
```
Move to the OpenModuli directory:
```bash
cd OpenModuli
```
Start the container:
```bash
docker compose up -d
```
OpenModuli will be available at `http://localhost:5000`.

### Accessing from other devices
By default, OpenModuli is reachable from any device on the same local network at `http://<server-ip>:5000`
If you want to expose OpenModuli over the internet, we recommend placing a reverse proxy
(such as [Nginx](https://nginx.org) or [Caddy](https://caddyserver.com)) in front of it
and enabling HTTPS.