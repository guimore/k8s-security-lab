# 🏗️ K8s Security Lab & Wazuh SIEM + Suricata IDS

Laboratorio virtualizado de infraestructura en contenedores, segmentación de red, detección de intrusiones y respuesta automática ante amenazas, construido sobre **VirtualBox** con criterios de operación y resolución de incidentes reales.

---

## 🛡️ Seguridad e Infraestructura Crítica

* **Alta Disponibilidad:** Configuración de balanceadores de carga **HAProxy**.
* **Seguridad Perimetral:** Segmentación de zonas y reglas de firewall en **pfSense**.
* **Hardening y Buenas Prácticas:** Monitoreo y endurecimiento de sistemas basado en módulos de **IBM SkillsBuild**.

---

## 🌐 K8s Security Lab — Arquitectura

```text
INTERNET / MÓDEM
        │
        ▼
┌──────────────────────────────┐
│       GATEWAY pfSense        │
├──────────────────────────────┤
│ WAN (em0): 10.0.2.15 (NAT)  │  ◄── Perímetro
│ LAN (em1): 192.168.56.2     │  ◄── Red de Control
└──────────────┬───────────────┘
               │
┌──────────────┴──────────────────────────────┐
│         HOST-ONLY NETWORK 192.168.56.0/24   │
▼                                             ▼
┌──────────────────────┐      ┌──────────────────────┐
│   MASTER — Kali      │      │  WORKER — Ubuntu     │
├──────────────────────┤      ├──────────────────────┤
│ 192.168.56.104       │◄────►│ 192.168.56.101       │
│ NAT: 10.0.2.15       │      │ NAT: 10.0.2.15       │
├──────────────────────┤      ├──────────────────────┤
│ kube-apiserver :6443 │      │ containerd           │
│ etcd                 │      │ kubelet              │
│ Rancher UI           │      │ pods / workloads     │
│ k3s server           │      │                      │
└──────────────────────┘      └──────────────────────┘
```

### Inventario de Nodos

| Componente | Software | Rol | IP | RAM |
| :--- | :--- | :--- | :--- | :--- |
| **pfSense** | pfSense 2.7.2 | Firewall / Gateway + Wazuh | `192.168.56.2` | 1 GB |
| **Master** | Kali Linux | K8s Control Plane + Suricata | `192.168.56.104` | 5 GB |
| **Worker** | Ubuntu Server | K8s Worker Node + Suricata | `192.168.56.101` | 4 GB |
| **Host** | Windows 11 | Hypervisor VirtualBox | `192.168.56.1` | 16 GB |

### Segmentación de Red

| Zona | Red | Propósito |
| :--- | :--- | :--- |
| **WAN** | `10.0.2.0/24` | Salida a internet vía NAT |
| **LAN** | `192.168.56.0/24` | Red interna del laboratorio |
| **Pod Network** | `10.244.0.0/16` | Comunicación inter-pod (Flannel) |
| **Service Net** | `10.96.0.0/12` | Servicios internos de Kubernetes |

### Roadmap y Objetivos del Laboratorio

- [x] Segmentación de red con pfSense como firewall perimetral
- [x] Cluster Kubernetes completo con kubeadm
- [x] Orquestación de contenedores con containerd
- [x] Gestión del cluster con Rancher UI
- [x] `etcd` persistido en SSD
- [x] Swap deshabilitado en todos los nodos
- [x] RBAC y TLS habilitados
- [ ] Deploy de aplicaciones vulnerables para pentesting
- [ ] Network Policies para aislamiento de pods
- [ ] Monitoreo con Prometheus + Grafana
- [ ] Práctica ofensiva con herramientas de Kali

---

## 🔐 Wazuh SIEM + Suricata IDS Lab

Laboratorio de ciberseguridad con detección de intrusiones en tiempo real, correlación de eventos y respuesta automática ante ataques (*Active Response*), montado sobre el mismo entorno **K8s Security Lab**.

### Arquitectura del Entorno SIEM / IDS

```text
                        INTERNET / MODEM
                              │
                              ▼
               ┌──────────────────────────────┐
               │       GATEWAY  pfSense        │
               │  WAN em0 : 10.0.2.15 (NAT)   │ ◄── Perímetro
               │  LAN em1 : 192.168.56.2      │
               │  Suricata IDS                │
               └──────────────┬───────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          │        RED INTERNA 192.168.56.0/24    │
          └───────────────────┬───────────────────┘
                   │                      │
                   ▼                      ▼
  ┌─────────────────────────┐  ┌──────────────────────────┐
  │   KALI LINUX — Atacante │  │  UBUNTU SERVER — SIEM    │
  │   eth0: 192.168.56.104  │  │  enp0s8: 192.168.56.101  │
  │─────────────────────────│  │──────────────────────────│
  │  Wazuh Agent        ✓   │  │  Wazuh Manager       ✓   │
  │  Suricata 8.0.3     ✓   │  │  Wazuh Indexer       ✓   │
  │  49.830 reglas ET       │  │  Dashboard :5601     ✓   │
  │  Nmap · SSH brute       │  │  Filebeat 7.10.2     ✓   │
  │  EICAR · Red Team       │  │  Suricata IDS        ✓   │
  └──────────┬──────────────┘  └──────────┬───────────────┘
             │  agente / alertas (1514/1515) │
             └───────────────────────────────┘
```

### Stack Implementado

| Componente | Versión | Rol |
| :--- | :--- | :--- |
| **Wazuh Manager** | `4.14.4` | SIEM — Correlación de eventos |
| **Wazuh Indexer** | `4.14.4` | OpenSearch `HTTPS:9200` con SSL |
| **Wazuh Dashboard** | `4.14.4` | Visualización en puerto `5601` |
| **Wazuh Agent** | `4.14.4` | Agente en Kali — Recolección de logs |
| **Filebeat** | `7.10.2` | Envío de alertas al Indexer |
| **Suricata** | `8.0.3` | IDS — 49.830 reglas Emerging Threats |

### Flujos de Detección Implementados

#### `[1]` Nmap Port Scan
* **MITRE ATT&CK:** `T1046` — *Network Service Discovery*

```text
Kali ──────────────► Suricata (SID 9000001)
                            │
                            ▼
              eve.json ──► Wazuh Agent ──► Manager
                                               │
                                               ▼
                                  Dashboard rule 86601 — Nivel 3
                                  "Suricata: Alert - NMAP SCAN"
```

#### `[2]` SSH Brute Force + Active Response
* **MITRE ATT&CK:** `T1110.001` (*Password Guessing*) · `T1021.004` (*SSH Lateral Movement*)

```text
Ubuntu ──► ssh fakeuser@kali ──► PAM / sshd logs en Kali
                                        │
                                        ▼
                       Wazuh Agent ──► Manager
                                        │
                                        ▼
                            Nivel 10 — rules 5551 / 2502
                            "PAM: Multiple failed logins"
                                        │
                                        ▼
                            Active Response: firewall-drop
                            iptables DROP 192.168.56.101
                            Bloqueo automático 300 segundos
```

#### `[3]` EICAR Malware Test

```text
Kali ──► /tmp/eicar_test.txt ──► rootcheck scan
                                        │
                                        ▼
                       Wazuh Agent ──► Manager
                                        │
                                        ▼
                            rule 510 — Nivel 7
                            "Trojaned version of file detected"
```

### Resultados Obtenidos

| Métrica | Resultado |
| :--- | :--- |
| **Alertas indexadas** | 310+ el primer día |
| **Ataques simulados y detectados** | 3 |
| **Reglas Suricata activas** | 49.830 ET |
| **CVE detectado** | `CVE-2026-40606` en `mitmproxy` (Kali) |
| **MITRE ATT&CK** | Mapeado automáticamente en dashboard |
| **Active Response** | Bloqueo de IP verificado con `iptables` |

---

## 🔧 Incidentes Resueltos (Post-Mortem)

Casos reales de troubleshooting sobre la infraestructura del laboratorio, documentados con criterio de operación productiva.

### `wazuh-indexer` no arrancaba (`SSL misconfig`)

* **Entorno:** Ubuntu Server (VirtualBox) — Wazuh `4.14.4`
* **Síntoma:** El servicio `wazuh-indexer` fallaba al arrancar, sin recibir eventos ni exponer el puerto `9200`.
* **Diagnóstico:** Revisión de logs mediante `journalctl -u wazuh-indexer`, detectando fallos de configuración SSL entre los certificados del indexer y las credenciales almacenadas en el keystore de OpenSearch.
* **Causa raíz:** Certificados SSL mal referenciados en la configuración sumado a credenciales desactualizadas en el keystore, impidiendo el handshake TLS interno del clúster.
* **Fix:** Corrección de la configuración SSL y regeneración/actualización de credenciales en el keystore; se instaló y configuró Filebeat para asegurar el envío de alertas al indexer.
* **Resultado:** Servicio operativo, indexando y correlacionando eventos correctamente vía Wazuh Manager.
* **Prevención:** Documentar la configuración SSL inicial y automatizar la verificación de certificados y estado del keystore antes de cada reinicio mediante un playbook de **Ansible**.
