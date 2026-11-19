# Fase de Inception (Inicio) — AgroCuadrilla

## 1. Visión y Caso de Negocio
- **Problema:** En el trabajo agrícola de campo (como en Chaparrosa, Villa de Cos), los encargados de cuadrilla administran asistencias, labores (por día o destajo), préstamos/vales y gastos de traslado en libreta de papel. Esto genera errores en la liquidación sabatina y pérdidas financieras al no contemplar los costos operativos del transporte.
- **Propósito del Sistema:** Proporcionar una aplicación móvil nativa/híbrida que automatice el control de asistencias, registro de avances, deducción de préstamos y gastos de transporte, calculando la ganancia neta real del cuadrillero.
- **Viabilidad Técnica y Operativa:** 
  - **Dispositivo:** Smartphone Android (portátil y accesible en el campo).
  - **Estrategia de Conectividad:** *Offline-First* (almacenamiento en base de datos local SQLite/Room y sincronización asíncrona a la nube cuando haya cobertura o conexión Wi-Fi).

---

## 2. Modelo de Casos de Uso (Inicial ~10%)

### Lista de Casos de Uso Identificados:
1. **CU01: Registrar Asistencia y Labor Diaria** *(Analizado en detalle en Inception)*
2. **CU02: Registrar Préstamo y Calcular Liquidación** *(Consolida préstamos/vales, gastos de traslado y cálculo de raya sabatina)*
3. **CU03: Sincronizar Datos Locales con la Nube**
4. **CU04: Gestionar Cuadrilla y Tarifas de Labor**
5. **CU05: Consultar Historial y Generar Reportes de Liquidación**
6. **CU06: Administrar Acceso, Sesión y Respaldo Local**

> **Nota de trazabilidad (UP):** Durante la transición de *Inception* a *Elaboración*, los flujos financieros semanales (préstamos, gastos de transporte y cálculo de raya sabatina) se unificaron en **CU02** para reflejar el cierre operativo integral, incorporando además los casos de uso de consulta histórica/reportes (**CU05**) y seguridad/respaldo local (**CU06**).

---

### Detalle del Caso de Uso Crítico (10% de Análisis)

#### **CU01: Registrar Asistencia y Labor Diaria**
- **Actor Principal:** Encargado de Cuadrilla (Mayordomo).
- **Precondición:** El encargado ha iniciado sesión localmente en la aplicación móvil.
- **Flujo Principal:**
  1. El encargado selecciona la fecha, el predio/parcela y la labor a realizar (ej. corte, deshierbe).
  2. El sistema despliega la lista de trabajadores registrados en la cuadrilla.
  3. El encargado marca la asistencia de cada trabajador.
  4. Para pagos a destajo (botes/surcos), el encargado ingresa la cantidad recolectada/trabajada por persona.
  5. El sistema calcula automáticamente el importe ganado en el día por cada trabajador.
  6. El encargado confirma el registro y el sistema lo almacena en la **Base de Datos Local (Offline)**.
- **Flujo Alternativo (Sin Red):**
  - Si no hay conexión a internet, el sistema almacena la transacción localmente con estado `Pendiente_Sincronizacion` y notifica que se actualizará al recuperar señal.

---

## 3. Especificación Suplementaria (Requisitos No Funcionales Críticos)
- **Usabilidad:** Interfaz táctil simplificada con botones grandes para facilitar la captura rápida de datos en campo.
- **Conectividad / Disponibilidad:** Operatividad 100% offline para registros diarios en parcelas sin señal de red celular.
- **Rendimiento:** Tiempos de respuesta menores a 1 segundo en el guardado de registros locales.
- **Persistencia:** Almacenamiento estructurado local en el dispositivo móvil con sincronización segura mediante API REST/JSON.

---

## 4. Glosario del Dominio
- **Cuadrilla:** Grupo de trabajadores agrícolas a cargo de un supervisor o encargado.
- **Cuadrillero / Mayordomo:** Encargado de la logística, transporte y pago de la cuadrilla.
- **Destajo:** Modalidad de pago basada en la cantidad de trabajo realizado (ej. botes de chile recolectados, metros de surco) en lugar de un sueldo fijo por día.
- **Vale / Préstamo:** Dinero adelantado al trabajador durante la semana que debe ser descontado en la raya o liquidación sabatina.
- **Troca / Vehículo de Traslado:** Transporte utilizado para mover a la cuadrilla hacia los predios agrícolas.
- **Raya / Liquidación Sabatina:** Pago final semanal realizado cada sábado tras descontar adelantos y agregar compensaciones.

---

## 5. Lista de Riesgos y Mitigación
1. **Pérdida de señal celular prolongada en campo:**
   - *Mitigación:* Arquitectura *Offline-First* con persistencia local en SQLite.
2. **Resistencia al uso de tecnología por parte del cuadrillero:**
   - *Mitigación:* Diseño UI centrado en flujos rápidos de pocos toques.
3. **Pérdida de datos por descarga o daño del dispositivo móvil:**
   - *Mitigación:* Respaldos automáticos en almacenamiento local y sincronización inmediata al detectar red Wi-Fi o datos móviles.

---

## 6. Plan de la Primera Iteración (Fase de Elaboración)
- **Objetivo:** Diseñar el diagrama de clases del dominio, estructurar el esquema relacional de la base de datos local y crear un prototipo funcional (MVP) de la interfaz de captura de asistencia en Android.


---

## Especificación Suplementaria (Categorización FURPS+)

### 1. F — Functionality (Funcionalidades y Capacidades)
* **Control de Asistencia y Avances:** Registro matutino de asistencias por trabajador y captura diaria de avances por destajo (botes, surcos, rejas).
* **Gestión Financiera de Cuadrilla:** Cálculo automatizado de la raya sabatina descontando los préstamos/vales emitidos en la semana.
* **Control Logístico:** Registro de gastos operativos del transporte (combustible, mantenimiento de vehículo) para determinar la ganancia neta real del encargado.

### 2. U — Usability (Usabilidad y Factores Humanos)
* **Interfaz de Campo:** Diseño visual táctil con botones amplios y alto contraste, optimizado para ser operado con una sola mano bajo luz solar directa.
* **Flujo Eficiente:** Captura de asistencia y avance diario parametrizado a un máximo de 3 toques por trabajador.

### 3. R — Reliability (Fiabilidad y Tolerancia a Fallos)
* **Almacenamiento Seguro:** Persistencia local mediante SQLite/Room para prevenir pérdida de registros de nómina por descarga de batería o reinicios.
* **Tolerancia a Desconexión:** Transacciones locales atómicas que garantizan consistencia en los datos aunque no exista cobertura de red celular.

### 4. P — Performance (Rendimiento)
* **Tiempos de Respuesta:** Confirmación y guardado de transacciones locales en menos de 1 segundo.
* **Eficiencia Energética:** Uso optimizado de memoria y procesos en segundo plano para permitir jornadas completas en campo (8-10 horas) sin recarga del dispositivo.

### 5. S — Supportability (Soportabilidad y Mantenibilidad)
* **Compatibilidad:** Soporte para versiones de Android 8.0 (API 26) o superior en smartphones de gama baja/media.
* **Arquitectura Modular:** Separación clara entre capas de lógica de negocio (cálculo de nómina) y lógica de almacenamiento local para facilitar mantenimiento futuro.

### 6. + — Factores Auxiliares y Restricciones
* **Implementación:** Desarrollo móvil en entorno Android nativo o híbrido con estrategia *Offline-First*.
* **Interfaz:** Conexión asíncrona mediante API REST/JSON con el servidor backend en la nube al detectar conexión Wi-Fi o datos móviles.
* **Operativo y Legal:** Cumplimiento con las políticas de privacidad en la gestión de datos de trabajadores y adecuación a los esquemas de pago tradicionales de la región.




---

## CU01: Registrar Asistencia y Labor Diaria

* **Alcance:** Aplicación móvil AgroCuadrilla (Android)
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere un registro rápido, ágil y sin errores bajo la luz del sol, para evitar confusiones en los pagos de la semana y optimizar el tiempo en la parcela.
  * **Trabajadores agrícolas:** Quieren que sus días trabajados y su destajo (botes, surcos o metros avanzados) queden registrados con total transparencia para asegurar el pago correcto de su raya.
  * **Propietario / Productor:** Quiere llevar un control exacto de los costos operativos, la mano de obra y el avance real de las labores agrícolas sin depender de cobertura de internet en el campo.

* **Precondiciones:** 
  * El mayordomo ha iniciado sesión previamente en la aplicación móvil con sus credenciales autorizadas.
  * La aplicación cuenta localmente con el catálogo actualizado de los trabajadores adscritos a la cuadrilla.

* **Éxito garantizado (Poscondiciones):** 
  * La asistencia diaria y el rendimiento por destajo quedan almacenados de manera segura en la base de datos local (SQLite/Room).
  * Los totales acumulados de la semana para cada trabajador se actualizan automáticamente.
  * Los registros quedan marcados pendientes de sincronización asíncrona hacia la nube en cuanto el dispositivo detecte conectividad.

* **Principal escenario de éxito:**
  1. El mayordomo llega a la zona de trabajo y abre el módulo de pase de lista en la aplicación móvil.
  2. El sistema muestra la lista completa de los trabajadores activos de la cuadrilla del día.
  3. El mayordomo selecciona el estado de asistencia ("Presente", "Falta" o "Permiso") para cada trabajador.
  4. Para los trabajadores bajo modalidad de destajo, el mayordomo introduce la cantidad de unidades avanzadas (ej. botes cosechados o surcos terminados).
  5. El sistema registra de forma instantánea cada línea de asistencia y calcula el acumulado diario del jornal o destajo.
  6. El mayordomo repite los pasos 3 y 4 hasta concluir con todos los integrantes de la cuadrilla.
  7. El sistema presenta un resumen general con el total de asistentes y el costo parcial acumulado del día.
  8. El mayordomo confirma y guarda el cierre del pase de lista diario.
  9. El sistema almacena los datos de forma local y confirma el éxito de la operación en pantalla.

* **Extensiones (Flujos alternativos):**
  * **3a. Trabajador temporal o no listado:**
    1. El mayordomo selecciona la opción de "Agregar trabajador eventual".
    2. El sistema solicita el nombre y datos básicos, los registra de manera local y continúa con el pase de lista normal.
  * **4a. Error de captura en las unidades de destajo:**
    1. El sistema detecta un valor numérico inválido o negativo y muestra una alerta visual.
    2. El mayordomo corrige el dato numérico y el sistema valida de nuevo.
  * ***b. En cualquier momento el dispositivo pierde energía o se apaga:**
    1. Gracias al almacenamiento local por transacciones atómicas, al reiniciar la aplicación se recupera automáticamente el último estado guardado sin pérdida de datos.

* **Requisitos especiales:**
  * Interfaz de usuario táctil optimizada con botones de gran tamaño para facilitar la operación rápida con una sola mano bajo luz solar directa.
  * Tiempo de respuesta del almacenamiento local menor a 1 segundo por cada registro guardado.
  * Funcionamiento 100% offline (sin dependencia de red celular o Wi-Fi en la parcela).

* **Lista de variaciones de tecnología y datos:**
  * 3a. La selección de asistencia puede realizarse mediante toques individuales en pantalla o usando casillas de verificación rápida ("Marcar todos presentes").
  * 4a. El ingreso de cantidades de destajo se realiza mediante teclado numérico táctil adaptado en la interfaz móvil.

* **Frecuencia de ocurrencia:** 
  * Diaria (generalmente al inicio y al término de la jornada laboral en campo).

* **Cuestiones abiertas:**
  * ¿Se requerirá validar la asistencia mediante algún código QR o identificación en el futuro?
  * ¿Debe permitir el sistema realizar correcciones en la asistencia de días anteriores una vez cerrado el turno?


  ---


## CU02: Registrar Préstamo (Vale) y Calcular Liquidación Sabatina

* **Alcance:** Aplicación móvil AgroCuadrilla (Android)
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere llevar un control claro de los préstamos (*vales*) entregados entre semana para no perder dinero y calcular con exactitud la raya del sábado y su ganancia neta tras descontar gastos de transporte (*troca*).
  * **Trabajadores agrícolas:** Quieren claridad y justicia en su pago semanal, viendo reflejados sus días/destajos acumulados y los descuentos exactos por vales solicitados durante la semana.
  * **Propietario / Productor:** Quiere transparencia en los montos liquidados, respaldo de los adelantos otorgados y trazabilidad del costo operativo de la cuadrilla sin depender de conexión a internet en campo.

* **Precondiciones:**
  * El mayordomo ha iniciado sesión previamente en la aplicación móvil con sus credenciales autorizadas.
  * Existen registros de asistencia y/o avance de labor diaria guardados localmente en la base de datos (SQLite/Room) para el ciclo semanal en curso.

* **Éxito garantizado (Poscondiciones):**
  * Cada préstamo/vale registrado queda guardado de forma persistente en la base de datos local y asociado al trabajador correspondiente.
  * La liquidación sabatina queda calculada y registrada con el desglose de ingreso bruto, descuentos por préstamos y saldo neto a pagar a cada trabajador, además del resumen de gastos de transporte y ganancia neta del mayordomo.
  * Los movimientos quedan marcados pendientes de sincronización asíncrona hacia la nube cuando haya conectividad.

* **Principal escenario de éxito:**
  1. El mayordomo abre el módulo de finanzas/raya en la aplicación móvil.
  2. Para registrar un préstamo entre semana, el mayordomo selecciona al trabajador, ingresa el monto del vale y confirma el registro.
  3. El sistema valida el monto, guarda el préstamo en la base de datos local y actualiza el saldo de adeudos acumulados del trabajador.
  4. Al llegar el cierre semanal (sábado), el mayordomo selecciona la opción de generar liquidación sabatina.
  5. El sistema calcula para cada trabajador el total devengado por asistencia/destajo, resta el total de préstamos registrados en la semana y muestra el neto a pagar.
  6. El mayordomo ingresa o verifica los gastos de transporte (*troca*) de la semana.
  7. El sistema calcula el resumen general de la cuadrilla (total pagado, préstamos descontados, transporte y ganancia neta del mayordomo).
  8. El mayordomo confirma el cierre de la liquidación sabatina y el sistema guarda el registro de forma local mostrando la confirmación en pantalla.

* **Extensiones (Flujos alternativos):**
  * **2a. El monto del préstamo supera el saldo acumulado estimado del trabajador:**
    1. El sistema muestra una advertencia indicando que el vale excede lo acumulado hasta el momento.
    2. El mayordomo decide si confirma el adelanto bajo su criterio o cancela la operación.
  * **3a. Monto inválido o igual a cero al registrar préstamo o gasto:**
    1. El sistema rechaza el valor y solicita un importe mayor a cero.
    2. El mayordomo corrige la cantidad y reintenta guardar.
  * **5a. El trabajador tiene saldo pendiente de semanas anteriores o no alcanzó a cubrir su préstamo con la raya:**
    1. El sistema calcula neto a pagar en $0.00 y registra el remanente como saldo pendiente para el siguiente periodo.
  * ***b. En cualquier momento el dispositivo se queda sin batería o se reinicia:**
    1. Gracias a las transacciones atómicas en la base de datos local, al reabrir la app se conservan los registros guardados y se recupera el estado previo sin pérdida de información.

* **Requisitos especiales:**
  * Cálculos financieros precisos sin errores de redondeo que comprometan los pagos semanales.
  * Operación 100% funcional sin conexión a internet (offline-first) y guardado local en menos de 1 segundo.
  * Interfaz clara y legible en exteriores con botones amplios.

* **Lista de variaciones de tecnología y datos:**
  * 2a. El monto del vale y de gastos de transporte se captura mediante teclado numérico táctil de la aplicación.
  * 5a. La consulta de la liquidación por trabajador puede visualizarse en pantalla como resumen individual o en lista consolidada de la cuadrilla.

* **Frecuencia de ocurrencia:**
  * Préstamos: ocasional o diaria durante la semana laboral.
  * Liquidación sabatina: semanal (cierre de semana).

* **Cuestiones abiertas:**
  * ¿Se requerirá exportar o compartir un comprobante/resumen de la raya sabatina (por ejemplo, en texto o PDF) al finalizar el cálculo?
  * ¿Cómo se manejarán abonos parciales a deudas arrastradas de semanas anteriores?


  ---

  ## CU03: Sincronizar Datos Locales con la Nube

* **Alcance:** Aplicación móvil AgroCuadrilla (Android) y servicio de sincronización en la nube
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Actores Secundarios / de Soporte:** Base de datos local (SQLite/Room), Servicio remoto de sincronización / API
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere que sus registros de asistencia, destajos, préstamos y liquidaciones queden respaldados de forma segura sin tener que preocuparse por perder información si cambia o repara su teléfono.
  * **Propietario / Productor:** Quiere consultar información actualizada y confiable de las cuadrillas, costos de mano de obra y cierres semanales una vez que haya conexión a internet.
  * **Trabajadores agrícolas:** Quieren que el historial de sus jornadas, destajos y pagos quede íntegro y sin alteraciones indebidas tras la sincronización.

* **Precondiciones:**
  * El mayordomo ha iniciado sesión previamente en la aplicación móvil con sus credenciales autorizadas.
  * Existen registros locales pendientes de sincronización o actualizaciones disponibles en el catálogo de trabajadores/tarifas.

* **Éxito garantizado (Poscondiciones):**
  * Todos los registros locales pendientes (asistencias, destajos, préstamos y liquidaciones) se transmiten y confirman en el servidor remoto.
  * Los registros sincronizados quedan marcados como enviados en la base de datos local (SQLite/Room), evitando duplicados.
  * El catálogo local de trabajadores y tarifas se actualiza con los cambios remotos vigentes.

* **Principal escenario de éxito:**
  1. El mayordomo regresa a una zona con señal de datos móviles o Wi-Fi y abre la aplicación o el módulo de sincronización.
  2. El sistema detecta conectividad disponible y verifica si existen registros locales pendientes de envío.
  3. El mayordomo pulsa la opción de sincronizar (o el sistema inicia el proceso de envío).
  4. El sistema envía los lotes de registros pendientes hacia el servidor remoto y solicita actualizaciones del catálogo.
  5. El servidor valida e integra los datos y devuelve la confirmación de recepción por lote.
  6. El sistema actualiza el estado de los registros locales a "Sincronizado", aplica las actualizaciones del catálogo y muestra un resumen de éxito en pantalla.

* **Extensiones (Flujos alternativos):**
  * **2a. No hay conexión a internet o la señal es inestable:**
    1. El sistema notifica al mayordomo que el dispositivo sigue operando en modo offline.
    2. El sistema conserva intactos los datos en la base de datos local y deja marcada la sincronización pendiente para un intento posterior.
  * **4a. Falla o interrupción de red durante la transmisión de un lote:**
    1. El sistema detiene el envío del lote afectado sin marcarlo como sincronizado.
    2. El sistema registra el punto de control y permite reintentar cuando se restablezca la conexión, garantizando que no se dupliquen registros ya confirmados.
  * **5a. El servidor detecta un conflicto o dato inconsistente en un registro:**
    1. El sistema aísla el registro con observación y notifica al mayordomo para su revisión.
    2. El resto de los registros válidos continúan su proceso de sincronización normal.
  * ***b. En cualquier momento el dispositivo pierde energía o se cierra la app durante la sincronización:**
    1. Las transacciones locales atómicas preservan el estado real de cada registro en SQLite/Room, permitiendo reanudar de forma segura al reabrir la aplicación.

* **Requisitos especiales:**
  * La sincronización no debe bloquear la interfaz principal ni impedir que el mayordomo consulte o registre información básica.
  * Uso eficiente de datos móviles, adecuado para zonas rurales con ancho de banda limitado.
  * Identificadores únicos o control de estado para evitar duplicados ante reintentos de red.

* **Lista de variaciones de tecnología y datos:**
  * 1a. La sincronización puede ejecutarse de forma manual por acción del mayordomo o de manera automática en segundo plano al detectar red.
  * 4a. El intercambio de datos puede realizarse mediante peticiones HTTPS/JSON hacia un servicio REST o backend en la nube.

* **Frecuencia de ocurrencia:**
  * Diaria o semanal (al regresar del campo o al cierre de la jornada/semana cuando hay cobertura).

* **Cuestiones abiertas:**
  * ¿Quién tendrá prioridad si se edita un mismo dato tanto en la nube como en el dispositivo móvil (regla *last-write-wins* o validación del administrador)?
  * ¿Se requerirá un botón para forzar la descarga completa del catálogo de trabajadores al iniciar una nueva temporada agrícola?


  ---


  ## CU04: Gestionar Cuadrilla y Tarifas de Labor

* **Alcance:** Aplicación móvil AgroCuadrilla (Android)
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Actores Secundarios / de Soporte:** Base de datos local (SQLite/Room)
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere dar de alta, editar o dar de baja trabajadores rápidamente y ajustar tarifas por jornal o destajo (bote, surco, metro) según la labor agrícola del día.
  * **Trabajadores agrícolas:** Quieren que sus datos y la tarifa acordada por su trabajo queden claros y vigentes para evitar malentendidos al momento de cobrar.
  * **Propietario / Productor:** Quiere que las tarifas aplicadas coincidan con lo autorizado para la parcela y que el padrón de la cuadrilla refleje con exactitud quién trabaja en cada periodo.

* **Precondiciones:**
  * El mayordomo ha iniciado sesión previamente en la aplicación móvil con sus credenciales autorizadas.
  * La aplicación cuenta con almacenamiento local disponible (SQLite/Room).

* **Éxito garantizado (Poscondiciones):**
  * Los cambios en el catálogo de trabajadores (altas, modificaciones o bajas/inactivaciones) y las tarifas de labor quedan guardados de forma persistente en la base de datos local.
  * Los módulos de asistencia, destajo y liquidación reflejan las tarifas y trabajadores activos vigentes sin afectar el historial ya cerrado de periodos anteriores.
  * Los cambios quedan marcados pendientes de sincronización hacia la nube cuando haya conectividad.

* **Principal escenario de éxito:**
  1. El mayordomo abre el módulo de gestión de cuadrilla y tarifas en la aplicación móvil.
  2. El sistema muestra la lista de trabajadores registrados y las tarifas vigentes de jornal o destajo.
  3. El mayordomo selecciona registrar un nuevo trabajador o modificar una tarifa de labor (por ejemplo, precio por bote o jornal diario).
  4. El mayordomo ingresa los datos solicitados (nombre, modalidad de pago por jornal o destajo y monto de tarifa) y confirma.
  5. El sistema valida los datos, guarda el registro en la base de datos local y actualiza la vista en pantalla.
  6. El mayordomo repite los pasos 3 a 5 si necesita realizar más ajustes y sale del módulo.

* **Extensiones (Flujos alternativos):**
  * **3a. El mayordomo da de baja o marca como inactivo a un trabajador:**
    1. El mayordomo selecciona al trabajador y elige la opción de desactivar o dar de baja.
    2. El sistema solicita confirmación y marca al trabajador como inactivo en el catálogo local, conservando su historial previo de asistencias, préstamos y pagos.
  * **4a. Datos incompletos o tarifa inválida (cero o negativa):**
    1. El sistema detecta el campo faltante o el valor no válido y muestra un aviso en pantalla.
    2. El mayordomo corrige la información y reintenta guardar.
  * **4b. Se intenta registrar un trabajador con nombre duplicado en la misma cuadrilla:**
    1. El sistema alerta sobre una posible coincidencia con un trabajador ya existente.
    2. El mayordomo decide si confirma el registro (por ejemplo, para distinguir homónimos) o cancela la operación.
  * ***b. En cualquier momento el dispositivo se queda sin batería o se reinicia:**
    1. Las transacciones locales atómicas conservan los cambios confirmados antes del corte y evitan registros corruptos.

* **Requisitos especiales:**
  * Operación 100% offline en campo con respuesta inmediata (menor a 1 segundo en operaciones locales).
  * Formularios sencillos y directos con pocos campos para agilizar la captura en el celular.
  * Respeto a la integridad histórica: cambiar una tarifa o dar de baja a un trabajador no debe alterar liquidaciones pasadas ya cerradas.

* **Lista de variaciones de tecnología y datos:**
  * 4a. Las tarifas pueden configurarse por jornada completa, medio día o por unidad de destajo (bote, caja, surco, metro o tarea).
  * 4a. Los montos se capturan mediante teclado numérico táctil de la aplicación.

* **Frecuencia de ocurrencia:**
  * Variable (semanal al iniciar ciclo/parcela o puntual cuando ingresan trabajadores eventuales o cambia la labor).

* **Cuestiones abiertas:**
  * ¿Se requerirá que el propietario o administrador apruebe previamente los cambios de tarifa antes de aplicarlos en la liquidación?
  * ¿Cómo se manejará el saldo pendiente de un trabajador que causa baja antes de liquidar un préstamo?


  ---



  ## CU05: Consultar Historial y Generar Reportes de Liquidación

* **Alcance:** Aplicación móvil AgroCuadrilla (Android)
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Actores Secundarios / de Soporte:** Propietario / Productor (receptor del reporte), Base de datos local (SQLite/Room)
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere consultar rápidamente semanas pasadas para aclarar dudas de algún trabajador y compartir el resumen de la raya con el propietario sin hacer cuentas manuales.
  * **Trabajadores agrícolas:** Quieren verificar el detalle histórico de sus jornadas, botes/surcos acumulados, vales descontados y pagos recibidos ante cualquier aclaración.
  * **Propietario / Productor:** Quiere recibir un reporte claro y desglosado del gasto semanal de mano de obra, préstamos y transporte (*troca*) para su control administrativo y financiero.

* **Precondiciones:**
  * El mayordomo ha iniciado sesión previamente en la aplicación móvil con sus credenciales autorizadas.
  * Existen registros históricos de asistencias, préstamos o liquidaciones sabatinas cerradas en la base de datos local (SQLite/Room).

* **Éxito garantizado (Poscondiciones):**
  * El mayordomo visualiza en pantalla el desglose histórico filtrado por periodo semanal o por trabajador.
  * En caso de solicitar exportación, el sistema genera un archivo o resumen estructurado (PDF o texto legible) listo para guardarse o compartirse localmente.
  * Los datos históricos permanecen íntegros y en modo de solo lectura.

* **Principal escenario de éxito:**
  1. El mayordomo abre el módulo de historial y reportes en la aplicación móvil.
  2. El sistema muestra la lista de semanas o periodos de liquidación registrados ordenados del más reciente al más antiguo.
  3. El mayordomo selecciona una semana específica (o aplica un filtro por trabajador).
  4. El sistema consulta la base de datos local y presenta el desglose completo: días trabajados, unidades de destajo, préstamos descontados, gastos de transporte y totales netos pagados.
  5. El mayordomo selecciona la opción de generar reporte o comprobante de liquidación.
  6. El sistema genera el documento de resumen y ofrece compartirlo o guardarlo en el dispositivo.

* **Extensiones (Flujos alternativos):**
  * **2a. No existen liquidaciones cerradas o registros en el periodo consultado:**
    1. El sistema muestra un mensaje informativo indicando que aún no hay registros cerrados para esa selección.
    2. El sistema permite regresar o seleccionar otro rango de fechas.
  * **5a. Error o falta de espacio al generar el archivo del reporte:**
    1. El sistema notifica que no fue posible crear el archivo descargable en el almacenamiento del teléfono.
    2. El sistema mantiene disponible la vista resumida en pantalla para consulta directa.
  * **6a. El dispositivo no tiene conexión a internet al intentar compartir el reporte:**
    1. El sistema guarda el reporte localmente en el dispositivo y permite enviarlo posteriormente por mensajería o correo cuando se recupere la señal.

* **Requisitos especiales:**
  * Consulta local instantánea (menor a 1 segundo) sin requerir acceso a internet en el campo.
  * Formato de reporte claro, ordenado y fácil de leer desde pantallas móviles o al imprimirse.
  * Protección de integridad: los periodos cerrados consultados en el historial no pueden alterarse accidentalmente desde esta vista.

* **Lista de variaciones de tecnología y datos:**
  * 3a. El filtrado puede realizarse por semana calendario, ciclo de corte sabatino o búsqueda por nombre de trabajador.
  * 6a. El reporte puede generarse en formato PDF o texto estructurado compatible con aplicaciones de mensajería instaladas en Android.

* **Frecuencia de ocurrencia:**
  * Semanal (al finalizar el cierre de la raya sabatina o al rendir cuentas al productor) y ocasional ante aclaraciones de trabajadores.

* **Cuestiones abiertas:**
  * ¿Se incluirá un espacio para firma digital o confirmación de recibido por parte de cada trabajador en el reporte semanal?
  * ¿Por cuánto tiempo se conservará el historial completo en el teléfono antes de archivarse únicamente en la nube?



  ---


  ## CU06: Administrar Acceso, Sesión y Respaldo Local

* **Alcance:** Aplicación móvil AgroCuadrilla (Android) y servicio de autenticación/respaldo
* **Nivel:** Objetivo del usuario
* **Actor Principal:** Mayordomo (encargado de la cuadrilla)
* **Actores Secundarios / de Soporte:** Base de datos local (SQLite/Room), Servicio de autenticación y respaldo en la nube
* **Stakeholders e Intereses:**
  * **Mayordomo:** Quiere iniciar sesión de forma rápida y confiable sin quedar bloqueado en campo si baja la señal, y contar con un respaldo seguro de sus datos si el celular sufre daños, extravío o reemplazo.
  * **Propietario / Productor:** Quiere que solo personal autorizado acceda a la información operativa y financiera de la cuadrilla y que los registros no se pierdan por incidentes con el dispositivo.
  * **Trabajadores agrícolas:** Quieren que sus registros de asistencia, destajos y pagos estén protegidos contra accesos no autorizados o pérdidas accidentales.

* **Precondiciones:**
  * La aplicación móvil AgroCuadrilla está instalada en el dispositivo Android.
  * Para el primer inicio de sesión o restauración remota, existe conectividad o credenciales cacheadas válidas en el dispositivo.

* **Éxito garantizado (Poscondiciones):**
  * El mayordomo accede al sistema con su sesión activa y sus datos locales protegidos según el estado de la cuenta.
  * Si se solicita respaldo o restauración local, el archivo de base de datos o paquete de respaldo queda generado o restaurado de forma íntegra en SQLite/Room.
  * Los datos sensibles de sesión y registros críticos permanecen consistentes ante cambios de estado.

* **Principal escenario de éxito:**
  1. El mayordomo abre la aplicación móvil AgroCuadrilla y accede al módulo de cuenta, sesión o respaldo.
  2. Para iniciar sesión, el mayordomo ingresa sus credenciales autorizadas y confirma el acceso.
  3. El sistema valida las credenciales (usando sesión local válida si está sin conexión o verificando con el servicio cuando hay red) y abre la pantalla principal de la cuadrilla.
  4. Si el mayordomo selecciona generar un respaldo local, el sistema empaqueta el estado actual de la base de datos local y confirma la creación del archivo de respaldo.
  5. Si el mayordomo selecciona restaurar un respaldo válido, el sistema verifica la integridad del archivo, actualiza la base de datos local y notifica que la restauración concluyó.

* **Extensiones (Flujos alternativos):**
  * **2a. Credenciales incorrectas o cuenta inactiva:**
    1. El sistema rechaza el acceso y muestra un mensaje claro indicando el motivo del fallo.
    2. El mayordomo reintenta ingresar los datos o contacta al administrador/propietario.
  * **3a. El dispositivo no tiene conexión a internet y no existe una sesión local previa válida:**
    1. El sistema informa que se requiere conexión para validar el primer acceso o renovar el token expirado.
    2. El mayordomo espera a contar con señal o red Wi-Fi para intentar de nuevo.
  * **4a. Espacio insuficiente en el almacenamiento del dispositivo al generar respaldo:**
    1. El sistema detiene la creación del respaldo y alerta sobre la falta de espacio disponible.
    2. El mayordomo libera espacio o cancela la operación sin dañar la base de datos actual.
  * **5a. El archivo de respaldo está corrupto o es incompatible:**
    1. El sistema rechaza la restauración antes de sobrescribir los datos actuales y muestra un aviso de error.
    2. El sistema conserva intacta la información vigente en SQLite/Room.
  * ***b. En cualquier momento se interrumpe la energía o se cierra la aplicación:**
    1. Las operaciones sobre SQLite/Room usan transacciones atómicas para evitar bases de datos a medio escribir o corruptas.

* **Requisitos especiales:**
  * Permitir trabajo continuo sin conexión una vez autenticada la sesión en el dispositivo.
  * Protección básica de datos locales y tokens de sesión acordes con buenas prácticas de Android.
  * Tiempo de respuesta rápido (menor a 2 segundos para validación de sesión local y operaciones ligeras).

* **Lista de variaciones de tecnología y datos:**
  * 2a. El inicio de sesión puede realizarse mediante usuario/correo y contraseña o método de autenticación configurado para el proyecto.
  * 4a. El respaldo puede guardarse como archivo local exportable en el almacenamiento del dispositivo o sincronizarse con el servicio en la nube.

* **Frecuencia de ocurrencia:**
  * Inicio de sesión: al instalar/abrir por primera vez o tras cerrar sesión/caducar el periodo.
  * Respaldo/restauración: semanal, al cambiar de dispositivo o ante incidencias técnicas.

* **Cuestiones abiertas:**
  * ¿Se requerirá bloqueo automático por PIN o biometría al reabrir la app en el teléfono del mayordomo?
  * ¿Cómo se manejarán los registros no sincronizados si el mayordomo cierra sesión de forma manual?



  ---


  ## Diagrama de Casos de Uso (UML)



 ```mermaid
flowchart LR
    %% Actores Principales y Secundarios
    Mayordomo(["👤 Mayordomo<br/>(Actor Principal)"])
    Propietario(["👤 Propietario / Productor<br/>(Actor Secundario)"])
    Nube(["☁️ Servicio Nube / API REST<br/>(Sistema Externo)"])

    %% Frontera del Sistema
    subgraph Sistema ["📱 Sistema AgroCuadrilla (App Móvil Offline-First)"]
        direction TB
        CU01(["CU01: Registrar Asistencia<br/>y Labor Diaria"])
        CU02(["CU02: Registrar Préstamo<br/>y Calcular Liquidación"])
        CU03(["CU03: Sincronizar Datos<br/>Locales con la Nube"])
        CU04(["CU04: Gestionar Cuadrilla<br/>y Tarifas de Labor"])
        CU05(["CU05: Consultar Historial y<br/>Generar Reportes de Liquidación"])
        CU06(["CU06: Administrar Acceso,<br/>Sesión y Respaldo Local"])
    end

    %% Relaciones del Actor Principal
    Mayordomo --- CU01
    Mayordomo --- CU02
    Mayordomo --- CU03
    Mayordomo --- CU04
    Mayordomo --- CU05
    Mayordomo --- CU06

    %% Relaciones de Actores Secundarios / Sistemas Externos
    CU05 --- Propietario
    CU03 --- Nube
    CU06 -.->|"«extend»<br/>Respaldo remoto"| Nube
```

---



## Modelo de Dominio (Diagrama de Clases Conceptuales)




```mermaid
classDiagram
    direction TB

    class Mayordomo {
        +String idMayordomo
        +String nombreCompleto
        +String telefono
        +String usuario
        +Float tarifaComision
    }

    class Cuadrilla {
        +String idCuadrilla
        +String nombre
        +String comunidad
        +Boolean activa
    }

    class Trabajador {
        +String idTrabajador
        +String nombreCompleto
        +String apodo
        +String telefono
        +Boolean activo
    }

    class Predio {
        +String idPredio
        +String nombreParcela
        +String ubicacion
        +String propietario
    }

    class TipoLabor {
        +String idLabor
        +String nombreLabor
        +String modalidadPago
        +String unidadMedida
        +Float tarifaVigente
    }

    class Jornada {
        +String idJornada
        +Date fecha
        +String observaciones
        +String estadoSincronizacion
    }

    class RegistroAsistencia {
        +String idRegistro
        +Boolean asistio
        +Float cantidadDestajo
        +Float importeGanado
    }

    class Prestamo {
        +String idPrestamo
        +Date fechaEntrega
        +Float monto
        +String concepto
        +Boolean descontado
        +String estadoSincronizacion
    }

    class GastoTraslado {
        +String idGasto
        +Date fecha
        +String tipoGasto
        +Float monto
        +String descripcion
        +String estadoSincronizacion
    }

    class LiquidacionSemanal {
        +String idLiquidacion
        +Date fechaInicio
        +Date fechaCorteSabado
        +Float totalBrutoManoObra
        +Float totalPrestamosDescontados
        +Float totalGastosTraslado
        +Float gananciaNetaMayordomo
        +Boolean cerrada
    }

    class DetallePagoTrabajador {
        +String idDetalle
        +Int diasTrabajados
        +Float totalUnidadesDestajo
        +Float subtotalGanado
        +Float prestamosDeducidos
        +Float pagoNetoEntregado
    }

    %% Relaciones y Multiplicidades
    Mayordomo "1" --> "1..*" Cuadrilla : administra
    Cuadrilla "1" o-- "1..*" Trabajador : agrupa
    Mayordomo "1" --> "0..*" Jornada : registra
    Jornada "0..*" --> "1" Cuadrilla : corresponde a
    Jornada "0..*" --> "1" Predio : se realiza en
    Jornada "1" *-- "1..*" RegistroAsistencia : contiene
    Trabajador "1" --> "0..*" RegistroAsistencia : participa en
    RegistroAsistencia "0..*" --> "1" TipoLabor : aplica tarifa de

    Trabajador "1" --> "0..*" Prestamo : solicita
    Mayordomo "1" --> "0..*" Prestamo : otorga

    Cuadrilla "1" --> "0..*" GastoTraslado : genera
    Mayordomo "1" --> "0..*" GastoTraslado : registra

    Cuadrilla "1" --> "0..*" LiquidacionSemanal : liquida en
    LiquidacionSemanal "1" *-- "1..*" DetallePagoTrabajador : desglosa
    Trabajador "1" --> "0..*" DetallePagoTrabajador : recibe
```

---


### DSS — CU01: Registrar Asistencia y Labor Diaria

```mermaid
sequenceDiagram
    autonumber
    actor M as Mayordomo
    participant S as :SistemaAgroCuadrilla

    M->>S: iniciarRegistroJornada(fecha, idPredio, idLabor)
    S-->>M: mostrarTrabajadoresYTarifa(listaTrabajadores, modalidadPago, tarifaVigente)

    loop Por cada trabajador en la cuadrilla
        M->>S: registrarAsistenciaYAvance(idTrabajador, asistio, cantidadDestajo)
        S-->>M: mostrarImporteCalculado(importeGanado)
    end

    M->>S: confirmarJornada()

    alt Con conexión disponible
        S->>S: guardarJornadaLocal(Sincronizado)
        S-->>M: confirmarGuardado(Jornada registrada)
    else Sin conexión a red
        S->>S: guardarJornadaLocal(Pendiente_Sincronizacion)
        S-->>M: notificarModoOffline(Guardado local pendiente de sincronizar)
    end
```


---


## DSS — CU02: Registrar Préstamo y Calcular Liquidación Sabatina

```mermaid
sequenceDiagram
    autonumber
    participant M as Mayordomo
    participant S as :SistemaAgroCuadrilla

    opt Registro de préstamo o vale entre semana
        M->>S: seleccionarTrabajadorParaPrestamo(idTrabajador)
        S-->>M: mostrarSaldoAcumuladoYDeudas(saldoEstimado, adeudoPrevio)
        M->>S: registrarPrestamo(idTrabajador, montoVale)
        alt Monto válido
            S-->>M: confirmarPrestamoRegistrado(nuevoAdeudoTotal)
        else Monto excede saldo estimado o es inválido
            S-->>M: solicitarConfirmacionOValidacion(alertaMonto)
        end
    end

    M->>S: iniciarLiquidacionSabatina(idSemana)
    S-->>M: mostrarResumenTrabajadores(listaLiquidacionIndividual)
    M->>S: ingresarGastosTransporte(montoTroca)
    S-->>M: mostrarResumenGeneralCuadrilla(totalPagado, totalVales, montoTroca, gananciaNetaMayordomo)
    M->>S: confirmarCierreLiquidacionSabatina()

    alt Con conexión disponible
        S-->>M: confirmarLiquidacionGuardada(Sincronizado)
    else Sin conexión a red
        S-->>M: notificarModoOffline(Guardado local pendiente de sincronizar)
    end
```


---


## DSS — CU03: Sincronizar Datos Locales con la Nube

```mermaid
sequenceDiagram
    autonumber
    participant M as Mayordomo
    participant S as :SistemaAgroCuadrilla

    M->>S: iniciarSincronizacion()
    S-->>M: verificarConectividadYPendientes(estadoRed, totalPendientes)

    alt Sin conexión a internet
        S-->>M: notificarModoOffline(Datos conservados en local pendientes de envio)
    else Con conexión disponible
        M->>S: confirmarEnvioYActualizacion()
        alt Transmisión exitosa de lotes y catálogo
            S-->>M: mostrarResumenSincronizacion(lotesEnviados, catalogoActualizado)
        else Falla de red o conflicto en registro
            S-->>M: notificarFallaOConflicto(lotePendienteOObservado)
        end
    end
```

