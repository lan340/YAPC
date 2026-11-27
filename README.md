# YAPC — Your Available Proxy Client

Мультиплатформенный VPN/прокси-клиент на базе **Xray-core** для Android, Windows и Linux.

Здесь публикуются только **готовые сборки** и подписанный манифест обновлений. Исходный код приложения
закрыт и в этом репозитории не публикуется.

**Скачать:** [последний выпуск](https://github.com/lan340/YAPC/releases/latest) · [все выпуски](https://github.com/lan340/YAPC/releases)

---

## Установка

### Android 7.0+

Скачайте `yapc-<версия>-production-universal.apk` и установите его (разрешите установку из этого источника).

- `production` — обычная версия (`com.yapc.app`);
- `diagnostic` — версия с расширенными журналами для разбора проблем (`com.yapc.app.diag`), ставится рядом
  с обычной.

### Windows 10/11 x64

Скачайте и запустите `YAPC-Setup-x64.exe`. Переносимая версия без установки — `YAPC-Windows-x64.zip`.

### Linux x86_64

Одной командой (Arch/CachyOS, Debian/Ubuntu, Fedora, openSUSE):

```sh
curl -fsSL https://github.com/lan340/YAPC/releases/latest/download/install.sh | sh
```

Ставит Flatpak-приложение `com.yapc.app` из репозитория https://lan340.github.io/YAPC и хост-часть
(сетевая служба для режима VPN). Только режим прокси, без хост-части: `… | sh -s -- --proxy-only`.
Удаление: `… | sh -s -- --uninstall`.

## Обновления

Приложение само проверяет обновления на всех платформах и берёт их только из
[последнего выпуска](https://github.com/lan340/YAPC/releases/latest) этого репозитория.

## Проверка подлинности

- **Манифест обновлений** `update-manifest.json` подписан Ed25519 (`update-manifest.json.sig`); приложение
  принимает только манифест с подписью ключа:
  `MCowBQYDK2VwAyEAFxS+U9S2BthS/jdm+9lda8hJjh8L47tL25+rs1CwzLA=` (SPKI, Base64).
- **APK** подписан сертификатом с SHA-256:
  `B9:A9:5E:52:43:DF:E6:A2:54:F6:10:E7:9E:DC:F5:B5:BD:85:58:C5:12:3F:A9:A4:CE:05:7C:AB:D9:21:FA:0E`
  (проверка: `apksigner verify --print-certs yapc-…apk`).
- **Flatpak-репозиторий** подписан GPG-ключом «YAPC Flatpak», отпечаток
  `1EA1 CFA8 7CE3 643F 8C56  CFC1 43D8 A555 222A 171D`; `install.sh` принимает только этот ключ.
- **SHA-256** всех файлов выпуска — в `SHA256SUMS`: `sha256sum -c SHA256SUMS`.

---

## Лицензии

### YAPC

© 2026 lan340. Все права защищены. YAPC — проприетарное программное обеспечение с закрытым исходным кодом.
Распространяется только в виде сборок из этого репозитория. Копирование, изменение, декомпиляция и
распространение изменённых сборок без письменного разрешения правообладателя не допускаются, кроме случаев,
прямо разрешённых законом или лицензиями сторонних компонентов ниже.

Права на сторонние компоненты принадлежат их авторам; на них распространяются их собственные лицензии,
а не лицензия YAPC.

### Сторонние компоненты

Полные тексты лицензий и точные версии — в `THIRD_PARTY_NOTICES.txt` (Android),
`THIRD_PARTY_NOTICES-Windows.txt` и `THIRD_PARTY_NOTICES-Linux.txt` каждого выпуска, а также внутри
приложения (APK, папка Windows-пакета, Flatpak).

**Сетевое ядро**

| Компонент | Лицензия | Где |
|---|---|---|
| [Xray-core](https://github.com/XTLS/Xray-core) — upstream-версия **с патчем YAPC** (только удаление Shadowsocks 2022, WireGuard и UDP-over-TCP и замена типа `control.Func`); патч [`xray-core-yapc.patch`](https://github.com/lan340/YAPC/releases/latest/download/xray-core-yapc.patch) и архив исходников [`xray-core-v1.260327.0-yapc-src.tar.gz`](https://github.com/lan340/YAPC/releases/latest/download/xray-core-v1.260327.0-yapc-src.tar.gz) (в [последнем выпуске](https://github.com/lan340/YAPC/releases/latest)) с SHA-256 приложены к каждому выпуску и указаны в NOTICES | MPL-2.0 | все платформы |
| [REALITY](https://github.com/XTLS/REALITY) (`github.com/xtls/reality`) | MPL-2.0 | все платформы |
| [Wintun](https://www.wintun.net/) `wintun.dll` 0.14.1 (WireGuard LLC) | Prebuilt Binaries License | Windows |

**Go-модули в составе ядра и служб**

| Лицензия | Модули |
|---|---|
| BSD-3-Clause | `golang.org/x/{crypto, exp, net, sync, sys, text, time}`, `google.golang.org/protobuf`, `github.com/cloudflare/circl`, `github.com/miekg/dns`, `github.com/refraction-networking/utls`, `github.com/ghodss/yaml`, `go4.org/netipx` |
| BSD-3-Clause / MIT | `lukechampine.com/blake3` |
| BSD-2-Clause | `github.com/gorilla/websocket`, `github.com/godbus/dbus/v5` (Linux) |
| MIT | `github.com/apernet/quic-go`, `github.com/quic-go/qpack`, `github.com/andybalholm/brotli`, `github.com/klauspost/cpuid/v2`, `golang.zx2c4.com/wintun` (Windows) |
| Apache-2.0 | `google.golang.org/grpc`, `google.golang.org/genproto/googleapis/rpc`, `gvisor.dev/gvisor`, `github.com/google/btree`, `github.com/klauspost/compress`, `github.com/pelletier/go-toml`, `github.com/pires/go-proxyproto`, `gopkg.in/yaml.v2`, `github.com/vishvananda/{netlink, netns}` (Linux), `fyne.io/systray` (Linux) |
| LGPL-3.0 с исключением о статической компоновке | `github.com/juju/ratelimit` |

**Интерфейс и платформа**

| Компонент | Лицензия |
|---|---|
| [Flutter](https://github.com/flutter/flutter) Engine и фреймворк | BSD-3-Clause |
| Dart-пакеты `flutter_bloc`, `bloc`, `equatable`, `archive`, `cupertino_icons` | MIT |
| Dart-пакеты `ffi`, `crypto`, `shared_preferences`, `flutter_secure_storage` | BSD-3-Clause |
| Dart-пакеты `cryptography`, `dynamic_color` | Apache-2.0 |
| Dart-пакет `dbus` (Linux) | MPL-2.0 |
| Kotlin stdlib, AndroidX `core-ktx` (Android) | Apache-2.0 |
| Runtime `org.gnome.Platform` (Linux) — ставится из Flathub отдельно, в пакет YAPC не входит | лицензии самого runtime |

Полный список Dart-пакетов с текстами лицензий (включая транзитивные зависимости) встроен в каждую сборку:
файл `NOTICES.Z` (zlib-сжатый текст) в каталоге `flutter_assets`.

**Исходный код компонентов под MPL-2.0:** Xray-core используется с патчем YAPC; исходники ровно в собранном
виде (upstream + патч, детерминированный архив [`xray-core-v1.260327.0-yapc-src.tar.gz`](https://github.com/lan340/YAPC/releases/latest/download/xray-core-v1.260327.0-yapc-src.tar.gz)) и сам патч [`xray-core-yapc.patch`](https://github.com/lan340/YAPC/releases/latest/download/xray-core-yapc.patch) приложены к [каждому выпуску](https://github.com/lan340/YAPC/releases/latest), их SHA-256 приведены в
NOTICES. Остальные модули — немодифицированные, исходники по ссылкам выше и в Go module proxy
(`https://proxy.golang.org`). Компонентов под GPL-3.0 (в том числе `sing`) в выпуске нет.
