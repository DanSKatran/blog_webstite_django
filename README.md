# Kapustino Space

Website of the Kapustino Center for Contemporary Art.

**Production website:** https://kapustino.space

## Technology stack

- Python 3.10
- Django 3.2.16
- SQLite
- Gunicorn
- Nginx
- Let's Encrypt / Certbot
- Django Modeltranslation
- Bootstrap 5
- WhiteNoise

The application runs directly on Linux using a Python virtual environment, without Docker.

## 1. Project structure

```text
blog_webstite_django/
??? .git/
??? .gitignore
??? README.md
??? requirements.txt
??? venv/
??? blog_website/
    ??? manage.py
    ??? db.sqlite3
    ??? media/
    ??? locale/
    ??? collected_static/
    ??? blog/
    ??? blog_website/
        ??? settings.py
        ??? urls.py
        ??? wsgi.py
```

Important directories:

- `db.sqlite3` Ч database containing users, posts and translated content.
- `media/` Ч uploaded photographs, videos and other files.
- `locale/` Ч interface translations.
- `collected_static/` Ч generated static files.
- `venv/` Ч Python virtual environment.

The database, media and virtual environment should not be tracked by Git.

## 2. Installation

### System dependencies

For Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y git curl ca-certificates gettext sqlite3
```

### Python version

The current project uses legacy dependencies compatible with Python 3.10.

If Python 3.10 is not available on the server, install it using `uv`:

```bash
curl -LsSf https://astral.sh/uv/install.sh -o /tmp/uv-install.sh
sh /tmp/uv-install.sh

export PATH="$HOME/.local/bin:$PATH"

sudo mkdir -p /opt/kapustino-python
export UV_PYTHON_INSTALL_DIR=/opt/kapustino-python

uv python install 3.10
```

Do not replace the operating system's default Python installation.

### Clone the repository

```bash
cd /home
git clone git@github.com:DanSKatran/blog_webstite_django.git
cd blog_webstite_django
```

For private repository access, generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "kapustino-space-server"
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to GitHub under:

Repository ? Settings ? Deploy keys

Enable write access only if commits need to be pushed directly from the server.

### Create a virtual environment

Using an existing Python 3.10 installation:

```bash
python3.10 -m venv venv
```

Alternatively, using `uv`:

```bash
uv venv --python 3.10 --seed venv
```

Activate the environment and install dependencies:

```bash
source venv/bin/activate

pip install -r requirements.txt
pip install gunicorn

pip check
```

## 3. Local development

Activate the virtual environment:

```bash
cd /home/blog_webstite_django
source venv/bin/activate
cd blog_website
```

For a new installation without an existing database:

```bash
python manage.py migrate
python manage.py createsuperuser
```

Check the application:

```bash
python manage.py check
```

Launch the development server:

```bash
python manage.py runserver 127.0.0.1:8000
```

Open:

http://127.0.0.1:8000/

Stop the development server using `Ctrl+C`.

The Django development server must not be used as the public production server.

### Administration

The superuser manages website content, including:

- Posts and articles
- Photographs
- Videos
- Translated content

## 4. Production deployment

### Production configuration

| Parameter | Value |
|---|---|
| Domain | kapustino.space |
| Server IP | 194.156.118.51 |
| Project directory | /home/blog_webstite_django |
| Django directory | /home/blog_webstite_django/blog_website |
| Virtual environment | /home/blog_webstite_django/venv |
| Gunicorn address | 127.0.0.1:8000 |
| Database | SQLite |
| Service user | kapustino |

### Django settings

Production settings are located in:

```text
blog_website/blog_website/settings.py
```

Required configuration:

```python
DEBUG = False

ALLOWED_HOSTS = [
    'localhost',
    '127.0.0.1',
    'kapustino.space',
    '194.156.118.51',
]
```

Recommended HTTPS settings when running behind Nginx:

```python
SECURE_PROXY_SSL_HEADER = (
    'HTTP_X_FORWARDED_PROTO',
    'https',
)

SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

Keep production secrets outside the Git repository.

### Collect static files

```bash
python manage.py collectstatic --noinput
```

### Create the application service user

For a new server:

```bash
sudo useradd --system --user-group \
    --create-home \
    --home-dir /home/kapustino \
    --shell /usr/sbin/nologin kapustino
```

Configure database and media permissions:

```bash
cd /home/blog_webstite_django/blog_website

sudo chown kapustino:kapustino db.sqlite3
sudo chmod 600 db.sqlite3

sudo chown -R kapustino:kapustino media
sudo chmod -R u+rwX,a+rX media

sudo chgrp kapustino .
sudo chmod 1775 .

sudo chmod -R a+rX collected_static
```

SQLite requires write access to both the database file and its containing directory.

### Gunicorn configuration

Create:

```text
/etc/systemd/system/gunicorn.service
```

Configuration:

```ini
[Unit]
Description=Kapustino Space Gunicorn
After=network.target

[Service]
User=kapustino
Group=kapustino
WorkingDirectory=/home/blog_webstite_django/blog_website

ExecStart=/home/blog_webstite_django/venv/bin/gunicorn \
    --workers 2 \
    --timeout 120 \
    --bind 127.0.0.1:8000 \
    blog_website.wsgi:application

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and launch Gunicorn:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gunicorn
```

Check the service:

```bash
sudo systemctl status gunicorn
```

Test the application:

```bash
curl -I -H "Host: kapustino.space" \
    http://127.0.0.1:8000/
```

### Nginx configuration

Install Nginx and Certbot:

```bash
sudo apt install -y nginx certbot \
    python3-certbot-nginx dnsutils
```

Create:

```text
/etc/nginx/sites-available/kapustino.space
```

Initial HTTP configuration:

```nginx
server {
    listen 80;
    server_name kapustino.space;

    client_max_body_size 500M;

    location /static/ {
        alias /home/blog_webstite_django/blog_website/collected_static/;
        expires 7d;
    }

    location /media/ {
        alias /home/blog_webstite_django/blog_website/media/;
        expires 7d;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }
}
```

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/kapustino.space \
    /etc/nginx/sites-enabled/kapustino.space
```

On a dedicated server, disable the default website:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Check and launch Nginx:

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

### DNS configuration

The VPS is hosted by Beget. The domain currently uses REG.RU nameservers.

```text
ns1.reg.ru
ns2.reg.ru
```

Configure the A record in REG.RU:

```text
Type: A
Name: @
Value: 194.156.118.51
```

Check DNS resolution:

```bash
dig kapustino.space A +short
dig kapustino.space NS +short

dig @ns1.reg.ru kapustino.space A +short
dig @ns2.reg.ru kapustino.space A +short
```

Allow incoming connections on ports 80 and 443. Gunicorn's port 8000 should remain private.

### HTTPS certificate

After DNS resolves to the correct server:

```bash
sudo certbot --nginx -d kapustino.space
```

Certbot automatically modifies the Nginx configuration to enable HTTPS.

Test automatic certificate renewal:

```bash
sudo certbot renew --dry-run
```

Verify the website:

```bash
curl -I https://kapustino.space
curl -I http://kapustino.space
```

HTTPS should return HTTP 200. HTTP should redirect to HTTPS.

## 5. Updating the production website

### Download updates from GitHub

```bash
cd /home/blog_webstite_django

git status
git pull --ff-only

source venv/bin/activate
cd blog_website
```

If dependencies have changed:

```bash
pip install -r ../requirements.txt
```

Check the application:

```bash
python manage.py check
```

If database migrations are required, create a database backup before applying them:

```bash
python manage.py showmigrations
python manage.py migrate --plan
```

After reviewing the migration plan and backing up the database:

```bash
python manage.py migrate
```

Update static files and translations if necessary:

```bash
python manage.py collectstatic --noinput
python manage.py compilemessages
```

Restart the application:

```bash
sudo systemctl restart gunicorn
```

Check that the website is responding:

```bash
curl -I https://kapustino.space
```

Nginx does not need to be restarted after normal Django code, template or translation updates.

### Push changes from the server

Review all changes before committing:

```bash
git status
git diff
```

Stage only the required files:

```bash
git add path/to/modified/file
git commit -m "Description of changes"
git push
```

Do not commit the database, uploaded media, virtual environment or private configuration.

## 6. Translations

The project uses Django internationalization for interface translations and Django Modeltranslation for translated database content.

### Translation files

```text
locale/
??? en/
    ??? LC_MESSAGES/
        ??? django.po
        ??? django.mo
```

- `.po` Ч editable translation source.
- `.mo` Ч compiled translation file used by Django.

### Mark text for translation

In HTML templates:

```django
{% load i18n %}

{% trans "“екст дл€ перевода" %}
```

### Generate or update translations

Activate the virtual environment:

```bash
cd /home/blog_webstite_django
source venv/bin/activate
cd blog_website
```

Generate English translation entries from HTML templates:

```bash
python manage.py makemessages -l en -e html
```

To extract translations from Python files as well:

```bash
python manage.py makemessages -l en
```

Edit the translation file:

```bash
nano locale/en/LC_MESSAGES/django.po
```

Example:

```po
msgid " апустинский центр современного искусства"
msgstr "Kapustino Center for Contemporary Art"
```

Remove the `#, fuzzy` marker from entries after verifying their translations.

### Compile translations

```bash
python manage.py compilemessages
```

Restart Gunicorn:

```bash
sudo systemctl restart gunicorn
```

Commit the updated `.po` files to Git. Compiled `.mo` files can either be tracked in Git or generated during deployment.

### Add a new language

Generate a translation file using the appropriate language code:

```bash
python manage.py makemessages -l fr -e html
```

Add the language to Django's `LANGUAGES` setting, provide translations and compile the messages.

If the new language is also required for Django Modeltranslation database fields, review the necessary model configuration and database migrations.

### Translation troubleshooting

If Django reports that `msguniq`, `msgfmt` or `xgettext` cannot be found:

```bash
sudo apt install -y gettext
```

Check the configured translation paths:

```bash
python manage.py shell -c "
from django.conf import settings
print(settings.LANGUAGE_CODE)
print(settings.LANGUAGES)
print(settings.LOCALE_PATHS)
"
```

## 7. Backup and disaster recovery

### Files required for recovery

The following data must be backed up independently of Git:

- `blog_website/db.sqlite3`
- `blog_website/media/`
- Translation files not tracked by Git
- Private application configuration
- `/etc/systemd/system/gunicorn.service`
- `/etc/nginx/sites-available/kapustino.space`

### Create a database backup

```bash
cd /home/blog_webstite_django/blog_website

sudo mkdir -p /var/backups/kapustino
sudo chmod 700 /var/backups/kapustino

sudo sqlite3 db.sqlite3 \
    ".backup /var/backups/kapustino/db-$(date +%F-%H%M%S).sqlite3"
```

Check database integrity:

```bash
sudo sqlite3 db.sqlite3 "PRAGMA integrity_check;"
```

Expected result:

```text
ok
```

### Back up uploaded media

```bash
sudo tar -czf \
    /var/backups/kapustino/media-$(date +%F-%H%M%S).tar.gz \
    media/
```

For a consistent database and media backup, temporarily stop application writes while creating both backups.

Transfer backups to independent external storage. Backups stored only on the production VPS are insufficient in the event of server loss.

### Restore the website on a new server

1. Prepare a new Linux server.
2. Configure GitHub SSH access.
3. Clone the Git repository.
4. Recreate the Python virtual environment.
5. Install dependencies.
6. Restore `db.sqlite3` and `media/`.
7. Restore translation files and private configuration.
8. Verify database integrity.
9. Check database migration status.
10. Collect static files and compile translations.
11. Configure file ownership and permissions.
12. Configure Gunicorn and Nginx.
13. Update DNS records.
14. Generate a new HTTPS certificate.
15. Verify website content and administration.

Do not restore the entire old operating system over a new server.

Do not overwrite the Git repository with outdated application files from a backup.

Do not initialize an empty database or apply migrations before checking the recovered database.

If a raw SQLite backup contains WAL or journal files, preserve them during recovery.

## 8. Useful server commands

### Activate the Python environment

```bash
cd /home/blog_webstite_django
source venv/bin/activate
cd blog_website
```

### Gunicorn

```bash
sudo systemctl start gunicorn
sudo systemctl stop gunicorn
sudo systemctl restart gunicorn
sudo systemctl status gunicorn
```

View recent logs:

```bash
sudo journalctl -u gunicorn -n 100 --no-pager
```

Follow live logs:

```bash
sudo journalctl -u gunicorn -f
```

### Nginx

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl status nginx
```

View Nginx logs:

```bash
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
```

### Django

```bash
python manage.py check
python manage.py showmigrations
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py compilemessages
```

### Server diagnostics

```bash
df -h
free -h
ss -ltnp
```

### DNS and HTTPS

```bash
dig kapustino.space A +short
curl -I https://kapustino.space
sudo certbot certificates
sudo certbot renew --dry-run
```

## 9. Maintenance and security

The current application uses legacy versions of Python and Django that are no longer supported upstream.

A future maintenance update should include:

- Upgrade to a supported Python version.
- Upgrade to Django 5.2 LTS or another supported release.
- Update and pin application dependencies, including Gunicorn.
- Review Django production security settings.
- Review custom media-serving views for path traversal vulnerabilities.
- Configure automated off-site database and media backups.
- Periodically test disaster recovery.

Always test dependency upgrades against a copy of the production database before deploying them.