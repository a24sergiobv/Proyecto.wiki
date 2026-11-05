# Políticas de Seguridade — TechFlow Solutions S.L.

## Táboa de selección e xustificación

| Nº | Política | Risco(s) que mitiga | Público obxectivo | Ligazón/Anexo |
|---|---|---|---|---|
| P01 | Política de contrasinais e autenticación | R02 | Todos os empregados | Anexo A |
| P02 | Política de copias de seguridade | R0X | Dpto. TI | Anexo B |
| P03 | Política de uso da rede corporativa | R03 | Todos os empregados | Anexo C |
| P04 | Política de desenvolvemento seguro de aplicacións | R01 (inxección na aplicación web), R03 (inxección na base de datos) | Desenvolvedores e persoal de TI | Anexo D |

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
Versión 1.0 | Data: [data] | Aprobado por: [cargo]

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
- Prohibido reutilizar os últimos **5 contrasinais**

### 4.2 Caducidade e renovación
- Os contrasinais caducan cada **[X] días**
- O sistema avisará con **[X] días** de antelación
- En caso de sospeita de compromiso, cámbiase de forma inmediata

### 4.3 Autenticación multifactor (MFA)
- **Obrigatorio** para: acceso VPN, correo corporativo, administración de sistemas
- **Recomendado** para: calquera sistema con acceso a datos de clientes
- Método aprobado: [aplicación de autenticación TOTP / tarxeta intelixente / outro]

### 4.4 Xestión de contrasinais
- Está **prohibido** compartir contrasinais entre usuarios
- Está **prohibido** anotálos en papel ou en documentos sen cifrar
- Recoméndase o uso dun xestor de contrasinais corporativo: [nome]

### 4.5 Contas de administración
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