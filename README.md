# Infra Project
Учебный инфраструктурный проект.
Проект для отработки навыков Git, Ansible и Docker.

## Запуск в Docker
```bash
docker build -t infra-web:1.0 docker/
docker run -d --name infra-web -p 8080:80 infra-web:1.0

Автор: Алтай Кундузбек
