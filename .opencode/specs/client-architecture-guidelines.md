# Lineamientos de Arquitectura de Desarrollo

**Fecha de Publicación:** 20/03/26

**Dueño del documento:** Fondo Nacional de Pensiones de los Trabajadores al Servicio del Estado (PENSIONISSSTE)

**Autor:** Jorge Adalberto Aguilar Gutiérrez (Softtek)

Clasificación de la información: ***CONFIDENCIAL***

Restricciones de uso:

El contenido de este documento es propiedad del Fondo Nacional de Pensiones de los Trabajadores al Servicio del Estado (PENSIONISSSTE), y solo para uso exclusivo de la Subdirección de Operaciones y Sistemas. Queda estrictamente prohibido cualquier reproducción total o parcial sin la autorización escrita por parte del PENSIONISSSTE. Este documento está sujeto a cambios. Los comentarios y correcciones al formato deberán ser enviados al dueño de este para su ***APROBACIÓN, PUBLICACIÓN Y DISTRIBUCIÓN***.

| **Audiencia a la que se dirige el documento** | **Propósito del documento**                                                                                                                                                                                                      |
|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Subdirección de Operaciones y Sistemas        | El documento de arquitectura para Desarrollo de proyectos PENSIONISSSTE, establece la visión técnica de la solución, define las decisiones clave y sirve como referencia común para guiar su construcción, evolución y operación |

Tabla de Revisión y/o Actualización:

Esta tabla se usa para enlistar la(s) modificación(es) que se hagan al contenido del documento, comenzando desde la creación; así como el indicar quien lo(s) aprueba para poder habilitar la publicación y/o distribución de este. ***La descripción debe ser detallada e incluir el nombre de quien aprueba los cambios.***

| Versión | Fecha en que se versiona<br>(dd/mm/aaaa) | Descripción de la modificación | Revisado por: | Fecha de Revisión<br>(dd/mm/aaaa) | Aprobado por: | Fecha de Aprobación<br>(dd/mm/aaaa) |
| --- | --- | --- | --- | --- | --- | --- |
| 1.0 | 20/03/2026 | Creación del documento | Marco Antonio Puga Malagón<br>Supervisor del Contrato | 27/03/2026 | Roque López Sánchez<br>Administrador del contrato | 27/03/2026 |
| 2.0 | 30/04/2026 | Actualización Arquitectura |  |  |  |  |

Contenido

[1. Objetivo y Alcance [4](#objetivo-y-alcance)](#objetivo-y-alcance)

[**2.** Principios de diseño (Solid y más allá) [4](#principios-de-diseño-solid-y-más-allá)](#principios-de-diseño-solid-y-más-allá)

[3. Metas y Restricciones de la Arquitectura [10](#metas-y-restricciones-de-la-arquitectura)](#metas-y-restricciones-de-la-arquitectura)

[4. Estructura de paquetes y organización de código. [12](#estructura-de-paquetes-y-organización-de-código.)](#estructura-de-paquetes-y-organización-de-código.)

[5. Firmas de aprobación. [15](#_Toc224894790)](#_Toc224894790)

# Objetivo y Alcance

El presente documento tiene como objetivo establecer el marco normativo técnico para el diseño, construcción de soluciones de software dentro de la organización. Estos lineamientos son de cumplimiento obligatorio para todos los desarrollos nuevos y las iteraciones mayores sobre los existentes. Su aplicación consistente garantiza la interoperabilidad, mantenibilidad, escalabilidad y seguridad de nuestros activos digitales, facilitando la incorporación de nuevos miembros al equipo y la evolución del ecosistema tecnológico.

# Principios de diseño (Solid y más allá)

El código debe adherirse a los principios de la Programación Orientada a Objetos y a las buenas prácticas de diseño para minimizar la deuda técnica y garantizar la evolución del sistema. 

- **S (Responsabilidad Única):** Cada clase, método y paquete debe tener una única razón para cambiar. Con esto separamos responsabilidades que pueden ser reutilizables. 

> **Escenario:** Tenemos un usuario que tiene que ser guardado en base de datos y al finalizar enviar un correo electrónico de bienvenida. 
>
> **// Clase solo para datos** 
>
> public class Usuario { private String nombre ……………} 
>
> **// Clase solo para acceso a datos** 
>
> Public class UsuarioRepository{  
>
> public void guardar(Usuario u) {  /\*lógica\*/ } 
>
> } 
>
> **// Clase solo para envio de correos electrónicos** 
>
> Public class EmailService{ 
>
> Public void enviarBienvenida(Usuario u) {  /\*lógica\*/ } 
>
> } 

 

- **O (Abierto/Cerrado):** Las clases deben estar abiertas para su extensión (herencia, composición) pero cerradas para su modificación. Con esto se puede agregar nuevas funciones sin cambiar código que ya funciona. 

> **Escenario:** El usuario solicita realizar pagos con distintos métodos de pago. 
>
> **// Interface para procesar pagos.** 
>
> public interface MetodoPago { void procesarPago(double monto); }  
>
> **// Clase para procesar pagos con tarjeta.** 
>
> public class PagoTarjeta implements MetodoPago { 
>
> public void procesarPago(double monto) { /\*lógica\*/  } 
>
> }  
>
> **// Clase para pagos en efectivo.** 
>
> public class PagoEfectivo implements MetodoPago { 
>
> public void procesarPago(double monto) { /\*lógica\*/  } 
>
> }  

- **L (Sustitución de Liskov):** Las clases derivadas deben poder sustituir a sus clases base sin alterar el correcto funcionamiento del programa. 

> **Escenario.** El usuario solicita realizar pagos por medio de su APP móvil o en tiendas de establecimiento permitidas. 
>
> **// Clase padre (abstract) contiene las funcionalidades comunes para cada escenario.** 
>
> public abstract class FormaPago { 
>
> protected double monto; 
>
> protected String transaccionId; 
>
> public abstract void prepararDatos(souble monto, String id); 
>
> } 
>
> **//Interfaces para comportamientos especificos.** 
>
> public interface ProcesableInmediato{ void realizarCobroDigital(); } 
>
> public interface GeneradorReferencia{ String obtenerCodigoReferencia(); } 
>
> **//implementaciones para cada escenario.** 
>
> public class PagoSpei extends FormaPago implements ProcesableInmediato{ 
>
> @Override 
>
> public void prepararDatos(souble monto, String id){  /\*lógica\*/ } 
>
> public void realizarCobroDigital(){ /\*lógica\*/ } 
>
> } 
>
> public class PagoEstablecimiento extends FormaPago implements GeneradorReferencia { 
>
> @Override 
>
> public void prepararDatos(souble monto, String id){  /\*lógica\*/ } 
>
> public void String obtenerCodigoReferencia(){ /\*lógica\*/ } 
>
> } 

- **I (Segregación de Interfaz):** Es preferible tener varias interfaces específicas que una interfaz de propósito general ("interfaz gorda"). 

> **Escenario. **En una librería se tienen dos tipos de usuario el lector y el escritor. 
>
> **// Interfaces específicas.** 
>
> Public interface Lector { void Leer(); } 
>
> Public interface Escritor { void Escribir(); } 
>
> // **Clases específicas.** 
>
> public class UsuarioLector impllements Lector {  
>
> void Leer() {/\*lógica\*/} 
>
> }  
>
> public class UsuarioEscritor impllements Escritor {  
>
> void Escribir() {/\*lógica\*/} 
>
> }  

- **D (Inversión de Dependencias):** Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones (interfaces). Inyectar dependencias por constructor, nunca por campo (@Autowired). 

> **Escenario.** Una clase necesita Controller necesita inyectar una clase de servicio. 
>
> @RestController 
>
> public class ArchivoController { 
>
> private final ArchivoService archivoService; 
>
> public ArchivoController(ArchivoService archivoService){ 
>
> this.archivoService = archivoService; 
>
> } 
>
> }  

**Prácticas Asociadas:** 

- **Arquitectura en Capas Microservicios:** Separación clara en Controlador (REST), Servicio (Lógica de negocio) y Repositorio (Acceso a datos). 

<!-- -->

- **Manejo de DTOs**: Usar Java Records para objetos de transferencia de datos inmutables. 

<!-- -->

- **Interfaces:** Uso de interfaces para polimorfismo. 

<!-- -->

- **Microservicios:** Bajo REST basado en desacoplamiento, la autonomía y la especialización. 

<!-- -->

- **Continuous Building:** Mediante Maven. 

<!-- -->

- **Control de versiones:** Mediante GitHub. 

<!-- -->

- **Gestión de Ramas: **Git Flow. 

> **Ramas principales:** 
>
>   **main**: **Intocable**. Contiene código que ya está en producción. 
>
> **development**: Es la rama de integración aquí se mezclan todos los  cambios nuevos. 
>
> **Ramas de soporte:** 
>
> **feature/nombre-tarea:** Nace de development, y finaliza en development. 
>
> **release/v1:** Nace de development, cuando se acerca una entrega es para corrección de bugs, no se añade funcionalidad. Al terminar se mezcla con main y development. 
>
> **hotfix/v1:** Nace de main. Sirve para corrección de errores críticos en producción. Se arregla y se mezcla con main y development. 

**Código Limpio:** prioriza la legibilidad y mantenibilidad del software se recomienda seguir los puntos siguientes: 

**BackEnd Java Spring.**

- **Nombres Descriptivos:** ¿Las variables dicen *qué son* y no *qué tipo son*? Evitar nombres genéricos de una letra o abreviaturas que solo el autor entiende. 

<!-- -->

- **Convenciones de Java:** Seguir el estándar de la industria ayuda a que cualquier desarrollador Java entienda el código al instante. 

<!-- -->

- **Clases:** PascalCase (ej. ReporteFinanciero, UsuarioController) 

<!-- -->

- **Métodos/Variables:** camelCase (ej. calcularTotal(), saldoPendiente) 

<!-- -->

- **Constantes:** UPPER_SNAKE_CASE (ej. MAX_RETRY_ATTEMPTS, DEFAULT_TIMEOUT) 

<!-- -->

- **Booleanos Claros:** Las variables booleanas responden a una pregunta de sí/no: **:** boolean isActivo;, boolean hasPermiso; 

<!-- -->

- **“NO usar números” ni Strings “Hardcodeados”:** números de texto suelto en el código no tiene contexto y es dificíl de cambiar masivamente.

>  if (status == 3) { ... } (¿Qué significa 3?). 
>
> **Correcto:** 
>
> Private static final int = ESTATUS_CANCELADO = 3; 
>
> if(status == CANCELADO) {……………………} 

- **Tamaño de Métodos:** ¿El método cabe en una pantalla (aprox. 20-30 líneas)? Si tienes que hacer *scroll* para ver el final del método, probablemente hace demasiadas cosas. Divide el método en sub-métodos con nombres descriptivos 

<!-- -->

- **Complejidad Ciclomática (Nesting Hell):** Evita la forma de "flecha" o pirámide causada por muchos if/else anidados. 

<!-- -->

- **No repetir código:** ¿Hay bloques de código copiados y pegados? Refactoriza, crea métodos descriptivos enfocados a cada tarea especifica y pueden ser reutilizables. 

<!-- -->

- **Parámetros de Método:** ¿El método recibe más de 2 parámetros? Muchos parámetros hacen el método difícil de usar y propenso a errores (confundir el orden). Utiliza records como parámetros. 

<!-- -->

- **No "dejar pasar" Excepciones: **Capturar una excepción y no hacer nada es la mejor forma de esconder bugs críticos.** Prohibido:** catch (Exception e) { e.printStackTrace(); } Envía un log y propaga la exception personalizada si es necesario. 

<!-- -->

- **Try-With-Resources (Crucial para migración): **puedes declarar los recursos dentro de los paréntesis del try, y Java se encarga de cerrarlos automáticamente. 

> **Correcto:** 
>
> try (Connection connection = getConnection();   
>      PreparedStatement pStatement = connection.prepareStatement(sql);   
>      ResultSet resultSet = pStatement.executeQuery()) {   
>      while (resultSet.next()) {   
>         // Gestionar ResultSet   
>     }   
> } catch (SQLException e) {   
>     throw new RuntimeException("Error al ejecutar la consulta.", e);   
> } 

- **Excepciones Específicas: **Descripción: catch (Exception e) captura TODO, incluso errores que no esperabas (como NullPointer), enmascarando el problema real. Usar catch (FileNotFoundException e) en lugar de catch (Exception e). 

<!-- -->

- **Verificación de Nulos: **Validar las entradas públicas para fallar rápido y claro. 

<!-- -->

- **Strings Vacíos: **Un espacio en blanco " " no es vacío, pero funcionalmente no sirve. 

<!-- -->

- **Colecciones Vacías: **Retornar null obliga a quien usa tu método a poner if (lista != null). Regla: Nunca retornar null en una Lista. Usa: return Collections.emptyList(); o return List.of(); 

<!-- -->

- **Concatenación en Bucles: **Los Strings en Java son inmutables. Concatenar con + crea un objeto nuevo en cada vuelta. Usar StringBuilder o Collectors.joining(). 

<!-- -->

- **No System.out.println: **System.out es lento, síncrono y no se puede apagar en producción. Usar SLF4J/Log4j: log.info("Proceso iniciado"); 

<!-- -->

- **No Exponer Datos Sensibles: **Nunca guardar secretos en texto plano. ¿El log muestra contraseñas, tokens JWT o tarjetas de crédito? Enmascarar datos: log.info("Tarjeta: \*\*\*\*-\*\*\*\*-\*\*\*\*-1234"); 

**Nota.** Guía de referencia: <https://www.oracle.com/java/technologies/javase/codeconventions-contents.html>

**FrontEnd (MicroFrontends Angular)**

- **Independencia:** Cada micro frontend debe ser desarrollado, probado y desplegado de forma autónoma sin depender de otros equipos.

- **Código Compartido Limitado:** Evitar la dependencia directa entre micro frontends para reducir el acoplamiento.

- **Aplicación Contenedor (Host):** Crear una aplicación shell (host) responsable de la navegación, autenticación y de cargar los micro frontends.

- **Ruteo:** El host define las reglas de ruteo para decidir qué micro frontend mostrar basado en la URL.

- **Componentes:** Sigue el principio de responsabilidad única (SRP). Los componentes deben ser pequeños, prefiriendo componentes de presentación (dumb) y de contenedor (smart).

- **Manejo de Datos:** Usa **RxJS** para la gestión de asincronía y tuberías (pipes) de datos en las plantillas. Evita suscribirse manualmente en el componente; usa el async pipe.

- **Tipado:** Aprovecha TypeScript al máximo, definiendo interfaces estrictas para compartir modelos entre microfrontends.

- **Nomenclatura:** Usa convenciones de nombres consistentes (ej. nombre.component.ts, nombre.service.ts) y estructura de archivos por funcionalidad (feature).

**Nota.** Guía de referencia: https://angular.dev/style-guide

# Metas y Restricciones de la Arquitectura

La seguridad es una responsabilidad compartida y se integra desde la primera línea de código, siguiendo el modelo de "Shift Left". 

**Autenticación/Autorización:** 

- Implementar filtros en la cadena de Spring Security es recomendable para validar JWTs (JSON Web Tokens) emitidos por el proveedor OAuth2 corporativo. 

<!-- -->

- La autorización se definirá a nivel de endpoint usando anotaciones como @PreAuthorize("hasRole('ADMIN')") y a nivel de método para lógica de negocio más fina. 

<!-- -->

- Validación de Entradas: Uso obligatorio de @Valid y anotaciones de jakarta.validation.constraints (e.g., @NotNull, @Pattern) en los DTOs de los controladores para prevenir inyecciones y asegurar la integridad de los datos. 

**Protección de Datos:** 

- En tránsito: Se recomienda la última versión de TLS. 

<!-- -->

- En reposo: Cifrado de datos sensibles a nivel de aplicación (usando una biblioteca de cifrado como Jasypt) o a nivel de base de datos (TDE), según la clasificación del dato. 

**OWASP Top 10:** 

- **Inyección SQL:** Prevenida mediante el uso exclusivo de consultas parametrizadas de Spring Data JPA. Prohibidas las consultas SQL nativas o Statement de JDBC. 

<!-- -->

- **Cross-Site Scripting (XSS):** Las APIs REST, al devolver datos estructurados (JSON), no son vulnerables por diseño. Si por alguna razón se devuelve HTML, se debe sanitizar la salida. 

**Backend Java - spring**

- **Dependencia de Sanitización:** Implementar **OWASP Java HTML Sanitizer en el backend** para limpiar cualquier cadena de texto que entre a la base de datos.  

<!-- -->

- Configura **Jackson** (el procesador JSON de Spring) con un serializador personalizado para que, al momento de generar el JSON de salida, convierta automáticamente caracteres peligrosos (como \< o \>) en sus entidades HTML equivalentes.  

<!-- -->

- Asegúrate de que el encabezado de respuesta sea siempre Content-Type: application/json, lo que indica al navegador que no debe interpretar el contenido como HTML.  

<!-- -->

- **Implementación de un Filtro/Serializer: **Configurar Jackson (el procesador JSON de Spring) para que limpie los strings automáticamente.   

**Frontend Angular.**  

- **Renderizado Seguro (Frontend):** Aprovecha la **Interpolación de Angular ** **({{ }})**: Esta herramienta escapa automáticamente el contenido, tratando cualquier script inyectado como simple texto plano.  

<!-- -->

- **Evita el uso de \[innerHTML\]**: Esta propiedad de Angular salta las protecciones de seguridad. Úsala únicamente con datos que hayan pasado por el DomSanitizer y que provengan de fuentes 100% confiables.  

**Auditoría y Control de Calidad:**  

- **Broken Access Control:** Probar exhaustivamente que los usuarios no puedan acceder a recursos de otros usuarios o realizar acciones para las que no están autorizados. 

<!-- -->

- **Gestión de Secretos:** Prohibido quemar credenciales en el código. Las contraseñas, API keys y URLs de bases de datos se inyectarán como variables de entorno o mediante un sistema de gestión de secretos (como HashiCorp Vault o los Secrets de Kubernetes). 

**Instrumentación de la Aplicación (Spring Boot 3 + Java 21)** 

- **Micrometer Tracing:** Dado que Java 21 y Spring Boot 3 ya no usan Spring Cloud Sleuth, es vital usar **Micrometer** para exponer métricas en formato Prometheus. 

<!-- -->

- **Virtual Threads:** Monitorear el rendimiento de los *Project Loom threads*. Es fundamental observar si el uso de hilos virtuales reduce el bloqueo en I/O. 

<!-- -->

- **Endpoint de Actuator:** Configurar el bean MeterRegistryCustomizer para añadir etiquetas (tags) globales como application_name, environment y server_instance. 

**Conectividad con Oracle Database** 

- **Oracle JDBC Telemetry:** Aprovechar las capacidades de los drivers modernos de Oracle para exponer estadísticas de tiempo de ejecución de queries hacia Micrometer. 

<!-- -->

- **DBA Exporter:** Considerar el uso de oracle_exporter (un binario separado) para obtener métricas internas de la base de datos (SGA, tablespaces, redologs) que la aplicación no ve. 

**Configuración del Ecosistema Prometheus** 

- **Relabeling:** Limpiar las métricas para eliminar el ruido innecesario de MBeans antiguos de WebLogic que no aportan valor al microservicio. 

- **Exposición de Métricas:** Se debe habilitar el endpoint de Prometheus en el archivo de configuración (application.yml):

<!-- -->

- **Métricas Personalizadas:** Utilizar la interfaz MeterRegistry de Micrometer para registrar métricas de negocio.

- **Service Discovery:** Configurar Prometheus para que detecte automáticamente las instancias de la aplicación (usando SD de Kubernetes si se despliega en OKE o configuración estática para instancias en OCI Compute).

- **Frecuencia de Raspado (Scrape Interval):** Definir un intervalo estándar de **15 a 30 segundos** para equilibrar la visibilidad en tiempo real con la carga sobre la red y el almacenamiento.

- **Retención de Datos:** Establecer un periodo de retención de al menos **15 días** para análisis de tendencias a corto plazo.

**Visualización y Alertas Críticas** 

- **Dashboards Estándar:** Importar el dashboard de la comunidad JVM para visualizar de inmediato el uso de memoria Heap, hilos (Threads), recolección de basura (GC) y rendimiento de CPU.

<!-- -->

- **Alertas Críticas:** Configurar umbrales de alerta para:

  - **Latencia (P99):** \> 2 segundos en servicios críticos.

  - **Disponibilidad:** Alertar si el servicio está "down" por más de 1 minuto.

  - **Uso de Recursos:** \> 80% de memoria o CPU de forma sostenida.

**Consideraciones de Seguridad y Nube**  

- **Seguridad de Endpoints:** El endpoint /actuator/prometheus debe protegerse mediante políticas de red (Security Lists en OCI) para que solo sea accesible por la instancia de Prometheus.

- **Etiquetado (Tagging):** Es indispensable que cada métrica incluya etiquetas de env (producción, desarrollo) y version para facilitar el filtrado en Grafana.

# Estructura de paquetes y organización de código.

La organización del código fuente sigue una arquitectura basada en **Capas con Orientación al Dominio**. El objetivo principal es mantener una alta cohesión y un bajo acoplamiento, facilitando la navegación, el testing y el mantenimiento evolutivo. 

La inyección de dependencias será a través de constructores (o setters) para garantizar el correcto funcionamiento de los test (mocks). 

**Backend: Organización de Paquetes (Spring Boot)** 

**Paquetes de Código Fuente (src/main/java):**

| **Paquete**                              | **Descripción**                                                                                           |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| mx.gob.pensionissste                     | Paquete raíz, contiene la clase principal de la aplicación Spring Boot                                    |
| mx.gob.pensionissste.common.util         | Clases de utilería y herramientas transversales (ej. generación de Trace ID).                             |
| mx.gob.pensionissste.config              | Configuraciones de la aplicación (CORS, OpenAPI, manejo de errores).                                      |
| mx.gob.pensionissste.controller          | Controladores REST (endpoints de la API).                                                                 |
| mx.gob.pensionissste.controller.dto      | Objetos de Transferencia de Datos (DTOs) para peticiones y respuestas.                                    |
| mx.gob.pensionissste.controller.mapper   | Mapeadores para convertir entre DTOs y modelos de dominio (usando MapStruct).                             |
| mx.gob.pensionissste.domain.model        | Modelos de dominio y entidades de negocio puras.                                                          |
| mx.gob.pensionissste.domain.repository   | Puertos (interfaces) de dominio para definir el acceso a datos.                                           |
| mx.gob.pensionissste.domain.service      | Interfaces de los servicios de negocio (casos de uso).                                                    |
| mx.gob.pensionissste.domain.service.impl | Implementación concreta de la lógica y reglas de negocio.                                                 |
| mx.gob.pensionissste.error               | Clases para la estandarización y estructuración de respuestas de error de la API.                         |
| mx.gob.pensionissste.exception           | Excepciones personalizadas para el manejo de reglas y errores de negocio.                                 |
| mx.gob.pensionissste.handler             | Interceptores globales para capturar excepciones y devolver respuestas estructuradas (@ControllerAdvice). |
| mx.gob.pensionissste.repository.adapter  | Adaptadores de infraestructura que implementan los puertos del dominio usando JPA.                        |
| mx.gob.pensionissste.repository.entity   | Entidades mapeadas directamente a las tablas de la base de datos (JPA @Entity).                           |
| mx.gob.pensionissste.repository.jpa      | Interfaces de repositorios de Spring Data JPA.                                                            |
| mx.gob.pensionissste.repository.mapper   | Mapeadores para convertir entre Entidades JPA y modelos de dominio.                                       |

**Paquetes de Pruebas (src/test/java):**

| **Paquete**                              | **Descripción**                                                                                  |
|------------------------------------------|--------------------------------------------------------------------------------------------------|
| mx.gob.pensionissste                     | Pruebas de integración de la clase principal y carga exitosa del contexto de Spring.             |
| mx.gob.pensionissste.common.util         | Pruebas unitarias de las clases y métodos utilitarios.                                           |
| mx.gob.pensionissste.config              | Pruebas unitarias de la inicialización de configuraciones de la aplicación.                      |
| mx.gob.pensionissste.controller          | Pruebas unitarias de los endpoints expuestos en los controladores REST.                          |
| mx.gob.pensionissste.controller.mapper   | Pruebas unitarias de la correcta conversión de datos de los mapeadores de DTO.                   |
| mx.gob.pensionissste.domain.service.impl | Pruebas unitarias exhaustivas de las reglas de lógica de negocio.                                |
| mx.gob.pensionissste.error               | Pruebas unitarias de los catálogos y formatos de respuesta de errores.                           |
| mx.gob.pensionissste.exception           | Pruebas unitarias de la correcta emisión de excepciones de negocio.                              |
| mx.gob.pensionissste.handler             | Pruebas unitarias que validan que el manejador global atrape correctamente las excepciones.      |
| mx.gob.pensionissste.repository.adapter  | Pruebas de los adaptadores de base de datos y su integración con los repositorios JPA.           |
| mx.gob.pensionissste.repository.mapper   | Pruebas unitarias que validan la correcta conversión entre entidades de base de datos y dominio. |

**MicroFrontend: Organización Modular (Angular)** 

**src/app**

| **Paquete**                            | **Descripción**                                                                               |
|----------------------------------------|-----------------------------------------------------------------------------------------------|
| mx.gob.pensionissste.core              | Servicios y configuraciones que deben instanciarse una sola vez en toda la aplicación.        |
| mx.gob.pensionissste.core.auth         | Maneja el ciclo de vida de la sesión, login y flujos de autenticación OAuth2/OIDC.            |
| mx.gob.pensionissste.core.interceptors | Intercepta peticiones para adjuntar el Bearer Token y manejar errores globales (401, 500).    |
| mx.gob.pensionissste.core.guards       | Lógica de control de acceso que decide si un usuario puede entrar a una ruta según sus roles. |
| mx.gob.pensionissste.core.services     | Servicios de comunicación con el backend que son transversales a toda la plataforma.          |
| mx.gob.pensionissste.shared            | Módulo de recursos compartidos. Todo lo que sea "presentacional" y sin lógica de negocio.     |
| mx.gob.pensionissste.shared.components | Componentes "tontos" (stateless) como botones, modales y tablas genéricas del ISSSTE.         |
| mx.gob.pensionissste.shared.pipes      | Transformación visual de datos: formato de moneda (MXN), fechas y texto.                      |
| mx.gob.pensionissste.shared.directives | Comportamientos reutilizables para elementos del DOM (ej. máscaras de entrada o tooltips).    |
| mx.gob.pensionissste.shell             | El contenedor principal que carga el layout (navbar/sidebar) y orquesta los Microfrontends.   |
| mx.gob.pensionissste.mfe-user          | Microfrontend o módulo funcional específico para la gestión de usuarios y sus vistas.         |
| mx.gob.pensionissste.models            | Interfaces y tipos TypeScript que deben ser el espejo de los DTOs definidos en Java.          |
| mx.gob.pensionissste.environments      | Variables dinámicas según el despliegue (URLs de APIs para Desarrollo, QA o Producción).      |

 

**Organización de Paquetes (Spring Batch)** 

**Paquetes de Código Fuente (src/main/java):**

| **Paquete**                                       | **Descripción**                                                                            |
|---------------------------------------------------|--------------------------------------------------------------------------------------------|
| mx.gob.pensionissste.batch                        | Paquete raíz institucional para el procesamiento por lotes.                                |
| mx.gob.pensionissste.batch.config                 | Configuración técnica: JobRepository, TransactionManager y beans de soporte.               |
| mx.gob.pensionissste.batch.jobs                   | Definición y ensamblado de los Jobs (flujo de trabajo y orquestación).                     |
| mx.gob.pensionissste.batch.steps                  | Contenedor de los pasos que componen un Job (orientados a Chunks).                         |
| mx.gob.pensionissste.batch.steps. steps.reader    | Lectura de fuentes (bases de datos, archivos de texto, colas de mensajes).                 |
| mx.gob.pensionissste.batch.steps. steps.reader    | Lectura de fuentes (bases de datos, archivos de texto, colas de mensajes).                 |
| mx.gob.pensionissste.batch.steps. steps.processor | Transformación de datos y aplicación de reglas de negocio institucionales.                 |
| mx.gob.pensionissste.batch.steps. steps.writer    | Escritura masiva de resultados (persistencia en BD o generación de archivos).              |
| mx.gob.pensionissste.batch.mapper                 | Conversión de formatos externos (ej. archivos de texto) a objetos de dominio Java.         |
| mx.gob.pensionissste.config                       | Configuración global de la aplicación (conexiones a BD de PENSIONISSSTE, seguridad, etc.). |

# Firmas de aprobación.

**Por “PENSIONISSSTE”**

| Roque López Sánchez Jefe de Departamento de Desarrollo<br>Administrador del Contrato<br>“PENSIONISSSTE” | Marco Antonio Puga Malagón Responsable de Área “A”<br>Supervisor del contrato<br>“PENSIONISSSTE” |
| --- | --- |

**Por “SOFTTEK”**

| Ángel Eduardo Guerrero García<br>Representante legal<br>“SOFTTEK” | Karla Paola Pulido Guillén,<br>Gerente de Proyecto<br>“SOFTTEK” |
| --- | --- |
