# Automatización con Ansible + Docker

> Automatización de configuración de 5 servidores Ubuntu usando Ansible y Docker

---

## ¿Qué hace este proyecto?

- Actualiza paquetes del sistema  
- Crea usuario `itla`  
- Crea carpeta `/app` con archivo `hola.txt`  
- Instala `cowsay` y `htop`

---

## Requisitos

- Docker Desktop
- WSL 2 (Ubuntu)
- Ansible

---

## Estructura

```
practica-ansible/
├── Dockerfile              # Imagen Ubuntu con SSH
├── docker-compose.yml      # 5 servidores
├── inventario.ini          # IPs y credenciales
├── ansible.cfg             # Configuración Ansible
└── playbook.yml            # Tareas automatizadas
```

---

## Ejecución Rápida

### 1. Levantar contenedores
```bash
docker compose up -d
```

![Contenedores creados](img/1.png)

### 2. Verificar conectividad
```bash
cd /mnt/c/practica-ansible
ansible servidores -i inventario.ini -m ping
```

![Ping a servidores](img/2.png)

### 3. Ejecutar playbook
```bash
ansible-playbook playbook.yml
```

![Ejecución del playbook](img/3.png)

---

## Verificación

```bash
docker exec -it servidor1 bash
id itla
cat /app/hola.txt
htop
```

![Verificación con htop](img/4.png)

---

## Comandos Útiles

```bash
# Docker
docker compose up -d                    # Levantar
docker compose down                     # Apagar
docker ps                               # Ver estado
docker exec -it servidor1 bash          # Entrar

# Ansible
ansible servidores -m ping              # Probar conexión
ansible-playbook playbook.yml           # Ejecutar
ansible-playbook playbook.yml -v        # Verbose
```

---

## Resultado

| Tarea | Estado |
|-------|--------|
| APT actualizado | Completado 5/5 |
| Usuario itla | Completado 5/5 |
| Carpeta /app | Completado 5/5 |
| Archivo hola.txt | Completado 5/5 |
| cowsay instalado | Completado 5/5 |
| htop instalado | Completado 5/5 |

---

**Práctica de Automatización - ITLA**