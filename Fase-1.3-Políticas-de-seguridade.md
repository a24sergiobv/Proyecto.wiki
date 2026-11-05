# Políticas de Seguridade — TechFlow Solutions S.L.

## Táboa de selección e xustificación

| Nº | Política | Risco(s) que mitiga | Público obxectivo | Ligazón/Anexo |
|---|---|---|---|---|
| P01 | Política de contrasinais e autenticación | R02 | Todos os empregados | Anexo A |
| P02 | Política de copias de seguridade | R0X | Dpto. TI | Anexo B |
| P03 | Política de uso da rede corporativa | R03 | Todos os empregados | Anexo C |
| P04 | Política de desenvolvemento seguro de aplicacións | R01 (inxección na aplicación web), R03 (inxección na base de datos) | Desenvolvedores e persoal de TI | Anexo D |
| P05 | Política de control de accesos e traballo remoto | R07 (sniffing), R10 (filtración de datos), R11 (roubo de credenciais) | Todos os empregados; administración a cargo de TI | Anexo E |
| P06 | Política de seguridade de equipos e actualizacións | R08 (malware), R09 (ransomware), R10 (filtración de datos) | Todos os empregados; administración a cargo de TI | Anexo F |
| P07 | Política de monitorización e xestión de incidentes | R02 (DDoS), R05 (phishing), R08 (malware), R09 (ransomware), R10 (filtración de datos) | Departamento de TI e Responsable de Seguridade | Anexo G |
| P08 | Política de formación e concienciación en ciberseguridade | R05 (phishing), R08 (malware), R11 (roubo de credenciais) | Todos os empregados | Anexo H |


---

## Estrutura mínima de cada política

Cada política que redactedes/adaptedes debe incluír:

1. **Obxectivo**: que protexe esta política e por que existe
2. **Alcance**: a quen aplica (todos, só TI, só directivos...)
3. **Responsable**: quen é o dono da política e quen vela polo seu cumprimento
4. **Normas**: as regras concretas (que SE DEBE facer e que NON SE DEBE facer)
5. **Consecuencias do incumprimento**: que pasa se non se cumpre
6. **Revisión**: con que frecuencia se revisa e quen a aproba

# Política de Contrasinais e Autenticación
**TechFlow Solutions S.L.**  
Versión 1.0 | Data: 05/11/26 | Aprobado por: Dirección

---

## 1. Obxectivo
Establecer os requisitos mínimos de complexidade e xestión de contrasinais
para o acceso aos sistemas de TechFlow, reducindo o risco de acceso
non autorizado por credenciais comprometidas.

## 2. Alcance
Esta política aplica a **todos os empregados, colaboradores e provedores**
que dispoñan de credenciais de acceso a calquera sistema de TechFlow.

## 3. Responsable
O **Responsable de Sistemas** é o dono desta política. A dirección
apróbaa. Todos os empregados son responsables do seu cumprimento.

## 4. Normas

### 4.1 Requisitos de contrasinal
- Lonxitude mínima: **12 caracteres**
- Debe conter: maiúsculas, minúsculas, números e polo menos un símbolo especial
- Prohibido usar: nome da empresa, ano actual, secuencias simples (1234, abcd)

### 4.2 Autenticación multifactor (MFA)
- **Obrigatorio** para: acceso VPN, correo corporativo, administración de sistemas
- **Recomendado** para: calquera sistema con acceso a datos de clientes
- Método aprobado: Cisco Duo

### 4.3 Xestión de contrasinais
- Está **prohibido** compartir contrasinais entre usuarios
- Está **prohibido** anotálos en papel ou en documentos sen cifrar
- Recoméndase o uso dun xestor de contrasinais corporativo: Bitwarden

### 4.4 Contas de administración
- As contas con privilexios de administrador só se usarán para tarefas
  que o requiran, nunca para o traballo diario
- Revisaranse trimestralmente as contas activas e eliminaranse
  as dos empregados que xa non están na empresa

## 5. Consecuencias do incumprimento
O incumprimento desta política poderá dar lugar a medidas disciplinarias
segundo o convenio colectivo aplicable e, en casos graves, á revogación
do acceso aos sistemas.

## 6. Revisión
Esta política revisarase **anualmente** ou tras calquera incidente de
seguridade relacionado con credenciais.

# Anexo B — Política de Copias de Seguridade e Recuperación

## 1. Obxectivo

Garantir a dispoñibilidade, integridade e recuperación dos datos e sistemas da empresa ante fallos técnicos, erros humanos, ataques de ransomware, eliminación accidental ou calquera outro incidente que poida provocar unha perda de información.

## 2. Alcance

Aplícase a todos os servidores, bases de datos, documentos de proxectos, contratos, código fonte, información de clientes e demais datos necesarios para o funcionamento da empresa.

## 3. Responsable

O Departamento de TI será responsable de configurar, executar e verificar as copias de seguridade. O Responsable de Seguridade supervisará o cumprimento da política e a Dirección aprobará os recursos necesarios.

## 4. Normas

### 4.1 Realización das copias

- Realizaranse copias de seguridade **diarias** dos datos críticos.
- As copias deberán incluír, como mínimo, as bases de datos de clientes, os datos de proxectos, os contratos, o código fonte e os ficheiros dos servidores.
- Establecerase un calendario de copias e un rexistro das operacións realizadas.
- As copias deberán almacenarse nunha localización distinta da dos datos orixinais.

### 4.3 Verificación e recuperación

- As copias comprobaranse semanalmente para verificar que se realizaron correctamente.
- Realizaranse probas de restauración, como mínimo, cada tres meses.
- Documentarase o resultado das probas e calquera erro detectado.
- En caso de perda de datos, TI iniciará o procedemento de recuperación e informará ao Responsable de Seguridade.

### 4.4 Retención

Como criterio inicial, establecerase a seguinte retención, que deberá adaptarse ás necesidades de negocio, aos contratos e ás obrigas legais:

- Copias diarias: 30 días.
- Copias semanais: 12 semanas.
- Copias mensuais: 12 meses.

Cando existan obrigas legais ou contractuais específicas, prevalecerán os períodos de conservación correspondentes.

## 5. Consecuencias do incumprimento

A falta de realización ou verificación das copias deberá comunicarse inmediatamente ao Responsable de Sistemas. O incumprimento poderá dar lugar á retirada de permisos sobre os sistemas de backup e ás medidas disciplinarias que correspondan.

## 6. Revisión

Revisarase anualmente e despois de calquera incidente que provoque perda de datos ou interrupción dun servizo. O Departamento de TI proporá os cambios e a Dirección aprobará a política.

# Anexo C — Política de Uso e Seguridade da Rede Corporativa
TechFlow Solutions S.L.
Versión: 1.0 | Data: 05/11/2026 | Aprobación: Dirección
## 1. Obxectivo

Regular o uso da rede corporativa e establecer medidas para protexer as comunicacións, evitar accesos non autorizados e reducir os riscos de intrusión, sniffing, malware e ataques de denegación de servizo.

## 2. Alcance

Aplícase a todos os empregados, colaboradores e provedores que se conecten á rede de TechFlow, tanto desde Santiago como desde Madrid ou outras localizacións autorizadas.

## 3. Responsable

O Departamento de TI será responsable da configuración, administración e protección da rede. O Responsable de Seguridade supervisará o cumprimento das medidas.

## 4. Normas

### 4.1 Segmentación da rede

- A rede corporativa deberá estar segmentada mediante VLANs segundo os departamentos e os servizos.
- A rede WiFi de visitantes deberá estar separada da rede interna.
- Os visitantes non poderán acceder a servidores, equipos internos nin información corporativa.
- Os accesos entre VLANs estarán limitados mediante regras de firewall.

### 4.2 Protección perimetral

- Toda a rede corporativa deberá estar protexida por un firewall.
- O firewall bloqueará o tráfico non autorizado e permitirá unicamente os servizos necesarios.
- Deberanse revisar periodicamente as regras de acceso.
- Implantarase unha solución de protección fronte a ataques DDoS, mediante un servizo do provedor, CDN ou solución perimetral adecuada á infraestrutura.

### 4.3 Comunicacións seguras

- Está prohibido utilizar Telnet ou outros protocolos que transmitan credenciais sen cifrar.
- Para a administración remota utilizaranse protocolos seguros, como SSH.
- Para conectar a sede de Madrid coa rede da empresa utilizarase unha VPN cifrada.
- Os usuarios deberán evitar conectarse a redes WiFi públicas sen empregar a VPN corporativa.

### 4.4 Direccións IP e dispositivos

- As direccións IP deberán estar documentadas e xestionadas de forma centralizada mediante DHCP ou mecanismos equivalentes.
- TI manterá un inventario dos dispositivos conectados á rede.
- Non se permitirá conectar dispositivos descoñecidos sen autorización.
- Os equipos que presenten comportamentos sospeitosos poderán ser illados da rede.

### 4.5 Uso da rede

- Non se permite acceder a recursos ou sistemas para os que non se teñan permisos.
- Está prohibido realizar escaneos, probas de intrusión ou capturas de tráfico sen autorización expresa de TI.
- Non se deberán descargar programas ou ficheiros de procedencia sospeitosa.
- Os usuarios deberán comunicar calquera anomalía na conexión ou actividade de rede.

## 5. Consecuencias do incumprimento

Os dispositivos ou contas que incumpran esta política poderán ser desconectados ou bloqueados temporalmente. Os incumprimentos graves poderán dar lugar a medidas disciplinarias e á comunicación do incidente ao Responsable de Seguridade.

## 6. Revisión

A política revisarase anualmente e tras cambios importantes na infraestrutura de rede ou incidentes de seguridade. O Responsable de Sistemas realizará a revisión técnica e a Dirección aprobará os cambios.

# **Anexo D — Política de Desenvolvemento Seguro de Aplicacións**

**TechFlow Solutions S.L.****
****Versión:** 1.0 | **Data:** 05/11/2026 | **Aprobación:** Dirección

## **1. Obxectivo**

Garantir que o software desenvolvido e mantido por TechFlow se constrúa seguindo boas prácticas de seguridade, evitando vulnerabilidades que poidan permitir ataques contra as aplicacións web ou as bases de datos.

## **2. Alcance**

Aplícase a todos os desenvolvedores, responsables técnicos, administradores de bases de datos e provedores externos que participen no desenvolvemento ou mantemento das aplicacións da empresa.

## **3. Responsable**

O Responsable de Desenvolvemento, en coordinación co Departamento de TI e co Responsable de Seguridade, será o encargado de implantar e supervisar esta política.

## **4. Normas**

### **4.1 Desenvolvemento seguro**

- O código deberá seguir boas prácticas de programación segura.
- Validaranse todos os datos introducidos polos usuarios.
- Deberanse utilizar consultas parametrizadas ou mecanismos equivalentes para evitar inxeccións SQL.
- As saídas das aplicacións deberán codificarse adecuadamente para reducir o risco de ataques XSS.
- Non se deberán incluír contrasinais, claves API ou outros segredos directamente no código fonte.

### **4.2 Revisión e probas**

- O código deberá revisarse antes de incorporarse á versión de produción.
- Realizaranse probas de seguridade sobre as aplicacións, especialmente nas funcións que procesen datos de clientes.
- Empregaranse ferramentas de análise estática e dinámica de código cando sexa posible.
- As vulnerabilidades críticas deberán solucionarse antes de publicar unha nova versión.
- As actualizacións importantes deberán probarse nun ambiente separado do de produción.

### **4.3 Protección das bases de datos**

- As bases de datos non deberán estar expostas directamente a Internet.
- O acceso estará limitado aos servizos e usuarios autorizados.
- Os permisos das aplicacións sobre a base de datos limitaranse ás operacións necesarias.
- Non se utilizarán datos reais de clientes en ambientes de proba, salvo autorización e aplicación das medidas de protección correspondentes.

### **4.4 Xestión do código fonte**

- O código fonte almacenarase en repositorios corporativos con control de acceso.
- Os cambios deberán quedar rexistrados e asociados a un usuario.
- Manteranse versións anteriores para facilitar a recuperación ante erros.
- A información sensible incluída accidentalmente nos repositorios deberá retirarse e tratarse como posible incidente de seguridade.

## **5. Consecuencias do incumprimento**

O código que non cumpra os requisitos de seguridade non poderá pasar a produción ata que se corrixan as vulnerabilidades. Poderanse suspender os permisos de publicación dos usuarios que incumpran reiteradamente esta política.

## **6. Revisión**

Revisarase anualmente e cando se detecten novas vulnerabilidades relevantes ou se incorporen tecnoloxías de desenvolvemento. A aprobación corresponderá á Dirección.

# **Anexo E — Política de Control de Accesos e Traballo Remoto**

**TechFlow Solutions S.L.****
****Versión:** 1.0 | **Data:** 05/11/2026 | **Aprobación:** Dirección

## **1. Obxectivo**

Garantir que cada usuario acceda unicamente aos sistemas e datos necesarios para realizar as súas funcións, reducindo o risco de accesos indebidos e filtración de información.

## **2. Alcance**

Aplícase a todos os empregados, colaboradores, administradores e provedores que accedan aos recursos informáticos de TechFlow, tanto presencialmente como en remoto.

## **3. Responsable**

O Departamento de TI será responsable de crear, modificar e eliminar contas e permisos. Recursos Humanos deberá comunicar as altas, baixas e cambios de funcións. O Responsable de Seguridade supervisará o cumprimento.

## **4. Normas**

### **4.1 Principio de mínimo privilexio**

- Cada usuario terá unicamente os permisos necesarios para o seu traballo.
- Os permisos concederanse mediante autorización do responsable correspondente.
- Non se utilizarán contas compartidas, salvo excepción técnica xustificada e documentada.
- Os permisos revisaranse trimestralmente e cando unha persoa cambie de posto ou función.

### **4.2 Alta e baixa de usuarios**

- As novas contas deberán ser autorizadas antes de seren creadas.
- Cando un empregado abandone a empresa, a súa conta deberá desactivarse de forma inmediata.
- Cando un usuario cambie de función, revisaranse os seus permisos e retiraranse os que xa non necesite.
- As contas inactivas deberán revisarse e desactivarse cando non estean xustificadas.

### **4.3 Acceso remoto**

- O acceso remoto á rede corporativa realizarase exclusivamente mediante VPN autorizada.
- Está prohibido utilizar Telnet ou conexións sen cifrar.
- Os usuarios remotos deberán utilizar preferentemente os equipos corporativos proporcionados pola empresa.
- O acceso desde dispositivos persoais estará restrinxido ao correo corporativo e aos servizos expresamente autorizados.
- As conexións remotas deberán utilizar MFA.

### **4.4 Protección da información**

- Os datos de clientes, contratos e proxectos só serán accesibles para o persoal autorizado.
- Está prohibido copiar información corporativa a dispositivos persoais ou servizos externos non aprobados.
- Os documentos sensibles deberán almacenarse nos espazos corporativos autorizados.
- Os usuarios deberán bloquear a sesión cando abandonen o posto de traballo.

## **5. Consecuencias do incumprimento**

Poderanse retirar os permisos ou bloquear as contas que incumpran esta política. Os accesos indebidos ou as filtracións de información deberán comunicarse ao Responsable de Seguridade e poderán dar lugar a medidas disciplinarias.

## **6. Revisión**

Revisarase anualmente e cando se produzan cambios na estrutura organizativa, nos sistemas de autenticación ou no modelo de traballo remoto.

# Anexo F — Política de Seguridade de Equipos e Actualizacións

**TechFlow Solutions S.L.**
**Versión:** 1.0 | **Data:** 05/11/2026 | **Aprobación:** Dirección

## 1. Obxectivo

Protexer os equipos de usuario e os servidores fronte a malware, ransomware e vulnerabilidades derivadas de software desactualizado ou dunha configuración insegura.

## 2. Alcance

Aplícase a todos os ordenadores, portátiles, servidores e dispositivos corporativos utilizados por TechFlow.

## 3. Responsable

O Departamento de TI será responsable de configurar, actualizar e supervisar os equipos. Todos os empregados deberán cumprir as normas de uso e comunicar as incidencias.

## 4. Normas

### 4.1 Protección dos equipos

- Todos os equipos deberán contar cunha solución antivirus ou EDR aprobada por TI.
- Deberá estar activado o firewall local dos equipos.
- Os sistemas de protección deberán permanecer actualizados e activos.
- Os usuarios non poderán desactivar o antivirus, o firewall nin outras medidas de seguridade.

### 4.2 Actualizacións e parches

- Os sistemas operativos e aplicacións deberán manterse actualizados.
- TI establecerá un procedemento centralizado de actualizacións.
- As vulnerabilidades críticas deberán corrixirse con prioridade.
- Antes de instalar actualizacións importantes en servidores, realizaranse probas e copias de seguridade cando sexa necesario.
- Os usuarios non deberán atrasar indefinidamente as actualizacións solicitadas por TI.

### 4.3 Cifrado e protección física

- Os discos dos equipos portátiles deberán estar cifrados mediante BitLocker ou unha solución equivalente aprobada.
- As claves de recuperación deberán almacenarse de forma segura e estar dispoñibles para TI.
- Os equipos deberán bloquearse automaticamente tras un período de inactividade.
- Os dispositivos perdidos ou roubados deberán comunicarse inmediatamente.

### 4.4 Administración dos sistemas

- TI manterá un rexistro dos sistemas operativos, versións de software e servizos activos nos servidores.
- Eliminaranse os servizos e aplicacións que non sexan necesarios.
- Limitaranse os privilexios de administrador nos equipos dos usuarios.
- As configuracións críticas deberán documentarse.

## 5. Consecuencias do incumprimento

Os equipos que non cumpran os requisitos poderán ser illados da rede ata que se corrixan as deficiencias. A instalación de software non autorizado ou a desactivación das medidas de seguridade poderá dar lugar á retirada de permisos.

## 6. Revisión

Revisarase anualmente e tras incidentes relacionados con malware, ransomware ou vulnerabilidades. O Departamento de TI realizará as revisións técnicas.

# **Anexo G — Política de Monitorización e Xestión de Incidentes**

**TechFlow Solutions S.L.****
****Versión:** 1.0 | **Data:** 05/11/2026 | **Aprobación:** Dirección

## **1. Obxectivo**

Establecer un procedemento para detectar, rexistrar, analizar e responder a incidentes de seguridade, reducindo o impacto sobre os sistemas e os datos da empresa.

## **2. Alcance**

Aplícase aos servidores, aplicacións, redes, equipos de usuario e servizos corporativos. Todos os empregados deberán comunicar os incidentes ou comportamentos sospeitosos que detecten.

## **3. Responsable**

O Responsable de Seguridade coordinará a resposta aos incidentes. O Departamento de TI realizará as actuacións técnicas de detección, contención e recuperación. A Dirección será informada dos incidentes graves.

## **4. Normas**

### **4.1 Monitorización**

- Deberase monitorizar o estado dos servidores, servizos e dispositivos conectados á rede.
- Rexistraranse os accesos aos sistemas, os intentos de autenticación e os eventos relevantes.
- Deberase prestar especial atención a actividades anómalas, intentos de acceso non autorizado, tráfico sospeitoso e posibles infeccións por malware.
- Os rexistros deberán protexerse fronte a modificacións ou eliminacións non autorizadas.
- A monitorización deberá respectar a normativa de protección de datos e os principios de proporcionalidade e limitación de acceso.

### **4.2 Comunicación de incidentes**

- Todo empregado deberá comunicar inmediatamente calquera sospeita de phishing, malware, roubo de credenciais ou perda de información.
- Os incidentes comunicaranse ao Departamento de TI ou ao Responsable de Seguridade.
- Non se deberán borrar ficheiros, rexistros ou mensaxes que poidan servir como evidencia.
- Os empregados non deberán intentar solucionar por conta propia incidentes técnicos graves sen autorización.

### **4.3 Resposta aos incidentes**

O procedemento de resposta incluirá as seguintes fases:

1. **Detección:** identificar a actividade sospeitosa.
2. **Rexistro:** documentar a data, o sistema afectado e a información dispoñible.
3. **Contención:** illar equipos ou contas comprometidas cando sexa necesario.
4. **Análise:** determinar a orixe, o alcance e o impacto do incidente.
5. **Recuperación:** restaurar os servizos e os datos afectados.
6. **Post-Incidente:** documentar as causas e adoptar medidas para evitar que se repita.

### **4.4 Notificación**

- Os incidentes que poidan afectar a datos persoais deberán comunicarse sen demora ao responsable correspondente para avaliar as obrigas de notificación previstas na normativa de protección de datos.
- Os incidentes graves que afecten á continuidade dos servizos deberán comunicarse á Dirección.
- Manterase un rexistro actualizado dos incidentes e das medidas adoptadas.

## **5. Consecuencias do incumprimento**

A ocultación intencionada dun incidente ou a eliminación non autorizada de evidencias poderá dar lugar a medidas disciplinarias. O persoal deberá colaborar na investigación e resolución dos incidentes.

## **6. Revisión**

Revisarase anualmente e despois de cada incidente grave. O Responsable de Seguridade será o encargado de actualizar o procedemento e a Dirección aprobará os cambios.

# **Anexo H — Política de Formación e Concienciación en Ciberseguridade**

**TechFlow Solutions S.L.****
****Versión:** 1.0 | **Data:** 05/11/2026 | **Aprobación:** Dirección

## **1. Obxectivo**

Mellorar os coñecementos dos empregados sobre ciberseguridade e reducir os incidentes provocados por erros humanos, especialmente os ataques de phishing, a divulgación de credenciais e a execución de ficheiros maliciosos.

## **2. Alcance**

Aplícase a todos os empregados, incluído o persoal directivo, o Departamento de TI e os administradores de sistemas. Tamén se aplicará aos colaboradores externos cando teñan acceso aos recursos corporativos.

## **3. Responsable**

O Responsable de Seguridade organizará as actividades de formación, coa colaboración de Recursos Humanos e do Departamento de TI. A Dirección facilitará os recursos necesarios.

## **4. Normas**

### **4.1 Formación inicial e periódica**

- Todos os empregados recibirán formación básica de ciberseguridade ao incorporarse á empresa.
- Realizarase, como mínimo, unha sesión de concienciación cada seis meses.
- O persoal de TI e os administradores recibirán formación específica sobre ameazas técnicas e protección dos sistemas.
- A asistencia ás formacións obrigatorias deberá quedar rexistrada.

### **4.2 Prevención do phishing**

- Os empregados deberán comprobar a identidade do remitente antes de abrir ligazóns ou anexos sospeitosos.
- Non deberán facilitar contrasinais nin códigos MFA por correo electrónico ou mensaxería.
- Deberán comunicar as mensaxes sospeitosas ao Departamento de TI.
- Non se deberán descargar ficheiros de procedencia descoñecida.

### **4.3 Boas prácticas**

- Os empregados deberán utilizar contrasinais seguros e MFA.
- Non compartirán contas nin credenciais.
- Bloquearán os equipos cando se ausenten do posto.
- Deberán cumprir as políticas de acceso, uso da rede e protección da información.
- Comunicarán inmediatamente calquera perda de dispositivos ou sospeita de infección.

### **4.4 Comprobación da eficacia**

- Poderán realizarse simulacións controladas de phishing para avaliar o nivel de concienciación.
- Os resultados utilizaranse para identificar necesidades de formación, non para fomentar prácticas de ocultación de incidentes.
- Documentaranse as actividades realizadas e o nivel de participación.

## **5. Consecuencias do incumprimento**

A falta de asistencia a formacións obrigatorias poderá comunicarse a Recursos Humanos. As condutas que supoñan un incumprimento das normas de seguridade poderán dar lugar ás medidas disciplinarias correspondentes.

## **6. Revisión**

Revisarase anualmente e cando se identifiquen novas ameazas que requiran formación específica.


