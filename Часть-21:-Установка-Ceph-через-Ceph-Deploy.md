### Подготовка
Для того, чтобы пользователь cephadmin мог выполнять действия от root без запроса пароля, нужно добавить его в /etc/sudoers. На каждом узле кластера создаем файл /etc/sudoers.d/cephadmin:
```
echo $USER "ALL=(ALL:ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/cephadmin
```

Также нам нужно прописать в файле /etc/hosts/ все IP к узлам:
```
xxx.xxx.xxx.xxx   cluster11
xxx.xxx.xxx.xxx   cluster12
xxx.xxx.xxx.xxx   cluster13
```

И обменяться ключами со всеми узлами, в том числе с самим собой.
```
ssh-keygen
ssh-copy-id cluster11
ssh-copy-id cluster12
ssh-copy-id cluster13
```

Для корректной работы всех компонентов ceph также необходимо, чтобы некоторые порты были открыты.
```
sudo firewall-cmd --permanent --add-port 6789/tcp
sudo firewall-cmd --permanent --add-port 6800-7300/tcp
sudo firewall-cmd --reload
```

Кроме всего вышеперечисленного, на всех узлах кластера должно быть синхронизированно время. Сделаем это с помощью утилиты chrony.

Устанавливаем пакет из репозитория:
```
sudo yum install chrony
```

Теперь давайте добавим сервер для синхронизации времени (Этот сервер можно настроить на одном из узлов, либо, добавить внешний. В СПбГУТ он есть). В файл /etc/chrony.conf добавляем IP-адрес сервера, и комментируем дефолтные:
```
server xxx.xxx.xxx.xxx iburst
```

Теперь нужно поставить юнит на автозагрузку, и поднять его:
```
sudo systemctl enable chronyd.service
sudo systemctl start chronyd.service
```

### Устанвка ceph-deploy
ceph-deploy - это скрипт, который поможет нам в автоматическом порядке установить и развернуть ceph.

Заходим на сайт [download.ceph.com](http://download.ceph.com), выбираем нужную версию (здесь ставится Luminous), и ставим с помощью пакетного менеджера yum:
```
sudo yum install http://download.ceph.com/rpm-luminous/el7/noarch/ceph-deploy-2.0.1-0.noarch.rpm 
```

### Развертывание ceph в кластере
В домашнем каталоге, с помощью ceph-deploy, создаем ceph.conf:
```
ceph-deploy new --public-network xxx.xxx.xxx.xxx/xx --cluster-network xxx.xxx.xxx.xxx/xx cluster1{1,2,3}
```

Ставим ceph на узлы (здесь ставится версия Luminous):
```
ceph-deploy install --release luminous cluster1{1,2,3}
```

Тепеь убедимся в том, что ceph установлен:
```
sudo ceph -v
```

Раздаем ceph.conf с административного узла на весь кластер:
```
ceph-deploy admin cluster1{1,2,3}
```

### Создание мониторов
```
ceph-deploy mon create-initial
```

### Подготовка и добавление OSD
Выбираем диски, на которых мы развернем наши osd. Подключенные диски можно увидеть, набрав `sudo fdisk -l`. Проверьте наличие дисков на каждом узле. Кроме того, на разных серверах названия могут отличаться. Я выберу диски sda, sdb и sdc. Названия одинаковы на всех узлах.

Подготавливаем диски
```
ceph-deploy disk zap cluster11:sd{a,b,d}
ceph-deploy disk zap cluster12:sd{a,b,d}
ceph-deploy disk zap cluster13:sd{a,b,d}
```

И разворачиваем сами OSD:
```
ceph-deploy osd create --data cluster11:sd{a,b,d}
ceph-deploy osd create --data  cluster12:sd{a,b,d}
ceph-deploy osd create --data  cluster13:sd{a,b,d}
```

По умолчанию развернется bluestore. Для использования вместе с filestore, нужно добавить журнал:
```
ceph-deploy osd create --data cluster11:sd{a,b,d} --journal cluster11:sde1 
ceph-deploy osd create --data  cluster12:sd{a,b,d} --journal cluster11:sde2
ceph-deploy osd create --data  cluster13:sd{a,b,d} --journal cluster11:sde3
```

### Ceph Manager Daemon
MGR работает вместе с монитором демонов, чтобы обеспечить дополнительный контроль и интерфейсы к внешним системам мониторинга и управления.  
Давайте установим его на все узлы:
```
ceph-deploy mgr create cluster1{1,2,3}
```

Теперь давайте проверим работоспособность ceph:
```
sudo ceph -s
sudo ceph osd tree
```