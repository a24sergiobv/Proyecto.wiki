# Plan Director de Seguridade — TechFlow Solutions S.L.

**Versión:** 1.0  
**Data:** 22/10/2026  
**Elaborado por:** César Baena Abuín, Sergio Boullón Veiga, Fernando Lázaro Masen Ferreiro
**Estado:** Borrador

---

## 1. Presentación da organización

| Campo | Detalle |
|---|---|
| Nome | TechFlow Solutions S.L. |
| Sector | Desenvolvemento de software e soporte TI |
| Nº empregados | 35 (28 Santiago + 7 Madrid) |
| Datos que manexa | Datos de clientes, contratos, código fonte |
| Normativa aplicable | RXPD, NIS2 |

---

## 2. Situación actual de seguridade

### 2.1 Inventario de activos principais

| ID | Activo | Tipo | Propietario | Criticidade (A/M/B) |
|---|---|---|---|---|
| A01 | Servidor web (app clientes) | Hardware/Software | Dpto. TI | Alta |
| A02 | Base de datos de clientes | Datos | Dpto. TI | Alta |
| A03 | Equipos de usuario (35) | Hardware | Usuarios | Media |
| A04 | Rede WiFi corporativa | Infraestrutura | Dpto. TI | Media |
| A05 | Conexión remota Madrid | Infraestrutura | Dpto. TI | Alta |
| A06 | Servidor de ficheros | Hardware/Software | Dpto. TI | Alta |
| A07 | Servidor de correo | Hardware/Software | Dpto. TI | Alta |
| A08 | Software de xestión de proxectos | Software | Dpto. TI | Alta |
| A09 | Administradores de sistemas | Personal | Recursos humanos | Crítica |
| A10 | Datos de proxectos | Software | Dirección | Critica |
| A11 | Datos de contratos | Software | Dirección | Critica |
| A12 | Datos de código fonte  | Software | Dirección | Critica |
| A13 | Licencias dos programas  | Software | Dpto. TI | Alta |

> Engadide todos os activos relevantes que identifiquedes no escenario.

### 2.2 Estado actual das medidas de seguridade

| Área | Medida actual | Valoración |
|---|---|---|
| Control de acceso lógico | Sen política formal de contrasinais | ❌ Inexistente |
| Control de acceso lógico | Sen MFA | ❌ Inexistente |
| Xestión de activos da empresa | Usan equipos de traballo para uso persoal | ⚠️ Deficiente |
| Copias de seguridade | Sen procedemento documentado | ❌ Inexistente |
| Rede | WiFi sen segmentación | ⚠️ Deficiente |
| Rede | Non existe documentación das direccións IP de cada equipo | ❌ Inexistente |
| Rede | Sin protección contra ataques DDos | ❌ Inexistente |
| Seguridade de rede | Sen firewall | ❌ Inexistente |
| Xestión de incidentes | Sen rexistro nin procedemento | ❌ Inexistente |
| Actualizacións | Sen política de parches | ❌ Inexistente |
| Xestión de servizos informáticos | Non se coñece o estado do certificado nin cando caduca | ❌ Inexistente |
| Acceso remoto | Utilizan metodos de comunicación anticuados (telnet) para acceder á rede da empresa | ⚠️ Deficiente |
| Xestión de servidores | Sen control de servizos ou versións de SO | ❌ Inexistente |
| Xestión de servidores | Sen redundancia, no temos SAI. | ❌ Inexistente |


### 2.3 Nivel de madurez estimado

> Usade o modelo de 5 niveis de INCIBE: Inexistente / Inicial / Xestionado / Optimizado / Excelente

Nivel estimado: Inicial
A empresa carece dun plan director de seguridade apropiado para garantir o cumplimiento de medidas en materia de ciberseguridade e protección de datos. É necesario intervir con urxencia para garantir ca empresa poida continuar en funcionamento.   

---

## 3. Obxectivos de seguridade

> ¿Onde queremos estar en 12 meses? Os obxectivos deben ser medibles.

| Obxectivo | Indicador de éxito | Prazo |
|---|---|---|
| Implantar control de acceso seguro | 100% usuarios con contrasinal conforme á política, usuarios usan cisco Duo para iniciar sesión unha vez ao día | 3 meses |
| Establecer copias de seguridade | Backup diario verificado semanalmente | 2 meses |
| Securizar rede | VLANs separadas por departamento operativas, separar o wifi utilizado polos visitantes do utilizado polo personal | 3 meses |
| Implantar un firewall | Firewall para filtrado de toda a rede | 1,5 mes |
| Aplicar certificado | Rexistrar información de certificado SSL para comunicación HTTPS y utilizar licencia. | 1 mes |
| Xestión centralizada de IP | IPs xestionadas por DHCP | 3 meses |
| Centralización de control de contas de usuario | Implementar AD na empresa | 5 meses |
| Monitorización de dispositivos | Rexistrar estado de servizos e versións de servidores e equipos clientes | 3 meses |
| Política de actualizacións | Establece control de actualizacións centralizado, limitar libertades dos usuarios | 4 meses |
| Establecer control de permisos | Principio de mínimo acceso | 8 meses |
| Cifrar de discos | Aplicar cifrado bitlocker a todos os discos | 7 meses |
| Limitar acceso remoto | Usuarios remotos sempre utilizarán o ordenador da empresa, acceso remoto únicamente mediante VPN, acceso con dispositivos persoais restrinxido únicamente ao correo | 9 meses |
| Asegurar alta disponibilidade | Adquirir un SAI para o funcionamento apropiado do servidor en situaciones críticas. | 9 meses |
| Asegurar disponibilidade do servidor | Adquirir un appliance anti-DDoS  para asegurar un correcto funcionamento do servidor | 2 semanas |
---

## 4. Proxectos e iniciativas priorizadas

> Esta sección complétase tras a análise de riscos (Parte 2).

| Prioridade | Iniciativa | RA/Risco que mitiga | Custo estimado | Prazo |
|---|---|---|---|---|
| 1 | Monitorización da rede e dos dispositivos conectados  | R10 (Filtración de datos críticos) | A determinar | 2 mes |
| 2| Securización do código con ferramentas modernas  | R03, R01 (Inxección XSS na base de datos e na app web) | A determinar | 1 mes |
| 3 | Copias de seguridade periódicas e redundancia  | R04 (Perda irrecuperable de datos)| A determinar | 2 mes |
| 4  |Segmentación en VLANs e despregamento de Firewall | R06 (Intrusión ou pivoting na WiFi)  | A determinar | 3 meses |
| 5  |Implantación de conexións seguras (VPN ou SSH) | R07 (Sniffing na conexión remota dende Madrid)  | A determinar | 2 meses |
| 6  |Despregamento de dispositivo/appliance Anti-DDoS| R01 (Ataques DDoS ao servidor web)  | A determinar | 1 mes] |
| 7  |Protección Endpoint (Antivirus, Firewall) e control de versións | R09 (Ransomware en datos críticos)  | A determinar | 4 meses |
| 8 | Implementación de MFA e nova política de contrasinais | R11 (Roubo de credenciais de usuario) | Baixo / Interno | 2 semanas |
| 9 | Plan de concienciación en ciberseguridade contra Phishing | R05 (Phishing aos administradores de sistemas) | Baixo / Interno | 3 mes |
| 10 | Rexistro e limitación de tráfico (entrante/saínte) | R07 (Infección por malware nos equipos de usuario) | A determinar | 4 mes |



## 5. Marco de referencia utilizado

> Indicade que estándar(es) ou guías seguistes e por que.

- **INCIBE — Protege tu empresa:** guía de referencia para PEMEs españolas, publicada polo organismo nacional de ciberseguridade.
- **[Engadir: ISO 27001 / ENS / NIST CSF / outro]:** [xustificación de por que aplica a TechFlow]

## 6. Aprobación e revisión

| Rol | Nome | Sinatura | Data |
|---|---|---|---|
| Responsable de seguridade | Fernando | Fernando | 3-11-26 |
| Dirección | Sergio | Sergio | 3-11-26 |
| Documental | Cesar | Cesar | 3-11-26 |

> **Revisión prevista:** [Anual]
