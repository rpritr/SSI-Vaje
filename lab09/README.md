# 🧩 Vaja 9: Projekt — spletni in delovni strežnik

V tej vaji na **enem Linux strežniku** postavite spletno trgovino in delovno okolje z uporabniki, mapami, varnostno kopijo in nadzorom delovanja.

V Codespacesu ni drugega strežnika, javnega IP-ja in lastne domene. Zato sta vlogi **web** in **work** na istem računalniku. Varnostna kopija gre z `rsync` v lokalno mapo, ne na drug naslov. Požarnega zidu ne vklapljate.

---

## 🧱 Predpogoji

1. Najprej **forkajte** repozitorij na svoj GitHub račun (gumb **Fork**).
2. Odprite **svoj fork** in ustvarite Codespace: **Code → Codespaces → Create codespace**.
3. V terminalu:

```bash
cd lab09
```

Codespaces nima **systemd**. Storitve zaženite z `sudo service ... start`, ne s `systemctl`.

Po ponovnem odprtju Codespacesa znova zaženite:

```bash
sudo service apache2 start
sudo service mysql start
sudo service cron start
sudo service ssh start
```

Spletno stran odprete v zavihku **Ports**: **Forward a Port** → vpišite `80` → ikona globusa. Naslova ne sestavljajte na roko.

Ukaza `sudo ufw enable` **ne zaženite**. Codespace lahko postane nedosegljiv.

---

## 🎯 Cilji

- Spletni strežnik: Apache, MySQL, PHP, WordPress in WooCommerce
- Uporabniki, skupine in skupne mape z omejenimi pravicami
- Varnostna kopija spletne vsebine (`rsync` + cron) in skripta za domačo mapo uporabnika
- Pregled obremenitve strežnika
- Zapis pravil požarnega zidu, brez vklopa na tem strežniku
- Kratka dokumentacija s slikami

---

## 1. Spletni strežnik

### Namestitev

```bash
sudo apt update
sudo apt -y install apache2 mysql-server php libapache2-mod-php php-mysql php-gd php-xml php-mbstring php-curl php-zip php-intl unzip
sudo service apache2 start
sudo service mysql start
sudo service apache2 restart
```

### Baza za WordPress

Geslo ima velike in male črke, številko in znak `#`. Znaka `!` ne uporabite.

```bash
sudo mysql -e "CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
sudo mysql -e "CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'WpTrgovina#2026';"
sudo mysql -e "GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost'; FLUSH PRIVILEGES;"
```

### WordPress

```bash
cd /tmp
curl -fsSL -o wordpress.tar.gz https://wordpress.org/latest.tar.gz
tar -xzf wordpress.tar.gz
sudo rm -rf /var/www/html/wordpress
sudo mv wordpress /var/www/html/wordpress
sudo chown -R www-data:www-data /var/www/html/wordpress
```

V zavihku **Ports** odprite vrata **80** in na konec naslova dodajte `/wordpress`. V namestitvenem obrazcu:

| Polje | Vrednost |
|---|---|
| Strežnik baze | `localhost` |
| Ime baze | `wordpress` |
| Uporabnik | `wp_user` |
| Geslo | `WpTrgovina#2026` |

Če vas stran po namestitvi preusmeri na `localhost`, v datoteko `/var/www/html/wordpress/wp-config.php` nad vrstico `/* That's all, stop editing! */` dodajte naslov iz zavihka Ports:

```php
define('WP_HOME', 'https://IME-80.app.github.dev/wordpress');
define('WP_SITEURL', 'https://IME-80.app.github.dev/wordpress');
```

`IME` zamenjajte s svojim naslovom. Nato stran osvežite.

### Trgovina

V WordPressu: **Plugins → Add New Plugin → WooCommerce → Install → Activate** in dokončajte čarovnika. V dokumentacijo dodajte sliko izdelka in košarice.

---

## 2. Uporabniki, skupine in mape

Na istem strežniku pripravite delovno okolje.

### Skupine

`vodstvo`, `racunovodstvo`, `operativa`, `logistika`, `proizvodnja`, `informatika`

### Uporabniki

Za vsako skupino ustvarite vsaj enega uporabnika z domačo mapo in geslom. Uporabnika iz skupine `informatika` dodajte še v `sudo` in v vse ostale skupine.

Zgled za enega uporabnika:

```bash
sudo groupadd vodstvo
sudo useradd -m -s /bin/bash -g vodstvo ana
sudo passwd ana
```

Informatika:

```bash
sudo usermod -aG sudo,vodstvo,racunovodstvo,operativa,logistika,proizvodnja IME_UPORABNIKA
```

Pripravite lahko skripto `users.sh`, ki ustvari vse skupine in uporabnike.

### Mape

```text
/srv/share/Vodstvo
/srv/share/Racunovodstvo
/srv/share/Operativa
/srv/share/Logistika
/srv/share/Proizvodnja
/srv/share/Informatika
/srv/share/skupno
```

Pravila:

- mapa oddelka: lastnik `root`, skupina oddelka, pravice `770`
- `skupno`: pravice `777`
- član oddelka piše samo v svojo mapo in v `skupno`
- informatika pride v vse mape, ker je član vseh skupin

Zgled:

```bash
sudo mkdir -p /srv/share/Vodstvo
sudo chown root:vodstvo /srv/share/Vodstvo
sudo chmod 770 /srv/share/Vodstvo

sudo mkdir -p /srv/share/skupno
sudo chmod 777 /srv/share/skupno
```

Preverite z `ls -ld /srv/share/*` in s prijavo testnega uporabnika (`sudo -u ana touch /srv/share/Vodstvo/test.txt`).

---

## 3. Varnostna kopija

Na dveh ločenih strežnikih bi `rsync` tekel prek SSH na IP drugega strežnika. Tukaj je vir `/var/www/`, cilj pa mapa na istem strežniku.

```bash
sudo mkdir -p /root/backup/web/daily /root/backup/web/weekly /root/backup/web/monthly /root/backup/operational
```

Skripta `backup_web.sh`:

```bash
#!/bin/bash
tip="${1:-daily}"
datum=$(date '+%Y-%m-%d %H:%M:%S')
mkdir -p "/root/backup/web/$tip"
rsync -a /var/www/ "/root/backup/web/$tip/"
echo "$datum  $tip  /var/www -> /root/backup/web/$tip" >> /root/backup/log.txt
```

```bash
sudo cp backup_web.sh /usr/local/bin/backup_web.sh
sudo chmod 755 /usr/local/bin/backup_web.sh
sudo /usr/local/bin/backup_web.sh daily
sudo tail /root/backup/log.txt
```

### Cron

Cron teče samo, dokler je Codespace odprt. Po zaprtju se ob 3:00 ne zgodi nič.

```bash
sudo apt -y install cron
sudo service cron start
echo '0 3 * * * root /usr/local/bin/backup_web.sh daily' | sudo tee /etc/cron.d/web-backup
echo '0 4 * * 1 root /usr/local/bin/backup_web.sh weekly' | sudo tee -a /etc/cron.d/web-backup
echo '0 5 1 * * root /usr/local/bin/backup_web.sh monthly' | sudo tee -a /etc/cron.d/web-backup
sudo chmod 644 /etc/cron.d/web-backup
sudo service cron restart
```

### SSH ključ na istem strežniku

S tem preverite prijavo s ključem. Namesto drugega strežnika je cilj `localhost`.

```bash
sudo apt -y install openssh-server
sudo service ssh start
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
ssh -o StrictHostKeyChecking=accept-new localhost echo OK
```

### Skripta za domačo mapo

`backup_user.sh` prejme ime uporabnika in z `rsync` kopira `/home/UPORABNIK` v `/root/backup/operational/UPORABNIK/`. V log zapiše datum in ime. Zaženite jo za vsaj enega uporabnika.

---

## 4. Nadzor delovanja

```bash
sudo apt -y install glances
glances
```

V dokumentaciji zapišite, kje v izpisu vidite CPU, pomnilnik, procese in mrežo. Izhod je s tipko `q`.

---

## 5. Požarni zid

Pravila zapišite v datoteko `firewall-pravila.sh`. Datoteke **ne zaženite** in ne vključite `ufw enable`.

```bash
# Na pravem strežniku, ne v Codespacesu:
# sudo ufw default deny incoming
# sudo ufw default allow outgoing
# sudo ufw allow 22/tcp
# sudo ufw allow 80/tcp
# sudo ufw allow 443/tcp
# sudo ufw enable
```

V dokumentaciji razložite, zakaj so odprta samo vrata 22, 80 in 443.

---

## ✔️ Pred oddajo

- WordPress in WooCommerce se odpreta prek vrat **80**
- `ls -ld /srv/share/*` ustreza pravilom oddelkov
- `/root/backup/log.txt` vsebuje vsaj eno uspešno kopijo
- `backup_user.sh` naredi kopijo ene domače mape
- `ssh localhost echo OK` izpiše `OK`
- `glances` ste zagnali in opisali izpis
- `firewall-pravila.sh` obstaja in ga niste pognali

---

## 📝 Oddaja

- PDF: kratki opis, slike trgovine, pravic, loga kopije in `glances`
- skripte `users.sh` (če ste jo napisali), `backup_web.sh`, `backup_user.sh`, `firewall-pravila.sh`
- naslov strani iz zavihka **Ports**

Gesel in zasebnih ključev ne prilagajte.

---

## 🧰 Če kaj ne dela

- `System has not been booted with systemd` → uporabite `sudo service ... start`.
- Brskalnik strani ne najde → v **Ports** vpišite `80` in odprite ikono globusa. Pred tem: `sudo service apache2 start`.
- `Your password does not satisfy the current policy requirements` → geslo potrebuje velike in male črke, številko in poseben znak, brez `!`.
- `You are not allowed to create a user with GRANT` → najprej mora uspeti `CREATE USER`.
- WordPress kaže `localhost` → nastavite `WP_HOME` in `WP_SITEURL` na naslov iz **Ports**.
- Cron se ni izvedel → Codespace je bil zaprt ali `cron` ne teče (`sudo service cron start`). Kopijo lahko vedno ročno preverite z `sudo /usr/local/bin/backup_web.sh daily`.
