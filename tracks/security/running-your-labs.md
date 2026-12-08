# Running Your Labs

Your labs listen only on your own laptop (127.0.0.1). Never change that. Never point a tool at anything that is not on this page or in a written scope from the system's owner.

## OWASP Juice Shop (weeks 1 and 2)

A web shop that is insecure on purpose. Your setup script already downloaded it.

- **Start:** `docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop`
- **Open:** `http://localhost:3000`
- **Stop:** `docker stop juice-shop`
- **Start again later:** `docker start juice-shop`
- **Reset everything:** `docker rm -f juice-shop`, then run the start command again.
- **Score board:** Juice Shop hides a page that lists its challenges. Finding it is your first challenge.

## See every request with Burp

The easiest way is Burp's own browser. It works without extra setup.

1. Open **Burp Suite Community** and start a temporary project with the default settings.
2. Go to **Proxy**, then **Intercept**, and click **Open browser**.
3. In that browser, open `http://localhost:3000`.
4. Go to **Proxy**, then **HTTP history**. Every request and response is there.
5. Right-click a request and choose **Send to Repeater** to change it and send it again.

Keep **Intercept** off unless you want to stop and edit a request before it is sent.

## OWASP crAPI (week 3)

An API that is vulnerable on purpose, with a web front end. It runs several containers, so give it 10 minutes the first time.

```bash
cd ~/projects
curl -L -o crapi.zip https://github.com/OWASP/crAPI/archive/refs/heads/main.zip
unzip crapi.zip
cd crAPI-main/deploy/docker
docker compose pull
docker compose -f docker-compose.yml --compatibility up -d
```

- **Open:** `http://localhost:8888`
- **Its email inbox** (for sign-up and password reset emails): `http://localhost:8025`
- **Stop:** in the same folder, `docker compose -f docker-compose.yml stop`
- **Start again:** `docker compose -f docker-compose.yml start`

Never set `LISTEN_IP` to anything. The default (127.0.0.1) keeps crAPI on your laptop only.

## The sample code for week 3

For the code review part of week 3 you scan the source code of Juice Shop itself. It is a public project that is insecure on purpose. You can compare what the scanners find with what you found by hand in week 2.

```bash
cd ~/projects
git clone https://github.com/juice-shop/juice-shop.git sample-repo
semgrep scan --config auto sample-repo > ~/projects/semgrep-raw.txt
docker run --rm -v ~/projects/sample-repo:/repo zricethezav/gitleaks detect --source /repo -v > ~/projects/gitleaks-raw.txt
```

The raw results stay outside your repo. In your repo, commit the triaged list: every result marked real or false alarm, with a one-line reason.

## When a lab misbehaves

**The page does not open**
Run `docker ps`. If the container is not listed, start it again. If it is listed, wait a minute and refresh.

**"port is already allocated"**
An old copy is still running. Run `docker ps -a`, then `docker rm -f` with its name, and start again.

**The laptop is slow with crAPI running**
Stop Juice Shop while you use crAPI, and stop crAPI when you finish for the day.
