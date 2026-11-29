# umbrel-apps — магазин приложений Umbrel

Community app store. Сейчас в нём одно приложение — **Agent Hands**: настоящий Brave
(Chromium), которым агент управляет по Chrome DevTools Protocol.

Исходники продукта — в приватном репозитории
[artemius125/agent-hands](https://github.com/artemius125/agent-hands). Здесь лежит только
упаковка магазина: манифест, compose и статус-страница.

## Установка на Umbrel

1. Umbrel → App Store → ⋯ → Community App Stores → добавить:

   ```
   https://github.com/artemius125/umbrel-apps.git
   ```

2. В магазине появится **Agent Hands** → Install.
3. Плитка откроет статус-страницу с командой SSH-туннеля к CDP.

## Два режима

| Режим | Где | Рендер |
|---|---|---|
| **GPU (основной)** | Debian-сервер с `/dev/dri` | Weston headless + EGL → Intel/NVIDIA GL |
| **Umbrel (резерв)** | этот магазин | Xvfb + Mesa llvmpipe (CPU) |

Один образ `agent-hands:1.3.0`, переключатель `DISPLAY_MODE=gpu|xvfb`.
Umbrel-приложение всегда использует `xvfb`.

## Что внутри Umbrel-режима

- Brave 1.100 (Chromium 158), запуск без `--headless` и `--enable-automation`.
- Xvfb 1680×1050, openbox и tint2: окно как на обычном десктопе.
- PulseAudio: два медиаустройства, 48 кГц.
- Постоянный профиль: cookies, история, логины переживают перезапуск.
- Локаль `ru-RU`, таймзона `Europe/Moscow`.
- Лимиты: 2 CPU, 3 ГБ RAM.

CDP **не публикуется в LAN**. Агент подключается по SSH-туннелю к IP контейнера:

```bash
IP=$(ssh umbrel@<umbrel> "sudo docker inspect agent-hands_browser_1 \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'")
ssh -N -L 9223:$IP:9223 umbrel@<umbrel>
curl -s http://127.0.0.1:9223/json/version
```

## GPU-режим (Debian)

Если нужен настоящий рендер — ставьте продукт на Debian-сервер с видеокартой:

```bash
git clone <приватный-репозиторий> agent-hands
cd agent-hands/deploy/debian
./install.sh
```

Проверка: `ANGLE (Intel, Mesa Intel(R) HD Graphics (BYT), OpenGL ES 3.0)`.
GPU не обязателен для Ozon (Brave проходит и на llvmpipe), но убирает `llvmpipe`
из отпечатка и даёт скорость — дополнительный слой для сайтов, которые смотрят на рендер.

## Образ

Образ лежит в локальном registry `192.168.0.81:5000/agent-hands:1.3.0`, потому что
публичного registry нет. Если ставите на чужую Umbrel — соберите образ из приватного
репозитория и запушьте в доступный registry, затем обновите `agent-hands/docker-compose.yml`.

## Важно

- Ozon отдаёт 403 как **первую ногу челленджа**, а не приговор; финал — `abt_att=1`.
- Подмена отпечатка JS-патчами не используется и не помогает.
- Автоматизированный доступ Avito/Ozon запрещён их соглашениями: риск — блокировка аккаунта и IP.
- Логин и 2FA — только руками через живой просмотрщик.
