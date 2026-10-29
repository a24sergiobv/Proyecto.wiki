# Análise de Riscos — TechFlow Solutions S.L.

**Versión:** 1.0  
**Data:** [data]  
**Metodoloxía:** MAGERIT v3 (simplificada)

---

## Táboa de análise de riscos

| ID | Activo | Ameaza | Vulnerabilidade | Probabilidade (1-5) | Impacto (1-5) | Risco (P×I) | Nivel | Salvagarda proposta |
|---|---|---|---|---|---|---|---|---|
| R01 | Servidor web (app clientes) | Posibilidade de inxección | XSS (Cross-Site Scripting) | 5 | 5 | 25 | Crítico | Securizar o código |
| R02 | Base de datos clientes | Posibilidad de inxección  | XSS (Cross-Site Scriptiing) | 5  | 5  | 25  | Crítico | Securizar o código  |
| R03 | Base de datos | Pérdida de información | Falta de redundancia e copias de seguridade dos datos.  | 5  |  5 | 25  | Crítico | Realizar cópias de seguridade periódicas. |
| R04 | Administradores de sistemas  |  Posibilidad de phishing  |  Falta de concienciación dos traballadores de IT  | 1  | 5  | 5  | alto | Charlas de concienciación ao personal informático.  |
| R05 | Red WiFi corporativa | Intrusión o pivoting  | WiFi sen segmentación e ausencia de Firewall  | 5 | 5  | 25  | Crítico  | Segmentar a rede en VLANs e despregar un fierwall |
| R06 | Conexión remota Madrid | Posibilidad de sniffing   | Uso de protocolos  anticuados (telnet)  | 5  | 5  | 25  | Crítico | Utilizar VPN o SSH  |
| R07 | Equipos de usuario | Infección por malware | Acceso sen control á rede dende equipos da empresa | 2 | 3 | 6 | Medio | Rexistrar e limitar o tráfico entrante e sainte dos equipos de usuario |
| R08 | Datos críticos | Ransomware  | Falta de antivirus/firewall/control de versións  | 4  | 5  | 20 | Crítico  | Implementar antivirus, firewall e control de versións |
| R09  | Datos críticos | Filtración de datos | infección por malware  |  5  | 5  | 25 | Crítico  | Mantener monitorizada a rede da empresa e os dispositivos conectados.  |
| R10  | Conta do usuário  | Robo das credenciais | Falta da política de contrasinais e MFA |  3  | 5  | 15 | Alto  | Establecer requisitos de contrasinal e MFA |


## Mapa de calor de riscos

> Colocade cada risco identificado (polo seu ID) na cela correspondente.

|  | **Impacto 1** | **Impacto 2** | **Impacto 3** | **Impacto 4** | **Impacto 5** |
|---|---|---|---|---|---|
| **Probabilidade 5** | 5 🟡 | 10 🟠 | 15 🟠 | 20 🔴 | 25 🔴 |
| **Probabilidade 4** | 4 🟢 | 8 🟡 | 12 🟠 | 16 🟠 | 20 🔴 |
| **Probabilidade 3** | 3 🟢 | 6 🟡 | 9 🟡 | 12 🟠 | 15 🟠 |
| **Probabilidade 2** | 2 🟢 | 4 🟢 | 6 🟡 | 8 🟡 | 10 🟠 |
| **Probabilidade 1** | 1 🟢 | 2 🟢 | 3 🟢 | 4 🟢 | 5 🟡 |

**Riscos identificados en cada cela:**
- 🔴 Críticos: [R0X, R0X...]
- 🟠 Altos: [R0X, R0X...]
- 🟡 Medios: [R0X, R0X...]
- 🟢 Baixos: [R0X, R0X...]

---

## Riscos priorizados (ordenados por nivel)

| Prioridade | ID | Activo | Ameaza | Risco | Salvagarda | Prazo de implantación |
|---|---|---|---|---|---|---|
| 1 | | | | 🔴 | | |
| 2 | | | | 🔴 | | |
| 3 | | | | 🟠 | | |
| [...] | | | | | | |

---

## Opcións de tratamento do risco

> Para cada risco alto ou crítico, indicade cal das 4 opcións elixistes e por que.

| Opción | Descrición | Cando usala |
|---|---|---|
| **Mitigar** | Implantar salvagardas que reduzan P ou I | Cando o custo da medida é menor que o do risco |
| **Transferir** | Contratar ciberseguro ou externalizar | Cando non se pode mitigar internamente |
| **Aceptar** | Asumir o risco de forma consciente | Cando o risco é baixo ou o custo é desproporcionado |
| **Evitar** | Eliminar a actividade que xera o risco | Cando ningunha outra opción é viable |

| ID Risco | Opción elixida | Xustificación |
|---|---|---|
| R01 | Mitigar | [...] |
| R02 | [...] | [...] |
