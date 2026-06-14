# Deploy n8n permanently & free (Oracle Cloud + Docker + Caddy)

This runs your Job Matcher form on an always-on server with a public HTTPS URL.

## What you need
- A credit/debit card (Oracle verifies identity; **always-free resources are not charged**).
- ~30–45 minutes.

---

## Step 1 — Create an Oracle Cloud account
1. Go to https://www.oracle.com/cloud/free/ → **Start for free**.
2. Sign up (pick your home region close to you, e.g. Germany Central / Frankfurt).
3. Verify email + card. Wait until the console is ready.

## Step 2 — Create an always-free VM
1. Console → **☰ Menu → Compute → Instances → Create instance**.
2. **Image:** click *Edit* → choose **Canonical Ubuntu 22.04**.
3. **Shape:** click *Edit* → **Ampere** → `VM.Standard.A1.Flex` (always-free: set 1–2 OCPUs, 6–12 GB RAM).
   - If you see "out of capacity", try a different Availability Domain or region, or retry later.
4. **SSH keys:** choose *Generate a key pair for me* → **download the private key** (keep it safe).
5. **Create**. When it's running, copy the **Public IP address**.

## Step 3 — Open the firewall (two places!)
**A) Oracle security list:**
1. On the instance page → click the **subnet** → **Security Lists** → the default list.
2. **Add Ingress Rules** (do this twice):
   - Source `0.0.0.0/0`, IP Protocol **TCP**, Destination Port **80**
   - Source `0.0.0.0/0`, IP Protocol **TCP**, Destination Port **443**

**B) OS firewall (run on the server in Step 5):**
```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo netfilter-persistent save
```

## Step 4 — Get a free domain (DuckDNS)
HTTPS needs a domain (not a bare IP).
1. Go to https://www.duckdns.org → sign in.
2. Create a subdomain, e.g. `munish-jobmatcher` → it becomes `munish-jobmatcher.duckdns.org`.
3. Set its IP to your VM's **Public IP** → **update**.

## Step 5 — Connect to the server
From your PC (PowerShell), using the key you downloaded:
```powershell
ssh -i C:\path\to\your-key.key ubuntu@YOUR_PUBLIC_IP
```
(Type `yes` on first connect.) Then run the firewall commands from Step 3B.

## Step 6 — Install Docker
```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
```
Log out and back in (`exit`, then SSH again) so Docker works without `sudo`.

## Step 7 — Upload the config files
On the server:
```bash
mkdir ~/n8n && cd ~/n8n
```
Create the three files here (paste contents from `D:\JobMatcher\deploy\`):
- `docker-compose.yml`
- `Caddyfile`
- `.env`  (copy from `.env.example`, fill in your real `DOMAIN` and a generated key)

Generate the encryption key:
```bash
openssl rand -hex 24
```
Put that value into `.env` as `N8N_ENCRYPTION_KEY`, and set `DOMAIN=your-subdomain.duckdns.org`.

> Quick way to create files on the server: `nano docker-compose.yml` → paste → Ctrl+O, Enter, Ctrl+X. Repeat for the others.

## Step 8 — Launch
```bash
docker compose up -d
docker compose logs -f
```
Caddy will fetch an HTTPS certificate automatically (takes ~30s). When logs settle, press Ctrl+C (containers keep running).

## Step 9 — Set up n8n
1. Open **https://your-subdomain.duckdns.org** in your browser.
2. Create your owner account.
3. **Import** `n8n-job-matcher.json`.
4. Confirm the Groq key is in both LLM nodes; add your **SMTP** email credential; set **From Email**.
5. Toggle the workflow **Active**.
6. Open the **On form submission** node → copy the **Production URL** → that's your public, permanent form link. 🎉

---

## Maintenance
- **Update n8n:** `cd ~/n8n && docker compose pull && docker compose up -d`
- **Logs:** `docker compose logs -f n8n`
- **Restart:** `docker compose restart`
- Data (workflows, credentials) lives in the `n8n_data` Docker volume and survives restarts/updates.

## Cost
Oracle Ampere A1 (up to 4 OCPU / 24 GB) + 2 small block volumes are in the **Always Free** tier. As long as you stay within those limits, this costs €0/month.
