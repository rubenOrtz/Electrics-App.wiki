# 🧬 El algoritmo de la doble pasada

El "corazón" de Electrics-App es un motor de cálculo bidireccional que trata la instalación eléctrica como un Grafo de dible sentido. A diferencia de las calculadoras lineales simples, este motor realiza dos recorridos completos del árbol de nodos para asegurar la coherencia física de todo el sistema.

## 📊 Diagrama del Proceso de Cálculo

Este diagrama explica cómo los datos fluyen desde las cargas individuales hasta la fuente y viceversa:

<div align="center">

```mermaid
graph TD
    subgraph "Pasada 1: Ascendente (Bottom-Up)"
        A1[Cargas/Consumos] -->|Suma Vectorial P y Q| B1[Subcuadros]
        B1 -->|Coef. Simultaneidad| C1[Cuadro General]
        C1 -->|Cálculo de Ib| D1[Fuente de Energía]
    end

    subgraph "Pasada 2: Descendente (Top-Down)"
        D2[Fuente de Energía] -->|Propagación de Impedancia Z| C2[Cuadro General]
        C2 -->|Caída de Tensión ΔU| B2[Subcuadros]
        B2 -->|Icc Cortocircuito| A2[Cargas Finales]
    end

    D1 -.-> D2
    style A1 fill:#e1f5fe,stroke:#01579b
    style D1 fill:#fff9c4,stroke:#fbc02d
    style D2 fill:#fff9c4,stroke:#fbc02d
    style A2 fill:#e1f5fe,stroke:#01579b
```

</div>

# ¿Como funciona exactamente el motor de cálculo?

## 1. Pasada Ascendente: Flujo de Carga ($I_b$)

En esta fase, la aplicación recorre el árbol desde cargas (Loads) hasta la fuente (Source).

### Suma de Potencias

No sumamos amperios directamente. Realizamos una suma vectorial de Potencia Activa ($P$) y Reactiva ($Q$) para obtener la Potencia Aparente ($S$).

### Gestión de Desequilibrios

El motor calcula el reparto de cargas entre fases (L1, L2, L3) para detectar neutrales sobrecargados.
Resultados: Al final de esta fase, conocemos la Intensidad de Diseño ($I_b$) exacta en cada tramo de la instalación.
Archivo clave: electrical_math.dart2.

## 2. Pasada Descendente: Impedancias y Fallos

Una vez conocida la carga, el motor vuelve a bajar desde la fuente para calcular la "salud" de la red.

### Propagación de Impedancia

Calculamos la resistencia ($R$) y reactancia ($X$) acumulada de cada cable y conexión usando Pitágoras:$$Z_{nodo} = \sqrt{(\sum R)^2 + (\sum X)^2}$$

### Caída de Tensión ($\Delta U$)

Aplicamos las fórmulas de la norma UNE-HD 60364-5-52, considerando la temperatura real de servicio del conductor.

### Corrientes de Cortocircuito ($I_{cc}$)

Calculamos la $I_{cc}$ máxima (en bornes de protección) y mínima (al final de la línea) según la IEC 60909, asegurando que las protecciones magnéticas actúen correctamente.

### Validación Normativa Automatizada

Tras las dos pasadas, el ValidationEngine compara los resultados físicos con los límites legales definidos en el REBT

### Criterio de Capacidad

$I_b \leq I_n \leq I_z$ (La carga debe ser menor que la protección, y esta menor que la capacidad del cable). Básico para que no salga ardiendo.

### Criterio de Caída de Tensión

Verifica que el acumulado no supere el 3% (alumbrado) o 5% (fuerza), o los límites configurados por el ingeniero.

### Criterio de Cortocircuito

Comprueba que el poder de corte de la protección sea superior a la $I_{cc}$ en ese punto.

## 💡 Nota para Colaboradores

Si deseas modificar las constantes de resistividad o los factores de corrección por agrupamiento, consulta el archivo iz_constants.dart, donde están mapeadas las tablas de la UNE 21143.
