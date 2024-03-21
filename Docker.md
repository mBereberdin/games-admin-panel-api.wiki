# Инструкции для работы с приложением в докер

## Собрать приложение в docker образ

1. Перейти в директорию: `games-admin-panel-api/`;
2. Выполнить команду:

```powershell
docker build -t games-admin-panel:latest .
```

## Собрать контейнер образа

1. Перейти в директорию: `games-admin-panel-api/`;
2. Выполнить команду:

```powershell
docker create --name LOCAL-games-admin-panel games-admin-panel:latest
```
