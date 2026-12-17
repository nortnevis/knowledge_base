[[Start Page|На главную]]
```table-of-contents
```

---
# CURL
Загрузка осуществляется с помощью ключа `-L` для следования редиректам и `-o` для сохранения с кастомным именем (`-O` для сохранения с оригинальным именем).
```bash
curl -LSf -O "https://example.com"
```
- `-L` (location): автоматически перенаправляет, если ссылка изменилась.
- `-s` (silent): отключает отображение процесса загрузки (индикатор прогресса).
- `-S` (show-error): заставляет `curl` выводить ошибку, если запрос завершился неудачно.
- `-f` (fail): завершает работу `curl` с кодом ошибки без вывода страницы, если сервер вернул ошибку 40x или 50x.
# Git
## Git directory scope configs
Create a file (for example `.gitconfig-repos`) and write configs:
```ini
[user]
	name = <Name>
	email = <Email>

[core]
	autocrlf = false
	eol = lf
```
Then you can include this config in **global configs** file (for example `~/.gitconfig-repos` instead of `<absolute_config_path>`):
```ini
[includeIf "gitdir/i:<dir_path>/"]
        path = <absolute_config_path>
```
You must add `/` after `<dir_path>`.
So, we have a folder, that we can apply configs to. And path to the configuration file. It can be stored anywhere.
### git global config final example
```ini
[user]
        name = <Name>
        email = <Email>
[alias]
        comr = !sh -c 'git fetch $1 merge-requests/$2/head:mr-$1-$2 && git checkout mr-$1-$2' -
        co = checkout
        br = branch
        ci = commit
        st = status
        hist = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --branches
[includeIf "gitdir/i:<dir_path>/"]
        path = <absolute_config_path>
```
## Local gitignore
`.git/info/exclude` - локальный аналог .gitignore, который не индексируется и не отслеживается.
Он позволяет игнорировать файлы только на своём компьютере
## Redo amend command
To undo an accidental `git commit --amend` while keeping your modified files safe, run **`git reset --soft HEAD@{1}`**
## List repos statuses
```bash
for d in ./*; do echo "$d:"; git -C $d st; echo "---"; done
```

---
lsof (List Open Files) — отображает информацию об открытых файлах, сетевых соединениях, сокетах и процессах, которые их используют.

```bash
lsof -p <PID>
```

Просмотр сетевых адаптеров Windows:
```run
ncpa.cpl
```

Быстро создать файл [StackOverflow](https://stackoverflow.com/questions/982659/quickly-create-large-file-on-a-windows-system):
```cmd
fsutil file createnew <filename> <length>
```

msvcmon parameters
```
msvcmon.exe /installed /nofirewallwarn /timeout 86400 /noauth /anyuser /nosecuritywarn
```

Проброс туннеля на примере отладки с `msvcmon`
```
ssh -nN -L localhost:4026:remotehost:4026 user@ssh-host
```
## GIT '~' и '^'
- Символ каретки (циркумфлекс) `^` используется для ссылки на родительский (предыдущий коммит) относительно указанного коммита или ветки.
- Символ тильды  `~` позволяет указать предшествующие коммиты, расположенные по прямой линии.
- Исключение коммита из списка при отображении истории: нужно поставить `^` перед именем ветки или хэшем, чтобы посмотреть коммиты в одной ветке, отсутствующей в другой: `git log main ^feature` покажет коммит в main, который будет отсутствовать в feature.

---
# TMUX
Создать сессию:
```bash
tmux new -s <task_name>
```
Отсоединиться от сессии:
```
'Ctrl + b', затем 'd'
```
Посмотреть список сессий:
```bash
tmux ls
```
Подключиться к сессии:
```bash
tmux attach -t <task_name>
```
Включить скроллинг мышью:
```bash
tmux set -g mouse on
```
Перевести управление в режим vi:
```bash
tmux set-window-option -g mode-keys vi
```
Далее войти в режим копирования (vi-режим):
```
'Сtrl + b', затем '['
```
Убираем задержку перед обработкой Escape (по умолчанию 500мс):
```bash
tmux set -sg escape-time 10
```
Проверяем и удаляем конфликтующие привязки к `Ctrl-[` (это синоним Escape):
```bash
tmux unbind-key -n C-[
```
## Сохранение настроек TMUX
Чтобы сохранить настройки, необходимо записать  их в `~/.tmux.conf`:
```ini
# Enable Vi mode for switching panes, copying text, etc.
set-window-option -g mode-keys vi

# Enable mouse support (clicking, resizing, scrolling)
set -g mouse on

# Remove waiting symbols after escape
set -sg escape-time 10

# Unbind Escape
unbind-key -n C-[
```
Они будут автоматически применяться  к новым сессиям. Чтобы применить их к существующей сессии:
```bash
tmux source-file ~/.tmux.conf
```
## Shared TMUX
1. **Создайте общую группу** (если её ещё нет) и добавьте туда обоих пользователей, чтобы они имели право читать и писать в один файл. Назовём группу `tmuxshare`:
```bash
sudo groupadd tmuxshare
sudo usermod -aG tmuxshare user1
sudo usermod -aG tmuxshare user2
```
2. **Пользователь 1** запускает сессию, указывая путь к общему сокету через флаг `-S`, и меняет права на этот сокет:    
```bash
# Создаем сессию в общем файле сокета
tmux -S /tmp/shared_socket new-session -s shared
```
3. После этого внутри tmux (или в соседнем окне) нужно дать группе доступ к этому файлу:
```bash
sudo chgrp tmuxshare /tmp/shared_socket
chmod 770 /tmp/shared_socket
```
4. **Пользователь 2** подключается со своего компьютера по SSH под своим именем (`user2`) и цепляется к этому же файлу сокета:
```bash
tmux -S /tmp/shared_socket attach-session -t shared
```

---
# GDB
## Красивый принт
Использовать команду `set print pretty on`. Это позволит выводит состав объектов в множестве строк.

---
# Performance
## Привязка процессов к ядрам `taskset`
Для того, чтобы привязать процесс (команду) к ядру, нужно выполнить команду с указанием номеров логических ядер (потоков) списком (начинается нумерация с 0):
```bash
taskset -c 2,7 qemu-system-arm ...
```
Или диапазоном:
```bash
taskset -c 0-3 qemu-system-arm ...
```
Просмотр потоков (CPU) и физических ядер (CORE):
```bash
lscpu -e=CPU,CORE
```
## Изменение частоты процессора
По умолчанию в Linux часто используется режим `powersave` или `ondemand`. Чтобы принудительно заставить процессор работать на максимальной базовой и буст-частоте (до перезагрузки), нужно использовать команду `cpupower`:
```bash
sudo cpupower frequency-set -g performance
```
Проверка текущего режима всех ядер:
```bash
watch -n 1 "grep \"^[c]pu MHz\" /proc/cpuinfo"
```
## Изменение приоритета процесса `nice`
Можно заставить планировщик ОС задавать приоритет. Наивысшее значение 20:
```bash
sudo nice -n -20 <command>
```
Изменить приоритет запущенного процесса:
```bash
sudo renice -n -20 -p <target_pid>
```
Можно совместить с `taskset`:
```bash
sudo taskset -c 0,2 nice -n -20 <command>
```
Приоритет реального времени FIFO:
```bash
sudo chrt -f 99 taskset -c 2,3 <command>
```
## Ограничения процессорного времени
Для программ существует ограничение на максимальное использование процессорного времени. Его можно временно снять:
Снять лимит в текущей сессии терминала:
```bash
ulimit -t unlimited
```
Проверить текущие лимиты:
```bash
ulimit -a
```
Ищите строку `cpu time (seconds)`. Если там стоит число, это и есть причина падения.

---
# System journal linux
Посмотреть используемое пространство:
```bash
journalctl --disk-usage
```
Задать лимит:
```bash
sudo journalctl --vacuum-size=500M
```

---
# PowerShell
## Git mv `*.cpp`
```powershell
git mv (Get-ChildItem *.cpp) ./src
```
## Formatting all files recursively
```
Get-ChildItem .\ProjectSourceFilesFolder -File -Recurse -Include "*.cpp","*.c","*.h","*.hpp" | Foreach {clang-format -i $_}
```

---
# Прочее
Путь до инструментов разработчика:
```
C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build
```

Путь до WDK (мб ещё и SDK)
```
C:\Program Files (x86)\Windows Kits\10\Include
```

Создать локальную ветку от удалённой и переключится на неё:
```git
git checkout -b branch1 origin/branch1
```

Использовать компилятор cl без создания проекта:
```cmd
cl /W4 /EHsc file1.cpp /link /out:program.exe
```

Конфиг для добавления профиля терминала в VS Code ${env:USERPROFILE}\AppData\Roaming\Code\User\setting.json
```json
"terminal.integrated.profiles.windows": {
	"Dev Command Prompt": {
		"path": [
			"${env:windir}\\Sysnative\\cmd.exe",
			"${env:windir}\\System32\\cmd.exe"
		],
		"args": [
			"/k",
			"C:\\Program Files\\Microsoft Visual Studio\\2022\\Community\\Common7\\Tools\\VsDevCmd.bat",
			"-arch=x64",
			"-host_arch=x64"
	],
		"icon": "terminal-cmd"
	},
}
```

Отобразить список переменных окружения в Powershell:
```powershell
gci env:* | Sort-Object name
```

Ещё один пример компиляции программы, только в batch-файле:
```bat
@echo off
del file.exe remove_entry.obj
cl /W4 /EHsc ../remove_entry.cpp /link /out:file.exe
echo:
echo:
.\file.exe
```

---
# Прокси для pacman и yay
###### Для HTTP прокси
```bash
http_proxy=http://127.0.0.1:10809 https_proxy=http://127.0.0.1:10809 yay -Syu
```
###### Для SOCKS5 прокси
```bash
all_proxy=socks5h://127.0.0.1:10808 yay -Syu
```
Буква `h` в `socks5h` важна: она заставляет резолвить DNS-имена через сам прокси, а не напрямую.
###### Нюанс с `sudo`
Важный нюанс для `yay` и `pacman`: при установке пакетов `yay` вызывает `sudo pacman`, а `sudo` по умолчанию сбрасывает переменные окружения пользователя. Чтобы `pacman` тоже качал пакеты через прокси, добавьте флаг `-E`:
```bash
sudo -E pacman -Syu
```
Чтобы `yay` передавал переменные окружения в `sudo` автоматически, пропишите в `/etc/sudoers` (через `sudo visudo`):
```bash
Defaults env_keep += "http_proxy https_proxy ftp_proxy all_proxy HTTP_PROXY HTTPS_PROXY FTP_PROXY ALL_PROXY"
```

---
# Debian apt utility
Для отображения общей информации о пакете можно использовать команду:
`apt-cache show <package_name>=<package_version>`

Если нужно отобразить только зависимости (например у метапакетов), то можно использовать:
`apt-cache depends <package_name>=<package_version>`

Список обратных зависимостей (то есть список пакетов, которые зависят от `package_name`):
`apt-cache rdepends --installed <package_name>`
`--installed` ограничивает вывод теми пакетами, которые в данный момент установлены.

# Пигментация консоли
(colorize, chromo)
Для того, чтобы добавить цвета в `less` для xml можно использовать `pygmentize`. Примеры команд:
```bash
cat file.xml | pygmentize -l xml -f terminal | less -R
```
# WinDbg
WinDbg Server Creation
```
dbgsrv -t tcp:port=5005,password=1234 
```

WinDbg Server Connecting
```
tcp:server=sys-dev-017.avsw.local,port=5005,password=1234
```
