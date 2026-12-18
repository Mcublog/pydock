# pydock

Докер образ для сборки питоновских бинарников

База — Ubuntu 22.04, системный Python 3.10. Несмотря на имя
`p3_11_cups.dockerfile`, Python 3.11 в этом образе не устанавливается.
Включён `gcc` для сборки C-расширений (в частности, `pycups`), инструменты
для PyInstaller и системные библиотеки Qt6 (GL/EGL,
XCB, xkbcommon, GLib, D-Bus), необходимые для сборки MagnaLock без запуска
`apt` в сборочном pipeline. Python-зависимости приложения устанавливаются
отдельно из его requirements.txt.

```bash
docker build -t mcublog/pydock:22.04 -f ./p3_11_cups.dockerfile .
```

После проверки образ публикуется владельцем репозитория:

```bash
docker push mcublog/pydock:22.04
```

После обновления тега сборочные ноды должны повторно скачать образ
(`docker pull` или `docker run --pull=always`), иначе Docker может
использовать старую локальную версию без библиотек Qt6.

## Перенос образа на другую машину

Образ не обязательно публиковать — его можно перенести файлом. `docker save`
сохраняет все слои вместе с тегом, `docker load` восстанавливает образ на
целевой машине. Образ занимает около 600 МБ, архив после gzip — около 210 МБ.

На машине, где образ собран:

```bash
docker save mcublog/pydock:22.04 | gzip -6 > pydock-22.04.tar.gz
sha256sum pydock-22.04.tar.gz
```

Копирование (пример по SSH):

```bash
scp pydock-22.04.tar.gz user@host:~
```

На целевой машине:

```bash
gunzip -c pydock-22.04.tar.gz | docker load
```

Проверка:

```bash
docker images mcublog/pydock:22.04
docker run --rm mcublog/pydock:22.04 bash -c 'python3 --version; gcc --version | head -1'
```

Перенос можно сделать и без промежуточного файла, сразу по SSH:

```bash
ssh user@host 'docker save mcublog/pydock:22.04 | gzip -6' | docker load
```

Примечания:

- Тег сохраняется в архиве, поэтому существующий на целевой машине
  `mcublog/pydock:22.04` будет перезаписан; старый образ останется без тега
  (`<none>`) и удаляется через `docker image prune`.
- `docker save`/`docker load` переносят образ как есть, с метаданными и
  историей слоёв; `docker export`/`docker import` для этого не подходят —
  они работают с контейнером и теряют слои, историю и `ENTRYPOINT`.
- Вместо gzip можно использовать zstd: `zstd -19 -T0 pydock-22.04.tar`
  (архив меньше), загрузка — `zstd -d -c pydock-22.04.tar.zst | docker load`.
- Образ собран под `linux/amd64`. На arm64-хостах (Apple Silicon, ARM-серверы)
  он запустится только через эмуляцию, а сборку внутри лучше повторить
  нативно.
