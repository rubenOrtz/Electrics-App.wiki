# Bootstrapping robusto para aplicaciones industriales

Para garantizar que Electrics-App funcione de manera fiable en modo Offline-First (sin conexión), el proceso de arranque sigue un flujo estricto de inicialización de servicios críticos (Base de datos Isar, Inyección de dependencias, etc.) antes de liberar la interfaz al usuario.

## 📊 Diagrama de Flujo: main.dart

Este diagrama describe el proceso desde que el usuario toca el icono de la app hasta que el motor de física y los estados de Bloc están listos.

## Code snippet

<div align="center">

```mermaid
flowchart TD
    A[App Launch] --> B[main]
    B --> C[WidgetsFlutterBinding.ensureInitialized]
    C --> D[FlutterNativeSplash.preserve]
    D --> E[runApp MyApp]
    E --> F[_MyAppState.initState]
    F --> G[addPostFrameCallback]
    G --> H[_initializeApp]
    
    H --> I{Initialization}
    I -->|Success| J[setState _isInitialized = true]
    I -->|Error| K[setState _hasError = true]
    
    J --> L[Future.delayed 300ms]
    L --> M[FlutterNativeSplash.remove]
    M --> N[MultiBlocProvider with Full App]
    
    K --> O[Show Error UI with Retry]
    O -->|User clicks Retry| H
    
    style A fill:#135BEC,color:#fff
    style D fill:#135BEC,color:#fff
    style M fill:#4CAF50,color:#fff
    style K fill:#F44336,color:#fff
```

</div>

## 🔍 Detalles del Proceso

### 1. **Preservación del Splash**

Utilizamos FlutterNativeSplash.preserve para evitar que el sistema operativo elimine la pantalla de carga antes de que nuestra base de datos local y los casos de uso estén inyectados. Esto evita "flashes" blancos y errores de null-pointer.

### 2. **El bloque _initializeApp**

En este punto, el sistema realiza las siguientes tareas críticas:

- Inyectamos las dependencias: Configuración de get_it (ver injection_container).

- Abrimos Isar: Inicialización del almacenamiento local para proyectos y componentes.

- Cargamos las Preferencias: Idioma, tema y configuración de usuario.

### 3. **Gestión de Errores Críticos**

Si la inicialización falla (por ejemplo, corrupción de DB o falta de permisos de almacenamiento), la app no se cierra. En su lugar, entra en el estado _hasError mostrando una interfaz de recuperación que permite al ingeniero reintentar el arranque sin reiniciar la app manualmente.
