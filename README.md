# 🛡️ Suricata HIDS con Análisis IA (Claude) y Dashboard Web en AWS EC2

Esta guía detalla paso a paso cómo implementar **Suricata** como sistema de detección de intrusiones basado en host (**HIDS**) en un servidor **Ubuntu 24.04 LTS**, integrarlo con **Claude** para interpretar las alertas en lenguaje natural con recomendaciones accionables y desplegar un **dashboard web en tiempo real** sobre Apache.

## 📋 Requisitos e Infraestructura

* **Plataforma:** AWS EC2
* **Tipo de instancia recomendada:** `t3.medium` (2 vCPU, 4 GB RAM)
* **Sistema Operativo:** Ubuntu Server 24.04 LTS
* **Herramientas adicionales:** `jq`, `curl`, `apache2`, Claude CLI

---

## 1. Instalación de Suricata

Para contar con la última versión estable, agrega el repositorio oficial de la **OISF** (*Open Information Security Foundation*) e instala el paquete:

```bash
sudo add-apt-repository ppa:oisf/suricata-stable -y
sudo apt-get update
sudo apt-get install suricata jq -y
```

---

## 2. Configuración de red e interfaz

Identifica el nombre de la interfaz de red activa y el segmento IP de la instancia ejecutando:

```bash
ip a
```
*(Alternativamente, puedes usar `ifconfig` si tienes instalado `net-tools`).*

Edita el archivo principal de configuración de Suricata para ajustar la red local (`HOME_NET`) y la interfaz de escucha en la sección `af-packet`:

```bash
sudo nano /etc/suricata/suricata.yaml
```

Asegúrate de que la interfaz coincida con la obtenida en el paso anterior (por ejemplo, `enX0` en instancias EC2 modernas):

```yaml
af-packet:
  - interface: enX0
    # Number of receive threads. "auto" uses the number of cores
    #threads: auto
```

---

## 3. Actualización de reglas (Rulesets)

Lista las fuentes de reglas disponibles y habilita los conjuntos recomendados para detección de amenazas, escaneos, malware y tráfico malicioso:

```bash
sudo suricata-update list-sources

sudo suricata-update enable-source tgreen/hunting
sudo suricata-update enable-source ptrules/open
sudo suricata-update enable-source pawpatrules
sudo suricata-update enable-source oisf/trafficid
sudo suricata-update enable-source ipfire/dbl
sudo suricata-update enable-source etnetera/aggressive
sudo suricata-update enable-source aleksibovellan/nmap
sudo suricata-update enable-source abuse.ch/urlhaus
sudo suricata-update enable-source abuse.ch/feodotracker

sudo suricata-update
```

---

## 4. Reinicio y pruebas de detección

Reinicia el servicio de Suricata para aplicar la configuración y las nuevas reglas:

```bash
sudo systemctl restart suricata
```

Genera tráfico de prueba hacia un sitio diseñado para disparar firmas de detección:

```bash
curl [http://testmyids.com/](http://testmyids.com/)
```

### Verificar alertas en `fast.log`

Consulta las últimas líneas del registro rápido de alertas:

```bash
sudo tail -n 2 /var/log/suricata/fast.log
```

Deberías observar una salida similar a la siguiente:

```text
12/01/2026-20:19:19.189607  [**] [1:3300109:5] 🐾 - 🚨 Curl User Agent 🌐 [**] [Classification: Potential Corporate Privacy Violation] [Priority: 1] {TCP} 172.31.81.37:60968 -> 217.160.0.187:80
12/01/2026-20:19:19.305316  [**] [1:2100498:7] GPL ATTACK_RESPONSE id check returned root [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 217.160.0.187:80 -> 172.31.81.37:60968
```

### Inspeccionar eventos estructurados en `eve.json`

Para ver el último evento completo en formato JSON legible:

```bash
sudo tail -n 1 /var/log/suricata/eve.json | jq .
```

Para filtrar únicamente los campos esenciales de las últimas 20 alertas (hora, firma, severidad, IP origen, IP destino y puerto):

```bash
sudo grep '"event_type":"alert"' /var/log/suricata/eve.json | tail -n 20 | jq -c '{hora:.timestamp, firma:.alert.signature, sev:.alert.severity, src:.src_ip, dst:.dest_ip, puerto:.dest_port}'
```

---

## 5. Instalación de Claude CLI

Instala Claude en la instancia EC2 y agrégalo al `PATH` del sistema:

```bash
curl -fsSL [https://claude.ai/install.sh](https://claude.ai/install.sh) | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
claude --version
```

Inicia sesión ejecutando `claude` y sigue el flujo de autenticación. Luego verifica que responda correctamente desde la terminal:

```bash
claude -p "Responde solo: OK"
```

---

## 6. Prueba de análisis de alertas con Claude

Inicia `claude` en el servidor y utiliza el siguiente prompt para validar la lectura e interpretación de los registros de Suricata:

> **Prompt de prueba:**
> ```text
> Suricata ya está instalado y corriendo en esta instancia. Lee /var/log/suricata/eve.json (últimas 20 líneas), dime qué tipos de eventos hay, cuántas alertas, y explícame una alerta campo por campo como si fuera un analista junior.
> ```

---

## 7. Despliegue del Dashboard Web en tiempo real

Instala el servidor web Apache:

```bash
sudo apt install apache2 -y
```

*(Asegúrate de tener habilitado el puerto `80/TCP` en el Security Group de tu instancia EC2 en AWS).*

Finalmente, ejecuta `claude` y utiliza el siguiente prompt para que construya e integre el dashboard de monitoreo en tiempo real con enriquecimiento de alertas:

> **Prompt para generar el dashboard:**
> ```text
> Suricata y Apache ya están instalados y corriendo en la instancia. Necesito que las alertas de Suricata sean procesadas y mostradas en un dashboard web en tiempo real que incluya: la alerta, el tipo de ataque, la IP de origen, el país de origen y una breve descripción humana de la alerta con recomendaciones.
> ```
