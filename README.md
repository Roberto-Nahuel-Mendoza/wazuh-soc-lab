# 🛡️ Wazuh SOC Lab — Detección y Triage de Ataques Básicos

Laboratorio casero de ciberseguridad donde simulo ataques contra un agente Linux monitoreado por **Wazuh**, y documento el proceso completo de detección, análisis (triage) y respuesta, siguiendo una metodología inspirada en **NIST SP 800-61** y mapeando los hallazgos a **MITRE ATT&CK**.

> 🎯 **Objetivo del proyecto:** demostrar competencias prácticas de Blue Team / SOC Analyst — generación de tráfico malicioso controlado, análisis de alertas en un SIEM, redacción de informes de incidentes y creación de reglas de detección personalizadas.

---

## 📐 Arquitectura del laboratorio

Todo el entorno corre en VMs locales (VirtualBox/VMware) sobre la misma red, simulando una red plana de una organización pequeña.

```mermaid
graph TB
    subgraph "Red local — misma VLAN"
        K["🖥️ Kali Linux<br/>(Atacante)<br/>nmap · hydra · msfconsole"]
        A["🐧 Ubuntu Server<br/>(Agente SSH)<br/>Wazuh Agent + sshd"]
        W["🛡️ Ubuntu Server<br/>(Wazuh Manager)<br/>Manager + Indexer + Dashboard"]
    end

    K -- "1. Ataques<br/>(scan, brute force, post-exploit)" --> A
    A -- "2. Logs (auth.log, syslog, FIM)" --> W
    W -- "3. Alertas, dashboards,<br/>reglas disparadas" --> ANALYST["👤 Analista<br/>(yo, haciendo triage)"]

    style K fill:#ff6b6b,color:#fff
    style A fill:#4dabf7,color:#fff
    style W fill:#51cf66,color:#fff
    style ANALYST fill:#ffd43b,color:#000
```

**Flujo de trabajo:**
1. Desde **Kali** ejecuto un ataque (reconocimiento, fuerza bruta, post-explotación).
2. El **Agente** registra la actividad en sus logs locales y el agente de Wazuh los envía al Manager.
3. El **Wazuh Manager** procesa los eventos con sus *decoders* y *rules*, generando alertas con nivel de severidad.
4. Yo, como analista, reviso el dashboard, hago el **triage** del incidente y documento todo en `docs/`.

---

## 🧩 Componentes

| Componente | Rol | Detalle |
|---|---|---|
| **Wazuh Manager** | SIEM / motor de correlación | Ubuntu Server, stack completo (Manager + Indexer + Dashboard) |
| **Agente SSH** | Víctima / host monitoreado | Ubuntu Server con Wazuh Agent instalado, expone SSH |
| **Kali Linux** | Atacante | Herramientas ofensivas: nmap, hydra, Metasploit, etc. |

---

## 🧪 Ataques documentados

> Se va completando a medida que avanza el laboratorio. Cada ataque tiene su informe de triage en `docs/`.

| # | Ataque | Técnica MITRE ATT&CK | Estado |
|---|---|---|---|
| 01 | Reconocimiento con Nmap | `T1046` - Network Service Discovery | ⏳ Pendiente |
| 02 | Fuerza bruta SSH | `T1110` - Brute Force | ⏳ Pendiente |
| 03 | Persistencia (usuario/cron/SSH keys) | `T1098` / `T1053` | ⏳ Pendiente |
| 04 | Escalación de privilegios | `T1548` | ⏳ Pendiente |
| 05 | Regla de detección personalizada | — | ⏳ Pendiente |

---

## 📁 Estructura del repositorio

```
wazuh-soc-lab/
├── README.md                     # Este archivo
├── docs/
│   ├── 01-lab-setup.md           # Instalación y configuración del entorno
│   ├── 02-ssh-bruteforce.md      # Informe de triage: fuerza bruta SSH
│   ├── 03-port-scan-detection.md # Informe de triage: escaneo de puertos
│   ├── 04-persistence-fim.md     # Informe de triage: persistencia + FIM
│   └── 05-custom-rules.md        # Reglas custom creadas y su justificación
├── evidence/
│   ├── screenshots/              # Capturas del dashboard, alertas, terminal
│   └── alerts-export/            # Alertas exportadas en JSON desde Wazuh
└── rules/
    └── custom-ssh-rules.xml      # Reglas XML propias para el Manager
```

---

## 🛠️ Stack técnico

- **SIEM:** Wazuh (Manager, Indexer, Dashboard)
- **SO víctima:** Ubuntu Server
- **SO atacante:** Kali Linux
- **Herramientas ofensivas:** Nmap, Hydra/Medusa, Metasploit Framework
- **Virtualización:** VirtualBox / VMware
- **Frameworks de referencia:** NIST SP 800-61 (gestión de incidentes), MITRE ATT&CK

---

## 📖 Metodología de triage

Cada incidente documentado en `docs/` sigue esta estructura:

1. **Resumen ejecutivo** — qué pasó, en 2-3 líneas.
2. **Indicadores de compromiso (IOCs)** — IP origen, usuario objetivo, timestamps.
3. **Regla de Wazuh disparada** — ID de la regla, nivel de severidad, descripción.
4. **Evidencia** — capturas del dashboard y/o alerta exportada en JSON.
5. **Mapeo MITRE ATT&CK** — técnica y táctica correspondiente.
6. **Respuesta recomendada** — contención, erradicación, remediación.
7. **Lecciones aprendidas** — ¿la regla por defecto alcanzó? ¿se necesitó una regla custom?

---

## ⚠️ Disclaimer ético

Todos los ataques de este repositorio se ejecutaron **exclusivamente contra máquinas virtuales propias, aisladas y creadas específicamente para este laboratorio educativo**. Ninguna técnica aquí descrita fue, ni debe ser, utilizada contra sistemas sin autorización explícita. El objetivo es exclusivamente educativo y de práctica defensiva (Blue Team).

---

## 🚧 Estado del proyecto

🔨 En construcción activa — se irá actualizando con cada ataque documentado.

---

## 👤 Autor

**Roberto Nahuel Mendoza**
Aspirante a SOC Analyst / Blue Team
🔗 [LinkedIn](https://www.linkedin.com/in/roberto-nahuel-mendoza/)
💻 [GitHub](https://github.com/Roberto-Nahuel-Mendoza)
