
# git help -g

ПОИСК ПО СОДЕРЖАНИЮ
git log -S'<a term in the source>'

УДАЛЕННАЯ СИНХРОНИЗАЦИЯ И ПЕРЕЗАПИСЬ ЛОКАЛЬНЫХ ИЗМЕНЕНИЙ
git fetch origin && git reset --hard origin/master && git clean -f -d

СПИСОК ВСЕХ ФАЙЛОВ ДО КОММИТА
git ls-tree --name-only -r <commit-ish>

ОТМЕНА КОММИТА
git update-ref -d HEAD

СПИСОК ВСЕХ КОНФЛИКТУЮЩИХ ФАЙЛОВ
git diff --name-only --diff-filter=U

СПИСОК ВСЕХ ФАЙЛОВ, ИЗМЕНЕННЫХ КОММИТОМ
git diff-tree --no-commit-id --name-only -r <commit-ish> —

ИЗМЕНЕНИЯ С МОМЕНТА ПОСЛЕДНЕГО КОММИТА
git diff

ИЗМЕНЕНИЯ, ВЫПОЛНЕННЫЕ ДЛЯ КОММИТА.
git diff --cached

АЛЬТЕРНАТИВА
git diff --staged

ПОКАЗАТЬ ПОДГОТОВЛЕННЫЕ/НЕПОДГОТОВЛЕННЫЕ ФАЙЛЫ ДЛЯ КОММИТА
git diff HEAD

ВСЕ ВЕТКИ, КОТОРЫЕ УЖЕ СОЕДИНЕНЫ С ВЕТКОЙ MASTER
git branch --merged master

БЫСТРЫЙ ПЕРЕХОД К ПРЕДЫДУЩЕЙ ВЕТКЕ
git checkout

АЛЬТЕРНАТИВА
git checkout @{-1}

УДАЛИТЬ ВЕТКИ, КОТОРЫЕ УЖЕ ОБЪЕДИНЕНЫ С MASTER
git branch --merged master | grep -v '^\*' | xargs -n 1 git branch -d

АЛЬТЕРНАТИВА
git branch --merged master | grep -v '^\*\| master' | xargs -n 1 git branch -d 

ВСЕ ВЕТКИ И ВЫХОДЯЩИЕ ИЗ НИХ, А ТАКЖЕ ПОСЛЕДНИЕ КОММИТЫ НА ВЕТКЕ
git branch -vv

ОТСЛЕЖИВАНИЕ ВЕТКИ
git branch -u origin/mybranch

УДАЛЕНИЕ ЛОКАЛЬНОЙ ВЕТКИ
git branch -d <local_branchname>

УДАЛЕНИЕ ВЕТКИ
git push origin --delete <remote_branchname>

АЛЬТЕРНАТИВА
git push origin :<remote_branchname>

УДАЛЕНИЕ ЛОКАЛЬНОЙ МЕТКИ
git tag -d <tag-name>

УДАЛЕНИЕ МЕТКИ
git push origin :refs/tags/<tag-name>

ОТМЕНЕНА ЛОКАЛЬНЫХ ИЗМЕНЕНИЙ
git checkout -- <file_name>

ОТМЕНА КОММИТА, СОЗДАНИЕ НОВОГО КОММИТА
git revert <commit-ish>

ОТМЕНА КОММИТА, ПРЕДПОЧИТЕЛЬНО ДЛЯ ПРИВАТНЫХ ВЕТОК
git reset <commit-ish>

ПОВТОР ПРЕДЫДУЩЕГО СООБЩЕНИЕ КОММИТА
git commit -v --amend

ПРОСМОТР ИСТОРИИ КОММИТОВ ДЛЯ ТЕКУЩЕЙ ВЕТКИ
git cherry -v master

ИЗМЕНИТЬ АВТОРА
git commit --amend --author='Author Name <email@address.com>'

СБРОС АВТОРА, ПОСЛЕ ТОГО КАК АВТОР БЫЛ ИЗМЕНЕН В ГЛОБАЛЬНОЙ КОНФИГУРАЦИИ
git commit --amend --reset-author --no-edit

ИЗМЕНЕНИЕ УДАЛЕННОГО URL
git remote set-url origin <URL>

ПОЛУЧЕНИЕ СПИСКА ВСЕХ УДАЛЕННЫХ ССЫЛОК
git remote

АЛЬТЕРНАТИВА
git remote show

ПОЛУЧЕНИЕ СПИСКА ВСЕХ ЛОКАЛЬНЫХ И УДАЛЕННЫХ ВЕТОК
git branch -a

ПОЛУЧЕНИЕ СПИСКА ТОЛЬКО УДАЛЕННЫХ ВЕТОК
git branch -r

ПОЛУЧЕНИЕ СПИСКА ИЗМЕНЕНИЙ ФАЙЛА, А НЕ ВЕСЬ ФАЙЛ
git add -p

ЧТО ИЗМЕНИЛОСЬ ЗА ДВЕ НЕДЕЛИ
git log --no-merges --raw --since='2 weeks ago'

АЛЬТЕРНАТИВА
git whatchanged --since='2 weeks ago'

ПРОСМОТРЕТЬ ВСЕ КОММИТЫ, СДЕЛАННЫЕ С МОМЕНТА СОЗДАНИЯ ВЕТКИ МАСТЕРА
git log --no-merges --stat --reverse master.. 

ПОКАЗАТЬ ВЕТКИ, СОДЕРЖАЩИЕ COMMIT-HASH
git branch -a --contains <commit-ish>

АЛЬТЕРНАТИВА
git branch --contains <commit-ish>

СОЗДАНИЕ АЛИАСОВ
git config --global alias.<handle> <command>
git config --global alias.st status

СОХРАНЕНИЕ ТЕКУЩЕГО СОСТОЯНИЯ ОТСЛЕЖИВАЕМЫХ ФАЙЛОВ БЕЗ КОММИТОВ
git stash

git stash save

git stash -k

СОХРАНЕНИЕ ТЕКУЩЕГО СОСТОЯНИЯ ИЗМЕНЕНИЙ В ОТСЛЕЖИВАЕМЫХ ФАЙЛАХ
git stash --keep-index

git stash save --keep-index

git stash -u

СОХРАНЕНИЕ ТЕКУЩЕГО СОСТОЯНИЯ, ВКЛЮЧАЯ НЕИСПОЛЬЗУЕМЫЕ ФАЙЛЫ
git stash save -u

git stash save --include-untracked

СОХРАНЕНИЕ ТЕКУЩЕГО СОСТОЯНИЯ С СООБЩЕНИЕМ
git stash save <message>

git stash -a

СОХРАНЕНИЕ ТЕКУЩЕГО СОСТОЯНИЯ ВСЕХ ФАЙЛОВ (ИГНОРИРУЮТСЯ, НЕ ОТСЛЕЖИВАЮТСЯ И ОТСЛЕЖИВАЮТСЯ)
git stash --all

git stash save --all

ПОКАЗАТЬ СПИСОК ВСЕХ ДАННЫХ, СОХРАНЕННЫХ В ТАЙНИКЕ
git stash list

СПРЯТАТЬ БЕЗ УДАЛЕНИЯ ИЗ СПИСКА
git stash apply <stash@{n}>

ВЗЯТЬ ФАЙЛ ИЗ ТАЙНИКА
git checkout <stash@{n}> -- <file_path>

git checkout stash@{0} -- <file_path>

ПОКАЗАТЬ ВСЕ ОТСЛЕЖИВАЕМЫЕ ФАЙЛЫ
git ls-files -t

ПОКАЗАТЬ ВСЕ НЕОТСЛЕЖИВАЕМЫЕ ФАЙЛЫ
git ls-files --others

ПОКАЗАТЬ ВСЕ ПРОИГНОРИРОВАННЫЕ ФАЙЛЫ
git ls-files --others -i --exclude-standard

СОЗДАНИЕ НОВОГО РАБОЧЕГО ДЕРЕВА ИЗ РЕПОЗИТОРИЯ (GIT 2.5)
git worktree add -b <branch-name> <path> <start-point>

ОТСЛЕЖИВАНИЕ ФАЙЛОВ БЕЗ УДАЛЕНИЯ
git rm --cached <file_path>

АЛЬТЕРНАТИВА
git rm --cached -r <directory_path>

ПЕРЕД УДАЛЕНИЕМ НЕНУЖНЫХ ФАЙЛОВ / КАТАЛОГОВ, ПОЛУЧИТЬ СПИСОК ЭТИХ ФАЙЛОВ / КАТАЛОГОВ
git clean -n

УДАЛЕНИЕ НЕОТСЛЕЖИВАЕМЫХ ФАЙЛОВ
git clean -f

УДАЛЕНИЕ НЕОТСЛЕЖИВАЕМОГО КАТАЛОГА
git clean -f -d

ОБНОВЛЕНИЕ ВСЕХ ПОДМОДУЛЕЙ
git submodule foreach git pull

АЛЬТЕРНАТИВА
git submodule update --init --recursive

git submodule update --remote

ПОКАЗАТЬ ВСЕ КОММИТЫ В ТЕКУЩЕЙ ВЕТКЕ
git cherry -v master

АЛЬТЕРНАТИВА
git cherry -v master <branch-to-be-merged>

ПЕРЕИМЕНОВАНИЕ ВЕТКИ
git branch -m <new-branch-name>

АЛЬТЕРНАТИВА
git branch -m [<old-branch-name>] <new-branch-name>

АРХИВАЦИЯ ВЕТКИ MASTER
git archive master --format=zip --output=master.zip

ИЗМЕНИТЬ ПРЕДЫДУЩИЙ КОММИТ БЕЗ СООБЩЕНИЯ ОБ РЕДАКТИРОВАНИИ
git add --all && git commit --amend --no-edit

УДАЛЕНИЕ ССЫЛОК, ССЫЛАЮЩИХСЯ НА УДАЛЕННЫЕ ВЕТКИ
git fetch -p

АЛЬТЕРНАТИВА
git remote prune origin

ВИЗУАЛИЗАЦИЯ ДЕРЕВА ВЕРСИЙ
git log --pretty=oneline --graph --decorate --all

АЛЬТЕРНАТИВА
gitk --all

 

ДОБАВЛЕНИЕ ПРОЕКТА К РЕПОЗИТОРИЮ С ИСПОЛЬЗОВАНИЕМ ПОДДЕРЕВА
git subtree add --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master

ПОЛУЧЕНИЕ ПОСЛЕДНИХ ИЗМЕНЕНИЙ В РЕПОЗИТОРИИ ПРОЕКТА С ИСПОЛЬЗОВАНИЕМ ПОДДЕРЕВА
git subtree pull --prefix=<directory_name>/<project_name> --squash git@github.com:<username>/<project_name>.git master

ЭКСПОРТ ИСТОРИИ ВЕТКИ В ФАЙЛ
git bundle create <file> <branch-name>

ИМПОРТ ИЗ ПАКЕТА
git clone repo.bundle <repo-dir> -b <branch-name>

ПОЛУЧЕНИЕ ИМЕНИ ТЕКУЩЕЙ ВЕТКИ
git rev-parse --abbrev-ref HEAD

ИГНОРИРОВАТЬ ОДИН ФАЙЛ ПРИ КОММИТЕ
git update-index --assume-unchanged Changelog; git commit -a; git update-index --no-assume-unchanged Changelog

ЗАПРОС ПО ИДЕНТИФИКАТОРУ В ЛОКАЛЬНУЮ ВЕТКУ
git fetch origin pull/<id>/head:<branch-name>

АЛЬТЕРНАТИВА
git pull origin pull/<id>/head:<branch-name>

ПОКАЗАТЬ САМУЮ ИСПОЛЬЗУЕМУЮ МЕТКУ В ТЕКУЩЕЙ ВЕТКЕ
git describe --tags --abbrev=0

НЕ УЧИТЫВАТЬ ИЗМЕНЕНИЯ ОТСЛЕЖИВАЕМОГО ФАЙЛА
git update-index --assume-unchanged <file_name>

ОТМЕНА БЕЗ ИЗМЕНЕНИЙ
git update-index --no-assume-unchanged <file_name>

УДАЛЕНИЕ ФАЙЛОВ ИЗ .GITIGNORE
git clean -X -f

ВОССТАНОВЛЕНИЕ УДАЛЕННОГО ФАЙЛА
git checkout <deleting_commit>^ -- <file_path>

ВОССТАНОВЛЕНИЕ ФАЙЛОВ К ОПРЕДЕЛЕННОМУ КОММИТУ
git checkout <commit-ish> -- <file_path>

СПИСОК ВСЕХ АЛИАСОВ И КОНФИГОВ
git config --list

АВТОМАТИЧЕСКОЕ ИСПРАВЛЕНИЕ ОПЕЧАТОК
git config --global help.autocorrect 1

ПРОВЕРИТЬ, ЯВЛЯЕТСЯ ЛИ ИЗМЕНЕНИЕ ЧАСТЬЮ РЕЛИЗА
git name-rev --name-only <SHA-1>

ПОМЕТИТЬ КОММИТ, КАК ИСПРАВЛЕНИЕ ПРЕДЫДУЩЕГО КОММИТА
git commit --fixup <SHA-1>

ПРОПУСТИТЬ ОБЛАСТЬ ВО ВРЕМЯ КОММИТА
git commit --only <file_path>

СПИСОК ИГНОРИРУЕМЫХ ФАЙЛОВ
git check-ignore *

СТАТУС ИГНОРИРУЕМЫХ ФАЙЛОВ
git status --ignored

СПИСОК N ПОСЛЕДНИХ КОММИТОВ
git log -<n>

АЛЬТЕРНАТИВА
git log -n <n>

ОТКРЫТЬ ВСЕ КОНФЛИКТУЮЩИЕ ФАЙЛЫ В РЕДАКТОРЕ
git diff --name-only | uniq | xargs $EDITOR

ПРОСМОТР GPG ПОДПИСИ В ЖУРНАЛЕ КОММИТОВ
git log --show-signature

УДАЛЕНИЕ ЗАПИСИ В ГЛОБАЛЬНОЙ КОНФИГУРАЦИИ
git config --global --unset <entry-name>

СОЗДАНИЕ НОВОЙ ВЕТКИ БЕЗ ИСТОРИИ
git checkout --orphan <branch_name>

ИЗВЛЕЧЬ ФАЙЛ ИЗ ДРУГОЙ ВЕТКИ
git show <branch_name>:<file_name>

СПИСОК ВСЕХ ВЕТОК — WIP
git checkout master && git branch --no-merged

БИНАРНЫЙ ПОИСК ОШИБОК
git bisect start
git bisect bad
git bisect good v2.6.13-rc2
git bisect bad
git bisect good
git bisect reset

СОЗДАНИЕ СПИСКА КОММИТОВ И ИЗМЕНЕНИЙ В КОНКРЕТНОМ ФАЙЛЕ
git log --follow -p -- <file_path>

КЛОНИРОВАТЬ ВЕТКУ
git clone -b <branch-name> --single-branch https://github.com/user/repo.git

СОЗДАНИЕ И РЕДАКТИРОВАНИЕ НОВОЙ ВЕТКИ
git checkout -b <branch-name>

АЛЬТЕРНАТИВА
git branch <branch-name> && git checkout <branch-name>

КЛОНИРОВАТЬ РЕПОЗИТОРИЙ
git clone https://github.com/user/repo.git --depth 1

ПОИСК КОММИТОВ ПО ВСЕМ ВЕТКАМ
git log --all --grep='<given-text>'

ПОЛУЧЕНИЕ ПЕРВОГО КОММИТА В ВЕТКЕ
git log master..<branch-name> --oneline | tail -1

ПОКАЗАТЬ КОММИТЫ ПО АВТОРАМ И НАЗВАНИЮ
git shortlog

КОЛИЧЕСТВО КОММИТОВ В ВЕТКЕ
git rev-list --count <branch-name>

ИЗМЕНИТЬ GIT КОНФИГУРАЦИЮ
git config [--global] --edit

УЗНАТЬ НАЗВАНИЕ РЕПОЗИТОРИЯ
git rev-parse --show-toplevel

ПОКАЗАТЬ ЛОГИ МЕЖДУ ДИАПАЗОНОМ ДАТ
git log --since='FEB 1 2017' --until='FEB 14 2017'

ИСКЛЮЧИТЬ АВТОРА ИЗ ЛОГОВ
git log --perl-regexp --author='^((?!excluded-author-regex).*)

СОЗДАНИЕ СВОДКИ ОЖИДАЮЩИХ ИЗМЕНЕНИЙ
git request-pull v1.0 https://git.ko.xz/project master:for-linus

ПЕРЕНОС ЛОКАЛЬНОЙ ВЕТКИ В УДАЛЕННЫЙ РЕПОЗИТОРИЙ
git push -u origin <branch_name>

ЧТОБЫ ВЕРНУТЬ СОСТОЯНИЕ ОДНОГО ФАЙЛА ДО ОПРЕДЕЛЕННОГО КОММИТА
git checkout 3f25701874aa5a2c16cc6275fa30baa5b6e477a6 <имя_файла>