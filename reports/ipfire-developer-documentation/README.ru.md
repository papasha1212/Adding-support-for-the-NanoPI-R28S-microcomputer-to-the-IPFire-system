# Поддержка FriendlyELEC NanoPi R28S в IPFire — краткое описание (RU)

Основная документация на английском: [README.md](README.md). Здесь — только
структура и текущее состояние.

## Что реализовано

Поддержка платы FriendlyELEC NanoPi R28S (Rockchip RK3528A, ARM64) для
сборки IPFire 2.29 (core207) aarch64. Состав изменений (ветка
`nanopi-r28s`, база `01770bf` «kernel: update to 6.18.67»):

1. **Конфигурация ядра** (коммит `9735c93`):
   `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` в `config/kernel/config-aarch64-generic`
   — модуль драйвера для опционального eMMC платы.
2. **DTS-бэкпорт для ядра** (новый файл
   `src/patches/linux/aarch64/0009-rockchip-rk3528-nanopi-r28s.patch`):
   device tree платы R28S, общие узлы NanoPi RK3528, PCIe/USB-узлы RK3528 в
   `rk3528.dtsi`, поддержка RK3528 в `phy-rockchip-inno-usb2.c`. Применяется
   штатным механизмом `lfs/linux`. Все коммиты — upstream/OpenWrt-бэкпорты.
3. **U-Boot 2026.10** (правка `lfs/u-boot` + 9 новых патчей в
   `src/patches/u-boot/2026.10/`): изолированная вторая сборка загрузчика в
   том же рецепте. U-Boot 2024.10, который shipping'ит IPFire, не умеет
   RK3528. Сборка использует defconfig `nanopi-zero2-rk3528_defconfig`
   (один образ содержит DTB и Zero2, и R28S; плата выбирается в рантайме по
   HW_ID на SARADC), проприетарные бинарники BL31 и DDR TPL из rkbin
   (зафиксированы ревизия и BLAKE2). Установка в
   `/usr/share/u-boot/nanopi_r28s/u-boot-rockchip.bin`.
4. **Второй образ** (правка `lfs/flash-images` + rootfiles): additionally
   собирается `ipfire-2.29-core207-aarch64-nanopi_r28s.img.xz` — копия
   базового образа с заменой загрузчика на том же смещении 32 КиБ. Путь
   сборки и имя существующего образа R2S не изменяются.

## Структура документации

| Файл | Содержание |
|---|---|
| `00-project-overview.md` | Плата, SoC, загрузочная цепочка |
| `01-change-inventory.md` | Полный реестр изменений (категории A/B/C/D) |
| `02-kernel-support.md` | Ядро 6.18.67, механизм сборки и установки DTB |
| `03-kernel-configuration.md` | Обоснование `CONFIG_MMC_SDHCI_OF_DWCMSHC=m` |
| `04-device-tree-and-hardware.md` | DTS R28S поузлово |
| `05-bootloader-and-boot-chain.md` | U-Boot 2026.10, 9 бэкпорт-патчей, загрузочная цепочка |
| `06-flash-image-generation.md` | Формирование второго образа, сохранение R2S |
| `07-ipfire-build-integration.md` | Интеграция в архитектуру сборки IPFire |
| `08-validation-and-test-results.md` | Что проверено и как |
| `09-known-limitations.md` | Ограничения и открытые вопросы |
| `10-maintainer-review-guide.md` | Порядок ревью для сопровождающего |
| `FILE-MAP.md` | Карта файлов |

## Состояние проекта

- Проверена сборка U-Boot 2026.10 отдельно (2026-12-12, внешний
  тулчейн): `u-boot-rockchip.bin` 9 463 808 байт, помещается в отведённый
  gap; FIT содержит оба DTB.
- Полная сборка IPFire aarch64 штатным тулчейном **выполняется**; пакеты
  `linux`, `u-boot`, `flash-images` ещё не достигнуты — образов пока нет.
- **Аппаратных проверок не было**: платы R28S не было в наличии. Wi-Fi
  AIC8800D80 не поддерживается (нет upstream-драйвера).

## Главные открытые вопросы

1. Завершить сборку и структурно проверить оба образа.
2. Подтвердить, что `bootflow scan -lb` корректно загружает IPFire с
   разметки образа (открытый вопрос Q2).
3. Аппаратный тест: загрузка с microSD, WAN (GMAC1/RTL8211F), LAN
   (PCIe/RTL8111H), eMMC, USB, RTC, LED.
4. Вопрос лицензирования распространения бинарников rkbin (BL31, DDR TPL).
5. Судьба изменений `make.sh`, сделанных для локальной сборки: они не
   относятся к поддержке платы и в состав изменений R28S не входят.