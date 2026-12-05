# Red Textil Circular — MVP Android

**Caso:** Gestión de Perfil, Catálogo Gráfico y Contactos para la Red Textil Circular (DSY1105 · Desarrollo de Aplicaciones Móviles).  
**Contraparte:** Fundación Textil Circular (Catalina Herrera).

## 1. Integrantes del equipo
- **Felipe Avilés**
- **Javier Muñoz**
- **Matías Pérez**

## 2. Explicación del caso planteado
La **Fundación Textil Circular** impulsa la economía circular textil en Chile (reutilizar, reparar, suprarreciclar y reciclar), articulando a cientos de emprendedoras en las 16 regiones. Su flujo anterior presentaba limitaciones clave:
- **Brecha digital:** muchas emprendedoras (entre 18 y 80 años) tenían dificultades para usar Instagram o subir sus creaciones.
- **Google Forms y Excel:** generaban fichas estáticas con errores de tipeo y sin validación de **un solo RUT por cuenta**.
- **Dependencia externa y falta de autogestión:** el contacto se derivaba a WhatsApp/Instagram y no existía una vía directa para actualizar el catálogo o darse de baja del directorio.

## 3. Explicación de la solución propuesta
La aplicación Android (rama actual `main`, **Capa 1 — UI y Navegación**) complementa al directorio web con una interfaz minimalista y accesible (`minSdk 24`, Kotlin `2.0.0`, Jetpack Compose, Material 3 y Navigation Compose `2.7.7`). En esta etapa los datos operan en memoria desde [DatosDemo.kt](app/src/main/java/com/example/textilcircular/ui/preview/DatosDemo.kt), mientras `data/local`, `data/remote` y `data/repository` quedan preparados (`.gitkeep`) para la persistencia y conexión a API de etapas posteriores.

- **Identidad visual y accesibilidad:** [Theme.kt](app/src/main/java/com/example/textilcircular/ui/theme/Theme.kt), [Color.kt](app/src/main/java/com/example/textilcircular/ui/theme/Color.kt) y [Type.kt](app/src/main/java/com/example/textilcircular/ui/theme/Type.kt) definen un tema claro único de alto contraste (`TurquesaFundacion`, `AmarilloAcento`, cuerpo mínimo `16.sp`, botones `>= 52.dp` y doble señalización ícono + texto).
- **Acceso y registro guiado:** bienvenida, login (con accesos demo Emprendedora/Administradora) y registro en 4 pasos (`TOTAL_PASOS_REGISTRO = 4`) con selección cerrada Región → Comuna, hasta `2` rubros (`MAX_RUBROS = 2` sobre los `5` definidos en [Rubro.kt](app/src/main/java/com/example/textilcircular/model/Rubro.kt)) y consentimiento de la Ley N.º 21.719 (`aceptaLeyDatos`). *(Los errores de formato/RUT duplicado se previsualizan mediante un switch demo en pantalla).*
- **Emprendedora:** panel de inicio con visibilidad (`ACTIVA`/`OCULTA`), catálogo en cuadrícula con detalle (`HorizontalPager`) y formulario CRUD en memoria (límite provisorio de `5` fotos simuladas con placeholders), vista previa pública, chat interno en memoria, edición de perfil, sincronización simulada y baja voluntaria (`activa = false`).
- **Administración:** panel de métricas con barras nativas (`Box`), buscador y filtros por estado (`ACTIVA`, `OCULTA`, `POR_REVISAR`, `DADA_DE_BAJA`), moderación de fichas y auditoría/reenvío simulado de correos.

### Diagramas (arquitectura y modelo de datos)
```mermaid
flowchart TB
    MA["MainActivity + TextilCircularTheme"] --> Nav["NavHostApp (estado en memoria + DatosDemo)"]
    Nav --> UI["22 Pantallas (auth · home · catalog · chat · profile · admin)\n+ 15 Componentes accesibles + BarraNavegacion"]
    Nav --> Model["model/ (Emprendedora · Rubro · Producto · Conversacion\nMensaje · ItemSincronizacion · RegistroAutomatizacionCorreo · FichaAdminEmprendimiento)"]
    Nav -. "Pendiente (Capas 2 y 3)" .-> Data["data/ (local · remote · repository .gitkeep)"]
```

```mermaid
classDiagram
    class Emprendedora {
        +Int id
        +String rut
        +String nombre
        +String nombreComercial
        +String region
        +String comuna
        +List~Rubro~ rubros
        +Boolean activa
    }
    class Producto {
        +Int id
        +Int emprendedoraId
        +String nombre
        +String descripcionCorta
        +List~String~ fotos
        +Boolean pendienteSincronizar
    }
    class Conversacion {
        +Int id
        +String nombreCliente
        +Int mensajesNoLeidos
    }
    class Mensaje {
        +Int id
        +TipoEmisor emisor
        +String contenido
    }
    class FichaAdminEmprendimiento {
        +EstadoFichaEmprendimiento estadoFicha
        +List~String~ problemasDetectados
    }
    Emprendedora "1" --> "0..2" Rubro : rubros
    Emprendedora "1" <-- "0..*" Producto : emprendedoraId
    Emprendedora "1" <-- "0..*" Conversacion : emprendedoraId
    Conversacion "0..*" --> "0..1" Producto : productoAsociado
    Conversacion "1" *-- "0..*" Mensaje : conversacionId
    FichaAdminEmprendimiento "1" *-- "1" Emprendedora : emprendedora
```

### Flujos de navegación
Definidos en [Rutas.kt](app/src/main/java/com/example/textilcircular/ui/navigation/Rutas.kt) y [NavHostApp.kt](app/src/main/java/com/example/textilcircular/ui/navigation/NavHostApp.kt), divididos en 3 grafos:
- **Autenticación (`Bienvenida` como inicio):** deriva a `Registro` (4 pasos → `RegistroExitoso` → `Inicio`) o `Login` (requiere correo y clave no vacíos, o botones demo → `Inicio` / `PanelAdmin` limpiando pila con `popUpTo(0)`).
- **Emprendedora (`BarraNavegacionEmprendedora`):** 4 pestañas (`Inicio`, `Catalogo`, `Mensajes`, `Perfil`) y vistas secundarias sin barra inferior (`ProductoForm`, `ProductoDetalle`, `VistaPreviaPublica`, `Conversacion`, `EditarPerfil`, `Sincronizacion`, `BajaCuenta` → `BajaExitosa` → `Bienvenida`).
- **Administradora (`BarraNavegacionAdmin`):** 4 pestañas (`PanelAdmin`, `EmprendimientosAdmin`, `AutomatizacionesAdmin`, `CuentaAdmin`) y vistas secundarias (`DetalleEmprendimientoAdmin`, `FormEmprendimientoAdmin`).

```mermaid
flowchart LR
    B["Bienvenida"] --> R["Registro (4 pasos)"] --> RE["RegistroExitoso"] --> I["Inicio"]
    B --> L["Login"] -->|Emprendedora| I
    L -->|Administradora| PA["PanelAdmin"]

    subgraph Emp["Emprendedora (Barra inferior)"]
        I & C["Catalogo"] & M["Mensajes"] & P["Perfil"]
    end
    I & C --> PF["ProductoForm"]
    C --> PD["ProductoDetalle"] --> PF
    M --> CV["Conversacion"]
    P --> EP["EditarPerfil"] & VP["VistaPreviaPublica"] & SY["Sincronizacion"]
    P --> BC["BajaCuenta"] --> BE["BajaExitosa"] --> B

    subgraph Adm["Administradora (Barra inferior)"]
        PA & EA["EmprendimientosAdmin"] & AA["AutomatizacionesAdmin"] & CA["CuentaAdmin"]
    end
    PA --> EA --> DE["DetalleEmprendimientoAdmin"] --> FE["FormEmprendimientoAdmin"]
    EA --> FE
    CA --> B
```
- **Bienvenida y Login (`docs/capturas/01_bienvenida_login.png`)
  ![Bienvenida y Login](docs/capturas/bienvenida_login.png)
- **Registro Guiado (`docs/capturas/02_registro_guiado.png`)
  ![Registro Guiado](docs/capturas/datos.png)
- ![Registro Guiado](docs/capturas/emprendimiento.png)
- ![Registro Guiado](docs/capturas/ubicacion_contacto.png)
- ![Registro Guiado](docs/capturas/confirmacion.png)
- **Inicio y Catálogo (`docs/capturas/03_inicio_catalogo.png`)
  ![Inicio y Catálogo](docs/capturas/catalogo.png)
- **Mensajes y Perfil (`docs/capturas/04_mensajes_perfil.png`)
  ![Mensajes y Perfil](docs/capturas/mensajes_perfil.png)
- **Módulo Administración (`docs/capturas/05_admin_panel.png`)
  ![Panel de Administración](docs/capturas/panel_control.png)
  ![Panel de Administración](docs/capturas/emprendimientos.png)
- ![Panel de Administración](docs/capturas/automatizacion.png)
  
## 4. Cómo ejecutar
Abrir el proyecto en Android Studio (`JDK 17`, `AGP 8.5.2`) y ejecutar en emulador/dispositivo (`API 24+`), o compilar con `./gradlew assembleDebug`.

## 5. Disponibilidad del servidor (Entorno académico AWS EC2)
Esta aplicación corresponde a un **proyecto académico** cuyo backend (microservicios Spring Boot `ms-usuarios` y `ms-mercado`) está desplegado en una instancia **AWS EC2**.

* **Disponibilidad de la instancia:** al tratarse de un entorno académico, el servidor en la nube **no permanece encendido 24/7** y se habilita durante las sesiones de demostración y evaluación.
* **Comportamiento con el servidor encendido:** funcionamiento completo (autenticación con JWT, creación/edición de productos, mensajería en tiempo real, moderación administrativa y módulo educativo de Wikipedia).
* **Comportamiento con el servidor apagado:** la app permite abrir, iniciar sesión con los accesos demo, explorar datos precargados en SQLite (Room) y consultar la API externa de Wikipedia, pero las operaciones que requieren persistencia y token JWT en el servidor (crear/editar/eliminar productos, enviar mensajes nuevos y moderar fichas desde Administración) mostrarán aviso de conexión.
* **Ejecución local alternativa:** el código fuente completo de ambos microservicios se encuentra en `backend/ms-usuarios` y `backend/ms-mercado` en caso de requerir levantarlos de forma local con `./gradlew bootRun`.
