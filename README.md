# Шаблон среды разработки на C/C++ (x86)

Dev Container для VS Code на базе Debian trixie: GCC 14, LLVM 19, CMake, Ninja, Meson, autotools,
отладчики, санитайзеры, анализаторы и проброс USB/COM-устройств хоста с поддержкой hotplug.

## Состав

| Файл | Назначение |
|---|---|
| `.devcontainer/Dockerfile` | Образ со всеми инструментами и пользователем `dev` |
| `.devcontainer/devcontainer.json` | Расширения VS Code, права для отладчиков, проброс устройств |
| `.vscode/settings.json` | Форматирование при сохранении, настройки clangd |
| `CMakeLists.txt`, `src/` | Заготовка проекта: C17/C++20, предупреждения, ccache, опция `ENABLE_SANITIZERS` |
| `CMakePresets.json` | Пресеты CMake: Ninja, сборка в `build/`, `compile_commands.json` |
| `cmake/toolchains/` | Toolchain-файлы: `gcc.cmake` (x86_64), `gcc-m32.cmake` (x86, `-m32`) |
| `.clangd` | Флаги clangd, отключение диагностики для сторонних библиотек |
| `.clang-format` | Стиль кода |
| `.clang-tidy` | Базовый набор проверок clang-tidy |
| `cspell.config.yaml`, `.cspell/` | Проверка орфографии (en, ru) и словарь проекта |
| `.gitignore` | Артефакты сборки C/C++, CMake, Ninja |

## Использование

1. Скопируйте файлы из таблицы в корень нового проекта.
2. В VS Code выполните **Dev Containers: Reopen in Container**.
3. Сконфигурируйте проект через CMake Tools. Сборка должна идти в `build/`:
   там clangd ищет `compile_commands.json`.
   Из терминала: `cmake --preset gcc-debug && cmake --build --preset gcc-debug`.
   Все пресеты используют общий `build/`, поэтому при смене toolchain нужна чистая
   реконфигурация (CMake Tools: **Delete Cache and Reconfigure**).

## Что настроить под проект

- **`CMakeLists.txt`** — имя проекта в `project()` (по умолчанию `app`), стандарты C/C++ и список
  исходников. Новые цели подключайте к `project_options`, чтобы получить общие флаги.

- **`.clangd`** — `PathMatch` с путём к сторонним библиотекам (по умолчанию `lib/`).
- **`devcontainer.json`** — если устройства хоста не нужны, удалите из `runArgs` блок проброса `/dev`.
- **`.cspell/project-words.txt`** — слова проекта; пополняется действием «Add to workspace dictionary».
- **Проекты на Make/autotools** не создают `compile_commands.json` сами. Без него clangd не знает
  флагов сборки; файл создаёт утилита [bear](https://github.com/rizsotto/Bear), установленная в контейнере.
  clangd ищет его только в `build/`, поэтому:
  `mkdir -p build && bear --output build/compile_commands.json -- make`.

## Требования к хосту

- Linux с Docker. UID пользователя `dev` подстраивается под UID хоста автоматически.
- Для доступа к USB-устройствам через libusb без root нужно udev-правило на хосте,
  например `/etc/udev/rules.d/99-usb-plugdev.rules`:

  ```
  SUBSYSTEM=="usb", MODE="0664", GROUP="plugdev"
  ```

  После этого: `sudo udevadm control --reload && sudo udevadm trigger`.
  COM-порты (`ttyUSB*`, `ttyACM*`) доступны через группу `dialout` без дополнительных правил.
