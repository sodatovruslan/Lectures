# Дарси 9: Деплойменти Django REST Framework бо Nginx ва Gunicorn

Дар ин дарс мо меомӯзем, ки чӣ тавр лоиҳаи Django-и худро дар сервери воқеӣ ҷойгир (Deploy) кунем. Мо домени `softclub.win` ва поддомени `www.softclub.win`-ро истифода мебарем.

Барои ин ба мо **Gunicorn** ва **Nginx** лозим мешавад.

---

## 1. Фаҳмиши асосҳо: Gunicorn ва Nginx чистанд?

Пеш аз оғоз, биёед фаҳмем, ки чаро мо сервери стандартии Django (`python manage.py runserver`)-ро дар продакшн (сервери аслӣ) истифода намебарем.
Сервери дохилии Django танҳо барои таҳия (development) ва тести код пешбинӣ шудааст. Он наметавонад дар як вақт дархостҳои зиёдро қабул кунад ва бехатар нест.

### Gunicorn (Green Unicorn) чист?
Gunicorn ин **WSGI Server** мебошад. Вазифаи асосии он ин аст, ки рамзи (коди) Python-и шуморо ба забоне тарҷума кунад, ки серверҳои веб (ба монанди Nginx) онро фаҳманд.
Gunicorn метавонад якчанд "коргар" (workers) созад ва дар як вақт даҳҳо/садҳо дархостҳоро ба лоиҳаи Django-и шумо фиристад.

### Nginx чист?
Nginx ин **Web Server** ва **Reverse Proxy**-и хеле пуриқтидор мебошад. 
Вазифаҳои асосии Nginx дар лоиҳаи мо:
1. Қабул кардани дархостҳо аз истифодабарандагон (аз браузер) дар домени `www.softclub.win`.
2. Файлҳои статикӣ (CSS, JS, Images) ва медиа файлҳоро мустақиман ва хеле зуд баргардонад (бе он ки Django-ро нороҳат кунад).
3. Дархостҳои динамикиро (ки ба базаи маълумот ва мантиқ ниёз доранд) ба **Gunicorn** ирсол кунад (Reverse Proxy).
4. Таъмин кардани бехатарӣ ва HTTPS (SSL).

**Схемаи корӣ:**
Истифодабаранда (Браузер) ➔ [ Nginx ] ➔ [ Gunicorn ] ➔ [ Django REST Framework ]

---

## 2. Қадами 1: Омодасозии Сервер (Linux Ubuntu)

Ҳангоми харидани сервер (VPS), шумо ба он тавассути SSH пайваст мешавед.

**1. Навсозии система:**
```bash
sudo apt update
sudo apt upgrade -y
```

**2. Насби бастаҳои лозима (Python, pip, venv, Nginx):**
```bash
sudo apt install python3-pip python3-venv nginx -y
```

---

## 3. Қадами 2: Омодасозии лоиҳа

**1. Гузоштани лоиҳа дар сервер:**
Шумо метавонед лоиҳаро аз GitHub гиред (clone) ё бо тариқи SFTP партоед. Мо фарз мекунем, ки лоиҳа дар папкаи `/home/ubuntu/Drf` қарор дорад.

```bash
cd /home/ubuntu/Drf
```

**2. Сохтани муҳити виртуалӣ (Virtual Environment) ва фаъолсозии он:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Насб кардани китобхонаҳо:**
```bash
pip install -r requirements.txt
pip install gunicorn  # Насби Gunicorn хеле муҳим аст!
```

**4. Танзимоти `settings.py` барои Production:**
Дар `server/settings.py` тағйироти зеринро ворид кунед:

```python
# Бехатариро фаъол кунед (ҳеҷ гоҳ дар сервер DEBUG = True набояд бошад!)
DEBUG = False

# Домени худро илова кунед
ALLOWED_HOSTS = ['softclub.win', 'www.softclub.win', 'IP_АДРЕСИ_СЕРВЕР']

# Танзимоти Static ва Media файлҳо (Nginx аз ин ҷо мехонад)
import os

STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media/')
```

**5. Ҷамъоварии файлҳои статикӣ ва Мигратсия:**
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py collectstatic
```

---

## 4. Қадами 3: Танзимоти Gunicorn ҳамчун Сервис (Service)

Барои он ки Gunicorn ҳамеша кор кунад (ҳатто ҳангоми рестарти сервер), мо онро ҳамчун Systemd Service месозем.

**1. Тест кардани Gunicorn:**
Пеш аз сохтани сервис, биёед санҷем, ки оё Gunicorn дуруст кор мекунад:
```bash
gunicorn --bind 0.0.0.0:8000 server.wsgi
```
*Агар хатогӣ надиҳад, `Ctrl+C` -ро пахш кунед то қать кунед.*

**2. Сохтани файли Socket барои Gunicorn:**
```bash
sudo nano /etc/systemd/system/gunicorn.socket
```
Дар дохили он ин кодҳоро нависед:
```ini
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock

[Install]
WantedBy=sockets.target
```
*Барои сабт кардан: `Ctrl+O`, `Enter`, ва барои баромад `Ctrl+X` -ро пахш кунед.*

**3. Сохтани файли Service барои Gunicorn:**
```bash
sudo nano /etc/systemd/system/gunicorn.service
```
Дар дохили он ин кодҳоро нависед:
*(Диққат диҳед: Роҳҳо (paths) ва номи истифодабаранда (`ubuntu`) бояд ба роҳҳои сервери шумо мувофиқ бошад)*
```ini
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/home/ubuntu/Drf
ExecStart=/home/ubuntu/Drf/venv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          server.wsgi:application

[Install]
WantedBy=multi-user.target
```

**4. Фаъолсозӣ ва ба кор андохтани Gunicorn:**
```bash
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```

Барои дидани ҳолати он:
```bash
sudo systemctl status gunicorn
```
*(Бояд `active (running)` навишта шуда бошад)*

---

## 5. Қадами 4: Танзимоти Nginx ва Домен

Акнун мо ба Nginx мефаҳмонем, ки домени `softclub.win` ва `www.softclub.win`-ро гӯш кунад ва дархостҳоро ба Gunicorn гузаронад.

**1. Сохтани файли конфигуратсия барои домен:**
```bash
sudo nano /etc/nginx/sites-available/softclub.win
```

**2. Дохил кардани танзимот:**
```nginx
server {
    listen 80;
    # Домен ва поддомени мо
    server_name softclub.win www.softclub.win;

    # Барои боркунии файлҳои калон (масалан видео ё расмҳои калон)
    client_max_body_size 100M;

    # Фаҳмонидани ҷои файлҳои статикӣ
    location /static/ {
        alias /home/ubuntu/Drf/static/;
    }

    # Фаҳмонидани ҷои медиа файлҳо (расмҳои боркардашуда)
    location /media/ {
        alias /home/ubuntu/Drf/media/;
    }

    # Ирсоли ҳамаи дархостҳои дигар ба Gunicorn
    location / {
        include proxy_params;
        proxy_pass http://unix:/run/gunicorn.sock;
    }
}
```

**3. Фаъолсозии конфигуратсия ва санҷиши хатогиҳо:**
```bash
# Фаъол кардани сайт
sudo ln -s /etc/nginx/sites-available/softclub.win /etc/nginx/sites-enabled/

# Санҷидани он ки оё Nginx хатогӣ дорад ё не
sudo nginx -t
```
*(Агар `syntax is ok` ва `test is successful` набаромад, пас дар файли конфигуратсия хатогӣ ҳаст. Роҳҳо ва нуқтаву вергулҳо `;` -ро тафтиш кунед).*

**4. Перезагрузкаи Nginx:**
```bash
sudo systemctl restart nginx
```

Акнун агар шумо ба `http://www.softclub.win` дароед, сайти шумо бояд бе хатогӣ кор кунад!

---

## 6. Қадами 5: Насби SSL Certbot (HTTPS - Бехатарӣ)

Сайти бе HTTPS дар замони муосир қобили қабул нест ва браузерҳо онро "Not Secure" нишон медиҳанд. Мо SSL-ро ба таври ройгон тавассути **Let's Encrypt** насб мекунем.

**1. Насб кардани Certbot ва плагини Nginx:**
```bash
sudo apt install certbot python3-certbot-nginx -y
```

**2. Гирифтани Сертификат барои доменҳои худ:**
```bash
sudo certbot --nginx -d softclub.win -d www.softclub.win
```
Дар рафти насб:
- Почтаи электронии худро ворид кунед.
- Ба шартҳои истифодабарӣ розӣ шавед (`Y`).
- Ба саволи фиристодани хабарҳо метавонед `N` ҷавоб диҳед.

Certbot ба таври автоматӣ конфигуратсияи Nginx-и шуморо тағйир медиҳад ва HTTPS-ро фаъол месозад.

**3. Перезагрузкаи автоматии сертификатҳо:**
Сертификатҳои Let's Encrypt танҳо 90 рӯз кор мекунанд. Барои он ки онҳо худкор нав карда шаванд:
```bash
sudo systemctl status certbot.timer
```

---

## 7. Фармонҳои муҳим барои идоракунӣ (Хулоса)

Ҳангоме ки шумо дар коди Django тағйирот ворид мекунед ва онро дар сервер нав мекунед (бо тариқи `git pull`), шумо бояд **Gunicorn**-ро перезагрузка кунед, то ки кодҳои нав хонда шаванд:

**Барои Gunicorn:**
```bash
sudo systemctl restart gunicorn      # Перезагрузка ҳангоми тағйири коди Python
sudo systemctl status gunicorn       # Дидани ҳолат (кор мекунад ё не)
```

**Барои Nginx:**
```bash
sudo systemctl restart nginx         # Перезагрузка ҳангоми тағйири конфигуратсияи Nginx
sudo nginx -t                        # Санҷиши синтаксиси Nginx
```

**Барои дидани Журнали хатогиҳо (Logs):**
Агар сайти шумо кор накунад (масалан хатогии `502 Bad Gateway`), шумо бояд сабабашро аз логҳо бинед:
```bash
sudo journalctl -u gunicorn -f       # Логҳои Gunicorn (Хатогиҳои коди Django)
sudo tail -f /var/log/nginx/error.log # Логҳои Nginx
```

---

## Хулоса барои Талабаҳо:
1. **Django** ин мағзи лоиҳа аст, ки мантиқ ва маълумотро идора мекунад.
2. **Gunicorn** ин пайвандкунанда байни Django ва Nginx аст, ки ба сервер имкон медиҳад даҳҳо дархостҳоро якбора ва бо суръат коркард кунад.
3. **Nginx** ин дарвозабон (Web Server) аст. Вай дархостҳоро қабул мекунад, файлҳои статикӣ медиҳад ва дархостҳои душворро ба Gunicorn мефиристад ва инчунин амнияти лоиҳаро тавассути SSL нигоҳ медорад. 

*Бо ҳамин лоиҳаи шумо акнун дар сатҳи Production ва дастрас ба тамоми ҷаҳон аст!*
