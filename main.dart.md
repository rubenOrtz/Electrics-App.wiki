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
    style K fill:#F44336,color:#ff
```