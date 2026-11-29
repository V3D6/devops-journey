# Nginx — веб-сервер и обратный прокси

## Что сделано

- Установлен Nginx
- Nginx переключён с порта 80 на 8080 (чтобы не конфликтовать с Apache)
- Создана своя страница в `/var/www/nginx/`
- Nginx настроен как обратный прокси на Zabbix (порт 8081 → Apache 80)

## Порты

- `:80` — Apache (Zabbix)
- `:8080` — Nginx (веб-сервер)
- `:8081` — Nginx (прокси на Zabbix)

## Команды

```bash
# Проверка конфига
sudo nginx -t

# Перезапуск
sudo systemctl restart nginx

# Проверка портов
sudo ss -tulpn | grep -E ':80|:8080|:8081'

# Логи
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```
Git практикум: изучение системы контроля версий.

Практика: создание первого Pull Request.
