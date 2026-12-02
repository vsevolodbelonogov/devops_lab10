# Лабораторная работа №10: Дополнительные инструменты для Kubernetes (Helm, Kompose, Kustomize)

## Цель работы
Освоить конвертацию Docker Compose-манифестов в Helm-чарты с помощью Kompose, управление релизами и значениями через Helm, а также многоокружностное развёртывание приложений с помощью Kustomize и проброс переменных окружения в поды.

## Окружение
- ОС: Ubuntu 24.04 (WSL2)
- Кластер: Minikube (Docker driver)
- Инструменты: `kubectl`, `helm`, `kompose`, `kustomize` (встроен в `kubectl`)

## Ход выполнения

### 1. Подготовка кластера и установка Helm + Kompose
Выполнена очистка предыдущих ресурсов кластера, установлены Helm и Kompose (`v1.34.0`).

![Установка инструментов](screenshots/01_tools_installed.png)

### 2. Конвертация `prometheus_grafana` в Helm-чарт `promgra`
С помощью `kompose convert --chart` сгенерирован Helm-чарт, переименован в `promgra`, обновлены `Chart.yaml`, `values.yaml` и `templates/grafana-service.yaml`, выполнен `helm lint`, упаковка в архив, установка релиза и обновление параметра `EXTERNAL_PORT`.

![Конвертация в Helm-чарт](screenshots/02_kompose_chart.png)

![Установка и обновление релиза promgra](screenshots/03_helm_promgra_deploy.png)

### 3. Базовый слой и оверлеи `dev` / `prod` в Kustomize (`flask-redis`)
Манифесты `flask-redis` оформлены в каталоге `base` с общим лейблом `app: devops-course-2026`. Созданы оверлеи `dev` и `prod` с префиксами имён, лейблами окружений, патчами сервисов (порты `54321` и `54000`) и патчами деплойментов (`replicas: 2` для `dev`, переменные окружения `REDIS_HOST` и `ENV`).

![Проверка kustomize base](screenshots/04_kustomize_base.png)

![Развёртывание окружений dev и prod](screenshots/05_kustomize_dev_prod_pods.png)

### 4. Проверка работы окружений
Обновлённый образ `flask` читает `REDIS_HOST` и `ENV` из переменных окружения, что позволило параллельно развернуть и проверить изолированные инстансы `PRODUCTION` и `DEVELOPMENT`.

![Проверка ответов curl для prod и dev](screenshots/06_kustomize_curl_envs.png)
