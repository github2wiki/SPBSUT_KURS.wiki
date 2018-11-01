## Что означает заголовок?
Под созданием ВМ на Ceph подразумивается создание ВМ у которых в качестве дисков будут использоваться образы, расположенные в rbd пуле.

## Pool для хранения образов
Сначала создаём пул где будут располагаться наши образы 

```
ceph osd pool create NAME_POOL PG
```
> где NAME_POOL **заменяем на своё имя пула**, а PG заменяем на количество **групп размещения*

Например:
```
ceph osd pool create swimming-pool 128
```
> Тут мы создали пулл с именем swimming-pool котором 128 PG

Проверка
```
ceph osd lspools
```

## cephx пользователь для libvirt

Для того, что бы Ceph и libvirt могли взаимодействовать друг с другом необходимо создать пользователя в ceph, которого будет использовать libvirt и задать ему права ему права .
```
ceph auth get-or-create client.NAME_LIBVIRT_USER mon 'allow r' osd 'allow class-read object_prefix rbd_children, allow rwx pool=NAME_POOL'
```
> заменяем NAME_LIBVIRT_USER на то имя которое будем в дальнейшем использовать

## Создание образа.

Для создания образа будем использовать утилиту qemu-img.

```
qemu-img create -f rbd rbd:NAME_POOL/NAME_IMG SIZE G
```
> NAME_IMG И SIZE меняем на необходимые значения

Например:
```
qemu-img create -f rbd rbd:swimming-pool/swimmer 16G
```
> Тут мы создали в, созданном ранее, пуле  образ swimmer на 16 Gb

## Создание ВМ

Описание процесса создания ВМ описан [тут](https://github.com/github2wiki/SPBSUT_KURS/wiki/%D0%A7%D0%B0%D1%81%D1%82%D1%8C-10:-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%92%D0%9C).Но в данном случае необходимо указать в после ``--disk`` **none**

## Редактирование XML файла ВМ

Теперь нам необходимо добавить в XML файл ВМ тег disk особого формата.
Открывать XML на редактирование необходимо через virsh
```
# virsh edit VM_NAME
```
Затем ищем тег **divices**
и добавляем в него 
```
<disk type='network' device='disk'>
        <source protocol='rbd' name='swimming-pool/NAME_IMG'>
                <host name='{monitor-host}' port='6789'/>
        </source>
        <target dev='vda' bus='virtio'/>
</disk>
```
В данном случае в ВМ будет отобрадаться диск vda, образ которого - swimmer в пуле swimming-pool
В "{monitor-host}" заменяем на  *АДРЕС* где расположен монитор , если мониторов больше чем один, можно указать  
их, добавив точно такой же тег (``<host name='{monitor-host}' port='6789'/>``)  следом за предыдущим.

## Создание секрета 
Необходимо создать файл с таким содержанием
```
<secret ephemeral='no' private='no'>
        <usage type='ceph'>
                <name>client.NAME_LIBVIRT_USER  secret</name>
        </usage>
</secret>
```
Затем добавить этот секрет в virsh

```
sudo virsh secret-define --file CREATED_FILE
```
После чего в консоли появится uuid секрета. Его необходимо сохранить для дальнейшего шага.

Далее записываем ключ созданного ранее пользователя в файл
```
ceph auth get-key client.NAME_LIBVIRT_USER | sudo tee FILE
```
Теперь достаём наш uuid 
```
sudo virsh secret-set-value --secret {uuid of secret} --base64 $(cat FILE)
```
и добавляем в наш тег **disk** следущее
```
<auth username='libvirt'>
        <secret type='ceph' uuid='{uuid of secret}'/>
</auth>
```
Запустить ВМ