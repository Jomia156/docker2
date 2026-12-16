# Домашнее задание к занятию «Docker. Часть 2» - Макаров Алексей

### Задание 1

**Напишите ответ в свободной форме, не больше одного абзаца текста.**

Установите Docker Compose и опишите, для чего он нужен и как может улучшить лично вашу жизнь.

Ответ: Docker Compose — инструмент для управления многоконтейнерными Docker‑приложениями. Он позволяет описать всю инфраструктуру проекта в одном конфигурационном файле и управлять группой контейнеров как единым целым.

### Задание 2

**Выполните действия и приложите текст конфига на этом этапе.**

Создайте файл docker-compose.yml и внесите туда первичные настройки:

 * version;
 * services;
 * volumes;
 * networks.

При выполнении задания используйте подсеть 10.5.0.0/16.
Ваша подсеть должна называться: <ваши фамилия и инициалы>-my-netology-hw.
Все приложения из последующих заданий должны находиться в этой конфигурации.

```
version: '4.0'

services:

networks:
  makarovas-my-netology-hw:
    driver: bridge
    ipam:
      config:
        - subnet: 10.5.0.0/16
        - gateway: 10.5.0.1

volumes:

```

### Задание 3

**Выполните действия:**

1. Создайте конфигурацию docker-compose для Prometheus с именем контейнера <ваши фамилия и инициалы>-netology-prometheus.
2. Добавьте необходимые тома с данными и конфигурацией (конфигурация лежит в репозитории в директории [6-04/prometheus](https://github.com/netology-code/sdvps-homeworks/tree/main/lecture_demos/6-04/prometheus) ).
3. Обеспечьте внешний доступ к порту 9090 c докер-сервера.

---

![prometheus_config](images/prometheus_config.png)

![prometheus](images/prometheus.png)

### Задание 4

**Выполните действия:**

1. Создайте конфигурацию docker-compose для Pushgateway с именем контейнера <ваши фамилия и инициалы>-netology-pushgateway.
2. Обеспечьте внешний доступ к порту 9091 c докер-сервера.

---

![pushgateway_config](images/pushgateway_config.png)

![pushgateway](images/pushgateway.png)

### Задание 5

**Выполните действия:**

1. Создайте конфигурацию docker-compose для Grafana с именем контейнера <ваши фамилия и инициалы>-netology-grafana.
2. Добавьте необходимые тома с данными и конфигурацией (конфигурация лежит в репозитории в директории [6-04/grafana](https://github.com/netology-code/sdvps-homeworks/blob/main/lecture_demos/6-04/grafana/custom.ini).
3. Добавьте переменную окружения с путем до файла с кастомными настройками (должен быть в томе), в самом файле пропишите логин=<ваши фамилия и инициалы> пароль=netology.
4. Обеспечьте внешний доступ к порту 3000 c порта 80 докер-сервера.

---

![grafana_config](images/grafana_config.png)

![grafana](images/grafana.png)

### Задание 6

**Выполните действия.**

- [X] 1. Настройте поочередность запуска контейнеров (секция depends_on).
- [X] 2. Настройте режимы перезапуска для контейнеров (секция restart)
- [X] 3. Настройте использование контейнерами одной сети (секция networks)
- [X] 4. Запустите сценарий в detached режиме (docker compose up с ключом -d)

---

### Задание 7

**Выполните действия.**
1. Выполните запрос в Pushgateway для помещения метрики <ваши фамилия и инициалы> со значением 5 в Prometheus: ```echo "<ваши фамилия и инициалы> 5" | curl --data-binary @- http://localhost:9091/metrics/job/netology```.
2. Залогиньтесь в Grafana с помощью логина и пароля из предыдущего задания.
3. Cоздайте Data Source Prometheus (Home -> Connections -> Data sources -> Add data source -> Prometheus -> указать "Prometheus server URL = http://prometheus:9090" -> Save & Test).
4. Создайте график на основе добавленной в пункте 5 метрики (Build a dashboard -> Add visualization -> Prometheus -> Select metric -> Metric explorer -> <ваши фамилия и инициалы -> Apply.

В качестве решения приложите:

* [docker-compose.yml](./docker-compose.yml)
* скриншот команды docker ps после запуске docker-compose.yml;
![containers](images/containers.png)
* скриншот графика, постоенного на основе вашей метрики.
![grafana_metrics](images/grafana_metrics.png)

---

### Задание 8

**Выполните действия:**

1. Остановите и удалите все контейнеры одной командой.

В качестве решения приложите скриншот консоли с проделанными действиями.

![rm_containers](images/rm_containers.png)
---
