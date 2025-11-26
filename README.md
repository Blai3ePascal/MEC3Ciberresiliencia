# CISO Command Center – 1 Year Campaign

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Estado](https://img.shields.io/badge/Estado-Beta%20did%C3%A1ctica-brightgreen)
![Rol](https://img.shields.io/badge/Rol-CISO%20Simulator-critical)
![Tecnolog%C3%ADa](https://img.shields.io/badge/Stack-HTML%2FCSS%2FJavaScript%2FChart.js-informational)
![Persistencia](https://img.shields.io/badge/Storage-localStorage-blueviolet)

> **Objetivo:** simular un año de trabajo de un **CISO** gestionando la salud de una infraestructura, el **SLA**, el **presupuesto** y distintas **amenazas**, tomando decisiones tácticas día a día con herramientas, inversiones de **OpEx** y una postura de seguridad ajustable.

---

## Índice

1. [Descripción del simulador y del código (ES)](#1-descripción-del-simulador-y-del-código-es)  
2. [Cómo usar la mecánica en el aula (ES)](#2-cómo-usar-la-mecánica-en-el-aula-es)  
3. [Objetivos didácticos (ES)](#3-objetivos-didácticos-es)  
4. [Resolución sugerida / guía docente (ES)](#4-resolución-sugerida--guía-docente-es)  
5. [Exercise overview (EN)](#5-exercise-overview-en)  
6. [How to use the exercise in class (EN)](#6-how-to-use-the-exercise-in-class-en)  
7. [Learning goals (EN)](#7-learning-goals-en)  
8. [Suggested instructor walkthrough (EN)](#8-suggested-instructor-walkthrough-en)  
9. [Licencia](#9-licencia)  
10. [Glosario de términos](#10-glosario-de-términos)  

---

## 1. Descripción del simulador y del código (ES)

### 1.1. Arquitectura técnica

- El recurso es una **single page application (SPA)** en **HTML**, **CSS** y **JavaScript**.  
- Carga dos librerías externas:
  - **Chart.js**: genera dos gráficos de líneas (evolución del **SLA** y de la salud global).  
  - **jsPDF**: preparada para futuras extensiones de exportación a **PDF** (no se usa aún en la lógica principal).  
- Emplea un objeto global `Config` y un objeto `Game` para representar el **estado de juego**:
  - Duración fija de la campaña: `365` días.  
  - Presupuesto inicial: `120k`.  
  - Número de **assets / nodos** simulados: `40`.  
  - Parámetros como **decay** (desgaste) y clave de **localStorage** (`ciso_campaign_save_v1`).  
- El estado se persiste en el navegador mediante **localStorage**, de modo que la campaña continúa al recargar la página.  
- La interfaz está maquetada como un **dashboard** de tres columnas con:
  - Panel de controles (izquierda).  
  - Mapa de nodos tipo **heatmap** y gráficos (centro/inferior).  
  - Bitácora y alertas (derecha).  

### 1.2. Interfaz principal y paneles

**Cabecera – KPIs globales**

- Zona superior con marca “CISO COMMAND CENTER – 1 YEAR CAMPAIGN”.  
- Indicadores clave (**KPI**):
  - **SALUD** media de todos los nodos (0–100%).  
  - **SLA** acumulado (porcentaje de servicio mantenido).  
  - **PRESUPUESTO** disponible (en miles: `120k`, `90k`, etc.).  
  - Día actual de la campaña (`Día 1/365`, `Día 120/365`, …).  
- Botones rápidos:
  - Cambio de **tema** visual (`dark`, `solarized`, `eclipse`).  
  - Acceso a **AYUDA / glosario** contextual.

**Columna izquierda – Decisiones del CISO**

1. **Postura de Seguridad (GOMA vs TIZA)**  
   - Un **slider** (`policy-slider`) define `Game.rigidity` (0–1).  
   - Tres modos lógicos:
     - **GOMA (Flexible)**: menos desgaste de **CPU**, pero **WAF** permisivo y propagación viral alta.  
     - **EQUILIBRADO**: compromiso entre rendimiento y seguridad.  
     - **TIZA (Rígido)**: **WAF** estricto, contención de virus, más desgaste de **hardware / CPU**.  
   - Un recuadro explicativo se actualiza dinámicamente para que el alumnado vea pros y contras.

2. **Cinturón de Herramientas (acciones tácticas)**  
   Cuatro botones seleccionables que después se aplican sobre nodos del mapa:

   - **Parchear (Patch)**  
     - Coste: `100`.  
     - Uso: sobre nodo **sano o degradado**, no sobre **legacy** duro ni **caído**.  
     - Efecto: recupera salud (cura **degradación** lógica).  

   - **Renovar (Refresh)**  
     - Coste: `1000`.  
     - Uso: sobre nodo en funcionamiento.  
     - Efecto: lo deja como nuevo (100% salud), pensado para equipos **Legacy**.  

   - **Segmentar (Segment)**  
     - Coste: `300`.  
     - Efecto: marca el nodo como **segmentado**, reforzando su aislamiento lógico y ayudando a contener **virus / ransomware**.  

   - **Reiniciar (Reboot)**  
     - Coste: `200`.  
     - Uso: sobre nodo **caído**.  
     - Efecto: lo devuelve al servicio con salud media (50%), simulando un **reboot** de emergencia.

3. **Inversiones Globales (OpEx)**  
   Botones tipo inversión con coste inicial + coste mensual (**OpEx**):

   - **Redundancia HA**  
     - Coste inicial: `15k`.  
     - Coste mensual: `+2k/mes`.  
     - Efecto: mitiga impactos de fallos **physical** en nodos envejecidos.  

   - **Backup Continuo**  
     - Coste inicial: `8k`.  
     - Coste mensual: `+1k/mes`.  
     - En la narrativa representa recuperación casi instantánea frente a corrupción de datos o **ransomware**.  

   - **Threat Intel**  
     - Coste inicial: `5k`.  
     - Coste mensual: `+1k/mes`.  
     - Efecto en código: reduce la probabilidad de eventos de caos aleatorio.  

   - **Formación (Training)**  
     - Coste inicial: `3k`.  
     - Coste mensual: `+500/mes`.  
     - Efecto: reduce el número de nodos afectados cuando un **virus / phishing** tiene éxito.

4. **FINALIZAR DÍA (Turno)**  
   - Botón principal al final de la columna.  
   - Llama a `nextTurn()` y ejecuta toda la lógica de ese día:
     - Desgaste de nodos.  
     - Aplicación de amenazas.  
     - Pago de **OpEx** mensual cuando toca.  
     - Entrada de nuevo presupuesto cada **quarter**.

---

### 1.3. Mapa de nodos y gráficos

**Mapa tipo heatmap**

- Ocupa la parte central, con una **grid** de 8×5 celdas (`grid-container`).  
- Cada celda representa un **node / asset** con:
  - Icono según tipo (`DB`, `WEB`, `API`, `APP`, `AUTH`).  
  - Color por estado:
    - Verde (**Sano**).  
    - Amarillo (**Degradado**).  
    - Naranja (**Legacy**).  
    - Rojo (**Caído**).  
  - Borde resaltado si está **Segmentado**.  
  - Barra de salud (0–100%).  
- Al hacer clic en un nodo:
  - Si no hay herramienta seleccionada: se abre ficha de detalle (tipo, salud, estado, segmentación).  
  - Si hay herramienta seleccionada: se intenta aplicar la acción (parchear, renovar, segmentar, reiniciar) con coste y validaciones de reglas.

**Gráficos de evolución**

- Panel inferior con dos **canvas** de **Chart.js**:
  - **TrafficChart**: muestra la evolución del **SLA (%)** por día.  
  - **EntropyChart**: muestra la evolución de la salud media global.  
- Cada vez que avanza un día:
  - Se añade un nuevo punto a cada gráfico.  
  - Si hay más de 30 días, se descartan los más antiguos (ventana móvil).

---

### 1.4. Mecánica interna de simulación

**Ciclo de un día (`nextTurn`)**

1. **Desgaste de nodos**  
   - Cada nodo no caído pierde salud en función de:
     - Un valor base de degradación (`decayBase`).  
     - La **Postura de Seguridad** (más rigidez = más desgaste).  
     - Un pequeño factor aleatorio.  
     - Penalización o mejora por estar **segmentado**.  
   - Existe probabilidad de **glitch**:
     - Evento aleatorio que quita de 10 a 30 puntos extra de salud a un nodo y genera una entrada de log.

2. **Costes de OpEx mensual**  
   - Cada 30 días se suman los costes mensuales de todas las inversiones activas:
     - Redundancia, Backup, Threat Intel, Training.  
   - El importe se descuenta del **budget** y se registra un evento en la bitácora.

3. **Gestión de amenazas**

   - El simulador mantiene una lista de amenazas previsibles para el día siguiente (**forecast**).  
   - Al cerrar el día:
     - Se decide si esas amenazas se materializan o quedan en “falsa alarma”.  
     - Además, hay probabilidad de una amenaza **chaos** extra, más alta cuanto peor esté la salud media.  
   - Tipos de amenaza (`THREAT_TYPES`):
     - **TRAFFIC**  
       - Ejemplos: `DDoS`, `SQLi`.  
       - Se enfrentan sobre todo a la postura **WAF / TIZA**.  
       - Si superan la defensa, reducen el **SLA** y dañan varios nodos.  
     - **VIRUS**  
       - Ejemplos: `Malware`, `Phishing`.  
       - Se calcula un `defenseScore` por nodo que tiene en cuenta:
         - Salud, rigidez, segmentación y si hay **training** activo.  
       - Si la defensa falla:
         - Infecta varios nodos (la cantidad depende de la rigidez y la formación).  
         - Reduce el **SLA** proporcionalmente.  
     - **PHYSICAL**  
       - Ejemplo: fallo de **hardware** en cluster de discos.  
       - Afecta sobre todo a nodos **Legacy**.  
       - Si hay **Redundancia HA** activa, el impacto se evita; si no, puede derribar un nodo.

4. **Presupuesto y bonus**

   - Cada **quarter (90 días)** se ingresa un extra fijo de presupuesto.  
   - Si el **SLA** se mantiene alto (>90%) existe probabilidad de bonus adicional (10k).  

5. **Resumen diario**

   - Se construye un resumen del día con:
     - Lista de eventos (incidentes, defensas, pagos, bonus).  
     - Valores de **SLA** y salud media.  
     - Panel de **INTELIGENCIA (mañana)** con amenazas previstas y consejos.  
   - Se muestra en una ventana tipo informe.  

6. **Condiciones de fin de campaña**

   - **VICTORIA**: se alcanzan los 365 días sin que el **SLA** caiga por debajo del umbral crítico.  
   - **GAME OVER**: si el **SLA** baja de 90%, se dispara un final de “despido inmediato” y se borra el progreso.

---

## 2. Cómo usar la mecánica en el aula (ES)

1. **Arranque y contexto**  
   - El profesorado abre la página y aparece un mensaje de bienvenida al nuevo **CISO**.  
   - Se explica que hay 365 días de campaña y que el objetivo es mantener salud, **SLA** y presupuesto.

2. **Explicar la cabecera y el mapa**  
   - Revisar con el grupo:
     - Qué significa **SLA**.  
     - Qué representa la **salud** media de la infraestructura.  
     - Cómo leer el día actual (`Día X/365`).  
   - Mostrar el mapa de nodos y la leyenda de colores (Sano, Degradado, Legacy, Caído, Segmentado).

3. **Presentar controles de decisión**  
   - Postura de Seguridad: mover el slider y leer el texto que cambia (**GOMA / EQUILIBRADO / TIZA**).  
   - Cinturón de Herramientas: comentar cuándo usar **Parchear**, **Renovar**, **Segmentar** y **Reiniciar**.  
   - Inversiones globales: explicar la diferencia entre gasto puntual y **OpEx** mensual.

4. **Primer día guiado (Día 1)**  
   - Como docente, sugerir una configuración inicial:
     - Postura EQUILIBRADA.  
     - Adquirir al menos **Formación** o **Threat Intel** (para discutir “personas” vs “tecnología”).  
   - No usar herramientas todavía, sólo observar el resultado de `FINALIZAR DÍA`.

5. **Rutina diaria para el alumnado**

   Para cada día o bloque de días:

   1. Revisar indicadores (SLA, salud, presupuesto).  
   2. Leer la **INTELIGENCIA (mañana)** del resumen anterior.  
   3. Ajustar Postura de Seguridad si hace falta.  
   4. Decidir nuevas inversiones globales (si el presupuesto lo permite).  
   5. Aplicar herramientas sobre:
      - Nodos **Legacy** o muy degradados.  
      - Nodos caídos que convenga levantar.  
      - Nodos que conviene **segmentar** para limitar propagación.  
   6. Pulsar **FINALIZAR DÍA** y analizar lo ocurrido.

6. **Uso de la bitácora diaria (Logs)**  
   - Animar al alumnado a revisar la **BITÁCORA DIARIA Y ALERTAS**:
     - Días con **DDoS** o **SQLi** bloqueados por el **WAF**.  
     - Días con **Malware / Phishing** exitosos y número de nodos infectados.  
     - Impacto de fallos físicos y si la **Redundancia** los ha mitigado.  

7. **Comparación entre grupos**  
   - Dividir la clase en varios equipos de **CISO**.  
   - Cada grupo juega la campaña (o un arco de X días) con estrategias diferentes:  
     - Grupo orientado a **segmentación**.  
     - Grupo que prioriza **formación**.  
     - Grupo “todo tecnología” (Redundancia + Threat Intel, poca formación).  
   - Comparar resultados en términos de **SLA**, salud final y presupuesto restante.

---

## 3. Objetivos didácticos (ES)

1. Entender el rol de un **CISO** más allá de la pura técnica: gestión de riesgo, presupuesto y continuidad de negocio.  
2. Diferenciar entre **acciones tácticas** (herramientas día a día) e **inversiones estructurales** (**OpEx** recurrente).  
3. Comprender la relación entre **Postura de Seguridad** (GOMA/TIZA), rendimiento y exposición a amenazas.  
4. Observar cómo **segmentación**, **formación** y **threat intel** reducen impacto frente a **virus**, **phishing** y ataques de red.  
5. Practicar la lectura de **logs** y métricas (**SLA**, salud media) para tomar decisiones informadas.  
6. Reflexionar sobre **trade-offs** entre seguridad, coste y disponibilidad (por ejemplo, un **WAF** muy rígido vs desgaste de hardware).  
7. Introducir conceptos de **ciberresiliencia** y de “campaña larga” (gestión a 1 año, no sólo reacción a un incidente aislado).

---

## 4. Resolución sugerida / guía docente (ES)

> Propuesta para orientar soluciones sin imponer un único “camino correcto”.

### 4.1. Primer trimestre (Días 1–90)

- Recomendaciones:
  - Mantener Postura en zona **EQUILIBRADA**.  
  - Priorizar **Formación** y, después, **Threat Intel**.  
  - Usar **Parchear** para evitar que nodos pasen de Degradado a **Legacy**.  
  - No abusar del **Reboot**: reiniciar sólo lo imprescindible.  
- Objetivo pedagógico:
  - Que perciban el efecto de la formación y de la inteligencia en la reducción del caos.

### 4.2. Segundo trimestre (Días 91–180)

- A esta altura:
  - Algunos nodos habrán envejecido (**Legacy**).  
  - Habrá ocurrido algún evento **Physical / Hardware**.  
- Recomendaciones:
  - Activar **Redundancia HA** antes de que haya muchos Legacy.  
  - Empezar a **Renovar (Refresh)** los nodos más críticos.  
  - Subir ligeramente la rigidez hacia zona **TIZA** cuando se prevean ataques de tipo **Traffic** (DDoS, SQLi).  
- Discusión sugerida:
  - ¿Es mejor renovar muchos nodos antiguos o invertir primero en Redundancia?

### 4.3. Tercer trimestre (Días 181–270)

- Escenario típico:
  - Presupuesto tensionado por **OpEx** mensual.  
  - Mezcla de amenazas **TRAFFIC**, **VIRUS** y **PHYSICAL**.  
- Recomendaciones:
  - Ajustar la Postura de Seguridad según el forecast diario.  
  - Mantener una base de nodos segmentados en zonas críticas (DB, AUTH).  
  - Usar herramientas con criterio económico (Parchear donde da más beneficio por coste).  
- Objetivo pedagógico:
  - Obligarlos a priorizar: no se puede “curar todo”.

### 4.4. Tramo final (Días 271–365)

- En este punto:
  - Cualquier bajada brusca de salud o incidente fuerte puede llevar el **SLA** por debajo de 90.  
- Recomendaciones:
  - Postura más próxima a **TIZA**, salvo que el desgaste conduzca a demasiados Legacy.  
  - Uso intensivo de **Refresh** en nodos clave para llegar al final con buena salud.  
  - Revisar todas las inversiones activas y su coste de **OpEx** para evitar quedarse sin budget.  
- Cierre:
  - Comparar campañas “conservadoras” (mucho gasto temprano) vs campañas que ahorran y gastan más al final.  
  - Conectar con la idea de planificación anual real en una organización.

---

## 5. Exercise overview (EN)

The **CISO Command Center – 1 Year Campaign** is a **single page application (SPA)** where students play the role of a **CISO** running a 365-day security campaign.

They must:

- Monitor three main **KPIs**: overall health, **SLA** and **budget**.  
- Adjust the **Security Posture** slider (from **GOMA** / flexible to **TIZA** / strict).  
- Use a **tool belt** on individual **nodes** (Patch, Refresh, Segment, Reboot).  
- Decide on global **OpEx** investments (Redundancy HA, Continuous Backup, Threat Intel, Training).  
- Survive waves of:
  - **TRAFFIC** threats (DDoS, SQLi).  
  - **VIRUS** threats (Malware, Phishing).  
  - **PHYSICAL** risks (hardware failures).

The system simulates:

- Daily wear of hardware and services.  
- Random **glitches**.  
- Monthly **OpEx** payments.  
- Quarterly budget injections.  
- Random and forecasted threats, with a final **Game Over** if the **SLA** drops under 90%.

---

## 6. How to use the exercise in class (EN)

1. **Introduce the scenario** (365-day campaign, CISO role, main KPIs).  
2. **Explain the layout**:
   - Header with **SLA**, health, budget and day.  
   - Left column for posture, tools and investments.  
   - Center heatmap of nodes and **Chart.js** graphs.  
   - Right log panel (“BITÁCORA DIARIA”).  
3. For the **first day**, drive decisions yourself:
   - Set a balanced posture.  
   - Enable at least one global investment (e.g. Training).  
   - Run the day and read the daily summary together.  
4. Then let groups of students:
   - Tune posture day by day.  
   - Apply **Patch / Refresh / Segment / Reboot** on critical nodes.  
   - Decide when to buy Redundancy, Backup or Threat Intel.  
   - React to the forecasted threats shown in the end-of-day report.  
5. Ask groups to keep notes about:
   - Major incidents (DDoS, Malware, hardware failures).  
   - When and why they changed posture or bought new investments.  
6. At the end of the session or campaign:
   - Compare **SLA**, health and remaining budget between groups.  
   - Use this as a basis for a **post-incident review** and discussion on risk appetite and strategy.

---

## 7. Learning goals (EN)

- Experience the decision-making process of a **CISO** over a full year.  
- See how **security posture** (WAF strictness) interacts with performance and wear-and-tear.  
- Understand the difference between **local tools** (per-node interventions) and **global OpEx** investments.  
- Observe the effect of **segmentation**, **training** and **threat intel** on virus and phishing-type threats.  
- Practise reading **logs** and simple time-series charts (**SLA** and health).  
- Reflect on **trade-offs** between cost, security and availability in a long-running campaign.

---

## 8. Suggested instructor walkthrough (EN)

- Use the **first quarter** to explain posture and simple tool use, with only one or two global investments.  
- In the **second quarter**, introduce hardware ageing and Redundancy vs Refresh decisions.  
- In the **third quarter**, highlight the impact of OpEx accumulation on the budget and force students to prioritise.  
- In the **final stretch**, emphasise:
  - SLA risk,  
  - the cost of having too many Legacy nodes,  
  - the role of strict posture (TIZA) versus CPU wear.  

Encourage students to document their strategy and later compare it with other groups’ approaches.

---

## 9. Licencia

Este recurso se propone bajo **licencia MIT**:

- Permite usar, copiar, modificar y redistribuir el código y los materiales.  
- Requiere conservar el aviso de copyright y el texto de la licencia.  

---

## 10\. Glosario de términos

> Términos técnicos y en inglés usados en este documento, explicados para el alumnado.

-   **CISO (Chief Information Security Officer)**: responsable máximo de la seguridad de la información en una organización.
    
-   **Command Center**: “centro de mando”; panel o sala desde donde se coordina y se monitoriza todo lo que está pasando.
    
-   **Campaign (campaña)**: periodo de tiempo prolongado (aquí, 1 año) en el que se mantiene una estrategia y se toman decisiones continuas.
    
-   **Single Page Application (SPA)**: aplicación web que se carga una sola vez y actualiza su contenido dinámicamente sin recargar toda la página.
    
-   **HTML (HyperText Markup Language)**: lenguaje de marcas usado para definir la estructura básica de una página web.
    
-   **CSS (Cascading Style Sheets)**: lenguaje de estilos que define la apariencia visual (colores, tamaños, disposición) de la web.
    
-   **JavaScript**: lenguaje de programación que se ejecuta en el navegador y permite añadir lógica, interacción y simulación.
    
-   **Chart.js**: librería de JavaScript que facilita la creación de gráficos (líneas, barras, etc.) dentro de la página.
    
-   **jsPDF**: librería JavaScript para generar archivos **PDF** directamente desde el navegador.
    
-   **PDF (Portable Document Format)**: formato de archivo que conserva el diseño del documento en cualquier dispositivo.
    
-   **Dashboard**: panel de control con varios indicadores, gráficos y controles que permiten ver el estado de un sistema de un vistazo.
    
-   **Heatmap**: representación visual donde el color de cada celda indica la intensidad o estado de algo (aquí, la salud de un nodo).
    
-   **Grid**: rejilla; estructura en filas y columnas donde se colocan elementos (en este caso, nodos).
    
-   **KPI (Key Performance Indicator)**: indicador clave para medir el rendimiento o el éxito (por ejemplo, SLA, salud media).
    
-   **SLA (Service Level Agreement)**: porcentaje de tiempo que un servicio se compromete a estar disponible y funcionando correctamente.
    
-   **Budget / Presupuesto**: cantidad de dinero disponible para gastar en herramientas, inversiones y operaciones.
    
-   **OpEx (Operating Expenditure)**: gasto operativo periódico (por ejemplo mensual), distinto de una compra puntual.
    
-   **Quarter**: trimestre; periodo de tres meses (aprox. 90 días) tras el cual se suele revisar o añadir presupuesto.
    
-   **Asset / Activo**: cualquier elemento valioso que se protege (servidor, base de datos, aplicación, etc.).
    
-   **Node / Nodo**: representación individual de un activo en el mapa (cada casilla de la grid).
    
-   **DB (DataBase)**: base de datos; sistema que almacena información estructurada.
    
-   **WEB**: servidor o servicio web que responde a peticiones HTTP desde navegadores u otros clientes.
    
-   **API (Application Programming Interface)**: interfaz a través de la cual otros programas se comunican con un servicio.
    
-   **APP (Application)**: aplicación de negocio que usan personas u otros sistemas.
    
-   **AUTH (Authentication)**: servicio de autenticación; comprueba identidad de usuarios o sistemas.
    
-   **Hardware**: parte física de un sistema: servidores, discos, tarjetas, cables, etc.
    
-   **Cluster**: conjunto de máquinas o recursos que trabajan juntos como un solo sistema lógico.
    
-   **CPU (Central Processing Unit)**: “cerebro” del servidor; componente que realiza los cálculos.
    
-   **Sano**: estado de un nodo con buena salud y funcionamiento normal.
    
-   **Degradado**: nodo que sigue funcionando pero con problemas o rendimiento reducido.
    
-   **Legacy**: equipo antiguo u obsoleto, más propenso a fallos o vulnerabilidades.
    
-   **Caído**: nodo fuera de servicio, que no responde ni presta funcionalidad.
    
-   **Segmentado**: nodo colocado en una zona aislada de la red para limitar la propagación de ataques o problemas.
    
-   **Glitch**: fallo pequeño, aleatorio y difícil de prever que empeora la salud de un sistema.
    
-   **Patch / Parchear**: aplicar actualizaciones de software para corregir errores o vulnerabilidades.
    
-   **Refresh / Renovar**: renovar un sistema (hardware o software) dejándolo como nuevo.
    
-   **Segment / Segmentar**: dividir la red en zonas separadas para limitar el movimiento de ataques.
    
-   **Reboot / Reiniciar**: apagar y encender un sistema para intentar recuperarlo de un fallo.
    
-   **Redundancia HA (High Availability)**: tener componentes duplicados o de respaldo para que, si uno falla, otro continúe dando servicio.
    
-   **Backup Continuo**: realización frecuente de copias de seguridad, casi en tiempo real, para poder recuperar datos tras un incidente.
    
-   **Threat Intel (Threat Intelligence)**: recopilación y análisis de información sobre amenazas y actores maliciosos para anticiparse a sus ataques.
    
-   **Training / Formación**: capacitación de personas (usuarios, técnicos) para que reconozcan y eviten ataques como phishing o malware.
    
-   **Threat / Amenaza**: cualquier evento, ataque o situación que pueda causar daño a sistemas o datos.
    
-   **DDoS (Distributed Denial of Service)**: ataque distribuido que envía muchísimo tráfico para saturar un servicio y dejarlo inaccesible.
    
-   **Traffic / Tráfico**: conjunto de peticiones y datos que viajan por la red hacia los servicios.
    
-   **SQLi (SQL Injection)**: ataque que envía comandos maliciosos a una base de datos a través de peticiones de aplicación.
    
-   **Malware**: software malicioso diseñado para causar daño, robar o cifrar información.
    
-   **Ransomware**: tipo de malware que cifra datos y exige un rescate económico para devolver el acceso.
    
-   **Phishing**: correos o mensajes fraudulentos que intentan engañar a personas para que revelen datos o instalen malware.
    
-   **Virus**: tipo de malware que se replica y se propaga entre equipos o ficheros.
    
-   **Physical / Riesgo físico**: amenazas relacionadas con daños físicos: fallos de hardware, incendios, cortes eléctricos, etc.
    
-   **Postura de Seguridad**: nivel de rigidez de las defensas; combina cantidad de controles y tolerancia al riesgo.
    
-   **GOMA (Flexible)**: postura más permisiva; menos controles, menos desgaste, pero mayor riesgo de ataques exitosos.
    
-   **TIZA (Rígido)**: postura muy estricta; más controles, mejor filtrado, pero más carga sobre CPU y hardware.
    
-   **WAF (Web Application Firewall)**: cortafuegos especializado en tráfico de aplicaciones web, capaz de inspeccionar peticiones HTTP.
    
-   **Logs / Bitácora**: registro cronológico de eventos, avisos e incidentes que han ocurrido en el sistema.
    
-   **Turno / Día de simulación**: ciclo de juego que representa un día en la campaña; al finalizar se aplican eventos y se pasa al siguiente.
    
-   **Game Over**: estado en el que la simulación termina por no cumplir las condiciones mínimas (por ejemplo, SLA crítico).
    
-   **LocalStorage**: mecanismo de almacenamiento del navegador que permite guardar datos persistentes en el dispositivo del usuario.
    
-   **Estado de juego (game state)**: conjunto de variables que guardan la situación actual de la simulación (día, salud, dinero, etc.).
    
-   **Ciberresiliencia / Cyber-resilience**: capacidad de un sistema u organización para resistir y recuperarse de incidentes de ciberseguridad manteniendo sus servicios esenciales.
    
-   **Trade-off**: compromiso; situación en la que mejorar un aspecto (por ejemplo, seguridad) implica empeorar otro (por ejemplo, coste o rendimiento).
    
-   **Post-incident review**: análisis posterior a un incidente para entender causas, impactos y medidas de mejora.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
