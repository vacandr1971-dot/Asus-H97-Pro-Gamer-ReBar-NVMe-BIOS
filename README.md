# Asus-H97-Pro-Gamer-ReBar-NVMe-BIOS
Asus-H97-Pro-Gamer-ReBar-NVMe-BIOS

# ASUS H97-PRO GAMER Ultimate Modified BIOS (Resizable BAR + NVMe Boot Support)

Полностью протестированный модифицированный BIOS для материнской платы **ASUS H97-PRO GAMER**, созданный на базе финальной официальной версии **2503**. 

This is a fully tested custom modified BIOS for the **ASUS H97-PRO GAMER** motherboard based on the final official version **2503**.

---

## 🇷🇺 Описание проекта (Russian)

### 💻 Конфигурация, на которой проводилось тестирование:
* **Процессор:** Intel Core i7-4790K (Haswell)
* **Видеокарта:** NVIDIA GeForce RTX 4060 (8 GB)
* **ОС:** Linux Mint 21.x / Windows 10 & 11

### 🛠 Примененные модификации:
1. **Поддержка NVMe SSD:** Интегрирован модуль для возможности загрузки операционной системы со скоростных M.2 NVMe накопителей через переходник PCIe.
2. **Resizable BAR (ReBarUEFI):** Внедрен модуль для поддержки технологии прямого доступа процессора к видеопамяти.
3. **Патч шины PCI:** Через инструмент `UEFIPatch` успешно сняты жесткие лимиты шины PCI и отключен белый список NVRAM (замена 11 и 22 байт). Благодаря этому **лимит в 1 ГБ полностью побежден**. И в Windows, и в Linux видеокарта успешно задействует все **8 ГБ** видеопамяти!

### 📦 Инструкция по установке:
1. **Прошивка:** Встроенная утилита EZ Flash в BIOS выдаст ошибку безопасности. Прошивать файл необходимо строго через утилиту **Flashrom** в Linux/Windows (команда: `sudo flashrom -p internal -w имя_файла.bin`) или с помощью аппаратного программатора **CH341A**.
2. **Обязательные настройки BIOS после прошивки:**
   * `Advanced` -> `PCI Subsystem Settings` -> `Above 4G Decoding` -> **Enabled**
   * `Boot` -> `Compatibility Support Module (CSM)` -> **Disabled**
   * `Advanced` -> `System Agent Configuration` -> `Graphics Configuration` -> `iGPU Multi-Monitor` -> **Enabled** *(Критически важно для правильного распределения адресов памяти на Haswell)*
3. **Активация ReBar в ОС:** Запустите утилиту `ReBarState` и установите значение **`32`** (Unlimited). После перезагрузки система получит полный доступ ко всей видеопамяти.

---

## 🇺🇸 Project Description (English)

### 💻 Test Bench Specifications:
* **CPU:** Intel Core i7-4790K (Haswell)
* **GPU:** NVIDIA GeForce RTX 4060 (8 GB)
* **OS:** Linux Mint 21.x / Windows 10 & 11

### 🛠 Modifications Implemented:
1. **NVMe Boot Support:** Integrated NVMe driver module. Enables booting the OS from high-speed M.2 NVMe SSDs via a PCIe adapter.
2. **Resizable BAR (ReBarUEFI):** Injected module for advanced GPU memory sharing.
3. **PCI Bus Fix:** Successfully patched PCI bus limits and disabled NVRAM whitelist using `UEFIPatch` (11 and 22 bytes replaced). The **1 GB limit is completely bypassed**. Both Windows and Linux successfully allocate and utilize the full **8 GB** of VRAM!

### 📦 Flashing & Configuration Guide:
1. **Flashing:** The stock ASUS EZ Flash utility will reject this file due to security verification. Flash this BIOS strictly using **Flashrom** (`sudo flashrom -p internal -w filename.bin`) or a hardware programmer like **CH341A**.
2. **Required BIOS Settings:**
   * `Advanced` -> `PCI Subsystem Settings` -> `Above 4G Decoding` -> **Enabled**
   * `Boot` -> `Compatibility Support Module (CSM)` -> **Disabled**
   * `Advanced` -> `System Agent Configuration` -> `Graphics Configuration` -> `iGPU Multi-Monitor` -> **Enabled** *(Critical for proper MMIO resource allocation on Haswell)*
3. **Activation:** Boot into your OS, open the `ReBarState` utility, and set the value to **`32`** (Unlimited). After a reboot, the system will have full access to the VRAM.

---
*Disclaimer: Use this modified BIOS at your own risk. Always make a backup of your original BIOS before flashing.*
