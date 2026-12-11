# devops-ci-app

Учебное Flask-приложение для практической работы №10.

CI проверяет Pylint и pytest, собирает образ и проверяет `/health` в контейнере.
GitHub Container Registry получает образ только после изменений в `main`.

Образ: `ghcr.io/na22ka/devops-ci-app`.
