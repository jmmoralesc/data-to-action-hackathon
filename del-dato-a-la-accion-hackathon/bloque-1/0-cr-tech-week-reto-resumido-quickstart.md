# 🟣 Desafío 0 – Configurar mi ambiente

## 🎯 Objetivo
Configuar el ambiente de trabajo donde vamos a realizar los diferentes retos que nos propusimos para este día.


## 📋 Instrucciones

1. Clone el siguiente repositorio Git: https://github.com/jmmoralesc/data-to-action-hackathon
2. Seleccionar un usuario de la lista que se encuentra en el repositorio (solo funcionarán por un día)
3. Loggearse a al portal de Azure con su nuevo usuario. (https://azure.microsoft.com/)
4. Instalar MS Authenticator, si no está ya instalado.
5. Ligar el nuevo usuario a Authenticator
6. Ingresar a Azrure Fabric https://app.fabric.microsoft.com/
7. Seleccionar el workspace por defecto (My Workspace)
8. En la parte superior derecha donde está el icono del usuario haga click y presione el botón de Start Trial
9. Presione ok a ambas ventanas de notificación para continuar

Ya en su sesión de fabric ejecute las siguientes acciones

10. Cree un Lakehouse
11. Adjunte los 4 archivos de ejemplo que están en este repositorio git
12. Carguelos a tablas

## ✅ Resultado esperado

Usted va a tener una sesión activa de Microsoft Fabric, con un Lakehouse, conteniendo 4 tablas con datos de vehículos.

## 🚀 Próximo desafío - Modelo Semántico

Crear un **Modelo Semántico** en Microsoft Fabric a partir de las Delta Tables (tablas creadas a partir de los archivos), definiendo relaciones entre tablas, medidas DAX y una estructura optimizada para el consumo analítico en Power BI.

Crear y configurar un **Modelo Semántico** en Microsoft Fabric siguiendo estos pasos:

**Creación del modelo:**
- Desde el Lakehouse, seleccionar las Delta Tables que formarán el modelo.
- Generar el Modelo Semántico automáticamente o crearlo desde cero en el workspace.

**Definición de relaciones:**
- Identificar las claves primarias y foráneas entre tablas.
- Crear las relaciones en el editor del modelo semántico (tipo: muchos a uno, dirección del filtro).
- Verificar la integridad referencial del esquema en estrella.

**Creación de medidas DAX:**
- Definir al menos **3 medidas DAX** relevantes para el negocio.  
  Ejemplos:
  - `Total Ventas por X periodo de tiempo`
  - `Ticket Promedio`
  - `Producción de CO2 YTD`
- Organizar las medidas en una **tabla de medidas** dedicada.

**Validación:**
- Crear un reporte de prueba rápido en Power BI conectado al modelo semántico.
- Verificar que los filtros cruzados entre dimensiones y hechos funcionan correctamente.

## 🧠 Consideraciones

- El Modelo Semántico en Fabric puede generarse **directamente desde el Lakehouse** usando la opción *"New semantic model"* sobre las tablas Gold.
- Utilizar el modo de almacenamiento **DirectLake** para aprovechar el acceso directo a los archivos Delta del Lakehouse sin necesidad de importar los datos.
- En **DirectLake**, los datos se leen directamente desde OneLake, combinando el rendimiento de los modelos importados con la frescura de los datos en tiempo real.
- Asignar nombres de columnas y tablas **amigables para el usuario final** (sin prefijos técnicos ni guiones bajos cuando sea posible).
- Documentar brevemente cada medida DAX con una descripción en sus propiedades.`

## ✅ Resultado esperado

Al finalizar el desafío, el entorno debería contar con:

- Un **Modelo Semántico** publicado en el workspace de Fabric, conectado a las tablas Gold mediante **DirectLake**.
- Relaciones configuradas correctamente entre las tablas del modelo en un **esquema en estrella**.
- Al menos **3 medidas DAX** que encapsulen lógica de negocio relevante.
- Un **reporte de validación** en Power BI que confirme que el modelo responde correctamente a los filtros y agregaciones.


Para una explicación más detallada revisar bloque-2, punto 5 - Modelo Semántico



## 🚀 Próximo desafío - Data Agent


## 🎯 Objetivo

Crear un **Data Agent** en Microsoft Fabric que permita a los usuarios hacer preguntas en **lenguaje natural** sobre los datos del Modelo Semántico Gold, obteniendo respuestas generadas automáticamente por inteligencia artificial sin necesidad de escribir consultas DAX o SQL.

---

## 🧩 Contexto

Microsoft Fabric incluye capacidades de **IA generativa** integradas directamente en la plataforma. Una de las más poderosas es el **Data Agent** : un agente conversacional que utiliza un Large Language Model (LLM) para traducir preguntas en lenguaje natural a consultas sobre tus datos y devolver respuestas comprensibles para el usuario de negocio.

El Data Agent se conecta a fuentes de datos dentro de Fabric (Lakehouses, Warehouses o Modelos Semánticos) y puede ser expuesto como:

- Un endpoint de API consumible desde aplicaciones externas.
- **Un copiloto conversacional integrado en Microsoft Teams**.

Esto representa el cierre natural del ciclo **del dato a la acción**: los datos que fueron ingestados, transformados y modelados a lo largo del hackathon ahora pueden ser consultados de forma conversacional por cualquier usuario del negocio.

| Capacidad del Data Agent     | Descripción                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| Lenguaje natural → consulta  | Traduce preguntas en texto a DAX o SQL automáticamente                     |
| Contexto del modelo          | Entiende las relaciones y medidas definidas en el Modelo Semántico         |
| Respuesta explicada          | Devuelve el resultado junto con una explicación en lenguaje natural         |
| Refinamiento iterativo       | El usuario puede hacer preguntas de seguimiento para profundizar el análisis|

---

## 📋 El Desafío!

Crear y configurar un **Data Agent** en Microsoft Fabric conectado al Modelo Semántico Gold:

**Creación del Data Agent:**
- Desde el workspace de Fabric, crear un nuevo ítem de tipo **Data Agent**.
- Seleccionar el **Modelo Semántico Gold** como fuente de datos del agente.
- Revisar el esquema de tablas y medidas que el agente utilizará para responder preguntas.

**Configuración y personalización:**
- Agregar **instrucciones de contexto** al agente para que comprenda el dominio de negocio (por ejemplo: *"Este modelo contiene datos de ventas de una empresa retail. La tabla de hechos principal es fact_ventas."*).
- Definir **ejemplos de preguntas y respuestas esperadas** (few-shot examples) para mejorar la precisión del agente.
- Configurar qué tablas y medidas el agente tiene permitido consultar.

**Prueba conversacional:**
- Realizar al menos **5 preguntas de negocio** al agente en lenguaje natural. Ejemplos:
  - *"¿Cuál fue el total de ventas del último trimestre?"*
  - *"¿Qué producto tuvo el mayor ticket promedio en 2024?"*
  - *"Muéstrame las ventas por región ordenadas de mayor a menor."*
  - *"¿Cuántos clientes nuevos tuvimos en el primer semestre?"*
  - *"Compara las ventas de este año con las del año anterior."*
- Verificar que las respuestas son correctas contrastándolas con el informe de Power BI creado previamente.



## 🧠 Consideraciones

- El Data Agent requiere que la **capacidad de Fabric tenga habilitada la IA generativa** (Fabric Copilot). Verificar con el administrador del tenant que esta funcionalidad esté activa.
- La calidad de las respuestas del agente depende directamente de la calidad del Modelo Semántico: nombres descriptivos de tablas y columnas, medidas bien documentadas y relaciones correctamente definidas mejoran notablemente los resultados.
- Las **instrucciones de contexto** son clave: describir el dominio del negocio, las entidades principales y cualquier regla de negocio especial ayuda al LLM a generar consultas más precisas.
- El agente no reemplaza la validación humana: siempre contrastar respuestas críticas con los datos fuente.
- Para escenarios de producción, evaluar el uso de **Microsoft Copilot Studio** para construir agentes más avanzados sobre los datos de Fabric con flujos de conversación personalizados.


## ✅ Resultado esperado

Al finalizar el entorno debería contar con:

- Un **Data Agent** publicado en el workspace de Fabric, conectado al Modelo Semántico Gold.
- Instrucciones de contexto configuradas que describan el dominio de negocio.
- Al menos **3 ejemplos few-shot** definidos para mejorar la precisión del agente.
- Evidencia de al menos **5 preguntas respondidas correctamente** por el agente en lenguaje natural.
- Respuestas validadas contra el informe de Power BI del Bloque 3.

---

> 💡 **Reflexión final:** Al completar este hackathon, has recorrido el camino completo **del dato a la acción**: desde la ingesta cruda en Bronze, pasando por la transformación en Silver y Gold, la modelización semántica y la visualización en Power BI, hasta llegar a un agente conversacional que democratiza el acceso a los datos para cualquier usuario del negocio. ¡Eso es una arquitectura analítica moderna de extremo a extremo!

