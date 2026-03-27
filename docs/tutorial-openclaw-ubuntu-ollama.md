# OpenClaw desde cero en Ubuntu/WSL con Ollama

**Menos clics. Más control. Cero API keys para empezar.**

Esta guía está pensada para una persona que estrena computador o instalación y quiere comprobar, rápido y bien, que **OpenClaw** funciona dentro de **Ubuntu o WSL** sin depender de cuentas externas ni proveedores de pago.

La idea es simple:

1. instalar Ubuntu/WSL si hace falta
2. instalar Node.js y OpenClaw
3. instalar Ollama
4. descargar un modelo local
5. verificar que OpenClaw arranca y responde

---

## Qué vas a lograr

Al terminar tendrás:

- OpenClaw instalado en Ubuntu/WSL
- el Gateway funcionando en local
- un modelo local vía Ollama
- una prueba real que confirma que todo corre

---

## Requisitos previos

Necesitas:

- Ubuntu Linux **o** Windows con **WSL + Ubuntu**
- conexión a internet
- permisos para instalar paquetes
- al menos 15–25 GB libres si vas a bajar modelos locales cómodamente

Si estás en Windows y aún no tienes WSL, puedes instalarlo así desde PowerShell:

```powershell
wsl --install
```

Luego abre **Ubuntu** y haz todo lo demás ahí.

> Importante: si OpenClaw vive en WSL, los comandos y variables de entorno deben ejecutarse en **Ubuntu**, no en PowerShell.

---

## Paso 1: actualizar Ubuntu

En la terminal de Ubuntu:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential
```

Esto deja el sistema al día e instala herramientas básicas que vas a necesitar.

---

## Paso 2: instalar Node.js

OpenClaw funciona con Node.js moderno. Una ruta sencilla es NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Verifica:

```bash
node -v
npm -v
```

Si ambos comandos responden, vas bien.

---

## Paso 3: instalar OpenClaw

Instala OpenClaw globalmente:

```bash
npm install -g openclaw
```

Comprueba la instalación:

```bash
openclaw --help
```

Si ves la ayuda del CLI, OpenClaw ya está instalado.

---

## Paso 4: onboarding básico de OpenClaw

Ahora ejecuta:

```bash
openclaw onboard
```

Para una instalación limpia y sencilla, elige:

- **modo local**
- **gateway en loopback**
- la configuración más simple posible

Si aún no quieres conectar servicios externos, no pasa nada. El objetivo de esta guía es primero comprobar que OpenClaw corre bien.

---

## Paso 5: comprobar que el Gateway levanta

Revisa el estado:

```bash
openclaw gateway status
```

Si no está arriba, arráncalo:

```bash
openclaw gateway start
```

Y vuelve a revisar:

```bash
openclaw gateway status
```

También conviene mirar el estado general:

```bash
openclaw status
```

Aquí quieres ver una instalación sana, sin errores importantes de configuración.

---

## Paso 6: instalar Ollama

Ollama te permite correr modelos locales sin API key.

Instálalo con:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Verifica:

```bash
ollama --version
```

---

## Paso 7: descargar un modelo local

Para una primera prueba, conviene usar algo razonable y fácil de mover. Algunas opciones:

```bash
ollama pull llama3.2
```

O si quieres algo pequeño:

```bash
ollama pull qwen2.5:3b
```

Si prefieres seguir una recomendación cercana a la documentación de OpenClaw, también puedes probar:

```bash
ollama pull glm-4.7-flash
```

---

## Paso 8: comprobar que Ollama responde

Antes de mezclar OpenClaw con Ollama, prueba el modelo directo:

```bash
ollama run llama3.2 "di hola en una frase"
```

Si responde, tu runtime local ya está funcionando.

---

## Paso 9: habilitar Ollama para OpenClaw

La forma más simple es exponer una variable de entorno para que OpenClaw detecte el proveedor:

```bash
export OLLAMA_API_KEY="ollama-local"
echo 'export OLLAMA_API_KEY="ollama-local"' >> ~/.bashrc
source ~/.bashrc
```

Sí: aunque Ollama local no usa una API key real, OpenClaw usa esta señal para habilitar el proveedor y hacer descubrimiento de modelos.

---

## Paso 10: comprobar que OpenClaw ve los modelos

Mira qué modelos detecta:

```bash
ollama list
openclaw models list
```

Lo ideal es ver tu modelo de Ollama reflejado en OpenClaw.

Si no aparece, vuelve a comprobar:

- que `ollama` esté instalado
- que el modelo exista en `ollama list`
- que `OLLAMA_API_KEY` esté cargada en Ubuntu

---

## Paso 11: dejar un modelo por defecto

Si quieres fijar uno como principal:

```bash
openclaw models set ollama/llama3.2
```

O el que tengas disponible. También puedes gestionarlo desde configuración si prefieres una instalación más explícita.

---

## Paso 12: la prueba real

La validación de verdad no es solo “instaló”, sino “responde”.

Comprueba estas cuatro cosas:

```bash
openclaw --help
openclaw gateway status
openclaw status
openclaw models list
```

Y luego haz una prueba corta desde tu sesión/chat con algo como:

> hola, responde solo “ok”

Si responde, ya sabes que:

- OpenClaw está instalado
- el Gateway corre
- el agente responde
- el modelo está funcionando

---

## Problemas comunes

### `openclaw --help` no funciona

OpenClaw no quedó instalado o `npm` global no está en tu PATH.

Repite:

```bash
npm install -g openclaw
```

---

### `openclaw gateway status` sale caído

Prueba:

```bash
openclaw gateway start
```

Si estás en Linux con servicio de usuario, quizá necesites revisar el estado del entorno o reiniciarlo.

---

### `openclaw models list` no muestra modelos de Ollama

Revisa:

```bash
ollama list
echo $OLLAMA_API_KEY
```

Si la variable está vacía:

```bash
export OLLAMA_API_KEY="ollama-local"
```

---

### En PowerShell sí, en Ubuntu no

Eso significa que configuraste cosas en el lugar incorrecto. Si OpenClaw corre dentro de WSL, todo debe configurarse en **Ubuntu**.

---

## Checklist final

Tu instalación está lista si se cumple esto:

- `openclaw --help` responde
- `openclaw gateway status` está bien
- `openclaw status` no muestra errores graves
- `openclaw models list` muestra al menos un modelo usable
- el agente responde a una prueba sencilla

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
openclaw models set ollama/llama3.2
```

---

## Siguiente paso recomendado

Cuando ya confirmes que OpenClaw corre bien con Ollama, el siguiente salto natural es conectar un proveedor cloud gratuito para comparar velocidad, calidad y facilidad de uso.

La opción más atractiva para eso es:

- **NVIDIA + Kimi K2.5**

Ese tutorial está en el otro documento de esta carpeta.
