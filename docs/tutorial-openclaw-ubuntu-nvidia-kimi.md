# OpenClaw desde cero en Ubuntu/WSL con NVIDIA + Kimi K2.5

**Instala OpenClaw limpio, conecta una API gratis para empezar y prueba Kimi K2.5 sin complicarte la vida.**

Esta guía está pensada para una persona que estrena computador o instalación y quiere dejar **OpenClaw** funcionando dentro de **Ubuntu o WSL**, usando **NVIDIA** como proveedor y **Kimi K2.5** como modelo.

---

## Qué vas a lograr

Al terminar tendrás:

- OpenClaw instalado en Ubuntu/WSL
- Gateway local funcionando
- una API key de NVIDIA cargada de forma segura
- Kimi K2.5 disponible dentro de OpenClaw
- una prueba real del modelo

---

## Requisitos previos

Necesitas:

- Ubuntu Linux o Windows con WSL + Ubuntu
- conexión a internet
- una cuenta en NVIDIA Build
- una API key de NVIDIA que empiece por `nvapi-...`

Si aún no tienes WSL en Windows:

```powershell
wsl --install
```

Luego abre **Ubuntu** y haz el resto ahí.

> Importante: si OpenClaw corre en WSL, la variable `NVIDIA_API_KEY` debe configurarse en **Ubuntu**, no en PowerShell.

---

## Paso 1: actualizar Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential
```

---

## Paso 2: instalar Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Verifica:

```bash
node -v
npm -v
```

---

## Paso 3: instalar OpenClaw

```bash
npm install -g openclaw
```

Comprueba:

```bash
openclaw --help
```

Si aparece la ayuda del CLI, OpenClaw ya está instalado.

---

## Paso 4: onboarding básico

```bash
openclaw onboard
```

Para una instalación simple, elige:

- modo local
- gateway en loopback
- la configuración mínima necesaria

Después revisa:

```bash
openclaw gateway status
openclaw status
```

Si el gateway no está arriba:

```bash
openclaw gateway start
```

---

## Paso 5: crear tu API key de NVIDIA

Abre tu navegador y entra a:

- <https://build.nvidia.com>
- <https://build.nvidia.com/settings/api-keys>

Pasos:

1. crea tu cuenta o inicia sesión
2. verifica tu correo si hace falta
3. genera una API key
4. guarda la key en un lugar seguro

La clave tendrá este formato:

```text
nvapi-...
```

No la pegues en chats, tickets ni documentos públicos.

---

## Paso 6: guardar la API key en Ubuntu de forma segura

En la terminal de Ubuntu:

```bash
export NVIDIA_API_KEY="nvapi-TU-CLAVE-REAL"
```

Para hacerla persistente:

```bash
echo 'export NVIDIA_API_KEY="nvapi-TU-CLAVE-REAL"' >> ~/.bashrc
source ~/.bashrc
```

Verifica sin mostrarla completa:

```bash
echo $NVIDIA_API_KEY | cut -c1-12
```

Deberías ver algo como:

```bash
nvapi-abc123
```

---

## Paso 7: hacer backup de tu configuración

Antes de modificar nada:

```bash
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup
```

Comprueba que existe:

```bash
ls ~/.openclaw/openclaw.json*
```

---

## Paso 8: configurar OpenClaw para usar NVIDIA + Kimi

Abre el archivo de configuración:

```bash
nano ~/.openclaw/openclaw.json
```

O si usas VS Code:

```bash
code ~/.openclaw/openclaw.json
```

### 8.1 Agregar el perfil de NVIDIA

Dentro de `auth > profiles`, agrega este bloque sin borrar lo que ya exista:

```json
"nvidia:default": {
  "provider": "nvidia",
  "mode": "api_key"
}
```

---

### 8.2 Agregar el proveedor NVIDIA en models.providers

Dentro de `models`, agrega:

```json
"models": {
  "mode": "merge",
  "providers": {
    "nvidia": {
      "baseUrl": "https://integrate.api.nvidia.com/v1",
      "apiKey": "${NVIDIA_API_KEY}",
      "api": "openai-completions",
      "models": [
        {
          "id": "moonshotai/kimi-k2.5",
          "name": "Kimi K2.5 (NVIDIA NIM)",
          "reasoning": false,
          "input": ["text"],
          "cost": {
            "input": 0,
            "output": 0,
            "cacheRead": 0,
            "cacheWrite": 0
          },
          "contextWindow": 200000,
          "maxTokens": 8192
        }
      ]
    }
  }
}
```

---

### 8.3 Alias opcional para Kimi

Dentro de `agents > defaults > models`, puedes añadir:

```json
"nvidia/moonshotai/kimi-k2.5": {
  "alias": "Kimi"
}
```

---

### 8.4 Elegir si será tu modelo principal o no

Tienes dos caminos:

#### Opción conservadora
No cambies el modelo principal todavía. Primero valida que todo funciona.

#### Opción directa
Si quieres usar Kimi como modelo principal desde ya:

```json
"agents": {
  "defaults": {
    "model": {
      "primary": "nvidia/moonshotai/kimi-k2.5"
    }
  }
}
```

Mi recomendación: primero valida, luego cambias el principal.

---

## Paso 9: comprobar que OpenClaw reconoce Kimi

Ejecuta:

```bash
openclaw models list
```

Quieres ver algo parecido a esto:

```text
nvidia/moonshotai/kimi-k2.5 text 195k no yes configured,alias:Kimi
```

Lo importante es:

- que el modelo aparezca
- que `Auth` esté en `yes`

---

## Paso 10: si el shell ve la variable pero el servicio no

A veces tu terminal ve `NVIDIA_API_KEY`, pero el proceso de OpenClaw no la heredó.

Prueba esto:

```bash
systemctl --user set-environment NVIDIA_API_KEY="$NVIDIA_API_KEY"
systemctl --user restart openclaw-gateway
```

Y luego vuelve a mirar:

```bash
openclaw models list
openclaw status
```

---

## Paso 11: prueba real de Kimi

Haz una prueba sencilla con algo corto, por ejemplo:

> Preséntate en una frase, resume tus capacidades en 3 puntos y resuelve 17×19.

Con eso validas:

- que el modelo responde
- que no hay errores de auth
- que OpenClaw y el proveedor están bien conectados

---

## Paso 12: comprobación mínima de instalación limpia

Si quieres validar que todo quedó sano desde cero, yo miraría esto:

```bash
openclaw --help
openclaw gateway status
openclaw status
openclaw models list
```

Y además una prueba real en el chat.

Para darlo por bueno, deberían cumplirse estas condiciones:

- OpenClaw responde desde CLI
- el Gateway está arriba
- no hay errores graves de configuración
- Kimi aparece como modelo usable
- el agente responde correctamente

---

## Problemas comunes

### `missing env var "NVIDIA_API_KEY"`

OpenClaw no está viendo la variable.

Comprueba:

```bash
echo $NVIDIA_API_KEY | cut -c1-12
```

Si no sale nada:

```bash
export NVIDIA_API_KEY="nvapi-TU-CLAVE-REAL"
```

---

### En PowerShell sí sale, pero en Ubuntu no

Eso significa que la configuraste en el entorno equivocado. Si OpenClaw corre en WSL, debes configurarla en Ubuntu.

---

### `Auth: no` en `openclaw models list`

Revisa:

- que la variable exista
- que la configuración use `${NVIDIA_API_KEY}`
- que el gateway haya sido reiniciado si era necesario

---

### Error 401 o unauthorized

Normalmente significa:

- API key inválida
- API key revocada
- variable no cargada en el proceso correcto

Si sospechas exposición, rota la key y vuelve a configurarla.

---

## Comandos útiles de gestión

```bash
openclaw help
openclaw status
openclaw gateway status
openclaw gateway start
openclaw gateway restart
openclaw gateway stop
openclaw models list
```

---

## Recomendación final

La forma más limpia de desplegar esto en un equipo nuevo es en dos fases:

1. instalar OpenClaw y confirmar que corre
2. agregar NVIDIA + Kimi y probarlo

Separar esas dos capas hace que el diagnóstico sea mucho más fácil y evita perder tiempo mezclando errores de instalación con errores de proveedor.

---

## Resumen corto

Si quieres la versión ultrarrápida:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
npm install -g openclaw
openclaw onboard
export NVIDIA_API_KEY="nvapi-TU-CLAVE-REAL"
echo 'export NVIDIA_API_KEY="nvapi-TU-CLAVE-REAL"' >> ~/.bashrc
source ~/.bashrc
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup
nano ~/.openclaw/openclaw.json
openclaw models list
openclaw status
```
