# Настройка межсетевого экрана и VPN-сервера

Проект по настройке сетевой безопасности: базовый фаервол и VPN-сервер для безопасного удалённого доступа.

## 🛠 Используемые технологии

- **ОС**: Ubuntu Server 22.04 LTS
- **Фаервол**: UFW (Uncomplicated Firewall)
- **VPN**: WireGuard
- **Протоколы**: SSH, HTTP, HTTPS, UDP (для WireGuard)

## 🚀 Пошаговая реализация

### Шаг 1: Подготовка сервера

```bash
# Подключение к серверу
ssh username@ip_адрес_сервера

# Обновление системы
sudo apt update && sudo apt upgrade -y
sudo reboot
```

### Шаг 2: Настройка базового фаервола (UFW)

```bash
# Установка UFW (если не установлен)
sudo apt install ufw

# Настройка политик по умолчанию
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Разрешение необходимых портов
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https

# Включение фаервола
sudo ufw enable

# Проверка правил
sudo ufw status verbose
```

### Шаг 3: Установка и настройка WireGuard

```bash
# Установка WireGuard
sudo apt install wireguard

# Генерация ключей сервера
cd /etc/wireguard/
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

### Шаг 4: Конфигурация сервера WireGuard

Создаем файл `/etc/wireguard/wg0.conf`:

```ini
[Interface]
Address = 10.0.0.1/24
SaveConfig = true
ListenPort = 51820
PrivateKey = <server_private_key>
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o <main_interface> -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o <main_interface> -j MASQUERADE
```

### Шаг 5: Настройка IP forwarding

```bash
# Редактируем sysctl.conf
sudo nano /etc/sysctl.conf

# Раскомментируем строку:
net.ipv4.ip_forward=1

# Применяем изменения
sudo sysctl -p
```

### Шаг 6: Открытие порта для WireGuard

```bash
sudo ufw allow 51820/udp
sudo ufw status
```

### Шаг 7: Запуск WireGuard сервера

```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
sudo systemctl status wg-quick@wg0
```

### Шаг 8: Создание клиентской конфигурации

```bash
# Генерация ключей клиента
wg genkey | tee client_private.key | wg pubkey > client_public.key
```

Добавляем в `/etc/wireguard/wg0.conf` секцию peer:

```ini
[Peer]
PublicKey = <client_public_key>
AllowedIPs = 10.0.0.2/32
```

Создаем клиентский конфиг `/etc/wireguard/client.conf`:

```ini
[Interface]
PrivateKey = <client_private_key>
Address = 10.0.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = <server_public_key>
Endpoint = <server_IP_address>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

### Шаг 9: Применение изменений и копирование конфига

```bash
# Перезагрузка конфигурации WireGuard
sudo wg syncconf wg0 <(wg-quick strip wg0)

# Копирование конфига на клиентскую машину
scp username@ip_адрес_сервера:/etc/wireguard/client.conf ./
```

## ✅ Проверка работоспособности

### Проверка фаервола

```bash
sudo ufw status
# Должны быть видны правила для портов 22, 80, 443, 51820/udp
```

### Проверка WireGuard сервера

```bash
sudo wg show
# Должен отображаться интерфейс wg0 и подключенные пиры
```

### Проверка клиентского подключения

```bash
# Активация VPN на клиенте
sudo wg-quick up ./client.conf

# Проверка подключения
ping 10.0.0.1
curl ifconfig.me  # Должен показывать IP сервера
```
