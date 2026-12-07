# Отчёт по Midterm-проекту: Git, Ansible и Docker

**Студент:** Алтай Кундузбек  
**Репозиторий:** https://github.com/Altay-ctr/infra-project

---

## Блок 1. Инициализация, .gitignore и работа с изменениями

### Задание 1.1. Игнорирование файлов (.gitignore)
Содержимое файла `.gitignore`:
~~text
.env
*.log
*.retry
~~

Проверка статуса (`git status`):
~~text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
~~
Файлы `.env` и `app.log` успешно игнорируются Git и не попадают в репозиторий.

### Задание 1.2. Поэтапная фиксация файлов
Файлы проекта добавлены в репозиторий отдельными коммитами в формате Conventional Commits:
- `558ae2d` chore: add .gitignore
- `c2ccf3a` docs: add README and .env.example
- `97438bf` feat(docker): add initial Dockerfile and index.html
- `dbf6bbc` feat(ansible): add initial playbook and configs

### Задание 1.3. Просмотр изменений (git diff)
- `git diff` до `git add README.md` показывает добавленную строку `+Проект для отработки навыков Git, Ansible и Docker.`.
- `git diff` после `git add README.md` ничего не выводит, так как изменения перенесены из рабочей директории в область подготовленных изменений (staging area).
- `git diff --staged` отображает подготовленные к коммиту изменения в `README.md`.

---

## Блок 2. История и ветвление

### Задание 2.1. История коммитов
Результат проверки `git show HEAD~1`:
- **Хэш коммита:** `dbf6bbc` (`dbf6bbc9cac3d9767e20626bb8041e9cbe087ca9`)
- **Сообщение:** `feat(ansible): add initial playbook and configs`

### Задание 2.2. Ветка feature/healthcheck и слияние
Ветка `feature/healthcheck` влита в `main` по стратегии **Fast-forward** (`60a38a6 feat(docker): add healthcheck instruction`), так как в ветке `main` не было новых коммитов с момента ответвления. После слияния ветка удалена.

### Задание 2.3. Разрешение конфликта слияния (app_port)
При слиянии ветки `fix/app-port` (`e5745d3`, значение `9090`) в `main` (`bf3a959`, значение `8000`) возник конфликт в файле `ansible/group_vars/all.yml`:
~~yaml
<<<<<<< HEAD
app_port: 8000
=======
app_port: 9090
>>>>>>> fix/app-port
~~
Конфликт разрешён в пользу значения `app_port: 8000`, маркеры конфликта удалены, зафиксирован merge-коммит `85475d3`.

---

## Блок 3. Удалённый репозиторий и Pull Request

### Задание 3.1 и 3.2. git pull и Pull Request #1
- Изменения, внесённые через веб-интерфейс GitHub, успешно получены локально командой `git pull`.
- Создана ветка `feature/ansible-curl` с задачей установки `curl` в `ansible/playbook.yml` (`88df105`).
- Ветка влита в `main` через Pull Request #1 на GitHub (`f2659ca Merge pull request #1 from Altay-ctr/feature/ansible-curl`).
  <img width="965" height="367" alt="Снимок экрана 2026-12-07 204438" src="https://github.com/user-attachments/assets/20e8e296-86b7-44fa-976a-ab6a54c8f778" />


### Задание 3.3. Очистка веток
Проверка списка веток после удаления локальной и удалённой веток (`git branch -a`):
~~text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
~~
<img width="897" height="285" alt="Снимок экрана 2026-12-07 204730" src="https://github.com/user-attachments/assets/ed171680-9b47-4f0e-9f96-f97568190052" />


---

## Блок 4. Docker

### Сборка и проверка контейнера
В ветке `feature/docker-page` (`c32dcc1`) обновлена страница `docker/index.html`, добавлена инструкция `EXPOSE 80` в `docker/Dockerfile` и документация в `README.md`.

Собранный образ (`docker images infra-web`):
~~text
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
infra-web:1.0   ce22e03c7726        102MB         28.8MB   U
~~

Проверка запущенного контейнера через `curl http://localhost:8080`:
~~html
<!DOCTYPE html>
<html>
<head><meta charset="utf-8"><title>Infra Project</title></head>
<body><h1>Infra Project — Алтай</h1></body>
</html>
~~
Ветка влита в `main` через Pull Request #2 (`6b5f5c4`).

---

## Блок 5. Исправление ошибок (amend и revert)

### Задание 5.1. git commit --amend
Опечатка в сообщении коммита (`docs: add autor info`) исправлена без создания нового коммита (`a0e8d3e docs: add author info`).
<img width="942" height="231" alt="Снимок экрана 2026-12-07 205303" src="https://github.com/user-attachments/assets/05044be1-2014-43ba-941f-552bd415ec3f" />


### Задание 5.2. git revert
Ошибочный коммит `6aed719 feat(ansible): experimental change` безопасно отменён с сохранением истории коммитом `67232ea Revert "feat(ansible): experimental change"`.
<img width="952" height="302" alt="Снимок экрана 2026-12-07 205401" src="https://github.com/user-attachments/assets/4985a603-3b9c-427d-a649-6087787695ff" />


### Итоговый граф истории (git log --oneline --graph --all)
~~text
* 67232ea (HEAD -> main, origin/main, origin/HEAD) Revert "feat(ansible): experimental change"
* 6aed719 feat(ansible): experimental change
* a0e8d3e docs: add author info
*   6b5f5c4 Merge pull request #2 from Altay-ctr/feature/docker-page
|\
| * c32dcc1 feat(docker): add personal page, expose port and update docs
|/
*   f2659ca Merge pull request #1 from Altay-ctr/feature/ansible-curl
|\
| * 88df105 feat(ansible): add task to install curl
|/
*   85475d3 merge: resolve app_port conflict between main and fix/app-port
|\
| * e5745d3 fix(ansible): set app_port to 9090
* | bf3a959 fix(ansible): set app_port to 8000
|/
* 60a38a6 feat(docker): add healthcheck instruction
* c346bb3 docs: add project description to README
* dbf6bbc feat(ansible): add initial playbook and configs
* 97438bf feat(docker): add initial Dockerfile and index.html
* c2ccf3a docs: add README and .env.example
* 558ae2d chore: add .gitignore
~~
