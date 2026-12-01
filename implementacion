Esta guía sirve para todos aquellos que quieran instalar suricata como un HIDS en un servidor Ubuntu 24.04 y luego integrar con Claude para obtener detalles de las alertas, explicadas de manera humana, entregando recomendaciones en un dashboard web.
Todo montado en AWS en una instancia EC2 t3.medium.
1.- Instalación de Suricata.
    Conviene agregar los repositorios oficiales de OISF (Open Information Security Foundation)
    sudo add-apt-repository ppa:oisf/suricata-stable
    sudo apt-get update
    sudo apt-get install suricata -y
2.- Configurar Suricata para que escuche por la interfaz correcta y la red correcta.
    Ejecuta ip add o ifconfig para averiguar el ID de la interfaz.
    Luego edita el archivo de configuración usando: sudo nano /etc/suricata/suricata.yaml

af-packet:
  - interface: enX0
    # Number of receive threads. "auto" uses the number of cores
    #threads: auto
3.- Actualizar reglas (ruleset)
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
4.- Reiniciar Suricata y probar
    sudo systemctl restart suricata
    curl http://testmyids.com/
    Debería alertar en los logs:
    sudo tail -n 2 /var/log/suricata/fast.log
    Así debería aparecer:
    12/01/2026-20:19:19.189607  [**] [1:3300109:5] 🐾 - 🚨 Curl User Agent 🌐 [**] [Classification: Potential Corporate Privacy Violation] [Priority: 1] {TCP} 172.31.81.37:60968 -> 217.160.0.187:80
    12/01/2026-20:19:19.305316  [**] [1:2100498:7] GPL ATTACK_RESPONSE id check returned root [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 217.160.0.187:80 -> 172.31.81.37:60968

    También revisar el archivo eve.json, que es el que recibe los eventos.
    sudo tail -n 1 /var/log/suricata/eve.json | jq .

    Solo lo esencial de cada alerta (firma, IPs, puerto, severidad):
    sudo grep '"event_type":"alert"' /var/log/suricata/eve.json | tail -n 20 | jq -c '{hora:.timestamp, firma:.alert.signature, sev:.alert.severity, src:.src_ip, dst:.dest_ip, puerto:.dest_port}'
5.- Instalar Claude en la instancia.
    curl -fsSL https://claude.ai/install.sh | bash
    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
    claude --version
    Ejecutar claude y autenticarse
    Probar usando: claude -p "Responde solo: OK"

Suricata ya está instalado y corriendo en esta instancia. Lee /var/log/suricata/eve.json (últimas 20 líneas), 
dime qué tipos de eventos hay, cuántas alertas, y explícame una alerta campo por campo como si fuera un analista junior.

Para crear el dashboard:
Instala apache2 con sudo apt install apache2 -y
Promt: Suricata y apache ya están instalados y corriendo en la instancia, necesito que las alertas de suricata sean enviadas, mostradas en un dashboard en tiempo real, 
que muestre la alerta, el tipo de ataque, ip origen, país de origen, breve descripción de la alerta, 
