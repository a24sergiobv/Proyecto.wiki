# Procedemento de Xestión de Incidentes de Seguridade
**TechFlow Solutions S.L.**  
Versión 1.0 | Data: [data]

---

## 1. Obxectivo e alcance
Este procedemento define como TechFlow Solutions S.L. debe detectar, clasificar, conter, erradicar e resolver os incidentes de seguridade, así como documentalos e extraer leccións aprendidas.
Aplica a todos os empregados e sistemas da organización, incluídos os equipos de usuario, servidores, aplicacións, bases de datos, redes e servizos corporativos das sedes de Santiago e Madrid.
O procedemento está relacionado coa Política de Monitorización e Xestión de Incidentes (P07) da fase 1.3.


---

## 2. Roles e responsabilidades

| Rol | Responsabilidade |
|---|---|
| **Calquera empregado** | Detectar e comunicar inmediatamente incidentes ou actividades sospeitosas ao Departamento de TI ou ao Responsable de Seguridade. |
| **Responsable de Sistemas** | Clasificar o incidente, coordinar a resposta técnica e documentar as actuacións realizadas. |
| **Responsable de Seguridade** | Coordinar a xestión do incidente e supervisar o cumprimento do procedemento. |
| **Departamento de TI** | Realizar as actuacións técnicas de detección, contención, erradicación e recuperación. |
| **Dirección** | Tomar decisións nos incidentes críticos e aprobar as comunicacións externas. |


**Canal de reporte interno:** [email / teléfono / sistema de tickets]  
**Horario de atención:** [horario laboral / 24x7]  
**Escalado de urxencia:** [email / teléfono]

---

## 3. Diagrama de fluxo do procedemento


[Detección de evento anómalo]
         │
         ▼
[¿É un incidente de seguridade?]
    │              │
   NON             SI
    │              │
[Pechar]    [CLASIFICAR nivel e tipo]
                   │
                   ▼
         [CONTER o dano]
                   │
                   ▼
         [ERRADICAR a causa]
                   │
                   ▼
         [RECUPERAR o servizo]
                   │
                   ▼
     [Documentar LECCIÓNS APRENDIDAS]
                   │
                   ▼
      [¿Obriga a notificar á AEPD / INCIBE?]
          │                    │
         NON                   SI
          │                    │
       [Pechar]        [Notificar en prazo]

---

## 4. Criterios de notificación externa

> Só aplicable se hai datos persoais de clientes comprometidos ou se o
> impacto supera o nivel Alto.

| Situación | A quen notificar | Prazo |
|---|---|---|
| Brecha de datos persoais | AEPD | 72 horas dende a detección |
| Incidente que afecta a clientes | Clientes afectados | O antes posible |
| Incidente crítico (empresa privada) | INCIBE-CERT | Recomendado (non sempre obrigatorio) |

---





## 5. Rexistro de incidentes

> Cada incidente debe quedar rexistrado coa seguinte ficha.


## Incidente 1: O ransomware do luns pola mañá

| Campo | Información do incidente |
|---|---|
| **ID do incidente** | INC-2026-001 |
| **Data e hora de detección** | Luns, ás 08:47 h |
| **Detectado por** | Laura, técnica de soporte |
| **Descrición inicial** | O equipo de Laura presenta todos os ficheiros coa extensión `.locked` e unha nota que esixe 2.000 € en Bitcoin para recuperar os datos. Compróbase que tamén foi cifrado un cartafol compartido da rede que contén proxectos de clientes. O servidor web, situado noutra rede, non parece afectado. |
| **Tipo de incidente** | Ransomware / infección por malware e cifrado de datos. |
| **Nivel de perigosidade** | 🔴 **Crítico.** O risco R09 da análise de riscos está clasificado como crítico. O ataque afectou tanto ao equipo dunha empregada como a un cartafol compartido con proxectos de clientes, comprometendo a dispoñibilidade da información. |
| **Activos afectados** | Equipo de Laura e cartafol compartido de rede con proxectos de clientes. O servidor web non presenta, inicialmente, indicios de afectación. |
| **Primeiras accións e contención** | A acción máis urxente é **illlar inmediatamente o equipo de Laura da rede**, desconectando a conexión de rede para evitar que o ransomware siga propagándose. A continuación, limitar ou desconectar o acceso ao cartafol compartido afectado, comprobar se hai outros equipos infectados e conservar os rexistros e evidencias. |
| **Erradicación e investigación da causa raíz** | Identificar como entrou o ransomware, revisar os rexistros do equipo e da rede e comprobar se outros dispositivos están afectados. Eliminar a infección e verificar que os sistemas están limpos antes de volver conectalos. |
| **Medida da análise de riscos que podería reducir o impacto** | O risco **R09 (ransomware en datos críticos)** propón implementar antivirus, firewall e control de versións. Tamén axudarían as copias de seguridade periódicas previstas para recuperar os datos cifrados. |
| **Data e hora de resolución** | Luns, ás 09:15 h  |
| **Servizos ou datos afectados** | Ficheiros do equipo de Laura e proxectos de clientes almacenados no cartafol compartido. Non se confirma se houbo extracción de información. |
| **Notificación externa** | Cómpre investigar se os ficheiros afectados conteñen datos persoais. Se se confirma unha violación de datos persoais que poida supoñer un risco para os dereitos e liberdades das persoas, deberá notificarse á AEPD no prazo aplicable de 72 horas desde que se teña constancia. Se non hai datos persoais afectados, este incidente por si só non xera esa obriga de notificación á AEPD. |
| **Leccións aprendidas** | Reforzar a protección dos equipos e da rede, comprobar que as copias de seguridade se realizan correctamente e verificar que os equipos infectados poden illarse rapidamente. |
| **Cambios nas políticas ou medidas** | Aplicar as medidas do risco R09: antivirus, firewall e control de versións. Reforzar tamén as copias de seguridade e a súa verificación. |

**Xustificación da perigosidade:** considérase crítico porque o ransomware cifrou información de traballo e datos de proxectos de clientes nun recurso compartido. O feito de que o servidor web non estea afectado limita o alcance coñecido, pero non reduce a gravidade do cifrado dos datos afectados.

## Incidente 2: O email que non debeu enviarse

| Campo | Información do incidente |
|---|---|
| **ID do incidente** | INC-2026-002 |
| **Data e hora de detección** | Xoves, 10 minutos despois do envío do correo (10 h) |
| **Detectado por** | Comercial de Madrid |
| **Descrición inicial** | Un comercial envía por erro a unha empresa (empresa A) un ficheiro Excel que contén o listado completo de prezos e condicións comerciais doutra empresa cliente (empresa B), que é competencia directa da primeira. O comercial detecta o erro aos 10 minutos e avisa ao Responsable de Sistemas. |
| **Tipo de incidente** | Divulgación non autorizada de información confidencial / erro humano no envío de información. |
| **Nivel de perigosidade** | 🟠 **Alto, de maneira provisional.** A información comercial dunha empresa cliente foi enviada a un competidor directo, polo que pode producirse un prexuízo económico ou comercial. |
| **Activos afectados** | Ficheiro Excel con prezos e condicións comerciais da empresa B e confidencialidade da información do cliente. |
| **Primeiras accións e contención** | Contactar inmediatamente coa empresa A para solicitar que non abra, utilice nin reenvíe o ficheiro, que o elimine e que confirme por escrito a eliminación. Avisar ao Responsable de Seguridade e á Dirección, e conservar o correo enviado como evidencia. |
| **Erradicación e investigación da causa raíz** | Comprobar que ficheiro se enviou, que información contiña e quen o recibiu. Investigar por que se seleccionou o destinatario incorrecto e comprobar se o documento foi aberto, descargado ou reenviado. Unha vez enviado e recibido, non se pode garantir a súa retirada técnica do buzón do destinatario. |
| **Medida técnica ou de política que podería evitalo** | Implantar mecanismos de revisión dos destinatarios e dos anexos antes de enviar correos, así como formación e concienciación dos empregados. Tamén sería útil establecer controis para evitar o envío de información confidencial a destinatarios externos non autorizados. |
| **Data e hora de resolución** | 10:30 h |
| **Servizos ou datos afectados** | Información de prezos e condicións comerciais da empresa B. Non se indica que o Excel conteña datos persoais. |
| **Notificación externa** | Informar á empresa B, propietaria da información, do envío accidental. A notificación á AEPD só sería necesaria se o ficheiro tamén contivese datos persoais e a súa divulgación supuxese un risco para os dereitos e liberdades das persoas. |
| **Leccións aprendidas** | Revisar coidadosamente os destinatarios e os documentos adxuntos antes de enviar correos, especialmente cando conteñen información confidencial de clientes. |
| **Cambios nas políticas ou medidas** | Reforzar a formación dos empregados e establecer un procedemento de comprobación dos destinatarios e anexos antes do envío de información confidencial. |

**Xustificación da perigosidade:** considérase alto de maneira provisional porque a información comercial confidencial chegou a unha empresa competidora. A gravidade definitiva dependerá do contido do ficheiro, do uso que faga del o destinatario e das consecuencias para a empresa B.

**Nota:** nos documentos 1.1–1.3 non aparece unha medida específica de prevención do envío accidental de correos. Por iso, no incidente 2, a revisión de destinatarios e anexos é unha proposta de mellora, non unha medida que xa figure expresamente no PDS.


## Incidente 3: Acceso sospeitoso ás 3 da mañá

| Campo | Información do incidente |
|---|---|
| **ID do incidente** | INC-2026-003 |
| **Data e hora de detección** | Venres, ás 20:32 h |
| **Detectado por** | Sistema de monitorización |
| **Descrición inicial** | Detéctase unha sesión VPN activa coas credenciais de Pedro, administrador de sistemas, que está accedendo á base de datos de clientes. Pedro está de vacacións e confirma por teléfono que non está realizando ese acceso. Considérase un posible acceso non autorizado mediante roubo de credenciais. |
| **Tipo de incidente** | Acceso non autorizado / posible roubo de credenciais |
| **Nivel de perigosidade** | 🟠  **Alto**, debido ao uso dunha conta de administrador e ao acceso á base de datos de clientes. Podería elevarse a crítico se se confirma unha filtración ou extracción de datos. |
| **Activos afectados** | Conta de administrador de Pedro, acceso VPN e base de datos de clientes. |
| **Primeiras accións (primeiros 5 minutos)** | 1. Revogar ou interromper inmediatamente a sesión VPN sospeitosa. 2. Bloquear temporalmente a conta de Pedro e impedir novos accesos. 3. Avisar ao Departamento de TI e ao Responsable de Seguridade. 4. Gardar os rexistros da VPN e da base de datos como evidencias, sen borralos nin modificalos. |
| **Contención** | Manter bloqueada a conta ata comprobar que é segura, revisar outras sesións activas e limitar temporalmente o acceso á base de datos ás contas autorizadas. |
| **Erradicación e investigación da causa raíz** | Restablecer as credenciais de Pedro e comprobar que non existen accesos ou sesións non autorizadas. Investigar os rexistros de conexión VPN, os intentos de autenticación e os accesos á base de datos para determinar a orixe, duración e alcance do acceso. Revisar tamén se as credenciais puideron obterse mediante phishing ou outro método de roubo. |
| **Medida da análise de riscos que podería impedilo** | A medida asociada ao **R11 (roubo de credenciais)**: establecer requisitos de contrasinais e autenticación multifactor (MFA). A análise de riscos contempla esta salvagarda, e a política de seguridade establece MFA obrigatorio para o acceso VPN e a administración de sistemas. |
| **Data e hora de resolución** | Venres, ás 20:45  |
| **Servizos ou datos afectados** | Base de datos de clientes. Non se confirma neste momento se houbo consulta, modificación ou extracción de información. |
| **Notificación externa** | Informar sobre o acceso non autorizado. Comprobar e informar se houbo unha filtración de datos |
| **Leccións aprendidas** | É fundamental que o MFA sexa estritamente obrigatorio para todas as contas privilexiadas e accesos VPN sen excepción. A monitorización e alertas automáticas en tempo real demostraron ser cruciais para cortar o incidente rapidamente. |
| **Cambios nas políticas ou medidas** | Reforzar a aplicación da medida R11 mediante o cumprimento efectivo dos requisitos de contrasinais e da autenticación multifactor (MFA), especialmente nas contas administrativas e nos accesos VPN. Revisar os procedementos de monitorización para prestar especial atención aos accesos de contas privilexiadas fóra do horario habitual e establecer a revisión dos rexistros da VPN e da base de datos ante calquera actividade sospeitosa.  |

