# Настройка сетевого фильтра UFW для сервера мониторинга

## **Цель работы**
Настроить брандмауэр `ufw` (Uncomplicated Firewall) для защиты сервера компании с установленным ПО мониторинга, обеспечив избирательный доступ к сервисам согласно политике безопасности.

## **Задание**
Настроить сетевой фильтр для виртуальной машины-сервера компании с установленным ПО:
- **Prometheus** - слушает TCP порт 9090
- **Grafana** - слушает TCP порт 3000  
- **Node Exporter** - слушает TCP порт 9100
- **SSH демон** - слушает TCP порт 22

IP адрес сервера: `192.168.55.50`

## **Требования к доступу**

### 1. SSH доступ
- **Разрешить:** только с ПК администратора (`192.168.55.90`) и localhost
- **Заблокировать:** все остальные подключения

### 2. Prometheus и Node Exporter
- **Разрешить:** только с ПК администратора (`192.168.55.90`) и localhost
- **Заблокировать:** все остальные подключения

### 3. Grafana
- **Разрешить:** отделам аналитиков и разработчиков в диапазонах:
  - `192.168.55.10` - `192.168.55.30` (21 IP)
  - `192.168.55.91` - `192.168.55.128` (38 IP)
- **Заблокировать:** все остальные подключения

### 4. Общая политика
- Все остальные входящие соединения должны быть заблокированы
- Все исходящие соединения должны быть разрешены

## **Выполнение работы**

### Сценарий настройки
```bash
# Сброс и настройка UFW
sudo ufw --force disable
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH - только администратор
sudo ufw allow from 192.168.55.90 to any port 22 proto tcp
sudo ufw allow from 127.0.0.1 to any port 22 proto tcp
sudo ufw allow from ::1 to any port 22 proto tcp

# Prometheus - только администратор и localhost
sudo ufw allow from 192.168.55.90 to any port 9090 proto tcp
sudo ufw allow from 127.0.0.1 to any port 9090 proto tcp
sudo ufw allow from ::1 to any port 9090 proto tcp

# Node Exporter - только администратор и localhost
sudo ufw allow from 192.168.55.90 to any port 9100 proto tcp
sudo ufw allow from 127.0.0.1 to any port 9100 proto tcp
sudo ufw allow from ::1 to any port 9100 proto tcp

# Grafana - для отделов аналитиков и разработчиков
for ip in {10..30}; do sudo ufw allow from 192.168.55.$ip to any port 3000 proto tcp; done
for ip in {91..128}; do sudo ufw allow from 192.168.55.$ip to any port 3000 proto tcp; done

# Включение UFW и проверка
sudo ufw --force enable

# Сохарнение вывода в файл
sudo ufw status verbose > /media/sf_Virtual/ufw_output.txt
```

**Результат:** Сервер защищен брандмауэром с политикой избирательного доступа, соответствующей требованиям безопасности компании.