# 📋 Diagrama: Flujo de Crear Tareas

## Descripción
Este diagrama muestra el flujo completo que sigue el usuario desde que ingresa una descripción de tarea hasta que la confirma con los valores ICE sugeridos por IA.

---

```mermaid
flowchart TD
    A["👤 Usuario entra a la app"] --> B["⬜ Ve MAIN SCREEN\ncon lista vacía/previa"]
    
    B --> C["📝 Usuario escribe descripción\nMax 200 caracteres"]
    
    C --> D{¿Descripción\nválida?<br/>10-200 cts}
    D -->|No| C
    D -->|Sí| E["✅ Botón 'Analizar IA'\nse habilita"]
    
    E --> F["🔘 Usuario click\n'Analizar con IA'"]
    
    F --> G["⏳ Estado: LOADING\nSpinner activo\nBotón desactivado"]
    
    G --> H["🌐 Fetch a Google Gemini API\nEnvía: descripción"]
    
    H --> I{¿API responde\nOK?}
    I -->|Error| J["❌ Mostrar error\nIntentar de nuevo"]
    J --> F
    
    I -->|Éxito| K["📊 IA devuelve:\nI, C, E, Explanation"]
    
    K --> L["📲 PRIORITY MODAL abre\nMuestra valores sugeridos"]
    
    L --> M["🔢 Mostrar:\n- Impact (I) = 8\n- Confidence (C) = 7\n- Ease (E) = 6"]
    
    M --> N["📈 Calcular Score ICE\nFórmula: I × C / E\nResultado: 9.33"]
    
    N --> O["💡 Mostrar explicación IA\n'Tarea crítica, factible...'"]
    
    O --> P{¿Usuario acepta\nvalores sugeridos?}
    
    P -->|Sí| Q["✅ Click 'Guardar Tarea'"]
    P -->|No| R["✏️ Click 'Editar Valores'\nAjusta con sliders"]
    P -->|Rechaza| S["❌ Click 'Cancelar'\nVuelve a input"]
    
    R --> R2["🎚️ Ajusta manualmente:\nI, C, E con sliders"]
    R2 --> R3["⚡ Score recalculado\nen tiempo real"]
    R3 --> Q
    
    S --> C
    
    Q --> T["💾 Guardar en estado global\ntareas.push(nuevaTarea)"]
    
    T --> U["🔒 Actualizar localStorage\nGuardar array completo"]
    
    U --> V["📤 Modal cierra\nPRIORITY MODAL = false"]
    
    V --> W["🎨 TaskCard aparece animada\nen lista (ordenada por score)"]
    
    W --> X["🔄 Input limpio\nFocus regresa al input"]
    
    X --> Y["✨ Usuario listo para\ncreate siguiente tarea"]
    
    style A fill:#e1f5ff
    style G fill:#fff3e0
    style H fill:#f3e5f5
    style K fill:#f3e5f5
    style L fill:#fff9c4
    style P fill:#ffebee
    style Q fill:#c8e6c9
    style T fill:#c8e6c9
    style Y fill:#b2dfdb
```

---

## Detalles del Flujo

### 1️⃣ **Entrada de Descripción**
- Input controlado con validación en tiempo real
- Counter visual (X/200)
- Botón deshabilitado si descripción < 10 caracteres

### 2️⃣ **Petición a IA**
- Estado Loading con spinner
- Botón desactivado durante petición
- Timeout de 10 segundos máximo
- Manejo de errores con reintentos

### 3️⃣ **Respuesta de IA**
- Recibe: Impact, Confidence, Ease, Explanation
- Calcula Score: (I × C) / E
- Abre PRIORITY MODAL

### 4️⃣ **Revisión y Ajuste**
- Usuario puede aceptar valores sugeridos
- O ajustar manualmente con sliders
- Score se recalcula en tiempo real
- Explicación de IA siempre visible

### 5️⃣ **Confirmación**
- Guardar en estado global (Context API)
- Actualizar localStorage
- Cerrar modal
- Mostrar tarea en lista

### 6️⃣ **Limpieza**
- Input limpiado
- Focus regresa al input
- Usuario listo para siguiente tarea

---

## Estados de Error Contemplados
- ⚠️ Descripción inválida (< 10 o > 200)
- ⚠️ API Gemini falla
- ⚠️ Valor Ease = 0 (evitar división)
- ⚠️ localStorage no disponible
- ⚠️ Timeout en petición

---

## Métricas de Éxito
- ✅ Tarea creada en < 30 segundos
- ✅ Tarea persiste en localStorage
- ✅ Score visible y correcto
- ✅ Usuario puede revertir cambios
