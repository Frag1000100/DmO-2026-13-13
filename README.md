# Демоэкзамен 09.02.06 · Вариант 2 · Модуль 1

Шпаргалка для ALT Linux и EcoRouter Camellia. Задания 1–11 по порядку. Команды для ручного ввода. Проверки на стенде выполнены только частично. Адреса взяты со стенда с BR-FW.

**Вводи по одному блоку на указанной машине.** На ALT работай под root. На EcoRouter при приглашении `>` введи `enable`, при `#` сразу начинай блок. Пинг на роутере останови Ctrl+C. При ошибке остановись до сохранения.

**Не меняй служебный интерфейс 169.254.2.101/30.** На роутерах это ge2, на серверах и клиенте ens4, на ISP и HQ-SW ens6. Пароли бери из задания. Не публикуй их.

## 1. Имена и IPv4

| Узел | Порт | Адрес | Шлюз |
|---|---|---|---|
| HQ-RTR | ge0 | 172.16.30.2/28 | 172.16.30.1 |
| HQ-RTR | ge1, VLAN 112 / 212 / 812 | 10.1.1.1/27 · 10.1.2.1/27 · 10.1.8.1/29 | |
| HQ-SRV | ens3 | 10.1.1.2/27 | 10.1.1.1 |
| HQ-CLI | ens3 | DHCP | 10.1.2.1 |
| HQ-SW | br0 | 10.1.8.2/29 | 10.1.8.1 |
| BR-RTR | ge0 | 172.16.40.2/28 | 172.16.40.1 |
| BR-SRV | ens3 | 10.20.20.2/28 | 10.20.20.1 |

### ALT — на каждом узле только своя строка

```
hostnamectl set-hostname HQ-SRV.au-team.irpo
hostnamectl set-hostname BR-SRV.au-team.irpo
hostnamectl set-hostname HQ-CLI.au-team.irpo
hostnamectl set-hostname HQ-SW.au-team.irpo
hostnamectl set-hostname ISP.au-team.irpo
```

Проверка — `hostname`. Старое имя в приглашении может остаться до нового входа.

### HQ-SRV и BR-SRV

Сначала выбери одну строку. На HQ-SRV первая, на BR-SRV вторая. В филиале пинг 10.20.20.1 подтверждён, маску BR-FW сверь отдельно.

```
addr=10.1.1.2/27; gw=10.1.1.1
addr=10.20.20.2/28; gw=10.20.20.1
```

Затем на каждом в той же консоли. Если IP и маршрут уже верны, пропусти настройку.

```
cd /etc/net/ifaces/ens3
cp -an . /root/ens3-original
ifdown ens3
printf '%s\n' TYPE=eth BOOTPROTO=static CONFIG_IPV4=yes ONBOOT=yes NM_CONTROLLED=no > options
echo "${addr:?}" > ipv4address
echo "default via ${gw:?}" > ipv4route
ifup ens3
ip -br -4 a
ip r
ping -c 3 "$gw"
```

### HQ-RTR

Сначала проверь `show ip interface brief` и `show service-instance brief`. Уже работающие привязки повторно не создавай. Если ge0 уже связан с isp, пропусти блок от port ge0 до end и введи end.

```
configure terminal
hostname HQ-RTR
ip domain-name au-team.irpo
interface isp
ip address 172.16.30.2/28
exit
interface vl112
ip address 10.1.1.1/27
exit
interface vl212
ip address 10.1.2.1/27
exit
interface vl812
ip address 10.1.8.1/29
exit
ip route 0.0.0.0/0 172.16.30.1
port ge0
service-instance isp
encapsulation untagged
connect ip interface isp
end
write memory
```

Если на vl212 уже есть 10.1.2.1/28, перед назначением /27 в режиме этого интерфейса введи `no ip address 10.1.2.1/28`. VLAN поднимутся после №4.

### BR-RTR

```
configure terminal
hostname BR-RTR
ip domain-name au-team.irpo
interface isp
ip address 172.16.40.2/28
exit
ip route 0.0.0.0/0 172.16.40.1
port ge0
service-instance isp
encapsulation untagged
connect ip interface isp
end
write memory
```

**Только для схемы BR-RTR ge1 → BR-FW oif0.** Вариант ниже предполагает 10.20.10.2/30 на BR-FW и свободный адрес 10.20.10.1. На фото виден адрес веб-интерфейса, привязка и маска не подтверждены. Сначала сверь с настройками стенда. Для прямого подключения BR-SRV этот блок не подходит.

```
configure terminal
interface lan
ip address 10.20.10.1/30
exit
port ge1
service-instance lan
encapsulation untagged
connect ip interface lan
end
show ip interface brief
ping 10.20.10.2
```

Если BR-FW маршрутизирует сеть сервера без NAT и разрешает трафик, добавь маршрут и проверь обратную связь.

```
configure terminal
ip route 10.20.20.0/28 10.20.10.2
end
ping 10.20.20.2
```

После проверки — `write memory`. Пинг шлюза с BR-SRV подтверждает только локальную связь.

## 2. ISP — ALT

Выполняй на выделенном учебном ISP. ens3 выходит в интернет, ens4 идёт к HQ, ens5 к BR. Перед сохранением проверь существующие правила.

```
cd /etc/net/ifaces
cp -an . /root/isp-ifaces-original
mkdir -p ens3 ens4 ens5
printf '%s\n' TYPE=eth BOOTPROTO=dhcp ONBOOT=yes CONFIG_IPV4=yes > ens3/options
sed s/dhcp/static/ ens3/options > ens4/options
cp ens4/options ens5/options
echo 172.16.30.1/28 > ens4/ipv4address
echo 172.16.40.1/28 > ens5/ipv4address
ifup ens3
ifup ens4
ifup ens5
ip -br -4 a
ip r
sysctl -w net.ipv4.ip_forward=1
echo net.ipv4.ip_forward=1 >> /etc/net/sysctl.conf
iptables -S FORWARD
iptables -t nat -S
```

Если правила уже есть, пропусти соответствующие строки с -A. При политике DROP потребуется отдельно разрешить пересылку по правилам стенда.

```
iptables -t nat -A POSTROUTING -s 172.16.30.0/28 -o ens3 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 172.16.40.0/28 -o ens3 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable iptables
ping -c 3 172.16.30.2
ping -c 3 172.16.40.2
ping -c 3 8.8.8.8
```

На каждом роутере — `ping 8.8.8.8`. Это ещё не проверка интернета на клиентах.

## 3. Пользователи

### HQ-SRV и BR-SRV

Проверь `id sshuser` и `id remote_user`. Создай только отсутствующие учётки. В задании встречаются оба имени. UID 2012 и sudo относятся к sshuser. Полный sudo без пароля — только для этого учебного задания.

```
useradd -m -u 2012 -G wheel sshuser
useradd -m remote_user
passwd sshuser
id sshuser
grep includedir /etc/sudoers
visudo -f /etc/sudoers.d/sshuser
```

В редакторе добавь строку и сохрани.

```
sshuser ALL=(ALL) NOPASSWD: ALL
```

```
chmod 440 /etc/sudoers.d/sshuser
visudo -c
su - sshuser -c 'sudo -n whoami'
```

Ожидается root. При ошибке оставь консоль root открытой.

### HQ-RTR и BR-RTR

Замени ПАРОЛЬ_ИЗ_ЗАДАНИЯ перед вводом.

```
configure terminal
username net_admin
password ПАРОЛЬ_ИЗ_ЗАДАНИЯ
role admin
end
write memory
```

## 4. VLAN

### HQ-RTR — ge1 к HQ-SW

```
configure terminal
port ge1
service-instance vl112
encapsulation dot1q 112 exact
rewrite pop 1
connect ip interface vl112
exit
service-instance vl212
encapsulation dot1q 212 exact
rewrite pop 1
connect ip interface vl212
exit
service-instance vl812
encapsulation dot1q 812 exact
rewrite pop 1
connect ip interface vl812
end
write memory
show service-instance brief
show ip interface brief
```

### HQ-SW — Open vSwitch

```
systemctl enable --now openvswitch
ovs-vsctl show
ovs-vsctl --may-exist add-br br0
ovs-vsctl --may-exist add-port br0 ens3
ovs-vsctl --may-exist add-port br0 ens4
ovs-vsctl --may-exist add-port br0 ens5
ovs-vsctl set port ens3 trunks=112,212,812
ovs-vsctl set port ens4 tag=112
ovs-vsctl set port ens5 tag=212
ovs-vsctl set port br0 tag=812
```

Чтобы IP и состояние портов восстанавливались после перезагрузки, создай службу на HQ-SW. Введи весь блок до отдельной строки UNIT.

```
cat > /etc/systemd/system/hq-br0.service <<'UNIT'
[Unit]
After=openvswitch.service network.target
Requires=openvswitch.service
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -ec 'for p in ens3 ens4 ens5 br0; do ip link set "$p" up; done'
ExecStart=/bin/sh -ec 'ip addr replace 10.1.8.2/29 dev br0'
ExecStart=/bin/sh -ec 'ip route replace default via 10.1.8.1 dev br0'
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now hq-br0
ovs-vsctl show
ip -br a
ping -c 3 10.1.8.1
```

С HQ-RTR проверь `ping 10.1.1.2` и `ping 10.1.8.2`.

## 5. SSH — HQ-SRV и BR-SRV

Работай из консоли, сохрани открытый доступ root до проверки. Службу SSH для скриптов не меняй.

```
cd /etc/openssh
cp -n sshd_config sshd_config.bak
echo 'Authorized access only' > banner
nano sshd_config
```

В начале файла до Match и Include добавь параметры. Убери дублирующие активные Port и AllowUsers. В nano сохрани Ctrl+O, Enter, Ctrl+X.

```
Port 2012
AllowUsers sshuser
MaxAuthTries 2
Banner /etc/openssh/banner
```

```
sshd -t
sshd -T | grep -E '^(port |allowusers |maxauthtries |banner )'
```

Только если проверка без ошибок и значения совпадают, выполни на каждом сервере.

```
systemctl reload sshd
ss -lnt | grep 2012
ssh -p 2012 sshuser@localhost
```

Проверь баннер и вход. Вернись командой `exit`. При ошибке восстанови резервную копию из консоли root в /etc/openssh.

```
cp sshd_config.bak sshd_config
sshd -t && systemctl reload sshd
```

## 6. GRE между офисами

С HQ-RTR проверь `ping 172.16.40.2`, с BR-RTR — `ping 172.16.30.2`. Если связи нет, проверь маршруты по умолчанию и пересылку на ISP из №2. Для GRE нужен IP-протокол 47. Сеть 10.10.10.0/30 выбрана для туннеля, она не должна пересекаться с другими сетями.

### HQ-RTR

```
configure terminal
interface tunnel.0
ip address 10.10.10.1/30
ip mtu 1400
ip tunnel 172.16.30.2 172.16.40.2 mode gre
end
show interface tunnel.0
```

### BR-RTR

```
configure terminal
interface tunnel.0
ip address 10.10.10.2/30
ip mtu 1400
ip tunnel 172.16.40.2 172.16.30.2 mode gre
end
ping 10.10.10.1
```

С HQ-RTR — `ping 10.10.10.2`. При ответах сохрани на обоих через `write memory`.

## 7. OSPF через GRE

Вместо KEY_HERE на обоих концах введи один и тот же отдельный учебный ключ до 16 символов. Соседство разрешаем только на tunnel.0. Аутентификация OSPF не шифрует трафик GRE.

### HQ-RTR

```
configure terminal
router ospf 1
ospf router-id 10.10.10.1
passive-interface default
no passive-interface tunnel.0
network 10.10.10.0/30 area 0
network 10.1.1.0/27 area 0
network 10.1.2.0/27 area 0
network 10.1.8.0/29 area 0
exit
interface tunnel.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 KEY_HERE
end
```

### BR-RTR

Для схемы с BR-FW проверь `show ip route`. Продолжай, если маршрут 10.20.20.0/28 через 10.20.10.2 установлен и связь с сервером проверена. В примере транзит /30. При другой маске исправь строку network. Фильтр разрешает передавать в OSPF только маршрут сервера из статических маршрутов. Синтаксис фильтра сверь через `?` на своей сборке. Если команда отклонена, остановись и не включай распространение всех статических маршрутов.

```
configure terminal
ip prefix-list BRLAN permit 10.20.20.0/28
route-map BRONLY permit 10
match ip address prefix-list BRLAN
exit
router ospf 1
ospf router-id 10.10.10.2
passive-interface default
no passive-interface tunnel.0
network 10.10.10.0/30 area 0
network 10.20.10.0/30 area 0
redistribute static route-map BRONLY
exit
interface tunnel.0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 KEY_HERE
end
```

На каждом роутере

```
show ip ospf neighbor
show ip route
```

Ожидается FULL. На HQ должен появиться маршрут к 10.20.20.0/28, на BR — к сетям HQ. Сохрани на каждом `write memory`. Для сквозного обмена BR-FW должен пропускать трафик между офисами, возвращать пакеты через BR-RTR и не подменять внутренние адреса между офисами. На самом BR-FW эти условия не проверены.

## 8. Динамический NAT на маршрутизаторах

В режиме конфигурации проверь `ip nat source dynamic ?`. Если подсказка показывает inside-to-outside вместо inside, замени только слово после dynamic. Интерфейс tunnel.0 оставь без NAT. Пулы ниже выделяют источники, чей трафик выходит через isp.

### HQ-RTR

```
configure terminal
interface isp
ip nat outside
exit
interface vl112
ip nat inside
exit
interface vl212
ip nat inside
exit
interface vl812
ip nat inside
exit
ip nat pool SRV 10.1.1.2-10.1.1.30
ip nat pool CLI212 10.1.2.2-10.1.2.30
ip nat pool MGMT 10.1.8.2-10.1.8.6
ip nat source dynamic inside pool SRV overload interface isp
ip nat source dynamic inside pool CLI212 overload interface isp
ip nat source dynamic inside pool MGMT overload interface isp
end
```

### BR-RTR

Вариант для маршрутизации через BR-FW без подмены адреса сервера. Если BR-FW уже выполняет SNAT на выходе к BR-RTR, адрес источника на lan будет другим. В таком случае сначала уточни настройки BR-FW.

```
configure terminal
interface isp
ip nat outside
exit
interface lan
ip nat inside
exit
ip nat pool BR 10.20.20.2-10.20.20.14
ip nat source dynamic inside pool BR overload interface isp
end
```

На HQ-SRV и BR-SRV — `ping -c 5 8.8.8.8`. Во время проверки на соответствующем роутере — `show ip nat translations`. При успехе сохрани `write memory`. Между офисами проверь с HQ-SRV `ping -c 3 10.20.20.2`.

## 9. DHCP для HQ-CLI

### HQ-RTR

Полный блок для новой настройки. Если пул cli уже существует, не создавай его заново. Перейди в dhcp-server 1 и pool cli 1, проверь параметры. Адрес шлюза исключён из диапазона.

```
configure terminal
ip pool cli 10.1.2.2-10.1.2.30
dhcp-server 1
pool cli 1
mask 255.255.255.224
gateway 10.1.2.1
dns 10.1.1.2
domain-name au-team.irpo
exit
exit
interface vl212
dhcp-server 1
end
write memory
show dhcp-server clients vl212
```

### HQ-CLI

```
nmcli dev connect ens3
ip -br -4 a
ip r
nmcli -f DHCP4 dev show ens3
nmcli dev show ens3
cat /etc/resolv.conf
ping -c 3 10.1.2.1
ping -c 3 10.1.1.2
```

Ожидаются адрес 10.1.2.2–30 с /27, шлюз 10.1.2.1, DNS 10.1.1.2 и суффикс au-team.irpo. На последнем фото DNS отсутствовал. Если в DHCP4 нет domain_name_servers, проверь команду dns в пуле. Если сервер DNS приходит, но NetworkManager игнорирует его, проверь имя профиля в выводе выше и выполни на HQ-CLI для этого профиля.

```
nmcli con mod "Проводное подключение 1" ipv4.ignore-auto-dns no
nmcli con up "Проводное подключение 1"
nmcli dev show ens3
```

## 10. DNS на HQ-SRV

Пример с dnsmasq. Перед установкой проверь, что репозитории доступны и порт 53 свободен. Если порт занят другой службой DNS, не запускай поверх неё второй сервер. В примере HQ-CLI получил 10.1.2.2. Сверь аренду после №9, при изменении обнови запись. Для BR-RTR используется предполагаемый адрес lan из №1, для docker и web — адреса ISP по заданию.

```
ss -luntp | grep ':53 '
rpm -q dnsmasq
```

Если пакет отсутствует

```
apt-get update
apt-get install dnsmasq
```

На чистом учебном HQ-SRV сохрани копию и запиши конфигурацию. Если уже есть рабочая конфигурация, объедини параметры вручную. Введи DNS в конце отдельной строкой.

```
cp -n /etc/dnsmasq.conf /root/dnsmasq.conf.orig
cat > /etc/dnsmasq.conf <<'DNS'
no-resolv
no-hosts
server=77.88.8.8
local=/au-team.irpo/
listen-address=127.0.0.1,10.1.1.2
bind-interfaces
host-record=hq-rtr.au-team.irpo,10.1.1.1
host-record=hq-srv.au-team.irpo,10.1.1.2
host-record=hq-cli.au-team.irpo,10.1.2.2
address=/br-rtr.au-team.irpo/10.20.10.1
address=/br-srv.au-team.irpo/10.20.20.2
address=/docker.au-team.irpo/172.16.30.1
address=/web.au-team.irpo/172.16.40.1
DNS
dnsmasq --test
```

При успешной проверке

```
systemctl enable dnsmasq
systemctl restart dnsmasq
systemctl is-active dnsmasq
ss -lunt | grep ':53 '
```

На HQ-CLI проверь прямые и обратные записи. Для dig на ALT при необходимости установи пакет bind-utils.

```
for n in hq-rtr hq-srv hq-cli br-rtr br-srv docker web; do echo "$n"; dig @10.1.1.2 "$n.au-team.irpo" A +short; done
for a in 10.1.1.1 10.1.1.2 10.1.2.2; do dig @10.1.1.2 -x "$a" +short; done
dig @10.1.1.2 ya.ru +short
getent hosts hq-srv.au-team.irpo
```

Если dig с явным сервером работает, а getent нет, вернись к выдаче DNS в №9.

## 11. Часовой пояс — для площадки в Москве

ISP, HQ-SRV, BR-SRV, HQ-CLI и BR-CLI при наличии. HQ-SW по условию исключён.

```
timedatectl set-timezone Europe/Moscow
timedatectl
```

HQ-RTR и BR-RTR

```
configure terminal
ntp timezone utc+3
end
write memory
show ntp timezone
```


[Руководство EcoRouter OS](https://kmt-krasnouralsk.ru/data/documents/EcoRouter-UserGuide.pdf) · [Документация EcoRouter](https://docs.ecorouter.ru/)

---

## Короткий ввод и проверка · задания 1–11

**Продолжаешь с фото?** Начни с №1 на BR-RTR и №9 на HQ-CLI. Если результат совпал, пропускай настройку. На чистом стенде иди по №1–11 сверху, подставляя короткие варианты из этого раздела. Два варианта подряд не вводи.

| На фото | Что ещё проверить |
|---|---|
| HQ-CLI получил `10.1.2.2/27`, шлюз и домен. От HQ-SRV пришло 2 ответа из 3 | Адреса DNS у клиента нет. Повтори пинг сервера и проверь №9 |
| BR-SRV получил 3 ответа из 3 от `10.20.20.1` | Сверь адрес и маску внешнего порта BR-FW со стороны BR-RTR |
| HQ-RTR и BR-RTR пинговали `8.8.8.8` | Выход с серверов и клиентов через NAT проверь отдельно в №8 |

**Экономия при настройке с нуля**

| Блок | Было символов | Стало |
|---|---:|---:|
| №4 · первый блок HQ-SW, включая запуск OVS и проверку | 331 | 183 |
| №8 · пулы и правила HQ-RTR | 289 | 140 |
| Всего для двух блоков без переводов строк | **620** | **323** |

Экономия около **48%** для этих двух блоков. Общие проверки и сохранение остаются.

| Где | Быстрый ввод | Что означает |
|---|---|---|
| EcoRouter, `>` | `en` | `enable` |
| EcoRouter, `#` | `conf t` | `configure terminal` |
| EcoRouter, `(config)#` | `int vl212` | `interface vl212` |
| EcoRouter, `(config-if)#` | `ip add 10.1.2.1/27` | `ip address 10.1.2.1/27` |
| ALT Linux | `ip -br -4 a` и `ip r` | Краткий список IPv4 и таблица маршрутов |

На EcoRouter жми **Tab** для дополнения, **?** для подсказки. Если сокращение не принято, используй полную форму. Выйди из конфигурации через `end`. После проверки сохрани изменения из `#` командой `write memory`. На ALT клавиша **↑** возвращает прошлую строку. Не меняй интерфейс с `169.254.2.101/30`.

### №1 · Сначала проверь филиал

**BR-RTR** после `en`

```text
show ip interface brief
show service-instance brief
show ip route
```

На фото привязаны `ge0` → `isp` и `ge2` → `ssh`. Их не повторяй. Для `ge1` нет привязки. Адреса `10.20.10.1/30 ↔ 10.20.10.2/30` в №1 — **пример**. Сверь `ge1` на BR-RTR и `oif0` на BR-FW до ввода этого блока и связанных адресов в №7, 8, 10.

**BR-SRV**

```bash
ip -br -4 a
ip r
ping -c3 10.20.20.1
```

Если на `ens3` стоит `10.20.20.2/28`, маршрут идёт через `10.20.20.1` и есть ответы, повторно менять IP не нужно. Если файлы уже исправлены, но в `ip r` остался старый шлюз `10.2.1.1`, достаточно одной команды.

```bash
ip r replace default via 10.20.20.1 dev ens3
```

На последнем фото маршрут уже правильный. Проверь сохранённые значения через `cat /etc/net/ifaces/ens3/ipv4{address,route}`. Доступ до самого сервера проверяй **с BR-RTR** командой `ping 10.20.20.2` с учётом правил BR-FW.

Если на **HQ-RTR** уже `vl112 10.1.1.1/27`, `vl212 10.1.2.1/27` и `vl812 10.1.8.1/29` в состоянии `up`, оставь адреса. На HQ-SRV проверь `10.1.1.2/27` и шлюз `10.1.1.1`. На ALT сверяй имя через `hostname`. Из пяти строк с `hostnamectl` сверху нужна только своя и только при неверном имени.

### №2 · ISP

На ISP проверь `ip -br -4 a`, `ip r`, `sysctl net.ipv4.ip_forward` и `iptables -t nat -S`. Если пересылка равна `1`, оба правила MASQUERADE есть и с каждого роутера идёт `ping 8.8.8.8`, не добавляй правила повторно. Проверь, что настройки сохранены.

На чистом ISP для второго правила нажми **↑** и поменяй только `30` на `40`. Для `ifup ens3` используй **↑**, **Backspace**, **4**, **Enter**, затем так же для `5`.

### №3 · Пользователи

На **HQ-SRV и BR-SRV** из root

```bash
id sshuser
id remote_user
su - sshuser -c 'sudo -n id -u'
```

Если UID `2012`, есть `wheel`, вторая учётка существует и последняя команда вернула `0`, повторно создавать пользователей и менять пароль не надо. Для проверки полного правила смотри `sudo -l -U sshuser`. Если прав нет, вернись к `visudo` в №3. На обоих роутерах `net_admin` с ролью admin уже создавался. Если учётка сохранилась, пропусти её настройку.

### №4 · VLAN и HQ-SW

На **HQ-RTR** проверь `show service-instance brief`. Если на `ge1` уже активны три нужные привязки, не повторяй `service-instance`. При ручном вводе дополняй `encap` и `rew` клавишей Tab.

На **HQ-SW** ниже короткая замена **первого блока Open vSwitch**. Набирай в интерактивном Bash по строкам. После первого `v show` пропусти `add-br`, если уже есть `br0`. Добавляй только отсутствующие порты.

```bash
systemctl enable --now openvswitch
alias v=ovs-vsctl
v show
v add-br br0
v add-port br0 ens3 trunks=112,212,812
v add-port br0 ens4 tag=112
v add-port br0 ens5 tag=212
v set port br0 tag=812
```

`v` действует до выхода из этой консоли. Если порт уже в `br0`, исправь только его параметр, например `v set port ens5 tag=212`. Сверь `v show`, `ip -br -4 a` и `ping -c3 10.1.8.1`. Для восстановления IP и состояния портов после перезагрузки оставь службу `hq-br0` из №4, если это не делает другая настройка. Наличие моста в OVS само по себе этого не гарантирует.

### №5 · SSH

На **обоих серверах** оставь консоль root открытой. Сохрани четыре строки конфигурации из №5. Проверь `sshd -T` и убедись, что активны нужные порт, пользователь, лимит попыток и баннер. После правок синтаксис и перечитывание можно объединить.

```bash
sshd -t && systemctl reload sshd
```

Проверь реальный вход с **HQ-CLI** на HQ-SRV командой `ssh -p 2012 sshuser@10.1.1.2`. Для BR-SRV с доступного узла замени IP на `10.20.20.2`. Вход через `localhost` не проверяет доступ по сети. Не закрывай root до успешного входа.

### №6 · GRE

На **HQ-RTR** выполни `ping 10.10.10.2`, на **BR-RTR** — `ping 10.10.10.1`. Если туннель уже работает и параметры совпадают, не создавай его заново. Иначе в №6 используй `conf t`, `int tunnel.0` и `ip add`. В `ip tunnel` сначала идёт свой WAN-адрес, затем соседний. На HQ это `172.16.30.2` → `172.16.40.2`, на BR наоборот. Оставь одинаковый MTU.

### №7 · OSPF

На **обоих роутерах** выполни `show ip ospf neighbor` и `show ip route`. Нужен сосед `FULL` через `tunnel.0`. На HQ должна появиться сеть сервера филиала, на BR — сети HQ. Проверь связь и с хостов.

Если `ospf router-id` отклонён, посмотри `?` внутри `router ospf 1`. На некоторых сборках доступна форма `router-id`. Не убирай аутентификацию, пассивные интерфейсы и фильтр статического маршрута. При схеме с BR-FW одна строка `network 10.20.20.0/28 area 0` не анонсирует удалённую сеть за экраном.

### №8 · NAT

На **HQ-RTR** при новой настройке оставь `ip nat outside` на `isp` и `ip nat inside` на трёх VLAN. **Вместо шести строк** с пулами и правилами в №8 введи следующие две в `(config)#`. Сначала проверь `ip nat source dynamic ?`. Если есть только `inside`, замени им `inside-to-outside`. При уже работающих правилах ничего не добавляй.

```text
ip nat pool HQ 10.1.1.2-10.1.1.30,10.1.2.2-10.1.2.30,10.1.8.2-10.1.8.6
ip nat source dynamic inside-to-outside pool HQ overload interface isp
```

Для **BR-RTR** отдельный пул из №8 подходит, только если BR-FW передаёт исходные адреса этой сети. Во время `ping -c5 8.8.8.8` с каждого сервера проверь `show ip nat translations` на соответствующем роутере. Туннель под NAT не включай.

### №9 · DHCP выдал IP, но DNS отсутствует

**HQ-CLI** · эта команда покажет IPv4, шлюз, DNS и параметры DHCP.

```bash
nmcli -f IP4,DHCP4 dev show ens3
```

Если `IP4.DNS` = `10.1.1.2`, переходи к №10. Если в аренде нет `domain_name_servers`, выполни на **HQ-RTR** после `en` команду `show running-config`. Когда сервер и пул уже есть, а DNS отсутствует, добавь только его. Подставь свои номера и имя пула, если они отличаются.

```text
conf t
dhcp-server 1
pool cli 1
dns 10.1.1.2
end
write memory
```

На **HQ-CLI** обнови подключение только на `ens3` и повтори проверку.

```bash
nmcli con up ifname ens3
nmcli -f IP4,DHCP4 dev show ens3
```

Если DNS пришёл в DHCP, а в `IP4.DNS` его нет, проверь `ipv4.ignore-auto-dns` в профиле из №9.

**На чистом стенде** вводи `mask 27` вместо `mask 255.255.255.224`. Если после `ip pool cli` устройство переходит в меню пула, введи там `range 10.1.2.2-10.1.2.30` и `exit` вместо однострочного создания пула.

### №10 · DNS

Сначала сверь текущую аренду HQ-CLI. В №10 запись `10.1.2.2` подходит, пока клиент получил именно её. При смене адреса обнови запись и повтори `dnsmasq --test` перед перезапуском. Для постоянного соответствия настрой привязку DHCP к фактическому MAC, если это предусмотрено заданием. Адрес `br-rtr` сверь с №1, а `web` и `docker` — со своей таблицей записей.

**HQ-CLI** · быстрая проверка после полной настройки

```bash
dig @10.1.1.2 hq-srv.au-team.irpo +short
dig @10.1.1.2 -x 10.1.1.2 +short
dig hq-srv.au-team.irpo +short
```

Ожидай по порядку `10.1.1.2`, `hq-srv.au-team.irpo.` и `10.1.1.2`. Если первые две команды работают, а третья нет, проверь DNS клиента в №9 и `/etc/resolv.conf`. Для сдачи проверь оставшиеся записи и пересылку по №10 выше.

### №11 · Время

На ALT достаточно `timedatectl`, на обоих роутерах — `show ntp timezone`. Если уже стоят `Europe/Moscow` и `UTC+3` соответственно, ничего не меняй. HQ-SW исключён по исходному условию.

---

Снимки сделаны в разное время. Локально проверены синтаксис Bash, четыре параметра OpenSSH и формат файла службы HQ-SW. На самом стенде остаётся проверить BR-FW, доступ между офисами и сохранение настроек после загрузки. Без листа оценивания процент за экзамен определить нельзя.

[EcoRouter · примеры NAT и DHCP](https://kmt-krasnouralsk.ru/data/documents/EcoRouter-UserGuide.pdf#page=44) · [Open vSwitch · VLAN](https://docs.openvswitch.org/en/stable/faq/configuration/) · [NetworkManager · nmcli](https://networkmanager.dev/docs/api/latest/nmcli.html) · [dnsmasq](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
