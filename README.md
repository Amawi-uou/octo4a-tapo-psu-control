# octo4a-tapo-psu-control
Guía y script para controlar enchufes Tapo (P100/P105/P110 con protocolo KLAP) desde Octo4a (Alpine ARM).
# Octo4a Tapo PSU Control (P100 / P105 / P110)

[English](#english) | [Español](#español)

---

<a name="english"></a>
## English

Control TP-Link Tapo smart plugs (KLAP encryption protocol) directly from **Octo4a** on Alpine Linux (ARM 32-bit / `armv7l`), bypassing missing Rust toolchains and broken legacy plugins.

### 1. Install System Dependencies & Library
Run via the Octo4a SSH terminal:
```bash
# Install precompiled Alpine binary packages (avoids building Rust/cryptography)
apk add py3-cryptography py3-requests

# Install plugp100 without isolated compilation
pip install plugp100 --no-build-isolation --break-system-packages
```

### 2. Create the Controller Script
Run the block below in `/root/tapo.py` (replace with your IP, Tapo email, and password):

```bash
cat << 'EOF' > /root/tapo.py
import sys
import asyncio
import aiohttp
from plugp100 import connect, AuthCredential, DeviceConnectConfiguration

IP = "192.168.X.X"
USER = "your_email@example.com"
PASS = "your_password"

async def main():
    if len(sys.argv) < 2:
        return
    action = sys.argv[1]
    
    credentials = AuthCredential(USER, PASS)
    
    async with aiohttp.ClientSession() as session:
        plug = None
        for version in [1, 2, None]:
            try:
                config = DeviceConnectConfiguration(
                    host=IP,
                    credentials=credentials,
                    encryption_type="KLAP" if version else None,
                    encryption_version=version,
                    timeout=10.0,
                    guess_timeout=15.0
                )
                plug = await connect(config, session=session)
                break
            except Exception:
                continue
                
        if not plug:
            print("Error: Could not connect to device.")
            return

        await plug.update()

        if action == "on":
            await plug.turn_on()
            print("Turned ON")
        elif action == "off":
            await plug.turn_off()
            print("Turned OFF")

if __name__ == "__main__":
    asyncio.run(main())
EOF
```

### 3. Test Execution
```bash
python3 /root/tapo.py off
python3 /root/tapo.py on
```

### 4. PSU Control Plugin Setup in OctoPrint
1. Navigate to **Settings (⚙️)** > **Plugins** > **PSU Control**.
2. Set **Switching Method** to `System Command`:
   * **On System Command:** `python3 /root/tapo.py on`
   * **Off System Command:** `python3 /root/tapo.py off`
3. Set **Sensing Method** to `Internal`.
4. Click **Save**.

---

<a name="español"></a>
## Español

Control de enchufes inteligentes TP-Link Tapo con protocolo **KLAP** directamente desde **Octo4a** en Alpine Linux (arquitectura ARM de 32 bits / `armv7l`), solucionando la falta de compilador Rust y plugins desactualizados.

### 1. Instalar dependencias del sistema y librería
Ejecuta en la terminal SSH de Octo4a:
```bash
# Instalar binarios precompilados de Alpine (evita compilar cryptography con Rust)
apk add py3-cryptography py3-requests

# Instalar plugp100 sin aislamiento de compilación
pip install plugp100 --no-build-isolation --break-system-packages
```

### 2. Crear el script de control
Ejecuta este bloque para crear `/root/tapo.py` (reemplaza IP, usuario y contraseña):

```bash
cat << 'EOF' > /root/tapo.py
import sys
import asyncio
import aiohttp
from plugp100 import connect, AuthCredential, DeviceConnectConfiguration

IP = "192.168.X.X"
USER = "tu_correo@ejemplo.com"
PASS = "tu_contraseña"

async def main():
    if len(sys.argv) < 2:
        return
    action = sys.argv[1]
    
    credentials = AuthCredential(USER, PASS)
    
    async with aiohttp.ClientSession() as session:
        plug = None
        for version in [1, 2, None]:
            try:
                config = DeviceConnectConfiguration(
                    host=IP,
                    credentials=credentials,
                    encryption_type="KLAP" if version else None,
                    encryption_version=version,
                    timeout=10.0,
                    guess_timeout=15.0
                )
                plug = await connect(config, session=session)
                break
            except Exception:
                continue
                
        if not plug:
            print("Error: No se pudo conectar al enchufe.")
            return

        await plug.update()

        if action == "on":
            await plug.turn_on()
            print("Encendido OK")
        elif action == "off":
            await plug.turn_off()
            print("Apagado OK")

if __name__ == "__main__":
    asyncio.run(main())
EOF
```

### 3. Probar funcionamiento
```bash
python3 /root/tapo.py off
python3 /root/tapo.py on
```

### 4. Configurar PSU Control en OctoPrint
1. Ve a **Ajustes (⚙️)** > **Complementos** > **PSU Control**.
2. Configura **Switching Method** en `System Command`:
   * **On System Command:** `python3 /root/tapo.py on`
   * **Off System Command:** `python3 /root/tapo.py off`
3. Configura **Sensing Method** en `Internal`.
4. Haz clic en **Guardar**.
