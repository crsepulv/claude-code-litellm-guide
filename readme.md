# Claude Code + LiteLLM + tmux usando Azure OpenAI

## Introducción

Esta guía explica cómo ejecutar Claude Code utilizando modelos de Azure OpenAI en lugar de la API oficial de Anthropic.

La solución funciona interceptando las llamadas que Claude Code normalmente enviaría a Anthropic y redirigiéndolas a LiteLLM, el cual actúa como proxy y traductor entre múltiples proveedores LLM.

Esto permite:

* usar Claude Code sin cuenta Anthropic
* utilizar Azure OpenAI como backend
* mapear modelos Claude hacia modelos GPT
* ejecutar múltiples instancias en paralelo
* mantener sesiones persistentes con tmux
* dejar LiteLLM ejecutándose como servicio del sistema

---

# Sistemas Operativos

La guía está orientada principalmente a Linux Ubuntu/Debian.

Los comandos fueron probados en:

* Ubuntu
* Debian

También se incluyen equivalentes para macOS cuando son diferentes.

---

# Arquitectura

```text id="q7g16o"
Claude Code
    ↓
LiteLLM Proxy
    ↓
Azure OpenAI
```

Claude Code cree que está hablando con Anthropic, pero realmente:

* LiteLLM recibe requests compatibles con Anthropic
* las transforma
* y las envía a Azure OpenAI

---

# Componentes que se instalarán

## Claude Code

CLI oficial de Anthropic para desarrollo asistido por IA.

Permite:

* programar desde terminal
* modificar proyectos
* ejecutar comandos
* analizar código
* trabajar en sesiones persistentes

---

## LiteLLM

Proxy universal para modelos LLM.

Funciones:

* traducir APIs entre proveedores
* mapear modelos
* exponer endpoint compatible Anthropic/OpenAI
* centralizar acceso a modelos
* balancear proveedores

En esta arquitectura:

* Claude Code hablará con LiteLLM
* LiteLLM hablará con Azure OpenAI

---

## tmux

Multiplexor de terminal persistente.

Permite:

* dejar Claude ejecutándose aunque cierres terminal
* mantener sesiones persistentes
* reconectarse posteriormente
* ejecutar múltiples workers paralelos

---

## systemd

Sistema de servicios Linux.

Se utilizará para:

* ejecutar LiteLLM automáticamente
* reiniciar LiteLLM si falla
* mantener el proxy siempre disponible

En macOS no existe systemd, por lo que LiteLLM normalmente se ejecuta:

* manualmente
* mediante tmux
* o usando launchd/homebrew services

---

# 1. Instalar dependencias

## Linux Ubuntu/Debian

```bash id="1u6e33"
sudo apt update

sudo apt install -y \
  python3-pip \
  tmux
```

---

## macOS

Requiere Homebrew:

```bash id="u44jsn"
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Instalar dependencias:

```bash id="ndjlwm"
brew install python tmux
```

---

# 2. Instalar Claude Code

Instalar globalmente:

```bash id="m26g6h"
npm install -g @anthropic-ai/claude-code
```

Verificar:

```bash id="snz6xq"
claude --version
```

---

# 3. Instalar LiteLLM

```bash id="2xg13d"
pip install --user 'litellm[proxy]'
```

Verificar ubicación:

```bash id="9p3gq8"
which litellm
```

Ejemplo:

```text id="0v6n2m"
/home/usuario/anaconda3/bin/litellm
```

La ruta será necesaria posteriormente para systemd.

---

# 4. Crear configuración LiteLLM

Crear carpeta:

```bash id="nq0owj"
mkdir -p ~/litellm
```

Archivo:

```bash id="jgrqzf"
nano ~/litellm/config.yaml
```

---

# Ejemplo configuración Azure OpenAI

```yaml id="epkrvt"
model_list:
  - model_name: claude-opus-4-7
    litellm_params:
      model: azure/gpt-5.4-pro
      api_base: "https://TU-ENDPOINT.openai.azure.com"
      api_key: "TU_API_KEY"
      api_version: "2025-04-01-preview"
      store: false

  - model_name: claude-sonnet-4-5-20251001
    litellm_params:
      model: azure/gpt-5.1-codex-max
      api_base: "https://TU-ENDPOINT.openai.azure.com"
      api_key: "TU_API_KEY"
      api_version: "2025-04-01-preview"
      store: false

  - model_name: claude-haiku-4-5-20251001
    litellm_params:
      model: azure/gpt-5.4-mini
      api_base: "https://TU-ENDPOINT.openai.azure.com"
      api_key: "TU_API_KEY"
      api_version: "2025-04-01-preview"
      store: false

litellm_settings:
  drop_params: true
```

---

# Qué hace esta configuración

Mapea nombres de modelos Claude hacia Azure OpenAI.

Ejemplo:

```text id="0j29gj"
claude-sonnet-4-5-20251001
↓
azure/gpt-5.1-codex-max
```

Claude Code seguirá funcionando normalmente aunque realmente utilice modelos GPT.

---

# 5. Crear servicio systemd para LiteLLM (Linux)

Crear servicio:

```bash id="4cr40o"
sudo nano /etc/systemd/system/litellm.service
```

---

# Configuración ejemplo

IMPORTANTE:

* reemplazar `usuario`
* reemplazar ruta real de `litellm`

```ini id="w0k2t9"
[Unit]
Description=LiteLLM Proxy
After=network.target

[Service]
Type=simple
User=usuario
WorkingDirectory=/home/usuario/litellm
ExecStart=/home/usuario/anaconda3/bin/litellm --config /home/usuario/litellm/config.yaml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

---

# Activar servicio

```bash id="0kz0hj"
sudo systemctl daemon-reload

sudo systemctl enable litellm

sudo systemctl start litellm
```

---

# Verificar servicio

```bash id="8wczf8"
systemctl status litellm
```

---

# Ver logs

```bash id="j77xni"
journalctl -u litellm -f
```

---

# Healthcheck

```bash id="yzj9q6"
curl http://localhost:4000/health
```

Debe responder algo como:

```json id="95d9fd"
{
  "healthy_count": 3,
  "unhealthy_count": 0
}
```

---

# 6. Configurar variables persistentes

Claude Code exige:

* una API key con formato Anthropic
* una URL base Anthropic

Como realmente no utilizaremos Anthropic, se usará:

* una key dummy inventada
* únicamente para pasar la validación del cliente

LiteLLM NO valida esta key.

---

# Editar ~/.bashrc (Linux)

```bash id="7kqnrf"
nano ~/.bashrc
```

Agregar al final:

```bash id="a7tfk0"
export ANTHROPIC_API_KEY="sk-ant-api03-abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890"

export ANTHROPIC_BASE_URL="http://localhost:4000"
```

Aplicar:

```bash id="n7t50x"
source ~/.bashrc
```

---

# Editar ~/.zshrc (macOS)

```bash id="7a9z9n"
nano ~/.zshrc
```

Agregar:

```bash id="mbvrpv"
export ANTHROPIC_API_KEY="sk-ant-api03-abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890"

export ANTHROPIC_BASE_URL="http://localhost:4000"
```

Aplicar:

```bash id="0m80ma"
source ~/.zshrc
```

---

# Explicación

## ANTHROPIC_API_KEY

No es una key real.

Es:

* una key dummy
* inventada
* con formato válido Anthropic
* utilizada únicamente para saltar la validación superficial de Claude Code

Claude Code verifica que:

* la variable exista
* tenga formato compatible

Pero las requests reales serán enviadas a LiteLLM.

---

## ANTHROPIC_BASE_URL

Redirige Claude Code hacia LiteLLM local.

En lugar de usar:

* api.anthropic.com

utilizará:

```text id="l54vy8"
http://localhost:4000
```

---

# Verificar variables

```bash id="3g4wej"
echo $ANTHROPIC_API_KEY
```

```bash id="3n4dx1"
echo $ANTHROPIC_BASE_URL
```

---

# 7. Ejecutar Claude Code

```bash id="7w7bwp"
claude
```

Ahora Claude Code utilizará Azure OpenAI vía LiteLLM.

---

# 8. Usar tmux para sesiones persistentes

Crear sesión:

```bash id="5z3mck"
tmux new -s claude
```

Dentro ejecutar:

```bash id="h0z8ry"
claude
```

---

# Salir sin cerrar Claude

```text id="t8s8lb"
CTRL+B luego D
```

Claude seguirá ejecutándose aunque:

* cierres terminal
* cierres SSH
* cierres VSCode

---

# Reconectar

```bash id="6xiz30"
tmux attach -t claude
```

---

# Ver sesiones

```bash id="l1b6dn"
tmux ls
```

---

# Cerrar sesión tmux

```bash id="2rqy9d"
tmux kill-session -t claude
```

---

# Resultado Final

Obtendrás:

* Claude Code funcional
* Azure OpenAI como backend
* LiteLLM como proxy Anthropic
* sesiones persistentes
* soporte para múltiples instancias paralelas
* arquitectura ideal para desarrollo asistido por IA
