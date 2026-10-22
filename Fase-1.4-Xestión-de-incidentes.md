# Procedemento de Xestión de Incidentes de Seguridade
**TechFlow Solutions S.L.**  
Versión 1.0 | Data: [data]

---

## 1. Obxectivo e alcance
Este procedemento define como TechFlow detecta, clasifica, contén,
erradica e aprende dos incidentes de seguridade. Aplica a todos os
empregados e sistemas da organización.

---

## 2. Roles e responsabilidades

| Rol | Responsabilidade |
|---|---|
| **Calquera empregado** | Detectar e reportar incidentes sospeitosos |
| **Responsable de Sistemas** | Clasificar, coordinar a resposta técnica e documentar |
| **Dirección** | Tomar decisións en incidentes críticos, aprobar comunicacións externas |
| **[Engadir se procede]** | [...] |

**Canal de reporte interno:** [email / teléfono / sistema de tickets]  
**Horario de atención:** [horario laboral / 24x7]  
**Escalado de urxencia:** [como se contacta fóra de horario]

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

### Ficha de incidente

| Campo | Valor |
|---|---|
| **ID do incidente** | INC-[ano]-[número] |
| **Data e hora de detección** | |
| **Detectado por** | |
| **Descrición inicial** | |
| **Tipo de incidente** | |
| **Nivel de perigosidade** | 🔵 Baixo / 🟡 Medio / 🟠 Alto / 🔴 Crítico |
| **Activos afectados** | |
| **Accións de contención** | |
| **Accións de erradicación** | |
| **Data e hora de resolución** | |
| **Servizos/datos afectados** | |
| **Notificación externa necesaria** | Si / Non — A quen: |
| **Leccións aprendidas** | |
| **Cambios en políticas ou medidas** | |
