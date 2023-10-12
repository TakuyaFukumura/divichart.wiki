- Apacheを入れる
```bash
sudo apt install apache2
```
参考記事：https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-20-04-ja
```bash
sudo systemctl stop apache2
sudo systemctl start apache2
sudo systemctl restart apache2
```

```bash
./acme.sh --issue -d divichart.click -w /var/www/html
↑だめそう

$ sudo apt install certbot
参考：https://www.server-world.info/query?os=Ubuntu_22.04&p=ssl&f=2

$ sudo certbot certonly --webroot -w /var/www/html -d divichart.click

$ sudo systemctl status certbot.timer
$ sudo systemctl cat certbot.timer

$ sudo openssl pkcs12 -export -in /etc/letsencrypt/live/divichart.click/fullchain.pem -inkey /etc/letsen
crypt/live/divichart.click/privkey.pem -certfile /etc/letsencrypt/live/divichart.click/chain.pem -out keystore.p12
```