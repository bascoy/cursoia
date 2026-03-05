# 🗺️ Diagrama: Flujo de Navegación del Usuario

## Descripción
Este diagrama muestra todas las pantallas, modales y transiciones posibles en el Gestor de Tareas ICE. Ilustra cómo el usuario navega entre diferentes vistas y estados.

---

```mermaid
graph TD
    Start["🚀 Usuario abre app"] --> MainScreen["📱 MAIN SCREEN<br/>ListaTareas vacía o previa"]
    
    MainScreen --> FormInput["📝 Focus en Input\nTaskInputForm"]
    
    FormInput -->|Usuario tipea| InputValid{"Validación:<br/>10-200 cts?"}
    InputValid -->|No| FormInput
    InputValid -->|Sí| BtnEnabled["✅ Botón 'Analizar IA'\nhabilitado"]
    
    BtnEnabled -->|Click Analizar| Loading["⏳ Loading State<br/>Esperando API Gemini"]
    
    Loading -->|✅ Éxito| PriorityModal["📲 PRIORITY MODAL abre<br/>Muestra valores ICE<br/>Usuario revisa & ajusta"]
    
    Loading -->|❌ Error| ErrorMsg["⚠️ Mensaje de error<br/>Opción reintentar"]
    ErrorMsg -->|Reintentar| Loading
    
    PriorityModal -->|Usuario click| PriorityActions{Acción en Modal}
    
    PriorityActions -->|Guardar Tarea| SaveTask["💾 Guardar en Context<br/>Actualizar localStorage"]
    PriorityActions -->|Editar Valores| EditValues["🎚️ Sliders editables<br/>Score recalcula real-time"]
    EditValues -->|Confirmar| SaveTask
    PriorityActions -->|Cancelar| CancelModal["❌ Modal cierra<br/>Input mantiene descripción"]
    
    SaveTask --> TaskAdded["✨ Tarea aparece en lista<br/>Ordenada por Score ICE"]
    TaskAdded --> InputClean["🔄 Input limpiado\nFocus regresa"]
    InputClean --> FormInput
    
    CancelModal --> FormInput
    
    TaskAdded --> TaskCard["🎨 TaskCard visible<br/>Con I, C, E, Score"]
    
    TaskCard -->|Usuario interactúa| CardActions{Acción en Card}
    
    CardActions -->|Ver Explicación| DetailModal["📖 TASK DETAIL MODAL<br/>Explicación completa IA<br/>Modo VIEW"]
    CardActions -->|Editar| DetailModalEdit["✏️ TASK DETAIL MODAL<br/>Modo EDIT<br/>Sliders editables"]
    CardActions -->|Eliminar| DeleteModal["🗑️ DELETE CONFIRMATION<br/>Confirmar eliminación"]
    
    DetailModal -->|Click Cerrar| TaskAdded
    DetailModalEdit -->|Guardar| UpdateTask["💾 Actualizar en Context<br/>Recalcular Score<br/>Reordenar lista"]
    UpdateTask --> TaskAdded
    DetailModalEdit -->|Cancelar| TaskAdded
    
    DeleteModal -->|Confirmar| DeleteTask["🗑️ Eliminar de Context<br/>Borrar de localStorage"]
    DeleteTask --> ListUpdated["📋 Lista actualizada<br/>Tarea desaparece"]
    ListUpdated --> FormInput
    DeleteModal -->|Cancelar| TaskAdded
    
    TaskAdded -->|Usuario abre navegador| Reload["🔄 F5 / Reload"]
    Reload --> LoadData["📂 Cargar datos localStorage"]
    LoadData --> RestoreList["✅ Lista restaurada\ncon tareas previas"]
    RestoreList --> MainScreen
    
    style Start fill:#e1f5ff
    style MainScreen fill:#f0f4c3
    style PriorityModal fill:#fff9c4
    style DetailModal fill:#f8bbd0
    style DeleteModal fill:#ffccbc
    style SaveTask fill:#c8e6c9
    style TaskAdded fill:#b2dfdb
    style Reload fill:#e0e0e0
```

---

## 📋 Descripción de Estados

### **MAIN SCREEN** (Principal/Siempre Visible)
```
+─────────────────────────────────────────+
│ NAVBAR                                  │
├─────────────────────────────────────────+
│ ┌─ INPUT SECTION ─────────────────────┐ │
│ │ Descripción... [Analizar con IA]    │ │
│ └─────────────────────────────────────┘ │
├─────────────────────────────────────────+
│ ┌─ TASK LIST -────────────────────────┐ │
│ │ [TaskCard 1]                        │ │
│ │ [TaskCard 2]                        │ │
│ │ [TaskCard N]                        │ │
│ └─────────────────────────────────────┘ │
├─────────────────────────────────────────+
│ FOOTER (Info)                           │
└─────────────────────────────────────────+
```

### **PRIORITY MODAL** (Modal #1 - Overlay)
```
Modal abre cuando IA responde exitosamente
- Muestra valores sugeridos I, C, E
- Score ICE calculado
- Explicación de IA
- Acciones: Guardar | Editar | Cancelar
```

### **TASK DETAIL MODAL** (Modal #2 - Overlay)
```
Modal abre con click "Ver Explicación" o "Editar"
- Modo VIEW: Solo lectura, información detallada
- Modo EDIT: Sliders editables, actualización real-time
- Explicación completa de IA
```

### **DELETE CONFIRMATION** (Modal #3 - Overlay)
```
Modal abre con click "Eliminar"
- Confirmación de eliminación
- Muestra descripción de tarea
- Acciones: Confirmar | Cancelar
```

---

## 🔄 Flujos Principales

### **Flujo Crear Tarea (Linear)**
```
Input → Validación → Click Analizar → Loading → API → 
Priority Modal → Guardar → Lista actualizados → Input limpio
```

### **Flujo Editar Tarea**
```
TaskCard → Click Editar → Detail Modal (EDIT) → 
Sliders → Guardar → Lista reordenada
```

### **Flujo Ver Detalles**
```
TaskCard → Click Ver → Detail Modal (VIEW) → Leer → Cerrar
```

### **Flujo Eliminar Tarea**
```
TaskCard → Click Eliminar → Delete Modal → 
Confirmar → Lista actualizada
```

### **Flujo Persistencia (Hidden)**
```
Crear/Editar/Eliminar → localStorage.setItem() → 
Reload → localStorage.getItem() → Lista restaurada
```

---

## 🎯 Puntos de Decisión

1. **¿Descripción válida?** → Habilitar/deshabilitar botón
2. **¿API responde?** → Modal o Error
3. **¿Usuario acepta valores?** → Guardar | Editar | Cancelar
4. **¿Usuario edita tarea?** → Reordenar lista
5. **¿Usuario recarga app?** → Restaurar localStorage

---

## 🚪 Puntos de Entrada

- ✅ Primera vez: App vacía
- ✅ Reload: Datos persistidos
- ✅ URL directa: Mismo estado

---

## 📤 Puntos de Salida

- ✅ Cerrar navegador (datos persisten)
- ✅ Limpiar localStorage manualmente
- ✅ Borrar todas las tareas

---

## 💾 Persistencia

- **Trigger**: Cualquier cambio (crear, editar, eliminar)
- **Storage**: localStorage
- **Key**: `gestor-tareas-ice`
- **Formato**: JSON stringificado
- **Capacidad**: ~5-10MB (suficiente para 1000+ tareas)

---

## ⚠️ Manejo de Errores

| Error | Ubicación | Acción |
|-------|-----------|--------|
| API Gemini fuera de servicio | During Loading | Mensaje + Reintentar |
| localStorage no disponible | On Save | Warning en consola + Continue |
| Descripción inválida | Input | Botón deshabilitado |
| Valor Ease = 0 | Modal/Detail | Prevenir (min 1) |

---

## 🎨 Transiciones Visuales

- Input → Loading: Fade-in spinner
- API responde → Modal: Slide-up con backdrop
- Modal cierra → List: Tarea aparece animada
- Tarea eliminada → List: Fade-out
- Reload → List: Restauración silenciosa (no visible)
