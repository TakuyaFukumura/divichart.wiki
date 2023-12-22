- ~~Apacheを入れる~~
```bash
# 結果的にapache2は不要で、certbotのみでできそう
$ sudo apt install apache2
$ sudo systemctl stop apache2
$ sudo systemctl start apache2
$ sudo systemctl restart apache2
```
参考記事：https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04-ja

---

# Certbot
- 前提
```bash
sudo apt update
```
```bash
sudo apt upgrade
```
- インストール
```bash
sudo apt install certbot
```
- aaa
```bash
sudo certbot certonly --webroot -w /var/www/html -d divichart.click
```
```bash
sudo systemctl status certbot.timer
```
```bash
sudo systemctl cat certbot.timer
```
```bash
cd
```
```bash
sudo openssl pkcs12 -export -in /etc/letsencrypt/live/divichart.click/fullchain.pem -inkey /etc/letsencrypt/live/divichart.click/privkey.pem -certfile /etc/letsencrypt/live/divichart.click/chain.pem -out keystore.p12
```
参考：https://www.server-world.info/query?os=Ubuntu_22.04&p=ssl&f=2
- 証明書更新
```bash
cd
```
```bash
sudo certbot certonly --standalone -d divichart.click
```
```bash
sudo openssl pkcs12 -export -in /etc/letsencrypt/live/divichart.click/fullchain.pem -inkey /etc/letsencrypt/live/divichart.click/privkey.pem -certfile /etc/letsencrypt/live/divichart.click/chain.pem -out keystore.p12
```
そして、アプリのrebuild&deploy