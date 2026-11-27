---
title: "Manual práctico CTF — Campo de Marte"
subtitle: "Categoría principiante | Arch Linux"
date: "27 de noviembre de 2026"
lang: es-CL
geometry: margin=2cm
fontsize: 10pt
---

# Introducción

Esta guía es una referencia de consulta rápida para la competencia Campo de Marte en la UTFSM, Valparaíso. Está organizada por categorías y prioriza herramientas que permiten avanzar en retos de nivel principiante. Cada herramienta incluye su propósito, casos de uso, instrucciones y un ejemplo.

**Prioridad:** P1 = imprescindible; P2 = recomendable; P3 = opcional o especializada. No es necesario instalar ni dominar todo antes de empezar.

**Alcance:** utiliza estas técnicas únicamente en laboratorios propios o en los objetivos expresamente autorizados por la organización. No escanees la red completa del evento, la plataforma de puntuación ni los equipos de otros participantes. Respeta las reglas de automatización e IA del evento. Los ejercicios de red de esta guía utilizan `127.0.0.1` (tu propio equipo) y datos ficticios.

## 1. Instalación y preparación en Arch Linux

### 1.1 Script de instalación

Comprueba primero el espacio libre con `df -h /`. Si ya tienes las herramientas, evita actualizar todo justo antes de competir. El siguiente script comprueba qué paquetes existen en tus repositorios y solicita confirmación antes de instalar; los opcionales se activan cambiando la variable `OPCIONALES` a `1`.

Arch Linux no admite actualizaciones parciales. El script usa `pacman -S --needed` con la base local existente, sin refrescarla de forma aislada. Si los paquetes no se pueden descargar porque la base está desactualizada, corresponde realizar una actualización completa (`sudo pacman -Syu`) cuando tengas tiempo y respaldo. No uses `pacman -Sy paquete` para solucionar el problema.

Copia el bloque completo en tu terminal Bash:

```bash
bash <<'BASH'
set -e
OPCIONALES=0

base=(iproute2 iputils networkmanager nmap openbsd-netcat
      curl wget openssh openvpn bind python python-pip
      nodejs npm git jq file binutils coreutils findutils
      grep xxd unzip 7zip openssl sqlite)
forense=(perl-image-exiftool binwalk wireshark-qt
         tcpdump john hashcat)
extra=(ghidra gdb gcc radare2 python-pwntools
       ffuf gobuster steghide sqlmap go)

# Hydra se incluye en la instalación principal.
paquetes=("${base[@]}" "${forense[@]}" hydra)
if [[ "$OPCIONALES" == 1 ]]; then
    paquetes+=("${extra[@]}")
fi

instalar=()
for p in "${paquetes[@]}"; do
    if pacman -Q "$p" >/dev/null 2>&1; then
        printf '[YA INSTALADO] %s\n' "$p"
    elif pacman -Si "$p" >/dev/null 2>&1; then
        instalar+=("$p")
    else
        printf '[NO DISPONIBLE] %s\n' "$p"
    fi
done

if (( ${#instalar[@]} )); then
    sudo pacman -S --needed "${instalar[@]}"
fi
mkdir -p "$HOME/ctf"/{web,cripto,forense,reversing,pwn,misc,ia,hardware,wordlists,lab}
echo "Preparación terminada. Revisa los paquetes omitidos."
BASH
```

No se instala automáticamente todo BlackArch, ni se habilitan servicios de red, ni se modifican las interfaces. Si ya utilizas otro gestor de red, no habilites NetworkManager encima de él. El script no sustituye la verificación de dependencias ni garantiza que todos los paquetes estén disponibles en tu espejo.

### 1.2 Software adicional y alternativas

| Herramienta | Instalación / preparación |
|---|---|
| Burp Suite Community | Descarga el instalador Linux de PortSwigger. Abre el instalador con `bash ruta/al/instalador.sh`. |
| CyberChef | Descarga el ZIP de la versión estable desde GitHub, extrae y abre el HTML en el navegador. |
| FFUF | Si no está en tus repositorios, usa Go: `go install github.com/ffuf/ffuf/v2@latest`. |
| Gobuster | Alternativa a FFUF; con Go: `go install github.com/OJ/gobuster/v3@latest`. |
| Steghide / SQLmap | Si no aparecen en el repositorio, consulta AUR o sus fuentes oficiales. Son opcionales. |
| RockYou | Usa tu copia local si ya la tienes; no necesitas descargarla de nuevo. |
| Navegador | Firefox o Chromium; las herramientas de desarrollo ya vienen incorporadas. |
| Pandoc | Opcional para convertir esta guía a PDF más adelante. |

Si instalaste herramientas mediante Go, incorpora el directorio de ejecutables a la sesión:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

No instales paquetes Python con `sudo pip`. Si necesitas dependencias adicionales, usa un entorno virtual:

```bash
python -m venv "$HOME/ctf/.venv"
source "$HOME/ctf/.venv/bin/activate"
python -m pip install requests
```

Descargas oficiales (realízalas antes de quedar sin Internet):

- Burp: <https://portswigger.net/burp/communitydownload>
- CyberChef: <https://github.com/gchq/CyberChef/releases>
- FFUF: <https://github.com/ffuf/ffuf>
- Gobuster: <https://github.com/OJ/gobuster>
- Steghide: <https://steghide.sourceforge.net/>
- SQLmap: <https://github.com/sqlmapproject/sqlmap>

### 1.3 Verificar herramientas y preparar diccionarios

```bash
for t in ip ping nmcli nmap nc curl wget ssh openvpn dig \
  python npm git jq file strings xxd unzip 7z openssl \
  sqlite3 exiftool binwalk wireshark tshark tcpdump \
  john hashcat hydra ffuf gobuster ghidra gdb r2 steghide; do
  if command -v "$t" >/dev/null 2>&1; then
    echo "[OK] $t"
  else
    echo "[FALTA / OPCIONAL] $t"
  fi
done
```

Busca tu diccionario existente:

```bash
find "$HOME/Downloads" "$HOME/Descargas" /usr/share/wordlists \
  -iname 'rockyou*' 2>/dev/null
```

Si tienes `rockyou.txt.gz`, descomprímelo sin modificar el original:

```bash
gzip -dc /ruta/real/rockyou.txt.gz > "$HOME/ctf/wordlists/rockyou.txt"
wc -l "$HOME/ctf/wordlists/rockyou.txt"
```

Si ya tienes el TXT, basta copiarlo a esa carpeta. Para los ejercicios del manual crearemos diccionarios pequeños; no hace falta RockYou para practicar.

### 1.4 Laboratorio común para los ejemplos

En una terminal crea un pequeño sitio web propio. Déjala abierta mientras usas Nmap, curl, Netcat, Burp, FFUF o Gobuster:

```bash
mkdir -p "$HOME/ctf/lab/web/docs"
cd "$HOME/ctf/lab/web"
printf '<h1>Laboratorio CTF</h1>\n' > index.html
printf 'flag{ejemplo_local}\n' > docs/pista.txt
printf '{"usuario":"demo","rol":"lector"}\n' > datos.json
python -m http.server 8000 --bind 127.0.0.1
```

En una segunda terminal ejecuta `curl http://127.0.0.1:8000/`. Debe aparecer el HTML creado. Todos los servicios de práctica deben quedarse en loopback; no los expongas a la red de la competencia. Pulsa Ctrl+C en la terminal del servidor al terminar.

# 2. Redes y conexión a los desafíos

## 2.1 ip, nmcli, ping y ss — P1

**Caso de uso:** acabas de enchufar Ethernet, no sabes qué IP recibiste, no puedes llegar al servidor o quieres comprobar qué escucha en tu notebook.

1. Conecta Ethernet o el adaptador USB-RJ45.
2. Identifica la interfaz y comprueba su estado.
3. Comprueba la dirección y la ruta al objetivo asignado.
4. Si no hay dirección o puerta de enlace cuando debería haberla, consulta al staff. No inventes una IP estática.

```bash
ip -br link
ip -br addr
nmcli device status
ip route
ping -c 3 127.0.0.1
ip route get 127.0.0.1
ss -lnt
```

`ip -br addr` muestra direcciones por interfaz; `ip route` muestra las rutas; `ss -lnt` muestra los puertos TCP locales en escucha. Si tienes NetworkManager activo y el staff indica DHCP, puedes conectar la interfaz con `nmcli device connect NOMBRE_INTERFAZ` sustituyendo el nombre real.

**Ejemplo de lectura:** `enp3s0 UP 192.168.10.25/24` significa que esa interfaz tiene una dirección IPv4. Un `ping` fallido no demuestra por sí solo que el destino esté apagado: ICMP puede estar bloqueado.

## 2.2 OpenVPN — P2 (solo si lo solicita el evento)

**Caso de uso:** te entregan un perfil `.ovpn` para acceder a una red privada del CTF, como ocurre en HTB.

```bash
openvpn --version
sudo openvpn --config /ruta/al/perfil-del-evento.ovpn
```

Deja esa terminal abierta. En otra, verifica:

```bash
ip -br addr
ip route
```

**Resultado:** suele aparecer `tun0` u otra interfaz de túnel. Ctrl+C desconecta la VPN. No necesitas OpenVPN para conectarte a un objetivo de una LAN si ya existe una ruta válida. Confirma con el staff si utilizarás Ethernet directo, VPN o configuración adicional; no uses el perfil de HTB en otra competencia.

## 2.3 Nmap — P1

**Caso de uso:** el reto entrega una IP autorizada y no indica qué servicio está ejecutándose. Nmap identifica puertos y, con `-sV`, intenta reconocer el protocolo o la versión.

Con el laboratorio web de la sección 1.4 encendido:

```bash
nmap -p 8000 127.0.0.1
nmap -sV -p 8000 127.0.0.1
```

| Opción | Significado |
|---|---|
| `-p 8000` | Examina el puerto indicado. |
| `-sV` | Intenta identificar el servicio. |
| `-Pn` | Omite el descubrimiento inicial del host. |
| `-oN reporte.txt` | Guarda la salida en texto. |

**Resultado esperado:** `8000/tcp open http` o una identificación HTTP equivalente. Si ya te entregaron IP y puerto, empieza directamente con el cliente adecuado; no hace falta escanear toda una máquina. Un puerto `filtered` no equivale a `closed`.

## 2.4 Netcat (nc) — P1

**Caso de uso:** un reto proporciona un host y puerto para conversar con un servicio de Pwn, criptografía o misceláneos.

```bash
nc -vz 127.0.0.1 8000
printf 'GET / HTTP/1.0\r\n\r\n' | nc -w 3 127.0.0.1 8000
```

`-v` muestra detalles, `-z` prueba conectividad sin enviar contenido de aplicación y `-w 3` fija un tiempo de espera. El segundo comando construye una petición HTTP mínima.

**Ejemplo interactivo local:** en una terminal, `nc -l 127.0.0.1 9000`; en otra, `nc 127.0.0.1 9000`. Escribe texto y pulsa Enter: aparecerá en la otra terminal. Ctrl+C termina la sesión. Si Netcat no muestra nada, puede estar esperando que envíes una línea.

## 2.5 SSH — P1

**Caso de uso:** el reto entrega un usuario, credenciales o una clave para una máquina Linux del laboratorio.

```bash
ssh -V
# Ejemplo de sintaxis; requiere servidor y usuario autorizados.
ssh -p 2222 usuario@127.0.0.1
ssh -i /ruta/a/clave_del_reto usuario@127.0.0.1
```

`-p` elige el puerto, `-i` la identidad privada. Comprueba la huella del servidor cuando sea posible. Tras autenticarte, usa `pwd`, `ls -la` y `whoami` para orientarte; `exit` cierra la sesión. El ejemplo no presupone que tengas un servidor SSH instalado o iniciado.

## 2.6 dig y DNS — P2

**Caso de uso:** un reto menciona registros DNS, dominios o problemas de resolución.

```bash
getent hosts localhost
# Solo si tienes Internet o un resolvedor que lo conozca:
dig example.org A +short
dig example.org TXT +short
```

`A` pregunta por IPv4, `AAAA` por IPv6, `TXT` por registros de texto y `MX` por servidores de correo. En el evento usa exclusivamente el dominio/resolvedor autorizado. `getent hosts` también tiene en cuenta la resolución local, a diferencia de `dig`, que consulta DNS.

# 3. Seguridad web y APIs

## 3.1 DevTools del navegador — P1

**Caso de uso:** la página parece esconder pistas, rutas de API, variables JavaScript, cookies o datos de sesión.

1. Abre `http://127.0.0.1:8000/` y pulsa F12.
2. En Inspector/Elements revisa el HTML, atributos y comentarios.
3. En Network/Red recarga la página, elige una solicitud y revisa URL, método, cabeceras y respuesta.
4. En Storage/Almacenamiento revisa cookies y Local Storage del origen del laboratorio.
5. En Sources/Debugger examina los archivos JavaScript.

**Ejemplo:** ejecuta en la consola de tu sitio local:

```javascript
fetch('/datos.json')
  .then(r => r.json())
  .then(console.log);
```

Verás un objeto con usuario y rol. Busca la solicitud correspondiente en Network. No pegues código de desconocidos en la consola. Un rol guardado en el navegador no constituye autorización real en el servidor.

## 3.2 curl — P1

**Caso de uso:** comprobar rutas, métodos, códigos de respuesta, headers o contenido JSON sin depender de la interfaz gráfica.

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/datos.json | jq .
curl -o pista.txt http://127.0.0.1:8000/docs/pista.txt
```

`-i` incluye cabeceras, `-I` realiza HEAD, `-sS` oculta progreso pero muestra errores, `-o` guarda el archivo. `-H` agrega headers y `-d` envía datos.

Ejemplo de petición JSON a un endpoint de práctica que acepte POST:

```bash
curl -i http://127.0.0.1:8001/api/login \
  -H 'Content-Type: application/json' \
  -d '{"usuario":"demo","clave":"ejemplo"}'
```

El puerto 8001 es ilustrativo y necesita un backend propio. El servidor estático de la sección 1.4 no implementa ese POST. Recuerda: 200 = éxito, 401 = falta autenticación válida, 403 = acceso rechazado, 404 = recurso no encontrado, 405 = método no admitido.

## 3.3 Burp Suite Community — P1

**Caso de uso:** inspeccionar y repetir una petición HTTP de un reto web para comprender cómo funciona una API.

1. Abre Burp, elige Temporary project y configuración por defecto.
2. En Proxy > Intercept, abre el navegador integrado (Open browser).
3. Deja Intercept off inicialmente y visita el servidor local del laboratorio. En Proxy > HTTP history, selecciona la solicitud.
4. Pulsa botón derecho > Send to Repeater (Ctrl+R).
5. En Repeater pulsa Send; examina estado, headers y cuerpo. Cambia una ruta del laboratorio y vuelve a enviar.

Ejemplo de solicitud en Repeater:

```http
GET /datos.json HTTP/1.1
Host: 127.0.0.1:8000
Connection: close
```

Cambia `/datos.json` por `/docs/pista.txt`. Obtendrás dos respuestas diferentes de tu servidor. Burp Decoder también permite trabajar con URL Encode y Base64. Si el navegador parece quedar cargando, verifica que Intercept no esté reteniendo la petición. El navegador integrado evita la mayor parte de la configuración manual de proxy y certificado.

## 3.4 jq — P1

**Caso de uso:** el reto devuelve un JSON largo y necesitas extraer un valor concreto.

```bash
curl -sS http://127.0.0.1:8000/datos.json | jq .
curl -sS http://127.0.0.1:8000/datos.json | jq -r '.rol'
printf '[{"id":1},{"id":2}]\n' | jq '.[].id'
```

**Resultado:** `lector` para el segundo comando y dos IDs para el tercero. `-r` elimina las comillas JSON de los strings; `.[]` recorre un array.

## 3.5 FFUF y Gobuster — P2

**Caso de uso:** un ejercicio de laboratorio requiere localizar un recurso web que no está enlazado. Úsalos únicamente cuando el reglamento permita enumeración automatizada, limitando ritmo y alcance.

Crea una lista corta para tu servidor propio:

```bash
printf 'docs\nprivado\ndatos.json\n' > "$HOME/ctf/lab/rutas.txt"
ffuf -u http://127.0.0.1:8000/FUZZ \
  -w "$HOME/ctf/lab/rutas.txt" -t 1 -rate 2

gobuster dir -u http://127.0.0.1:8000/ \
  -w "$HOME/ctf/lab/rutas.txt" -t 1 --delay 500ms
```

FFUF sustituye `FUZZ` por cada entrada. Gobuster `dir` realiza descubrimiento de rutas. Usa uno u otro, no ambos por obligación. El laboratorio debería mostrar `datos.json` (200) y `docs` (normalmente 301 por la barra final). Un 403 no demuestra que haya una vulnerabilidad; un 200 tampoco garantiza que exista un recurso real (algunos servidores devuelven páginas genéricas).

## 3.6 JWT y decodificación local — P1

**Caso de uso:** la aplicación utiliza un token con tres segmentos y quieres leer sus claims.

Un JWT firmado (JWS compacto) normalmente contiene cabecera, payload y firma separados por puntos. El payload codificado no está necesariamente cifrado. Leerlo no valida la firma ni concede permisos.

```bash
python - <<'PY'
import base64, json
payload = {"sub": "demo", "role": "lector"}
s = base64.urlsafe_b64encode(json.dumps(payload).encode())
s = s.decode().rstrip('=')
print('Segmento:', s)
print('Contenido:', base64.urlsafe_b64decode(s + '='*(-len(s)%4)))
PY
```

En CyberChef puedes usar `From Base64` con alfabeto URL-safe para examinar los segmentos de un token ficticio. No subas JWT reales a páginas externas. Revisa claims como `sub`, `exp`, `iss`, `aud` y `role`; su significado depende de la aplicación.

## 3.7 SQL y SQLite — P2

**Caso de uso:** el reto entrega un archivo `.db`, `.sqlite` o pide interpretar consultas y resultados.

```bash
cd "$HOME/ctf/lab"
sqlite3 demo.db "CREATE TABLE IF NOT EXISTS pistas (texto TEXT);"
sqlite3 demo.db "INSERT INTO pistas VALUES ('ejemplo');"
sqlite3 demo.db '.tables'
sqlite3 demo.db '.schema pistas'
sqlite3 -header -column demo.db 'SELECT * FROM pistas;'
```

**Resultado:** verás la tabla `pistas`, su estructura y la fila de prueba. Para archivos de evidencia originales usa `sqlite3 -readonly archivo.db`. Conceptos a repasar: SELECT, WHERE, UNION, parametrización, separación entre datos y código SQL. No ejecutes consultas destructivas sobre archivos entregados.

## 3.8 SQLmap — P3

**Caso de uso:** automatización de evaluaciones de inyección SQL en laboratorios expresamente habilitados. No es necesario para comenzar y no debe usarse si el reglamento limita herramientas automáticas.

```bash
sqlmap --version
sqlmap -hh
```

Revisa cómo se especifican una URL (`-u`), un parámetro (`-p`) y las opciones de riesgo. Para practicar el concepto sin tocar ningún servicio, compara en Python una consulta construida con datos concatenados frente a una parametrizada:

```python
import sqlite3
conn = sqlite3.connect(':memory:')
conn.execute('CREATE TABLE usuarios (nombre TEXT)')
conn.execute('INSERT INTO usuarios VALUES (?)', ('demo',))
nombre = 'demo'
print(conn.execute('SELECT * FROM usuarios WHERE nombre = ?',
                   (nombre,)).fetchall())
```

La consulta parametrizada mantiene los datos separados de la sintaxis SQL. La herramienta no es una sustitución del análisis manual.

# 4. Criptografía y recuperación de contraseñas

## 4.1 CyberChef — P1

**Caso de uso:** texto extraño, capas de codificación, XOR, bytes hexadecimales o formatos comprimidos.

1. Abre el HTML descargado de CyberChef.
2. Pega `ZmxhZ3tkZW1vfQ==` en Input.
3. Arrastra `From Base64` a Recipe.
4. Observa Output: `flag{demo}`.

| Pista | Operación sugerida |
|---|---|
| `Zmxh...` y posible `=` | From Base64 |
| `66 6c 61 67` | From Hex |
| `uryyb` | ROT13 |
| `%66%6C` | URL Decode |
| Serie de bits | From Binary |
| Bytes y clave conocida | XOR |

Puedes encadenar operaciones y guardar la receta. `Magic` ayuda a detectar algunos formatos, pero no garantiza el resultado correcto. Diferencia codificación reversible, cifrado con clave y hash unidireccional.

## 4.2 base64, xxd y OpenSSL — P1

**Caso de uso:** transformar datos desde la terminal sin conexión a Internet.

```bash
printf '%s' 'flag{demo}' | base64
printf '%s' 'ZmxhZ3tkZW1vfQ==' | base64 -d
printf '666c6167' | xxd -r -p
printf '%s' 'demo' | openssl dgst -sha256
printf '%s' 'demo' | sha1sum
```

`printf '%s'` evita añadir el salto de línea que modificaría el hash. `xxd -r -p` convierte hexadecimal a bytes. SHA-1 y SHA-256 son hashes, no formas de cifrado que se puedan descifrar.

## 4.3 Python — P1

**Caso de uso:** automatizar conversiones, pequeños algoritmos, procesamiento de textos y protocolos de un desafío.

```bash
python - <<'PY'
import base64, codecs, hashlib
print(base64.b64decode('ZmxhZ3tkZW1vfQ==').decode())
print(codecs.decode('uryyb', 'rot_13'))
print(hashlib.sha1(b'demo').hexdigest())
# XOR reversible con una clave de un byte conocida.
original = b'flag'
key = 7
cifrado = bytes(b ^ key for b in original)
print(cifrado.hex())
print(bytes(b ^ key for b in cifrado).decode())
PY
```

Resultado: `flag{demo}`, `hello`, un hash y la recuperación del texto `flag`. Para instalar librerías adicionales usa el entorno virtual de la sección 1.2. `bytes` y `str` no son lo mismo; convierte con `.encode()` y `.decode()` cuando proceda.

## 4.4 John the Ripper — P2

**Caso de uso:** el desafío entrega un hash de contraseña generado para la competencia y necesitas comprobar candidatos offline. No se conecta al servidor.

```bash
cd "$HOME/ctf/lab"
printf 'hola\ndemo123\nprueba\n' > candidatos.txt
printf '%s' 'demo123' | md5sum | cut -d ' ' -f 1 > hash.txt
john --format=raw-md5 --wordlist=candidatos.txt hash.txt
john --show --format=raw-md5 hash.txt
```

**Resultado esperado:** `demo123`. Si John indica que no quedan hashes, revisa `--show`, porque puede haber guardado una solución de un intento anterior. Para hashes reales del reto identifica antes el formato a partir del contexto; la longitud por sí sola no es suficiente.

## 4.5 Hashcat — P2

**Caso de uso:** probar candidatos contra un hash offline; puede utilizar CPU o GPU si el runtime compatible está instalado.

Usa los mismos archivos de John:

```bash
cd "$HOME/ctf/lab"
hashcat -I
hashcat -m 0 -a 0 hash.txt candidatos.txt
hashcat -m 0 --show hash.txt
```

`-m 0` es MD5 sin sal; `-a 0` es ataque de diccionario. Otros modos: `100` SHA-1, `1400` SHA-256, ambos sin sal. Elige el tipo exacto del desafío, no uno al azar. Si `hashcat -I` no lista dispositivos, falta un backend de cómputo compatible; utiliza John en vez de perder tiempo configurando drivers.

## 4.6 Hydra — P2

**Caso de uso:** evaluar credenciales de un servicio de autenticación de un laboratorio expresamente autorizado. A diferencia de John y Hashcat, Hydra hace peticiones al servicio. No lo uses contra cuentas reales ni contra la plataforma del CTF; verifica los límites de intentos del reglamento.

Consulta los módulos y las opciones antes de utilizarlo:

```bash
hydra -h
hydra -U http-get
```

Ejemplo reproducible: un servidor HTTP Basic de juguete que escucha solo en tu equipo. Guárdalo en `$HOME/ctf/lab/basic_demo.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from base64 import b64encode

esperado = 'Basic ' + b64encode(b'demo:demo123').decode()
class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.headers.get('Authorization') == esperado:
            self.send_response(200)
            self.end_headers()
            self.wfile.write(b'Laboratorio OK')
        else:
            self.send_response(401)
            self.send_header('WWW-Authenticate', 'Basic realm="Demo"')
            self.end_headers()
HTTPServer(('127.0.0.1', 8002), Handler).serve_forever()
```

En una terminal ejecuta `python "$HOME/ctf/lab/basic_demo.py"`. En otra:

```bash
printf 'incorrecta\ndemo123\n' > "$HOME/ctf/lab/hydra-demo.txt"
hydra -l demo -P "$HOME/ctf/lab/hydra-demo.txt" \
  -s 8002 -t 1 -f 127.0.0.1 http-get /
```

`-l` indica un usuario, `-P` una lista de contraseñas, `-s` el puerto, `-t 1` una tarea concurrente y `-f` detiene al encontrar una coincidencia. Resultado esperado: `demo / demo123`. Detén el servidor con Ctrl+C. Este ejemplo es HTTP Basic, no un formulario JSON; cada protocolo tiene opciones y criterios de respuesta distintos.

# 5. Forense digital y esteganografía

## 5.1 file, strings y xxd — P1

**Caso de uso:** recibes un archivo sin extensión o sospechas que contiene texto oculto o una cabecera distinta de la esperada.

```bash
cd "$HOME/ctf/lab"
printf '\x00\x01flag{forense_demo}\x00' > muestra.bin
file muestra.bin
strings -n 4 muestra.bin
xxd -l 64 muestra.bin
sha256sum muestra.bin
```

`file` reconoce tipos por contenido, `strings` recupera secuencias imprimibles, `xxd` muestra los bytes y `sha256sum` permite documentar la integridad. En el ejemplo `strings` revela `flag{forense_demo}`.

Firmas comunes: PNG empieza por `89 50 4e 47`, JPEG por `ff d8 ff`, ZIP por `50 4b 03 04`, PDF por `25 50 44 46` y ELF por `7f 45 4c 46`. Son pistas, no una identificación infalible.

## 5.2 ExifTool — P1

**Caso de uso:** un reto entrega fotografías, documentos o audio y pide autor, ubicación, fecha, comentario o software utilizado.

```bash
exiftool /ruta/a/imagen.jpg
exiftool -a -G1 -s /ruta/a/imagen.jpg
exiftool -GPSLatitude -GPSLongitude /ruta/a/imagen.jpg
```

`-a` incluye etiquetas duplicadas, `-G1` muestra grupos y `-s` usa nombres cortos. Si no existe GPS, no significa que la imagen sea falsa; simplemente puede no tener esos metadatos.

Ejemplo con una copia propia de un JPEG:

```bash
cp /ruta/a/imagen-propia.jpg "$HOME/ctf/lab/demo.jpg"
exiftool -Comment='flag{metadata_demo}' "$HOME/ctf/lab/demo.jpg"
exiftool -Comment "$HOME/ctf/lab/demo.jpg"
```

ExifTool suele conservar un respaldo `_original` al escribir. No modifiques los originales de un reto.

## 5.3 Binwalk — P2

**Caso de uso:** una imagen, firmware o binario podría contener otro archivo embebido.

```bash
cd "$HOME/ctf/lab"
printf 'texto de prueba\n' > contenido.txt
gzip -c contenido.txt > contenido.gz
printf 'CABECERA_DEMO\n' > compuesto.bin
cat contenido.gz >> compuesto.bin
binwalk compuesto.bin
```

Deberías observar una firma gzip a un offset posterior a la cabecera. Si la versión y los extractores instalados lo permiten, `binwalk -e compuesto.bin` extrae contenido; revisa antes `binwalk --help`. Trabaja en un directorio aislado sin root y no ejecutes automáticamente lo que se extraiga.

## 5.4 unzip y 7-Zip — P1

**Caso de uso:** tienes un archivo comprimido, con varios niveles o con una contraseña entregada por el reto.

```bash
unzip -l archivo.zip
7z l archivo.7z
mkdir -p "$HOME/ctf/forense/extraido"
7z x archivo.7z -o"$HOME/ctf/forense/extraido"
```

Ejemplo autocontenido:

```bash
cd "$HOME/ctf/lab"
printf 'pista de archivo\n' > pista-zip.txt
7z a demo.7z pista-zip.txt
7z l demo.7z
7z x demo.7z -oextraido-demo
```

`l` lista y `x` extrae preservando rutas. Comprueba tamaño y nombres antes de extraer archivos desconocidos; evita sobrescribir datos y ten cuidado con archivos comprimidos de tamaño expandido enorme.

## 5.5 Steghide — P2

**Caso de uso:** un reto de esteganografía utiliza formatos compatibles como JPEG, BMP, WAV o AU. No es una herramienta universal para PNG.

Con un JPEG propio y una frase de paso conocida:

```bash
cd "$HOME/ctf/lab"
printf 'flag{stego_demo}\n' > secreto.txt
steghide embed -cf /ruta/a/imagen-propia.jpg \
  -ef secreto.txt -sf estego.jpg
steghide info estego.jpg
steghide extract -sf estego.jpg -xf recuperado.txt
cat recuperado.txt
```

Introduce la misma frase de paso en las operaciones de inserción y extracción. Si el portador es demasiado pequeño, utiliza una imagen propia más grande. Mantén siempre el archivo original intacto.

## 5.6 Wireshark y tshark — P1

**Caso de uso:** te entregan una captura `.pcap` o `.pcapng` y buscas comunicaciones, consultas DNS, solicitudes HTTP o flujos TCP.

1. Abre Wireshark > File > Open y selecciona la captura.
2. Escribe un filtro de visualización en la barra superior.
3. Selecciona un paquete; inspecciona sus capas y bytes.
4. Usa Follow > TCP Stream si quieres reconstruir una conversación TCP.

| Filtro de visualización | Qué selecciona |
|---|---|
| `http` | Paquetes interpretados como HTTP |
| `dns` | Consultas y respuestas DNS |
| `tcp.port == 8000` | Tráfico TCP del puerto 8000 |
| `ip.addr == 127.0.0.1` | Paquetes con esa IP |
| `tcp.stream == 0` | Un flujo TCP concreto |

Alternativa de terminal, con una captura local:

```bash
tshark -r captura.pcap -Y 'http' \
  -T fields -e http.request.uri
```

El tráfico HTTPS suele estar cifrado; un PCAP no contiene automáticamente el texto de las solicitudes. No captures tráfico de otros participantes.

## 5.7 tcpdump — P2

**Caso de uso:** crear una captura de prueba propia para aprender Wireshark o inspeccionar cabeceras a bajo nivel.

Con el servidor del apartado 1.4 activo, abre otra terminal:

```bash
cd "$HOME/ctf/lab"
sudo tcpdump -i lo -nn -s 0 -w demo.pcap 'tcp port 8000'
```

En otra terminal ejecuta `curl http://127.0.0.1:8000/docs/pista.txt`. Detén tcpdump con Ctrl+C y abre la captura con `wireshark demo.pcap`. Si no tienes permiso de lectura, cambia el propietario únicamente de esa captura de laboratorio o utiliza una configuración de captura aprobada. No es necesario iniciar Wireshark como root.

# 6. Ingeniería inversa (reversing)

## 6.1 Ghidra — P2

**Caso de uso:** recibes un ejecutable compilado y quieres entender su lógica sin ejecutarlo.

Para practicar, genera un binario propio (requiere GCC):

```bash
cd "$HOME/ctf/lab"
cat > demo.c <<'C'
#include <stdio.h>
int main(void) {
    puts("flag{reversing_demo}");
    return 0;
}
C
gcc -g -O0 demo.c -o demo-elf
file demo-elf
```

1. Abre Ghidra y crea un proyecto Non-Shared Project.
2. Importa `demo-elf` y ábrelo en CodeBrowser.
3. Acepta el análisis automático.
4. Busca `main` en Symbol Tree; examina el panel Decompiler.
5. Abre la vista Defined Strings y busca `flag`.

**Resultado:** el decompilador mostrará una llamada equivalente a `puts` con la cadena. El pseudocódigo no es necesariamente el fuente original. Si el binario es desconocido, prioriza el análisis estático y utiliza una VM aislada para ejecutarlo si es necesario.

## 6.2 objdump y readelf — P2

**Caso de uso:** inspección rápida de arquitectura, secciones, símbolos e instrucciones de un ELF.

```bash
cd "$HOME/ctf/lab"
readelf -h demo-elf
readelf -S demo-elf
objdump -d demo-elf | less
strings demo-elf | grep -i flag
```

`readelf -h` muestra la cabecera ELF; `-S` las secciones; `objdump -d` desensambla código. Pulsa `q` para salir de `less`. Si el reto es un archivo Windows PE, `readelf` no es la herramienta apropiada.

## 6.3 Radare2 — P3

**Caso de uso:** reversing sin interfaz gráfica o con recursos limitados.

```bash
cd "$HOME/ctf/lab"
r2 -A demo-elf
```

En la consola de Radare2, ejecuta estos comandos:

```text
afl
iz
s sym.main
pdf
q
```

`iz` muestra strings de secciones de datos, `s` cambia de posición, `pdf` desensambla la función actual, `q` sale. Si no hay símbolos, revisa las funciones que detectó el análisis.

# 7. Pwn y depuración de binarios

## 7.1 GDB — P2

**Caso de uso:** comprender la ejecución, registros o variables de un binario de prueba. En Pwn principiante conviene entender primero qué hace el programa antes de investigar fallos de memoria.

```bash
cd "$HOME/ctf/lab"
gdb -q ./demo-elf
```

Dentro de GDB:

```text
break main
run
list
info registers
next
continue
quit
```

`break` fija un punto de ruptura, `run` ejecuta, `next` avanza una línea, `continue` reanuda y `info registers` muestra los registros de CPU. El binario se ejecuta: usa únicamente el ejemplo propio o un entorno aislado para archivos ajenos.

## 7.2 Pwntools — P3

**Caso de uso:** automatizar la interacción con procesos de un laboratorio o servicios que intercambian datos binarios. Es más avanzado que Netcat.

Ejemplo con un proceso local inocuo:

```bash
python - <<'PY'
from pwn import process
p = process(['cat'])
p.sendline(b'hola CTF')
print(p.recvline().decode().strip())
p.close()
PY
```

`sendline()` agrega un salto de línea, `recvline()` recibe una línea. La mayoría de las operaciones trabajan con `bytes`. El resultado esperado es `hola CTF`. Si no se importa `pwn`, revisa que `python-pwntools` esté instalado en el Python que estás ejecutando.

# 8. Misceláneos y utilidades de programación

## 8.1 grep, find, cat y ls — P1

**Caso de uso:** buscar pistas en múltiples archivos, archivos ocultos o logs.

```bash
cd "$HOME/ctf/lab"
ls -la
find . -type f -name '*.txt'
grep -RIn 'flag{' ./web
cat ./web/docs/pista.txt
```

`grep -R` recorre carpetas, `-I` omite binarios, `-n` muestra número de línea, `-i` ignora mayúsculas. `find -type f` selecciona archivos normales. Limita las búsquedas al directorio del reto.

## 8.2 wget — P2

**Caso de uso:** guardar archivos de un servidor de desafío autorizado para analizarlos offline.

```bash
cd "$HOME/ctf/lab"
wget -O pista-wget.txt http://127.0.0.1:8000/docs/pista.txt
file pista-wget.txt
cat pista-wget.txt
```

`-O` especifica el nombre de salida. No uses descarga recursiva contra servicios de la competencia salvo autorización. Nunca ejecutes directamente un archivo que acabas de descargar sin examinarlo.

## 8.3 Git — P2

**Caso de uso:** te entregan un repositorio local y necesitas consultar versiones antiguas, diferencias o commits.

```bash
mkdir -p "$HOME/ctf/lab/git-demo"
cd "$HOME/ctf/lab/git-demo"
git init
git -c user.name=Demo -c user.email=demo@example.org \
  commit --allow-empty -m 'Inicio'
printf 'primera pista\n' > pista.txt
git add pista.txt
git -c user.name=Demo -c user.email=demo@example.org \
  commit -m 'Agregar pista'
git log --oneline --all
git show HEAD:pista.txt
git diff HEAD~1 HEAD
```

**Resultado:** encontrarás los dos commits y el texto agregado. `git show` permite examinar contenido histórico sin cambiar tu copia. Las opciones `-c` configuran temporalmente autor y correo para este comando, no afectan tu configuración global.

## 8.4 Node.js y npm — P2

**Caso de uso:** un desafío entrega código JavaScript o un proyecto Node; quieres comprobar sintaxis o entender dependencias.

```bash
node --version
npm --version
node -e "console.log(Buffer.from('ZmxhZ3tkZW1vfQ==','base64').toString())"
```

Resultado: `flag{demo}`. Si te entregan un proyecto, primero lee `package.json` y el código. En proyectos con lockfile, `npm ci --ignore-scripts` instala las dependencias bloqueadas sin ejecutar scripts de ciclo de vida; aun así requiere confiar en el origen de las dependencias y puede necesitar Internet. No instales ni ejecutes paquetes desconocidos en tu equipo principal. `npm` gestiona paquetes; `nmap` descubre servicios: no son lo mismo.

# 9. Inteligencia artificial (IA)

## 9.1 Inspección de datasets con Python y jq — P2

**Caso de uso:** un reto entrega conversaciones, registros JSONL, prompts, un CSV o resultados de un modelo. Antes de pensar en técnicas complejas, determina qué datos existen y cómo se procesan.

```bash
cd "$HOME/ctf/lab"
cat > mensajes.jsonl <<'JSONL'
{"rol":"usuario","texto":"hola"}
{"rol":"asistente","texto":"respuesta demo"}
JSONL
jq -r 'select(.rol == "asistente") | .texto' mensajes.jsonl
```

Para CSV, utiliza la librería estándar de Python:

```bash
python - <<'PY'
import csv, io
for fila in csv.DictReader(io.StringIO('id,clase\n1,A\n2,B\n')):
    print(fila['id'], fila['clase'])
PY
```

**Resultado:** puedes filtrar mensajes por rol y leer columnas sin instalar un modelo pesado. Repasa diferencias entre instrucciones del sistema, entradas del usuario, datos de herramientas y resultados. No cargues modelos o archivos pickle de procedencia desconocida: algunos formatos pueden ejecutar código al deserializarse.

Si el reglamento permite consultar IA, úsala para comprender conceptos y sintaxis, no para delegar retos enteros. Confirma las restricciones específicas con la organización.

# 10. Hardware

## 10.1 lsusb, dmesg y dispositivos serie — P3

**Caso de uso:** el reto proporciona una placa, adaptador USB o consola serie. No conectes equipos desconocidos a tu notebook sin las instrucciones del staff; los dispositivos USB pueden ser peligrosos.

```bash
lsusb
ls -l /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
dmesg | tail -n 20
```

`lsusb` requiere `usbutils` si no está presente: `sudo pacman -S --needed usbutils`. `dmesg` puede necesitar permisos administrativos. Un dispositivo serie puede aparecer como `/dev/ttyUSB0` o `/dev/ttyACM0`.

Si la organización entrega un puerto serie y especifica velocidad, puedes usar `picocom` (paquete opcional; comprueba disponibilidad):

```bash
picocom --baud 115200 /dev/ttyUSB0
```

Los valores son ilustrativos. La velocidad y el dispositivo deben coincidir con las instrucciones del reto. Para salir de picocom, normalmente Ctrl+A y luego Ctrl+X. No adivines pines ni voltajes: una conexión incorrecta puede dañar hardware.

# 11. Tabla de decisión rápida

| Qué recibes | Primera herramienta | Después |
|---|---|---|
| IP sin puerto | Nmap (alcance autorizado) | Cliente del servicio |
| IP y puerto | Netcat o navegador | curl, Burp o SSH según protocolo |
| URL de una web | DevTools, curl | Burp, jq |
| Token JWT | CyberChef / Python | Revisar claims |
| Texto incomprensible | CyberChef | Python, xxd |
| Hash de práctica | Identificar formato | John o Hashcat |
| Login de laboratorio | Burp / documentación | Hydra si se autoriza |
| Imagen | file, ExifTool | strings, Binwalk, Steghide |
| PCAP | Wireshark | tshark, Follow TCP Stream |
| ZIP / 7z | 7-Zip | Listar y extraer con cuidado |
| Base de datos | SQLite | Tablas y consultas SELECT |
| ELF o ejecutable | file, strings | Ghidra, objdump, GDB |
| Socket interactivo | Netcat | Python, Pwntools |
| Repositorio Git | git log | git show, git diff |
| JSON o JSONL | jq | Python |
| Dispositivo serie | lsusb | picocom, según instrucciones |

## 11.1 Puertos habituales

| Puerto TCP | Servicio típico | Cliente inicial |
|---|---|---|
| 21 | FTP | Cliente FTP |
| 22 | SSH | ssh |
| 23 | Telnet | nc / cliente Telnet |
| 80 | HTTP | navegador, curl |
| 443 | HTTPS | navegador, curl |
| 445 | SMB | smbclient |
| 3306 | MySQL | mariadb / mysql |
| 5432 | PostgreSQL | psql |
| 8000 / 8080 | HTTP alternativo | navegador, curl |
| 9000+ | Variable | nc, según protocolo |

Los puertos no garantizan el servicio real. No instales todos los clientes por anticipado: FTP, SMB y clientes de base de datos son útiles solo si el desafío los requiere y proporciona acceso autorizado.

## 11.2 Método de trabajo durante la competencia

1. Lee el reto, identifica qué entrega y qué formato de flag solicita.
2. Clasifica: web, red, cripto, forense, reversing, Pwn, misc, IA o hardware.
3. Empieza con la herramienta más sencilla; conserva archivos originales.
4. Registra comandos, resultados, hipótesis y pistas.
5. Verifica que la respuesta coincide con el formato solicitado y envíala.
6. Si no avanzas tras 15–20 minutos, cambia de reto y vuelve más tarde.

Modelo de anotación:

```text
Reto:
Categoria:
Objetivo autorizado:
Archivos recibidos:
Comandos utilizados:
Resultados / pistas:
Hipotesis siguiente:
Flag (no compartir fuera del equipo):
```

## 11.3 Checklist de salida

- [ ] Notebook, cargador, cable Ethernet y adaptador USB-RJ45 si hace falta.
- [ ] Confirmar con el staff la configuración de red y si se requiere VPN.
- [ ] Nmap, Netcat, curl, Python y herramientas forenses disponibles.
- [ ] Burp abre correctamente y CyberChef funciona sin Internet.
- [ ] Diccionarios locales y suficiente espacio en disco.
- [ ] Copia offline de esta guía y un directorio por reto.
- [ ] Confirmar alcance, límites de automatización y reglas de IA.

# 12. Referencias y conversión a PDF

Este manual es una guía de estudio, no un reglamento ni una lista oficial de retos. Los ejemplos fueron diseñados para practicar con datos de juguete; el comportamiento exacto puede variar con la versión de las herramientas. La página oficial del evento no fue accesible durante la elaboración, por lo que no se puede garantizar aquí el método de conexión ni la lista definitiva de categorías.

**Referencias:**

- Campo de Marte: <https://campodemarte.cl/>
- Arch Linux, buscador de paquetes: <https://archlinux.org/packages/>
- ArchWiki, mantenimiento: <https://wiki.archlinux.org/title/System_maintenance>
- Nmap: <https://nmap.org/book/man.html>
- OpenVPN: <https://openvpn.net/community-resources/>
- Burp: <https://portswigger.net/burp/documentation/desktop>
- curl: <https://curl.se/docs/manpage.html>
- CyberChef: <https://github.com/gchq/CyberChef>
- Hydra: <https://github.com/vanhauser-thc/thc-hydra>
- John: <https://www.openwall.com/john/>
- Hashcat: <https://hashcat.net/wiki/>
- ExifTool: <https://exiftool.org/>
- Binwalk: <https://github.com/ReFirmLabs/binwalk>
- Wireshark: <https://www.wireshark.org/docs/>
- Ghidra: <https://ghidra-sre.org/>
- GDB: <https://www.gnu.org/software/gdb/documentation/>
- Pwntools: <https://docs.pwntools.com/>

**Conversión posterior:** el documento utiliza Markdown estándar, encabezados jerárquicos, tablas simples y bloques de código con lenguaje. Incluye metadatos YAML compatibles con Pandoc. Si ya tienes Pandoc y XeLaTeX instalados, puedes generar un PDF con índice:

```bash
pandoc Guia_CTF_Campo_de_Marte_ArchLinux.md \
  --toc --toc-depth=2 --pdf-engine=xelatex \
  -o Guia_CTF_Campo_de_Marte.pdf
```

El PDF aún no forma parte de esta entrega. Puedes imprimir el Markdown desde un visor compatible como alternativa. Revisa saltos de página y ancho de tablas al generar el PDF.
