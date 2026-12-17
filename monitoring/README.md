# Мониторинг VM

Стек включает Prometheus, Grafana, Node Exporter, cAdvisor и demo-контейнер.
Файлы из этого каталога размещаются в ~/monitoring на VM.

Запуск на VM:
cd ~/monitoring
sudo docker compose up -d

SSH-туннель из WSL:
ssh -i ~/.ssh/devops_vm -N \
  -L 127.0.0.1:19090:127.0.0.1:9090 \
  -L 127.0.0.1:13000:127.0.0.1:3000 \
  student@192.168.56.101

Prometheus: http://127.0.0.1:19090
Grafana: http://127.0.0.1:13000

При первом входе admin/admin замените пароль.
Источник Prometheus создаётся из datasources.yml.
Импортируйте dashboard.json в Grafana.

Остановка на VM:
sudo docker compose down

Тома сохраняют настройки Grafana и историю Prometheus.
Не удаляйте тома до защиты.
