# Home SOC Lab
 
A home security operations (SOC) lab for practicing detection engineering with the Elastic Stack. Everything runs locally in Docker on a laptop.
 
## Architecture
 
| Component | Role | Address |
|---|---|---|
| Elasticsearch | Stores and searches log data | http://localhost:9200 |
| Kibana | UI for searching logs, dashboards, and detection rules (Elastic Security) | http://localhost:5601 |
| DVWA (Damn Vulnerable Web App) | Intentionally vulnerable target for practicing attacks | http://localhost:8080 |
 
All services are bound to `127.0.0.1`, so they are only reachable from this machine and never exposed to the local network.
 
## Setup
 
### Prerequisites
- macOS (Linux, or Windows with WSL 2, should also work)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with at least 4–6 GB of memory allocated (Settings → Resources)
Confirm Docker works:
```bash
docker run hello-world
```
 
### 1. Elastic Stack (Elasticsearch + Kibana)
Installed with Elastic's official [start-local](https://github.com/elastic/start-local) script:
```bash
mkdir -p ~/seclab && cd ~/seclab
curl -fsSL https://elastic.co/start-local | sh
```
 
This creates an `elastic-start-local/` folder containing the Docker Compose file and a `.env` file with generated credentials. **`.env` is excluded from this repo via `.gitignore`.**
 
Verify Elasticsearch is responding:
```bash
cd elastic-start-local
source .env
curl $ES_LOCAL_URL -H "Authorization: ApiKey ${ES_LOCAL_API_KEY}"
```
 
Log in to Kibana at http://localhost:5601 as `elastic` using the password in `.env`.
 
### 2. Vulnerable target (DVWA)
```bash
docker run -d --name dvwa -p 127.0.0.1:8080:80 vulnerables/web-dvwa
docker ps   # PORTS column should show 127.0.0.1:8080->80
```
Open http://localhost:8080, log in with the DVWA default credentials (`admin` / `password`), and click **Create / Reset Database**.
 
### 3. Kibana Security
- Go to **Security → Rules → Detection rules** and install Elastic's prebuilt rules (left disabled until log data is flowing).
- If Security doesn't appear in the menu: **Stack Management → Spaces → Default → Solution view → Security** (or Classic).
## Everyday use
 
```bash
# Start the lab
cd ~/seclab/elastic-start-local && ./start.sh
docker start dvwa
 
# Stop the lab (data is preserved)
cd ~/seclab/elastic-start-local && ./stop.sh
docker stop dvwa
```
 
## Roadmap
- [x] Stand up Elasticsearch + Kibana in Docker
- [x] Deploy DVWA as a localhost-only target
- [ ] Log ingestion: ship target logs into Elastic with Elastic Agent
- [ ] Stage attacks (brute force, web scanning, reverse shell) from an attacker container
- [ ] Write detection rules for each attack, mapped to MITRE ATT&CK techniques
- [ ] Integrate vulnerability scanning with my vulnerability prioritization model
## Lab Notes
 
**11/26/26 — Initial setup**
- Learned the basics of Docker: pulling images, running containers, and port binding.
- Stood up Elasticsearch + Kibana with `start-local` and deployed DVWA.
- Bound all services to `127.0.0.1` so the vulnerable app isn't exposed to the network.
- Connected the repo to GitHub and kept credentials out of version control with `.gitignore`.
 
