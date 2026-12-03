# Настройка учебного сервера

## 10. Ansible

Управляющий узел запускает Ansible. Целевой узел — Ubuntu Server 24.04 в VMware Fusion.
С управляющего узла задайте адрес Host-only через `DEVOPS_VM_HOST`. SSH использует порт 22
и ключ `~/.ssh/devops_vm`. Переменная `DEVOPS_VM_KEY_PATH` переопределяет путь к ключу.

- `inventory/bootstrap.ini` используется для первого входа как `student`.
- `inventory/prod.ini` используется для последующих входов как `devops`.
- `base` устанавливает Docker Engine и зависимости, `ssh` настраивает SSH и UFW.
- `nginx` публикует HTTP на порту 80, `app` запускает контейнер из GHCR.
- `group_vars/all.yml` задаёт адрес образа и полный SHA версии. Контейнер доступен Nginx
  на `127.0.0.1:5000`. Снаружи проверка проходит через `http://<адрес-VM>/health`.

Команды с управляющего узла:

```sh
cd ansible
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini site.yml
ansible-playbook site.yml
ansible-playbook verify.yml
```
