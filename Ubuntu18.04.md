```
ssh root@123.34.45
password: password_root
```

***

### добавить юзера, от имени которого будет деплой
```
adduser
deployer
password: password_deployer
```

### добавить deployer права root
```
visudo
# в нано добавить под root ALL=(ALL:ALL) ALL
deployer ALL=(ALL:ALL) ALL
```
сохраниться и выйти ^O ^X

***

_### опционально измняем порт_
nano /etc/ssh/sshd_config

# не заработало с новым портом(
раскомментировать и поменять на свободный порт (например, 2222)
service ssh restart
service ssh status

***

# забросим на сервер публичный ключдля беспарольного доступа
на сервере mkdir ~/.ssh
с локальной
➜  ~ cat ~/.ssh/id_rsa.pub | ssh deployer@88.214.35.170 'cat >> /home/deployer/.ssh/authorized_keys'

##### установка всего
sudo apt update
# сказил сначала зупустить
sudo dpkg --configure -a
потом
sudo apt upgrade
предложит использовать наш конфиг ssh ===> просто жмем ентер
перезагружаем сервер
sudo reboot

# установка времени
просто посмотреть
date
sudo dpkg-reconfigure tzdata ===> выбрать город)

# установка ruby
для установки через rvm
надо установить пакет
sudo apt install gnupg2

>>  не сработало
gpg2 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
<<

заработало
gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB

\curl -sSL https://get.rvm.io | bash -s stable

# RVM установился, и чтобы запустить его в текущей сессии
source /home/deployer/.rvm/scripts/rvm

# для проверки запуска RVM
rvm list known

# установить системные зависимости для компиляции ruby
rvm requirements

rvm install 2.5.3
rvm use 2.5.3 --default
ruby -v

# postgresql
sudo apt install postgresql postgresql-contrib
в конце лога инсталяции надо посмотреть версию postgresql
чтобы знать под какую версию postgresql ставить дополнительные пакеты
10  main    5432 down   postgres /var/lib/postgresql/10/main /var/log/postgresql/postgresql-10-main.log

# установка доп пакетов
в конце команды указываем версию postgresql
sudo apt install postgresql-server-dev-10

# досатройка postgresql
при установке postgresql установилось два пользователе postgres: один системный, второй впользователь базы
нам надо у второго изменить пароль, чтобы мы его знали и могли использовать в database.yml
запускаем psql от имени пользователя базы postgres
sudo -u postgres psql
ALTER USER postgres WITH PASSWORD '123456';
\q

# nginx
sudo apt install nginx
должен стать доступен через браузер по ip

# установка passenger
# STEP 1
под Убунту с сайта https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/nginx/install/oss/bionic.html
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates

sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger bionic main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update

sudo apt-get install -y libnginx-mod-http-passenger

# STEP 2
if [ ! -f /etc/nginx/modules-enabled/50-mod-http-passenger.conf ]; then sudo ln -s /usr/share/nginx/modules-available/mod-http-passenger.load /etc/nginx/modules-enabled/50-mod-http-passenger.conf ; fi
sudo ls /etc/nginx/conf.d/mod-http-passenger.conf

# заходим в конфиг nginx
nano /etc/nginx/nginx.conf
ну типа посмотрели и все

# заходим в конфиг passenger
sudo nano /etc/nginx/conf.d/mod-http-passenger.conf
здесь два пути к passenger и ruby

надо удостовериться что они верные
в новом терминальном окне
which ruby # ==> вывод вставить в файл
passenger-config --root # ==> вывод вставить в файл

проверим конфиг nginx что ничего не испортили
sudo service ngnix configtest # ==> должен быть [ ОК ]

# reboot nginx
sudo service nginx restart

# создадим конфиг для сайта
sudo nano /etc/nginx/sites-enabled/takflow.conf

в файл
server {
  listen 80;
  listen [::]:80;

  server_name 88.214.35.170;
  root /home/deployer/taskflow/current/public;

  passenger_enabled on;


  location ^~ /assets/ {
              gzip_static on;
              expires max;
              add_header Cache-Control public;
  }
}

sudo service nginx configtest
sudo service nginx restart
# в браузере стало 404

### Надо ли ???? это всем
# setup redis
sudo apt install redis-server
# copy config redis с переименованием
sudo cp /etc/redis/redis.conf /etc/redis/redis.conf.default

# sphinx
sudo apt install sphinxsearch