# Guión de Exposición - Marlon Pecho (Scrum Master & Developer)
**Proyecto:** Sistema Web Ohana Club (APF2)  
**Temas asignados:**  
* **Punto 4:** Integración Front-End / Back-End (Págs. 46–48, Sec. 12.6)  
* **Punto 7:** Despliegue de la V1 y Demostración en Vivo (Págs. 54–55, Sec. 12.8)

---

## ESTRUCTURA DE TU PRESENTACIÓN (Tiempo estimado: 4 a 5 minutos)

1. **Introducción técnica:** Presentar la arquitectura de comunicación e integración E2E.
2. **Explicación del Flujo de Integración (Punto 4):** Cómo viajan los datos entre React $\rightarrow$ FastAPI $\rightarrow$ PostgreSQL Supabase.
3. **Entorno de Despliegue (Punto 7):** Plataforma en la nube, URLs activas y control de versiones.
4. **Demostración en Vivo (Demo interactiva):** Flujo completo en pantalla compartida.

---

## GUIÓN PASO A PASO (Lo que debes decir literalmente)

### PARTE 1: INTRODUCCIÓN Y ENLACE CON TU COMPAÑERO (30 segundos)

> *"Buenos días / tardes profesora y compañeros. Mi nombre es Marlon Pecho, Scrum Master y desarrollador del proyecto Ohana Club.*
> 
> *Continuando con la presentación, una vez visto el diseño de la base de datos y la arquitectura de servicios en FastAPI explicados por mi compañero, yo les voy a sustentar el **Punto 4: la Integración Extremo a Extremo entre Front-End y Back-End**, y el **Punto 7: el Despliegue y funcionamiento real de nuestra Versión 1 (V1)**."*

---

### PARTE 2: PUNTO 4 - INTEGRACIÓN FRONT-END / BACK-END (1 minuto y medio)

> *"Para la integración de Ohana Club, implementamos una arquitectura desacoplada de 3 capas comunicadas mediante el protocolo HTTPS y formato estándar JSON:*
> 
> 1. **Capa de Presentación:** Desarrollada en **React con TypeScript y Tailwind CSS**, siguiendo estrictamente una filosofía **Mobile-First**. El personal del club atiende desde smartphones y tablets a pie de cancha, por lo que la interfaz no tiene scroll horizontal y cuenta con áreas táctiles mínimas de 44x44 píxeles según los requerimientos no funcionales RNF01 y RNF03.
> 
> 2. **Capa de Servicios:** Nuestra API en **Python FastAPI**, donde desacoplamos las rutas mediante routers modulares (`reservas`, `pos`, `caja` y `auth`). 
> 
> 3. **Capa de Datos:** **PostgreSQL en Supabase Cloud**, asegurando transacciones ACID para evitar cualquier inconsistencia financiera o duplicidad.
> 
> **¿Cómo funciona el ciclo de integración en tiempo real?**
> * En el módulo de **Reservas**, el Front-End captura los datos del cliente, espacio y rango horario, y realiza una petición `POST /api/reservas`. El Back-End intercepta la solicitud, ejecuta la validación algorítmica `check_time_conflict` contra la base de datos para garantizar que la cancha esté libre, calcula si aplica tarifa diurna de S/ 60 o nocturna de S/ 80 según el corte de las 18:00 h, y exige el adelanto obligatorio de S/ 10. Si todo es correcto, retorna un estado `200 OK` con el ID generado (por ejemplo `res-99868`), la interfaz bloquea el horario en el Calendario y renderiza de inmediato el comprobante digital listo para compartir por WhatsApp. Si hubiera un cruce, el servidor responde con un código `409 Conflict`, impidiendo cualquier sobreventa.
> 
> * En el módulo **Minimarket POS**, la integración conecta el catálogo con el inventario: al confirmar un cobro por Efectivo, Yape, Plin o Transferencia, el sistema registra la venta, emite el ticket interno y ejecuta el débito automático del stock en vivo."*

---

### PARTE 3: PUNTO 7 - DESPLIEGUE DE LA V1 Y DEMOSTRACIÓN EN VIVO (2 a 3 minutos)

*(Aquí pasas a compartir tu pantalla con el navegador abierto en la URL desplegada o en el sistema local)*

> *"Para el **Punto 7: Despliegue de la V1**, nuestra aplicación se encuentra publicada y en producción con certificación SSL en la plataforma **Vercel** en la dirección web pública `sistema-ohanaclub.vercel.app`, conectada a nuestro repositorio de **GitHub** bajo la estrategia de ramas GitFlow.*
> 
> *A continuación, voy a realizar la **demostración en vivo de los flujos críticos solicitados para el APF2**:*

#### **Paso 1: Control de Acceso y Panel Principal**
*(Muestras la pantalla de Login y entras al Dashboard)*
> *"Aquí podemos observar el inicio de sesión con roles diferenciados: Administrador y Encargado de turno, cumpliendo el requerimiento RF01 y RNF09 de seguridad.*
> *Al ingresar, tenemos el Panel Principal con accesos rápidos adaptados a la jornada de atención."*

#### **Paso 2: Calendario Interactivo y Reserva en Turno Nocturno**
*(Entras a Calendario y luego a Nueva Reserva)*
> *"En el Calendario, el encargado visualiza los bloques libres y ocupados distinguiendo claramente entre Cancha y Zona de Eventos. Contamos con un botón de acceso directo 'Hoy' para situarnos en la fecha actual.*
> *Vamos a agendar una reserva para hoy de **19:00 a 20:00 h**:*
> *Como la reserva inicia después del corte de las 18:00 h, el motor de tarifas calcula automáticamente la tarifa nocturna con luz a **S/ 80.00**. Se exige el adelanto fijo obligatorio de **S/ 10.00**, quedando un saldo pendiente de **S/ 70.00**.*
> *Al confirmar, se genera la constancia interna con opción de compartir a WhatsApp y el turno queda bloqueado en la agenda."*

#### **Paso 3: Cobro y Liquidación de Saldo**
*(Abres el turno agendado en el calendario o la notificación)*
> *"Cuando el cliente llega a la cancha, el sistema permite registrar el cobro del saldo restante de S/ 70 en efectivo o billetera digital, pasando la reserva a estado PAGADA y enviando ese dinero a la caja del día."*

#### **Paso 4: Minimarket POS y Descuento de Stock en Vivo**
*(Te diriges a Minimarket POS)*
> *"En el módulo POS, diseñamos una interfaz de venta ultrarrápida: el catálogo tiene categorías de texto limpio (Bebidas, Snacks, Galletas, Otros) con desplazamiento horizontal fluido.*
> *Al seleccionar productos, la caja de 'Venta Actual' se mantiene estática a la derecha para no perder de vista los totales ni el botón de cobro mientras se navega por el catálogo.*
> *Cobramos con Yape: el ticket se procesa inmediatamente y el stock visible en pantalla se descuenta en tiempo real sin requerir recargar la página."*

#### **Paso 5: Cierre de Caja y Arqueo en Vivo**
*(Entras al módulo de Cierre de Caja)*
> *"Finalmente, en el Cierre de Caja resolvemos una de las problemáticas centrales del negocio: la separación de ingresos. El sistema calcula en vivo el total ingresado por alquileres de infraestructura diferenciado del total de ventas del minimarket, y desglosa cuánto ingresó en Efectivo y cuánto por billeteras digitales, permitiendo al dueño realizar un arqueo exacto al terminar el turno."*

---

### PARTE 4: CIERRE Y CONCLUSIÓN (30 segundos)

> *"Con esto demostramos que nuestra Versión 1 cumple con el objetivo del APF2: un incremento de software funcional, desplegado, responsivo en celulares y tablets, con base de datos en la nube y trazabilidad completa de reservas, ventas y caja.*
> 
> *Le doy el pase a mi compañero Slatter para que detalle los controles de seguridad y los resultados de las pruebas funcionales. Muchas gracias."*

---

## PREGUNTAS CLAVE QUE TE PUEDE HACER LA PROFESORA Y CÓMO RESPONDER

* **Pregunta 1: ¿Qué pasa si se cae el Wi-Fi en el local mientras registran una reserva? (Riesgo R05)**  
  * **Tu respuesta:** *"El sistema cuenta con un banner de monitoreo de red en tiempo real. Si se interrumpe la conexión, notifica al personal que opera en modo seguro y valida la transacción antes de duplicar envíos al servidor, cumpliendo el requerimiento de confiabilidad RNF13."*

* **Pregunta 2: ¿Cómo garantizan que dos encargados no alquilen la misma cancha a la misma hora? (Riesgo R02)**  
  * **Tu respuesta:** *"Implementamos una doble validación: a nivel de API mediante la función `check_time_conflict` que rechaza solapamientos con código 409 Conflict, y a nivel de base de datos en PostgreSQL mediante una restricción de exclusión de rango temporal (`EXCLUDE USING gist`) que impide físicamente filas superpuestas para la misma zona."*

* **Pregunta 3: ¿Por qué el POS no emite boleta electrónica SUNAT?**  
  * **Tu respuesta:** *"Porque según el análisis del alcance (Sección 1.6 - Out of Scope), el objetivo del sistema es la gestión operativa interna del club y arqueo de caja. La facturación electrónica con SUNAT se dejó fuera de alcance para priorizar la rapidez y simplicidad táctil que el personal necesita en cancha."*
