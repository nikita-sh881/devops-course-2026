# Учебный сервер lab12

## 10. Ansible

Управляющий узел devops-vm (192.168.56.101), управляемый lab12 (Ubuntu 24.04, 192.168.56.112). Сеть VirtualBox Host-only. В каталоге ansible находятся site.yml, verify.yml, inventory и group_vars/all.yml. Для bootstrap используется student с заранее настроенным ключом и sudo, затем devops по ключу из ~/.ssh/devops_vm. Сверить отпечаток хоста перед подключением.

Роль base устанавливает Docker CE и зависимости, ssh управляет ключом, sudo, sshd и UFW, nginx проксирует HTTP, app загружает образ и проверяет /health. Образ ghcr.io/nikita-sh881/devops-ci-app:ca7738047386de4841f311ee01a8d3033fb8633c. Привязка 127.0.0.1:5000 → 5000/tcp. Вход через Nginx на порту 80.

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml
ansible-playbook site.yml
ansible-playbook verify.yml
curl -fsS http://192.168.56.112/health
```

Повторный запуск применяет тег из group_vars. Для проверки без изменений запускается только verify.yml. В CD тег передаётся параметром -e app_tag="$GITHUB_SHA".
