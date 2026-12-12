# Core bancario

> El sistema que lleva el saldo de cada cuenta y de cada crédito, contado para cualquier área: el libro mayor, las cuentas y los depósitos, los préstamos, la fábrica de productos, el cierre de cada noche, el tiempo real frente a los lotes, y cómo se moderniza o se migra un core sin perder un centavo.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/core-bancario/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/core-bancario/temario.html.

## Parte 1 · El libro mayor

Qué es el core, cómo anota el dinero y por qué su saldo es la verdad que todos los demás sistemas consultan.

### 01. El *core* en el banco: la fuente de verdad del saldo

Dónde está el core en el mapa de sistemas, qué hace y qué no hace, y por qué todo lo demás lo consulta.

- La analogía del cuaderno del almacén: una sola libreta donde se anota cada fiado y cada pago
- El mapa del banco en una página: canales, integración, *core*, tarjetas, pagos y contabilidad (a fondo en Cómo funciona un banco, cap. 2)
- Lo que hace el *core*: clientes, cuentas, productos, saldos, movimientos e intereses
- Lo que no hace: autorizar tarjetas, enrutar pagos o decidir fraude, y con quién habla para cada cosa
- *Core* completo, por módulos o en piezas: depósitos, préstamos, contabilidad y clientes
- Los usuarios del *core*: la oficina, operaciones, contabilidad, los canales y el regulador
- El banco del curso y su *core*: lo que vamos a abrir en cada capítulo

**Laboratorios**

- Mapa del core: haz clic en cada sistema alrededor del *core* y mira qué le pide, qué le entrega y qué deja de funcionar si el *core* no contesta
- ¿Quién tiene la razón?: la app, la tarjeta y el *core* muestran tres saldos distintos; sigue los movimientos y descubre cuál manda y por qué

**Lo que te llevas:** El *core* es la fuente de verdad del saldo: los demás sistemas lo consultan, lo copian o lo esperan, pero no lo contradicen.

### 02. El libro mayor: movimientos que no se borran

Cómo anota el core cada peso con partida doble, por qué un movimiento nunca se borra y cómo se obtiene un saldo.

- Partida doble en un minuto: cada peso sale de un lugar y entra en otro (a fondo en Finanzas)
- El libro mayor (*ledger*): movimientos inmutables y saldos que se calculan
- Corregir sin borrar: el reverso y el contraasiento
- Fecha de operación, fecha valor y fecha contable: tres fechas para un mismo movimiento
- Cuentas de clientes y cuentas internas: puentes, transitorias y suspenso
- Monedas, redondeos y el centavo que no aparece
- El rastro de auditoría: quién, cuándo, desde dónde y con qué autorización

**Laboratorios**

- Libro mayor en vivo: deposita, retira, transfiere y reversa, y mira cada movimiento de doble entrada y cómo cambia el saldo sin borrar nada
- Tres fechas: registra una transferencia el viernes por la noche con fecha valor del lunes y mira qué saldo ve la clienta, cuál gana intereses y cuál ve contabilidad

**Lo que te llevas:** En un libro mayor nada se borra: lo que se equivocó se corrige con otro movimiento, y el saldo es la suma de toda la historia.

### 03. Cuentas y depósitos: a la vista, de ahorro y a plazo

Cómo vive una cuenta en el core desde que se abre hasta que se cierra, y por qué el saldo que se ve no siempre es el que se puede usar.

- El ciclo de vida de una cuenta: apertura, activa, inactiva, bloqueada, embargada y cerrada
- Cuenta corriente, de ahorro y depósito a plazo: qué guarda el *core* de cada una
- Saldo contable, saldo disponible y retenciones: el hotel que retiene, el cheque en canje y el embargo
- Sobregiro y línea de crédito asociada: cuando el disponible es mayor que el saldo
- Depósitos a plazo: apertura, vencimiento, renovación automática y cancelación anticipada
- Cuentas inactivas y abandonadas: qué hace el *core* con el dinero que nadie reclama
- Lo que llega de afuera: la apertura digital y el conocimiento del cliente, en una línea (a fondo en Banca digital y omnicanal y en Prevención de lavado y sanciones)

**Laboratorios**

- Saldo disponible: la clienta paga con tarjeta, le retienen un monto en un hotel, deposita un cheque y le llega un embargo; mira cómo se mueven el saldo contable y el disponible
- Vida de un depósito a plazo: abre un depósito, elige renovación automática o no, cancélalo antes y mira cuánto interés pierde

**Lo que te llevas:** El saldo contable dice cuánto hay; el disponible dice cuánto se puede usar: confundirlos es la mitad de los reclamos.

### 04. Intereses y devengo: el cálculo de cada noche

Cómo calcula el core los intereses de millones de cuentas cada día, con qué base de días y qué pasa cuando cambia la tasa.

- Devengar es ganar un poco cada día aunque se pague cada mes
- Bases de cálculo: 360, 365 y días reales, y por qué cambian el resultado
- Tasas por tramo de saldo, tasas escalonadas y tasas preferenciales
- Capitalización: cuándo el interés se suma al saldo y empieza a ganar interés
- Cambio de tasa a mitad de mes: el cálculo por periodos
- Retenciones de impuestos sobre los intereses
- Recalcular hacia atrás: el movimiento con fecha valor pasada y el ajuste de intereses

**Laboratorios**

- Calculadora de devengo: mueve saldo, tasa, base de días y frecuencia de capitalización, y mira el interés de cada día y el del mes
- Fecha valor retroactiva: registra hoy un depósito con fecha de hace diez días y mira cómo el *core* recalcula los intereses de cada noche intermedia

**Lo que te llevas:** El interés se gana día a día con una base de cálculo escrita en el producto: el mismo saldo con otra base es otro número.

## Parte 2 · Los productos

Préstamos, la fábrica que lanza productos sin programar y el motor que convierte cada movimiento en contabilidad.

### 05. Préstamos en el *core*: del desembolso a la última cuota

Lo que pasa en el core después de que el crédito se aprueba: el desembolso, el plan de pagos, la mora, los cambios y la cancelación.

- Antes del *core*: la originación y el motor de decisión, en una línea (en Cómo funciona un banco, cap. 4)
- El desembolso: la cuenta del préstamo, la cuenta del cliente y los cargos iniciales
- El plan de pagos: sistema francés, cuota fija, capital fijo, periodos de gracia y pagos globales (el cálculo está en Finanzas)
- El cobro de la cuota: débito automático, orden de aplicación de los pagos y pagos parciales
- Mora: días de atraso, intereses moratorios, cambio de estado y lo que se pasa a cobranza
- Abonos extraordinarios, refinanciación y reestructuración: rehacer el plan sin perder la historia
- Préstamos de tasa variable: la revisión de tasa y la cuota que cambia
- Provisiones y castigo en una línea (a fondo en Gestión de riesgos)

**Laboratorios**

- Plan de pagos vivo: desembolsa un crédito para un carro, mueve tasa, plazo y gracia, y mira cada cuota con su capital, interés y saldo
- Pago a destiempo: la clienta paga tarde, paga de menos y luego abona de más; mira en qué orden aplica el *core* cada pago y cómo cambia el estado del préstamo

**Lo que te llevas:** Un préstamo en el *core* es un plan de pagos que se cumple, se atrasa o se rehace, y cada cambio deja rastro.

### 06. La fábrica de productos: lanzar una cuenta sin programar

Cómo se parametriza un producto en el core: tasas, comisiones, límites y reglas, y quién decide cada parámetro.

- La analogía del molde: un producto es una plantilla y cada cuenta es una pieza sacada de ella
- Producto, subproducto y condiciones particulares de un cliente
- Los parámetros: tasa, base de cálculo, comisiones, saldo mínimo, límites y cargos por servicio
- Reglas y eventos: qué pasa al abrir, al vencer, al quedar inactiva o al bajar del mínimo
- Paquetes y precios por relación: la cuenta gratis si tienes la nómina
- El tiempo de salida al mercado: de seis meses de desarrollo a dos semanas de configuración
- Gobierno del cambio: quién propone, quién aprueba y cómo se prueba un parámetro antes de producción

**Laboratorios**

- Crea un producto: arma una cuenta de ahorro para jóvenes eligiendo tasa, comisiones, saldo mínimo y límites, y simula un mes de cien clientes
- El parámetro equivocado: cambia una comisión sin probar y mira a cuántos clientes afecta y cuánto cuesta revertirlo

**Lo que te llevas:** Un buen *core* separa el producto del código: lo que cambia el negocio se configura, lo que no cambia se programa.

### 07. El motor contable: de cada movimiento al balance

Cómo se traduce cada operación del core, de tarjetas y de pagos en asientos, y cómo se cuadra el día contra el mayor general.

- El plan de cuentas regulado en una sección (el marco está en Cómo funciona un banco, cap. 5)
- La regla contable: cada tipo de movimiento con sus cuentas de débito y crédito
- El *core* como libro auxiliar y el mayor general del ERP
- Asientos en línea y asientos resumidos al cierre
- Cuadres: auxiliar contra mayor, *core* contra tarjetas y *core* contra el banco central
- Partidas pendientes y cuentas puente que no se vacían: el síntoma de un proceso roto
- Lo que produce el *core* para los reportes regulatorios

**Laboratorios**

- Reglas contables: asigna cuentas a diez tipos de movimiento, corre un día y mira si el balance cuadra; luego rompe una regla y encuentra el descuadre
- Cuenta puente: sigue una transferencia que sale del *core* pero no llega al otro sistema y mira cuánto tiempo queda el dinero en tránsito

**Lo que te llevas:** Cada movimiento tiene su regla contable; si una cuenta puente no vuelve a cero, hay un proceso que no terminó.

## Parte 3 · El día y la noche del core

Lo que pasa en línea durante el día, lo que espera a la noche y la arquitectura que lo hace posible.

### 08. Tiempo real frente a lotes: lo que no puede esperar y lo que sí

Por qué unos procesos se hacen en milisegundos y otros en la madrugada, y cómo conviven sin que el cliente lo note.

- La analogía de la caja y el cuadre: atender en el momento y contar al final del día
- En línea: consultas de saldo, débitos y créditos que se ven al instante
- Por lotes (*batch*): intereses, cuotas, comisiones, archivos de otros sistemas y reportes
- El memo: anotar ahora y asentar después
- Archivos que llegan y salen: nómina, compensación, tarjetas y regulador
- Hacia el tiempo real: pagos inmediatos a toda hora y el *core* que no puede cerrar (los pagos inmediatos están en Switch transaccional y pagos inmediatos)
- Procesamiento por eventos: cada movimiento como un mensaje que otros escuchan, en una línea (el bus y la mensajería están en Banca digital y omnicanal)

**Laboratorios**

- ¿En línea o en lote?: arrastra veinte procesos del banco a una columna u otra y mira qué pasa con el cliente y con la carga del sistema según tu decisión
- Nómina de medianoche: carga un archivo de nómina de cinco mil empleados en lote y en línea, y mira cuánto tarda, qué ven los empleados y qué se bloquea

**Lo que te llevas:** Lo que el cliente espera ver ya va en línea; lo que se puede contar después va en lote, y el memo une los dos mundos.

### 09. El cierre del día: la noche en que el banco cuenta todo

La cadena de procesos de cada madrugada: el orden, las dependencias, la fecha contable que avanza y qué hacer cuando uno falla.

- Qué es el cierre (*end of day*) y por qué todavía existe
- La cadena: cortes, intereses, cuotas, comisiones, vencimientos, contabilidad, reportes y respaldo
- Dependencias y orden: el proceso que no puede correr antes que otro
- La fecha contable que avanza y la ventana en la que el banco sigue atendiendo
- Fin de mes, fin de año y feriados: las noches largas
- El planificador de trabajos y el operador de turno
- Cuando un proceso falla: reanudar, reprocesar o revertir, y la hora límite de la mañana

**Laboratorios**

- Cierre del día: avanza la fecha contable y mira qué procesos corren, en qué orden y cuánto tarda cada uno; luego haz fallar uno a las dos de la mañana y decide si reanudas o reviertes
- Ventana que se achica: agrega cuentas y procesos hasta que el cierre no termina antes de las seis, y prueba paralelizar o mover procesos al día

**Lo que te llevas:** El cierre es una cadena con orden y dependencias: diseñarlo es decidir qué se puede reanudar y qué hay que deshacer si se rompe a medianoche.

### 10. Arquitectura del *core*: del *mainframe* a los microservicios

Cómo están hechos los cores por dentro, por qué tantos siguen en COBOL y qué cambia en los diseños nuevos.

- *Mainframe* y COBOL: por qué tantos *core* siguen ahí y por qué funcionan
- El monolito: una sola base de datos y un solo programa para todo
- Cores modulares y por componentes: depósitos, préstamos y clientes por separado
- El libro mayor por eventos: guardar los hechos y calcular el estado
- Consistencia: por qué un débito y un crédito tienen que pasar juntos o no pasar
- Rendimiento: cuántos movimientos por segundo y cuántas cuentas en una noche
- Continuidad del *core* en una línea: réplicas, sitio alterno, RTO y RPO (a fondo en Switch transaccional y pagos inmediatos)

**Laboratorios**

- Monolito o módulos: cambia una regla de comisiones en cada arquitectura y mira cuántas piezas hay que tocar, probar y desplegar
- Todo o nada: manda una transferencia y corta la luz entre el débito y el crédito, con y sin transacción, y mira dónde queda el dinero

**Lo que te llevas:** Un débito y su crédito pasan juntos o no pasan: cualquier arquitectura de *core* se juzga primero por eso.

## Parte 4 · Modernizar el core

Cuándo cambiar el core, cómo migrar sin perder un centavo y qué trae la nube.

### 11. Modernizar el *core*: reemplazar, envolver o ir por partes

Por qué un banco decide cambiar su core, las estrategias posibles y las migraciones públicas que salieron mal.

- Por qué cambiar: costo, personas que se jubilan, tiempo de salida al mercado y tiempo real
- Las opciones: reemplazo total (*big bang*), por módulos, el *core* paralelo y envolver con APIs
- El patrón de la higuera estranguladora (*strangler fig*): el sistema nuevo crece alrededor del viejo
- Comprar, construir o alquilar: los proveedores del mercado como ejemplos públicos
- El caso de negocio: cuánto cuesta, cuánto dura y qué riesgo se acepta
- Migraciones famosas que salieron mal y lo que enseñan (casos públicos)

**Laboratorios**

- Estrategia de modernización: elige reemplazo total, por módulos o higuera estranguladora, y mira costo, duración, riesgo y valor entregado mes a mes
- La higuera estranguladora: mueve productos uno por uno del *core* viejo al nuevo y mira cómo se reparte el tráfico y qué hay que mantener en los dos

**Lo que te llevas:** Un *core* no se cambia de una vez: se rodea, se le quitan funciones de a poco y se apaga cuando ya no hace nada.

### 12. Migración de datos: que cada saldo llegue igual

Cómo se pasan millones de cuentas, préstamos y su historia de un core a otro, se cuadran y se cambia de sistema en un fin de semana.

- Qué se migra: clientes, cuentas, saldos, préstamos con su plan de pagos, historia y parámetros
- Mapear: el producto viejo que no existe en el nuevo
- Limpiar los datos: duplicados, campos vacíos y cuentas que nadie entiende
- Ensayos generales: migrar, cuadrar, corregir y volver a migrar
- Cuadres de migración: número de cuentas, saldos totales e intereses del día siguiente
- El fin de semana del cambio (*cutover*): el plan hora por hora y el punto de no retorno
- Volver atrás: el plan de reversa y cuándo usarlo

**Laboratorios**

- Ensayo de migración: migra mil cuentas, mira el cuadre de saldos, encuentra las que no llegaron igual y corrige el mapeo hasta que todo cuadre
- Fin de semana de cambio: avanza el plan hora por hora, mete un problema el domingo a mediodía y decide si sigues o vuelves al sistema viejo

**Lo que te llevas:** Una migración se ensaya hasta que el cuadre da cero, y se decide de antemano a qué hora ya no hay vuelta atrás.

### 13. *Cores* en la nube y banca como servicio

El core nativo de nube, el core alquilado como servicio, lo que pide el regulador y el banco que presta su core a otros.

- Del centro de datos propio a la nube: qué cambia y qué no
- *Core* nativo de nube y *core* como servicio (SaaS): ejemplos públicos del mercado
- Escalar con la demanda: la quincena, el Viernes Negro y el pago de la nómina
- Lo que pide el regulador: proveedores críticos, ubicación de los datos, salida del proveedor y auditoría
- Banca como servicio (BaaS): el *core* que una fintech alquila a un banco con licencia
- Bancos digitales que nacieron en la nube: lo que hicieron distinto (casos públicos)
- Las APIs para aliados y las finanzas embebidas, en una línea (en Banca digital y omnicanal)

**Laboratorios**

- Costo en la nube y en casa: mueve el volumen de cuentas, los picos de la quincena y los años, y compara el costo de un centro de datos propio con el de la nube
- Salida del proveedor: el proveedor de nube sube el precio o falla; recorre el plan de salida y mira qué datos y qué funciones hay que tener listos

**Lo que te llevas:** Llevar el *core* a la nube cambia dónde corre y cómo escala, no la responsabilidad del banco por cada saldo.
