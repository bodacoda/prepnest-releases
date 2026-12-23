<p align="center"><img src="logo.png" width="128" alt="PrepNest logo"></p>
<h1 align="center">PrepNest</h1>
<p align="center">A self-hosted exam preparation portal with multiple-choice questions and spaced repetition.</p>

<p align="center"><a href="../../releases/latest"><b>⬇️ Download the latest release</b></a></p>

![Course page with progress, learning modes and topics](screenshots/course.png)

## Features

- **Practice** all questions of a course with instant feedback and explanations. A Leitner system with five boxes tracks what you already know and asks weak questions first.
- **Review mistakes** until they stick.
- **Flag questions** and practise them separately until you feel sure.
- **Exam simulation** with random questions, optional time limit and pass mark.
- **Progress** per course and topic, activity over the last 14 days and learning streaks.
- **Questions with images**, single and multiple choice.
- **Course management** in the browser: create and edit courses, import JSON or ZIP, import from PDF or photos (OCR runs locally), export.
- **Users and roles** (user, editor, admin), local accounts and Microsoft Entra ID sign-in.
- **English and German** user interface.
- **JSON API** for native apps.
- **Easy to run:** a single binary with an embedded SQLite database. No external services needed.

| Dashboard | Question |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Question with diagram](screenshots/question.png) |

## Installation

Downloads are available for Linux **amd64** (Intel/AMD) and **arm64** (e.g. Raspberry Pi 4/5 with a 64-bit OS) on the [releases page](../../releases/latest). Each archive contains the program, an install script and a Docker Compose setup.

> [!IMPORTANT]
> The first account that registers becomes the **administrator**. Register right after installation, before the site is reachable by others. Self-registration is enabled by default; you can turn it off under *Admin*.

### Option 1: Debian / Ubuntu

```bash
VERSION=0.9.3
ARCH=$(dpkg --print-architecture)   # amd64 or arm64
wget https://github.com/bodacoda/prepnest-releases/releases/download/v$VERSION/prepnest_${VERSION}_linux_${ARCH}.tar.gz
tar xzf prepnest_${VERSION}_linux_${ARCH}.tar.gz
cd prepnest_${VERSION}_linux_${ARCH}
sudo ./install.sh --url https://prepnest.example.com
```

PrepNest now runs as the systemd service `prepnest` on port 8080. Without a domain, use `--url http://<server-ip>:8080`.

| What | Where |
|---|---|
| Program | `/usr/local/bin/prepnest` |
| Configuration | `/etc/prepnest.env` |
| Data | `/var/lib/prepnest/` |
| Logs | `journalctl -u prepnest` |

Optional, for text recognition in the photo import:

```bash
sudo apt install tesseract-ocr tesseract-ocr-eng tesseract-ocr-deu
```

**Update:** download the new release and run `sudo ./install.sh` again. Configuration and data are kept.

### Option 2: Docker Compose

Download and unpack the archive as above, then inside the folder:

```bash
echo "PREPNEST_BASE_URL=https://prepnest.example.com" > .env
docker compose up -d --build
```

Data is stored in the Docker volume `prepnest-data`.

**Update:** unpack the new release, copy your `.env` over and run `docker compose up -d --build`.

> [!WARNING]
> Installed with 0.9.2 or earlier? Run `docker compose ls` first. If your project is not called `prepnest`, add `-p <old-project-name>` to this and every later compose command. Otherwise PrepNest starts with a new, empty volume. Your data is still in the old one.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `PREPNEST_BASE_URL` | `http://localhost:8080` | Public URL. With `https://`, cookies are marked `Secure`. |
| `PREPNEST_ADDR` | `:8080` | Listen address |
| `PREPNEST_DB` | set by installer | SQLite database file (includes images) |
| `PREPNEST_TRUSTED_PROXIES` | private networks (`none` with Docker Compose) | Reverse proxies whose `X-Forwarded-For` header is trusted |

For access over the internet, put PrepNest behind a reverse proxy that provides HTTPS (nginx, Caddy, Traefik, …) and set `PREPNEST_TRUSTED_PROXIES` to the proxy's address.

### Microsoft Entra ID

1. In the Azure portal create an app registration with platform **Web**.
2. Redirect URI: `<BASE_URL>/auth/entra/callback`
3. Create a client secret and enter tenant ID, client ID and secret in PrepNest under *Admin*.

## Backup

Back up the data directory. It contains the database (`prepnest.db`) and the key file (`prepnest.db.key`) that encrypts the Entra ID client secret. Stop the service first so the copy is consistent.

## Course format

Import courses as `.json`, or as `.zip` containing `course.json` and the images.

```json
{
  "slug": "my-course",
  "title": "My Course",
  "description": "…",
  "language": "en",
  "pass_percent": 70,
  "exam_questions": 20,
  "exam_minutes": 30,
  "questions": [
    {
      "id": "q1",
      "topic": "Basics",
      "text": "Which protocol resolves host names?",
      "options": [
        { "text": "DNS", "correct": true },
        { "text": "DHCP" }
      ],
      "explanation": "Optional"
    }
  ]
}
```

- More than one correct option makes it a multiple-select question.
- Add images with `"image": "images/a.png"` (path inside the ZIP, or a base64 `data:` URI).
- Importing a course with the same `slug` updates it; progress is kept for questions with the same `id`.

## About

© 2026 Boris Mengler. This repository provides ready-to-run releases and documentation; the source code is not public.
