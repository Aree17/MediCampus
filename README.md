# MediCampus — Sistema de Historias Clínicas

MediCampus es el proyecto existente de historias clínicas y bienestar universitario. Esta rama incorpora la práctica APE 09 de Computación en la Nube: contenedores Docker y ejecución local con PostgreSQL. La aplicación base y su autoría corresponden al proyecto de origen: <https://github.com/tandazodev/Historias-Clinicas>.

## APE 10 — Despliegue en AWS (EC2 y RDS)

### Video demostrativo del despliegue (2:20)

https://github.com/user-attachments/assets/13fa86af-eb81-40cb-9e86-194ee92e70d0

Si el reproductor no aparece, [descarga el video](https://github.com/Aree17/MediCampus/raw/main/Documentacion/ape10/MediCampus_demo_APE10.mp4).

El video es un montaje de capturas del despliegue realizado el 31 de diciembre de 2026: imágenes en Amazon ECR, instancia EC2, base de datos privada en Amazon RDS, contenedores en ejecución, conexión TLS 1.3 y creación y persistencia de un usuario de prueba. No tiene audio; las explicaciones aparecen como subtítulos. La aplicación no se mantiene publicada en Internet, por lo que el video sirve como evidencia de su funcionamiento.

## APE 09 — Ejecución local con Docker

### Arquitectura

```text
Navegador -> 127.0.0.1:8080 -> frontend (React/Vite compilado + Nginx)
                                      | web_net
                               backend (Django/Gunicorn:8000)
                                      | data_net (interna)
                               db (PostgreSQL 16:5432)
                                      | volumen pgdata
```

Solo el frontend publica un puerto al host. `medicampus_data` conserva media y `pgdata` conserva PostgreSQL. `data_net` es una red bridge interna, y la base no publica puertos a Windows. El correo usa la salida de consola; no se configura AWS ni servicios externos.

### Requisitos y preparación

Probado en Windows PowerShell con Git 2.45.1, Docker 29.6.2 y Docker Compose v5.3.1 en modo Linux. Node 20 Alpine y Nginx Alpine compilan y sirven el frontend dentro de su Dockerfile multi-stage; Python 3.12 slim ejecuta el backend.

```powershell
docker --version
docker compose version
docker info --format 'Servidor: {{.ServerVersion}} | SO: {{.OSType}}'
```

El último comando debe indicar `SO: linux`. Después de que la rama autorizada esté disponible en el remoto personal:

```powershell
git clone --branch ape09-docker --single-branch https://github.com/Aree17/MediCampus.git
Set-Location MediCampus
Copy-Item .env.example .env
```

Genera tres secretos locales de 32 bytes, guarda los valores solo en `.env` y no los compartas ni los agregues a Git:

```powershell
function New-LabSecret {
  $bytes = New-Object byte[] 32
  $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
  try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
  ([BitConverter]::ToString($bytes)).Replace('-', '').ToLowerInvariant()
}
$content = [System.IO.File]::ReadAllText((Resolve-Path '.env'))
foreach ($name in @('SECRET_KEY', 'POSTGRES_PASSWORD', 'DJANGO_SUPERUSER_PASSWORD')) {
  $content = [regex]::Replace($content, "(?m)^$name=.*$", "$name=$(New-LabSecret)", 1)
}
[System.IO.File]::WriteAllText((Join-Path (Get-Location) '.env'), $content, (New-Object System.Text.UTF8Encoding($false)))
```

Equivalente para preparar el archivo en Linux (el comando no imprime los secretos):

```bash
cp .env.example .env
python - <<'PY'
import re, secrets
from pathlib import Path
p = Path('.env')
s = p.read_text()
for name in ('SECRET_KEY', 'POSTGRES_PASSWORD', 'DJANGO_SUPERUSER_PASSWORD'):
    s = re.sub(rf'(?m)^{name}=.*$', f'{name}={secrets.token_hex(32)}', s, count=1)
p.write_text(s)
PY
```

`DEBUG=False`, `ALLOWED_HOSTS` y `DJANGO_SEED_DATA=false` ya tienen valores locales no sensibles. El `.env` contiene claves privadas, queda ignorado y nunca debe mostrarse en capturas. No uses datos clínicos reales. Para habilitar inicio de sesión local se define una clave aleatoria para el superusuario; el entrypoint no imprime ni cambia la clave de un usuario ya existente.

### Construir y ejecutar

Todos los comandos usan el identificador fijo `medicampus-ape09`. El entrypoint aplica las migraciones existentes, ejecuta `collectstatic` y luego Gunicorn; no se requiere ejecutar `makemigrations`.

```powershell
docker compose -p medicampus-ape09 config --quiet
docker compose -p medicampus-ape09 build
docker compose -p medicampus-ape09 up -d
docker compose -p medicampus-ape09 ps
```

Abre <http://localhost:8080/>. Comprueba el estado de Django, PostgreSQL y el proxy:

```powershell
docker compose -p medicampus-ape09 exec backend python manage.py check
docker compose -p medicampus-ape09 exec backend python manage.py shell -c "from django.db import connection; print(connection.vendor); c=connection.cursor(); c.execute('SELECT 1'); print(c.fetchone())"
curl.exe -f -s -o NUL -w "HTTP %{http_code}`n" http://localhost:8080/
curl.exe -f -s -o NUL -w "HTTP %{http_code}`n" http://localhost:8080/health/
```

Resultados esperados: `System check identified no issues`, `postgresql`, `(1,)` y HTTP 200 para ambas rutas.

### Comparación single-stage y multi-stage del backend

El frontend ya era multi-stage y se conserva: Node 20 Alpine genera `dist` y Nginx Alpine sirve únicamente esos archivos. Para comparar el backend se usa una sola base `python:3.12-slim`, el mismo contexto, el mismo código, la resolución fijada en `requirements.ape09.lock` (obtenida de `requirements.txt`), Gunicorn 23.0.0 y el mismo contrato de usuario, entrypoint, comando y puerto. El lock adicional es necesario porque `requirements.txt` deja dependencias AWS con rangos abiertos; así ambas imágenes y futuras reconstrucciones de APE 09 usan versiones idénticas. El baseline conserva las herramientas `gcc` y `dos2unix` de la imagen original; el optimizado instala dependencias desde wheels temporales montados desde `builder` y no incorpora esos archivos ni herramientas al runtime.

Prueba el baseline con los mismos servicios y volumen de laboratorio:

```powershell
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml config --quiet
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml build backend
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml up -d
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml ps
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml exec backend python manage.py check
docker compose -p medicampus-ape09 -f docker-compose.yml -f docker-compose.baseline.yml exec backend python manage.py shell -c "from django.db import connection; print(connection.vendor); c=connection.cursor(); c.execute('SELECT 1'); print(c.fetchone())"
```

Después construye y activa la imagen optimizada (el frontend y PostgreSQL siguen siendo los mismos):

```powershell
docker compose -p medicampus-ape09 build backend
docker compose -p medicampus-ape09 up -d --no-deps backend
docker compose -p medicampus-ape09 ps
docker compose -p medicampus-ape09 exec backend python manage.py check
docker compose -p medicampus-ape09 exec backend python manage.py shell -c "from django.db import connection; print(connection.vendor); c=connection.cursor(); c.execute('SELECT 1'); print(c.fetchone())"
```

Medición realizada con `docker image inspect --format '{{.Size}}'` para ambas imágenes locales, en la misma plataforma `linux/amd64`. MiB usa 1 048 576 bytes. Son tamaños de imagen reportados por Docker, no memoria ni tráfico de descarga.

| Imagen | ID abreviado | Bytes | MiB |
|---|---|---:|---:|
| `medicampus-ape09-backend:baseline` | `1c0ddcaf8c7f` | 166463743 | 158,75 |
| `medicampus-ape09-backend:optimized` | `7232f1b7badac` | 98630363 | 94,06 |
| Reducción | — | 67833380 | 64,69 (40,75 %) |

La comparación controlada usa la misma base Python (digest `sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76`) y ambas imágenes instalan el mismo lock. La reducción observada corresponde principalmente a retirar `gcc`, `dos2unix` y dependencias de compilación del runtime. Repite los comandos de medición si reconstruyes las imágenes.

### CMD, ENTRYPOINT, logs y comandos internos

`ENTRYPOINT ["/entrypoint.sh"]` conserva el arranque común: migraciones, estáticos y configuración idempotente del usuario local. El script termina con `exec "$@"`. `CMD` contiene por defecto Gunicorn con `HistoriasClinicas.wsgi:application` y `0.0.0.0:8000`; el comando se puede sustituir en una ejecución. `EXPOSE 8000` documenta el puerto interno y no lo publica al host.

```powershell
docker image inspect medicampus-ape09-backend:optimized --format '{{json .Config.Entrypoint}}'
docker image inspect medicampus-ape09-backend:optimized --format '{{json .Config.Cmd}}'
docker run --rm --entrypoint python medicampus-ape09-backend:optimized --version
docker compose -p medicampus-ape09 run --rm --no-deps backend python --version
docker compose -p medicampus-ape09 logs --tail=30 backend db
docker compose -p medicampus-ape09 exec backend python manage.py check
docker image ls medicampus-ape09-backend
```

El entrypoint corre antes de un `CMD` sustituido, por lo que necesita la base activa. Los logs pueden mostrar información operativa; revísalos antes de compartirlos.

### Persistencia

Prueba reproducible con un marcador ficticio en una tabla dedicada de laboratorio (no usa tablas clínicas):

```powershell
docker compose -p medicampus-ape09 exec -T db psql -U medicampus_lab -d medicampus_lab -v ON_ERROR_STOP=1 -c "CREATE TABLE IF NOT EXISTS ape09_persistencia (marcador text PRIMARY KEY); INSERT INTO ape09_persistencia (marcador) VALUES ('ape09-medicampus-persistencia-2026') ON CONFLICT DO NOTHING; SELECT marcador FROM ape09_persistencia WHERE marcador = 'ape09-medicampus-persistencia-2026';"
docker compose -p medicampus-ape09 down
docker compose -p medicampus-ape09 up -d
docker compose -p medicampus-ape09 exec -T db psql -U medicampus_lab -d medicampus_lab -v ON_ERROR_STOP=1 -c "SELECT marcador FROM ape09_persistencia WHERE marcador = 'ape09-medicampus-persistencia-2026';"
```

El mismo marcador se conserva porque `down` sin `-v` elimina contenedores y redes, pero no los volúmenes. Para detener sin borrar contenedores usa `docker compose -p medicampus-ape09 stop`; para reanudar, `docker compose -p medicampus-ape09 start`. **No uses `docker compose down -v`** en esta práctica.

### Solución de problemas observados

- Si el puerto local 8080 está ocupado, cambia solo el lado izquierdo de `127.0.0.1:8080:80` y actualiza las URLs de las pruebas.
- PostgreSQL tiene healthcheck y el backend espera que esté saludable. Si acaba de iniciar, consulta `docker compose -p medicampus-ape09 ps` y luego los logs de `db` y `backend`.
- El frontend usa `npm install --legacy-peer-deps`, igual que la configuración preexistente, y compila su propio `dist` en Node. La construcción mostró 28 avisos de vulnerabilidad de npm y una advertencia de chunk grande; no se actualizaron dependencias ni se alteró el lockfile dentro del alcance del APE.

### Contenedores frente a máquinas virtuales

Un contenedor comparte el kernel del host y empaqueta aplicación y dependencias; normalmente arranca con menos sobrecarga y permite distribuir imágenes con rapidez. Una VM incluye un sistema operativo invitado y ofrece un límite de aislamiento distinto, con más recursos y tareas de administración. Compose facilita reproducir servicios, redes y volúmenes localmente; una VM suele ser útil cuando se requiere otro kernel o un entorno completo independiente. Ambos requieren configuración de seguridad, actualizaciones, control de acceso y protección de datos. No se midió una VM en esta práctica.

### Referencias

- Docker multi-stage: <https://docs.docker.com/build/building/multi-stage/>
- Referencia Dockerfile (`CMD`, `ENTRYPOINT`, `COPY`): <https://docs.docker.com/reference/dockerfile/>
- Docker Compose: <https://docs.docker.com/compose/>
- Redes Compose: <https://docs.docker.com/compose/how-tos/networking/>
- `docker compose down` y volúmenes: <https://docs.docker.com/reference/cli/docker/compose/down/>
- Imagen oficial PostgreSQL: <https://hub.docker.com/_/postgres>
- Proyecto base: <https://github.com/tandazodev/Historias-Clinicas>
