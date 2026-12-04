# 🛡️ Kali NetHunter Kernel — POCO X3 Pro (vayu)

[![Build NetHunter kernel for vayu](https://github.com/Frasick/vayu-nethunter-kernel/actions/workflows/build.yml/badge.svg)](https://github.com/Frasick/vayu-nethunter-kernel/actions/workflows/build.yml)
![Platform](https://img.shields.io/badge/platform-vayu%20%7C%20sm8150-blue)
![Kernel](https://img.shields.io/badge/kernel-4.14--openela-orange)
![License](https://img.shields.io/badge/license-GPL--2.0-green)

Готовый рецепт сборки ядра с поддержкой **Kali NetHunter** для **POCO X3 Pro (vayu)**
на базе исходников [AnymoreKernel](https://github.com/LeTanVn/anymorekernel_xiaomi_vayu_upstream)
(ветка `ksu`, патч KernelSU уже в исходниках).

## ❓ Зачем это

В стоковом/кастомном ядре выключены драйверы Bluetooth-адаптеров:

```text
# CONFIG_BT_HCIBTUSB is not set   ← USB-донглы через OTG
# CONFIG_BT_HCIUART is not set
# CONFIG_BT_HCIVHCI is not set
# CONFIG_BT_RFCOMM / BT_HIDP / BT_BNEP is not set
```

Из-за этого **Bluetooth Arsenal** в NetHunter не поднимает `hci0`.
Модуль NetHunter это не исправляет — нужна пересборка ядра.

## ✨ Что включено

- `CONFIG_BT_HCIBTUSB`, `CONFIG_BT_HCIUART`, `CONFIG_BT_HCIVHCI` — BT-адаптеры
- `CONFIG_BT_RFCOMM`, `CONFIG_BT_HIDP`, `CONFIG_BT_BNEP`
- `CONFIG_USB_ACM` + `CONFIG_USB_CONFIGFS_{SERIAL,ACM,OBEX,ECM,ECM_SUBSET,EEM}`
- HID / RNDIS / Mass Storage / NCM — уже были включены в исходном defconfig
- `CONFIG_SYSVIPC`, `CONFIG_MODULE_FORCE_UNLOAD`, `CFG80211_WEXT`, `MAC80211`
- **KernelSU** — из ветки `ksu` (рут сохраняется)
- AnyKernel3-упаковка с `dtb.img` / `dtbo.img` от рабочей прошивки

## 🚀 Сборка

1. Нажми **Actions** → **Build NetHunter kernel for vayu** → **Run workflow**.
2. Дождись зелёной галочки (обычно 15–40 минут).
3. Скачай артефакт **nethunter-vayu** → `nethunter-vayu-AnyKernel.zip`.

Локально:

```sh
git clone -b ksu https://github.com/LeTanVn/anymorekernel_xiaomi_vayu_upstream kernel
cp vayu_nethunter_defconfig kernel/arch/arm64/configs/
cd kernel
make O=out ARCH=arm64 vayu_nethunter_defconfig
make -j$(nproc) O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 CC="clang"  # см. workflow
```

## 📲 Установка

1. Сделай бэкап boot в recovery:
   ```sh
   dd if=/dev/block/bootdevice/by-name/boot_a of=/sdcard/boot_a.img
   ```
2. Прошей `nethunter-vayu-AnyKernel.zip` через recovery, перезагрузись.
3. Проверь:
   ```sh
   zcat /proc/config.gz | grep BT_HCIBTUSB   # CONFIG_BT_HCIBTUSB=y
   ```

Для Bluetooth Arsenal нужен внешний USB Bluetooth-донгл через OTG
(CSR 4.0, BCM20702, RTL8761 и т.п.). Встроенный BT телефона не используется.

## ⚠️ Важно

- Ядро собрано из публичной ветки `4.14.352-openela`; текущая прошивка может
  использовать `4.14.357-openela-perf` — это **другая сборка**. Перед прошивкой
  убедись, что драйверы и Android 17 работают.
- Всегда имей бэкап boot и recovery.
- Для точной сборки под `4.14.357` нужен исходник от `t.me@AnymoreProject`.

## 🙏 Благодарности

- [Kali NetHunter](https://www.kali.org/docs/nethunter/) — документация и требования к ядру
- [AnymoreKernel](https://github.com/LeTanVn/anymorekernel_xiaomi_vayu_upstream) — база ядра и патч KernelSU
- [osm0sis / AnyKernel3](https://github.com/osm0sis/AnyKernel3) — упаковщик boot.img

---

Сделано для личного пользования. Распространение — по лицензии GPL-2.0.
