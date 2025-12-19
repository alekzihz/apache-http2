# 🐳 Guía Docker DEV – Apache + PHP

Este documento recoge **todas las notas, decisiones y conceptos** tratados durante la preparación del entorno de desarrollo con Docker para **phpdocker.midominio.intra**.

---

## 1️⃣ ¿Qué significa `restart: unless-stopped`?

Es una **política de reinicio** de Docker que define **cuándo debe arrancar automáticamente un contenedor**.

### Opciones principales

| Política         | Comportamiento                                          |
| ---------------- | ------------------------------------------------------- |
| `no` (default)   | No se reinicia nunca                                    |
| `always`         | Se reinicia siempre (incluso si lo paras tú)            |
| `on-failure`     | Solo si el proceso falla                                |
| `unless-stopped` | Se reinicia siempre **excepto** si lo paras manualmente |

### `unless-stopped` en palabras claras

- Docker **reinicia el contenedor** si:

  - el proceso muere
  - el servidor se reinicia
  - Docker daemon se reinicia

- Docker **NO lo reinicia** si:

  - tú haces `docker stop`

👉 Es la opción **más usada en desarrollo y producción**.

### Ejemplo

```bash
docker stop apache-dev
```

Aunque reinicies el servidor:

```bash
reboot
```

➡️ El contenedor **no vuelve solo**.

Pero si Docker cae inesperadamente:
➡️ El contenedor **sí vuelve**.

---

## 2️⃣ Filosofía correcta en Docker

> Un contenedor no es una mascota, es ganado.

Esto implica:

- Puedes borrarlo sin miedo
- Todo lo importante vive en **volúmenes**
- Nada crítico se configura “en caliente”

---

## 3️⃣ Estructura del proyecto (DEV)

```text
project/
├── docker/
│   ├── php/
│   │   ├── Dockerfile
│   │   └── conf.d/
│   │       └── dev.ini
│   └── apache/
│       └── vhosts/
│           └── phpdocker.conf
├── docker-compose.yml
├── logs/
│   └── apache/
└── www/
    └── phpdocker/
        └── root/
```

---

## 4️⃣ Dockerfile (PHP 8.4 + Apache – DEV)

```dockerfile
FROM php:8.4-apache

RUN a2enmod rewrite headers ssl http2

RUN apt-get update && apt-get install -y \
    libicu-dev \
    libzip-dev \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    unzip zip \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
        mysqli \
        pdo \
        pdo_mysql \
        intl \
        zip \
        gd \
        opcache \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www
```

---

## 5️⃣ Configuración PHP de desarrollo (`dev.ini`)

```ini
; === Errors ===
display_errors = On
display_startup_errors = On
log_errors = On
error_reporting = E_ALL

; === Memory & execution ===
memory_limit = 1024M
max_execution_time = 120
max_input_time = 120

; === Uploads ===
upload_max_filesize = 256M
post_max_size = 256M
max_file_uploads = 50

; === Charset ===
default_charset = UTF-8
short_open_tag = On

; === Debug friendliness ===
html_errors = On
output_buffering = Off

; === Realpath ===
realpath_cache_size = 1024K
realpath_cache_ttl = 10

; === OPCache DEV ===
opcache.enable=1
opcache.enable_cli=1
opcache.validate_timestamps=1
opcache.revalidate_freq=0
opcache.memory_consumption=128
```

---

## 6️⃣ VirtualHost Apache (`phpdocker.midominio.intra`)

```apache
<VirtualHost *:80>
  ServerName phpdocker.midominio.intra
  ServerAlias www.phpdocker.midominio.intra

  DocumentRoot /var/www/phpdocker/root

  <Directory /var/www/phpdocker/root>
    AllowOverride All
    Require all granted
  </Directory>

  ErrorLog /var/log/apache2/phpdocker_error.log
  CustomLog /var/log/apache2/phpdocker_access.log combined
</VirtualHost>
```

---

## 7️⃣ docker-compose.yml (Compose V2, moderno)

```yaml
services:
  apache:
    build: ./docker/php
    container_name: apache-dev
    ports:
      - "80:80"
    volumes:
      - ./www:/var/www
      - ./docker/php/conf.d:/usr/local/etc/php/conf.d
      - ./docker/apache/vhosts:/etc/apache2/sites-enabled
      - ./logs/apache:/var/log/apache2
    environment:
      APACHE_RUN_USER: www-data
      APACHE_RUN_GROUP: www-data
    restart: unless-stopped
```

---

## 8️⃣ Sobre `version: "3.9"`

- **Ya no es necesario** con Docker Compose V2
- Está deprecado
- Se puede eliminar sin consecuencias

---

## 9️⃣ Dominio interno (`phpdocker.midominio.intra`)

### En el host

```text
127.0.0.1 phpdocker.midominio.intra
```

O IP real del servidor si es remoto.

---

## 🔴 Caso A – Añadir nuevas extensiones PHP (rebuild obligatorio)

Cuando se necesita **habilitar una nueva extensión o funcionalidad PHP** (por ejemplo `ldap`, `soap`, `redis`, `imagick`, etc.), **NO es posible hacerlo en caliente**.

### Principio clave

> Las extensiones PHP son binarios. Si no existen en la imagen, PHP no puede cargarlas.

Por tanto:

- ✅ Se modifica el **Dockerfile**
- ✅ Se reconstruye la **imagen Docker**
- ❌ No sirve cambiar solo un `.ini`

### Flujo correcto (Caso A)

1️⃣ Editar el `Dockerfile`

```dockerfile
RUN docker-php-ext-install ldap soap
```

2️⃣ Reconstruir la imagen

```bash
docker compose build
```

3️⃣ Levantar de nuevo los contenedores

```bash
docker compose up -d
```

4️⃣ Verificar

```bash
docker exec apache-dev php -m | grep ldap
```

---

## 🧱 Arquitectura decidida: dos Apaches separados

Se define explícitamente **una separación clara**:

### 🔹 Apache de PRODUCCIÓN (host)

- Atiende a empleados y usuarios reales
- Escucha en `:80` / `:443`
- NO se toca
- NO se detiene

### 🔹 Apache de PRUEBAS (Docker)

- Exclusivo para pruebas y validaciones
- Escucha en un **puerto alternativo** (ej. `:8085`)
- Totalmente aislado
- Se puede borrar y recrear sin riesgo

👉 Esto permite:

- Probar nuevas extensiones
- Validar cambios PHP
- Descartar errores
- Evitar impactos en producción

---

## 🧠 Regla de oro adoptada

> Nunca se prueba nada nuevo en el Apache de producción.
> Todo pasa antes por el Apache Docker.

---

## Estado final

✔ Entorno DEV separado
✔ Producción protegida
✔ Cambios controlados
✔ Rebuild solo cuando toca
✔ Decisión documentada

Siguiente pasos posibles:

- Imagen PROD vs DEV
- Xdebug solo en pruebas
- Checklist de extensiones PHP
- Pipeline de validación antes de PROD

✔ Entorno DEV limpio
✔ Replicable
✔ Profesional
✔ Alineado con producción

Siguiente pasos posibles:

- DEV vs PROD
- Xdebug
- HTTPS interno
- PHP-FPM + Nginx

---

## 🧾 Checklist de evaluación antes de instalar algo nuevo en PRODUCCIÓN

Este checklist sirve para **evaluar cualquier propuesta técnica nueva** (Docker, servicios, agentes, software, etc.) antes de instalarla en un servidor de producción.

La idea NO es bloquear, sino **entender el impacto real**.

---

### 1️⃣ ¿Qué es exactamente lo que se va a instalar?

- [ ] ¿Es un **servicio** (daemon) o solo una herramienta CLI?
- [ ] ¿Arranca automáticamente al instalarse?
- [ ] ¿Se queda residente en memoria?

📌 Ejemplo:

- Docker → servicio
- curl → herramienta

---

### 2️⃣ Impacto en el sistema

- [ ] ¿Instala dependencias adicionales?
- [ ] ¿Actualiza librerías del sistema (openssl, curl, glibc)?
- [ ] ¿Puede afectar a otros servicios ya instalados?

---

### 3️⃣ Impacto en puertos

- [ ] ¿Escucha en algún puerto por defecto?
- [ ] ¿Puede entrar en conflicto con puertos existentes?
- [ ] ¿Se pueden usar puertos alternativos?

---

### 4️⃣ Impacto en red / firewall

- [ ] ¿Añade reglas a iptables / nftables?
- [ ] ¿Usa NAT o bridges?
- [ ] ¿Interfiere con firewalld?
- [ ] ¿Afecta a VPNs, túneles o routing existente?

---

### 5️⃣ Impacto en seguridad

- [ ] ¿Introduce nuevos usuarios del sistema?
- [ ] ¿Corre como root o privilegios elevados?
- [ ] ¿Aumenta la superficie de ataque?
- [ ] ¿Tiene historial de CVEs frecuentes?

---

### 6️⃣ SELinux / AppArmor

- [ ] ¿Requiere contextos especiales?
- [ ] ¿Puede generar denegaciones silenciosas?
- [ ] ¿Necesita políticas adicionales?

---

### 7️⃣ Impacto en rendimiento

- [ ] ¿Consume CPU de forma constante?
- [ ] ¿Consume memoria?
- [ ] ¿Genera IO (logs, sockets, temporales)?

---

### 8️⃣ Impacto en disco

- [ ] ¿Dónde escribe datos?
- [ ] ¿Genera logs?
- [ ] ¿Puede crecer sin control?

---

### 9️⃣ Operación y mantenimiento

- [ ] ¿Quién lo mantiene?
- [ ] ¿Requiere actualizaciones frecuentes?
- [ ] ¿Se monitoriza?
- [ ] ¿Qué pasa si falla?

---

### 🔟 Plan de rollback

- [ ] ¿Se puede desinstalar fácilmente?
- [ ] ¿Cómo se revierte el cambio?
- [ ] ¿Hay snapshot o backup previo?

---

## 🧠 Nota importante (la parte que suele faltar)

Aunque la **parte técnica esté clara** (funciona, no requiere reboot, es estándar), muchas veces **NO se evalúa**:

- impacto en red
- impacto en firewall
- impacto en seguridad
- impacto operativo

Este checklist cubre precisamente **esa parte invisible**.

---

## 🎯 Conclusión

> No se trata de decir que no.
> Se trata de saber exactamente qué estamos aceptando.

Este checklist debe usarse **antes de cualquier instalación nueva en producción**.
