# Cove for macOS

**[Download for Mac · Скачать для Mac](https://github.com/saintshamanix/Cove/releases/download/v0.2.0/Cove-0.2.0-macOS-arm64.zip)**  ·  [Releases / Все версии](https://github.com/saintshamanix/Cove/releases)  ·  [Русский](#русский)

**Apple silicon · macOS 26+ · SwiftUI · Transmission 4.1.5**

## English

Cove is a native BitTorrent client for Mac. Open a torrent file or paste a magnet link, choose a folder and follow each transfer in one window. The interface is in Russian.

- Drop one or more `.torrent` files into the window, or press **⌘O** to select them. Use **⌘N** for a magnet link (BTIH).
- Filter by status or search by name. The toolbar queue menu acts only on matching transfers and shows how many will change.
- Check progress, transfer rates and remaining time. Use the row menu to verify data or remove a transfer without deleting its files.
- Press **⌘,** to set speed limits and the number of simultaneous downloads. Closing the main window stops the client. The queue is restored on launch.

### Install

Download **Cove-0.2.0-macOS-arm64.zip** from [Releases](https://github.com/saintshamanix/Cove/releases/latest), unzip it and move **Cove.app** to Applications. The engine is bundled. No separate installation is needed.

### Network and source code

BitTorrent connects directly to peers, who can see your network IP address. Uploading can start during download. The default seeding ratio limit is 1.0. Cove does not include a VPN.

This repository hosts documentation and releases. The SwiftUI application source is private. The separate Transmission daemon runs locally. [Third-party source code, build instructions and licenses](https://github.com/saintshamanix/Cove/releases/download/v0.2.0/Cove-ThirdParty-Sources.zip) are provided with the release. GitHub’s automatic “Source code” archives contain the repository contents only.

---

## Русский

Cove — нативный BitTorrent-клиент для Mac с русским интерфейсом. Выберите файл или вставьте magnet-ссылку, укажите папку и следите за загрузками в одном окне.

- Перетащите один или несколько файлов `.torrent` в окно или нажмите **⌘O**. Для magnet-ссылки с хешем BTIH нажмите **⌘N**.
- Выберите статус в боковой панели или найдите раздачу по имени. Команды меню очереди действуют только на отфильтрованные задачи. Число рядом с командой показывает, сколько задач она затронет.
- В строке загрузки видны прогресс, скорость и оставшееся время. Через меню строки можно проверить данные или убрать раздачу из списка с сохранением файлов.
- Нажмите **⌘,** для настройки скорости и числа одновременных загрузок. Закрытие главного окна завершает работу клиента. При следующем запуске очередь восстанавливается.

### Установка

Скачайте **Cove-0.2.0-macOS-arm64.zip** из [последнего релиза](https://github.com/saintshamanix/Cove/releases/latest), распакуйте архив и перенесите **Cove.app** в «Программы». Движок уже входит в комплект.

### Сеть и исходный код

При прямом подключении к пирам им виден ваш сетевой IP-адрес. Отдача может начаться во время загрузки. По умолчанию раздача останавливается при рейтинге 1,0. Встроенного VPN нет.

В репозитории опубликованы инструкции и релизы. Исходный код интерфейса Cove закрыт. Движок Transmission работает локально отдельным процессом. [Исходники сторонних компонентов, инструкции по сборке и лицензии](https://github.com/saintshamanix/Cove/releases/download/v0.2.0/Cove-ThirdParty-Sources.zip) приложены к релизу. Автоматические архивы GitHub «Source code» содержат только материалы репозитория.
