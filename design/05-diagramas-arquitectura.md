# 🎨 Diagramas de Arquitectura - React TypeScript

**Complemento a**: `04-arquitectura-react.md`  
**Propósito**: Visualizar estructura, flujos y relaciones de componentes

---

## 📊 Diagrama 1: Estructura de Carpetas Simplificada

```mermaid
graph TD
    ROOT["src/"]
    
    ROOT --> APP["📁 app/<br/>└─ App.tsx<br/>└─ App.css"]
    ROOT --> COMP["📁 components/"]
    ROOT --> CONT["📁 context/"]
    ROOT --> TYPES["📁 types/"]
    ROOT --> SERV["📁 services/"]
    ROOT --> HOOKS["📁 hooks/"]
    ROOT --> UTILS["📁 utils/"]
    ROOT --> STYLES["📁 styles/"]
    
    COMP --> COMP_LAYOUT["📁 layout/<br/>├─ Navbar<br/>├─ Footer<br/>└─ MainLayout"]
    COMP --> COMP_FORMS["📁 forms/<br/>├─ TaskInputForm<br/>└─ hooks/useTaskInput"]
    COMP --> COMP_TASKS["📁 tasks/<br/>├─ TaskList<br/>├─ TaskCard<br/>├─ TaskBadge<br/>└─ ScoreBar"]
    COMP --> COMP_MODAL["📁 modals/<br/>├─ Modal<br/>├─ PriorityModal<br/>├─ TaskDetailModal<br/>├─ DeleteConfirmationModal<br/>├─ LoadingState<br/>└─ ErrorState"]
    COMP --> COMP_SHARED["📁 shared/<br/>├─ Slider<br/>├─ Button<br/>├─ Badge<br/>└─ Toast"]
    
    CONT --> CONT_TASK["TaskContext.tsx<br/>TaskProvider.tsx<br/>types/<br/>hooks/"]
    TYPES --> TYPES_FILES["Task.ts<br/>ICE.ts<br/>API.ts<br/>UI.ts"]
    SERV --> SERV_FILES["iaService.ts<br/>storageService.ts<br/>taskService.ts<br/>validationService.ts"]
    HOOKS --> HOOKS_FILES["useLocalStorage.ts<br/>useDebounce.ts<br/>useAsync.ts"]
    UTILS --> UTILS_FILES["calculations.ts<br/>formatting.ts<br/>constants.ts<br/>errors.ts"]
    
    style ROOT fill:#f0f4c3
    style COMP fill:#fce4ec
    style CONT fill:#fff9c4
    style TYPES fill:#f3e5f5
    style SERV fill:#e1f5ff
    style HOOKS fill:#f0f4c3
    style UTILS fill:#c8e6c9
```

---

## 🏗️ Diagrama 2: Jerarquía de Componentes + DataFlow

```mermaid
graph TB
    APP["🚀 App.tsx<br/>═════════════<br/>Inicializa contexto<br/>Carga localStorage"]
    
    APP --> PROVIDER["📦 TaskProvider<br/>═════════════<br/>Context.Provider<br/>useReducer logic"]
    
    PROVIDER --> LAYOUT["📐 MainLayout<br/>═════════════<br/>├─ Navbar<br/>├─ Content<br/>└─ Footer"]
    
    LAYOUT --> NAVBAR["Navbar<br/>─────<br/>API Status<br/>Storage Status"]
    
    LAYOUT --> FORM["TaskInputForm<br/>─────────────<br/>├─ Input ctrl<br/>├─ Validación<br/>├─ Counter<br/>└─ onClick → acciones"]
    
    LAYOUT --> LIST["TaskList<br/>────────<br/>map(tareas)<br/>→ TaskCard"]
    
    LIST --> CARD["TaskCard (x N)<br/>───────────────<br/>├─ TaskBadge I<br/>├─ TaskBadge C<br/>├─ TaskBadge E<br/>├─ ScoreBar<br/>└─ Buttons<br/>[Ver|Editar|Elim]"]
    
    LAYOUT --> FOOTER["Footer<br/>──────<br/>Info API"]
    
    FORM -->|IAService| MODALS["Modals Layer<br/>════════════"]
    CARD -->|Click eventos| MODALS
    
    MODALS --> PRIOR["PriorityModal<br/>──────────────<br/>├─ Sliders I,C,E<br/>├─ Live Score<br/>├─ Explanation<br/>└─ [Guardar|Editar|Cancel]"]
    
    MODALS --> DETAIL["TaskDetailModal<br/>────────────────<br/>├─ State: VIEW|EDIT<br/>├─ Sliders editable<br/>└─ [Guardar|Cancel]"]
    
    MODALS --> DELETE["DeleteModal<br/>──────────<br/>├─ Confirmación<br/>└─ [Sí|No]"]
    
    PRIOR -->|onConfirm| ACTION1["TaskContext<br/>dispatch<br/>AddTask action"]
    
    DETAIL -->|onSave| ACTION2["TaskContext<br/>dispatch<br/>UpdateTask action"]
    
    DELETE -->|onConfirm| ACTION3["TaskContext<br/>dispatch<br/>DeleteTask action"]
    
    ACTION1 --> STORAGE1["storageService<br/>saveToStorage"]
    ACTION2 --> STORAGE2["storageService<br/>saveToStorage"]
    ACTION3 --> STORAGE3["storageService<br/>saveToStorage"]
    
    STORAGE1 --> RERENDER1["TaskList re-renderiza<br/>Ordena por score"]
    STORAGE2 --> RERENDER2["TaskList re-renderiza<br/>Actualiza posición"]
    STORAGE3 --> RERENDER3["TaskList re-renderiza<br/>Tarea desaparece"]
    
    style APP fill:#e1f5ff
    style PROVIDER fill:#fff9c4
    style LAYOUT fill:#f0f4c3
    style FORM fill:#f3e5f5
    style LIST fill:#fce4ec
    style MODALS fill:#ffccbc
    style PRIOR fill:#fff9c4
    style DETAIL fill:#f8bbd0
    style DELETE fill:#ffccbc
    style ACTION1 fill:#c8e6c9
    style ACTION2 fill:#c8e6c9
    style ACTION3 fill:#c8e6c9
```

---

## 🔄 Diagrama 3: Flujo de Estado (Context API)

```mermaid
graph TD
    REDUCER["useReducer Hook<br/>═══════════════<br/>Procesa acciones<br/>Actualiza estado"]
    
    REDUCER --> STATE["TaskState<br/>─────────<br/>tareas[]<br/>cargando<br/>error<br/>modals{}"]
    
    STATE --> CONTEXT["TaskContext<br/>──────────<br/>value objeto<br/>exportado"]
    
    CONTEXT --> PROVIDER["TaskProvider<br/>────────────<br/>Provider wrapper<br/>wraps App"]
    
    CONSUMER1["Components consume<br/>useTask hook"]
    CONSUMER2["Components dispatch<br/>useTaskActions hook"]
    
    PROVIDER --> CONSUMER1
    PROVIDER --> CONSUMER2
    
    CONSUMER1 --> READ["Leen estado<br/>tareas, cargando,<br/>modals, error"]
    
    CONSUMER2 --> DISPATCH["Disparan acciones<br/>─────────────<br/>crearTarea()<br/>actualizarTarea()<br/>eliminarTarea()<br/>openModal()"]
    
    DISPATCH --> ACTION["Action objects<br/>────────────<br/>{ type, payload }"]
    
    ACTION --> REDUCER
    
    READ --> RENDER["Components se<br/>re-renderizan<br/>con nuevo estado"]
    
    RENDER --> PERSIST["Side effect:<br/>localStorage sync"]
    
    style REDUCER fill:#fff9c4
    style STATE fill:#f3e5f5
    style CONTEXT fill:#b2dfdb
    style PROVIDER fill:#c8e6c9
    style CONSUMER1 fill:#e1f5ff
    style CONSUMER2 fill:#e1f5ff
    style DISPATCH fill:#fff3e0
    style ACTION fill:#f8bbd0
```

---

## 📡 Diagrama 4: Flujo de Crear Tarea (End-to-End)

```mermaid
sequenceDiagram
    participant User
    participant Form as TaskInputForm
    participant Service as iaService
    participant API as Gemini API
    participant Context as TaskContext
    participant Modal as PriorityModal
    participant Storage as localStorage
    participant List as TaskList

    User->>Form: Tipea descripción
    Form->>Form: Valida longitud
    User->>Form: Click "Analizar IA"
    
    Form->>Form: setLoading(true)
    Form->>Service: calcularICE(descripcion)
    
    Service->>API: POST + prompt
    API-->>Service: { I, C, E, explanation }
    Service-->>Form: Retorna IAResponse
    
    Form->>Form: setLoading(false)
    Form->>Context: dispatch openPriorityModal
    
    Context-->>Modal: isOpen = true
    Context-->>Modal: iaResponse = {...}
    
    Modal->>User: Muestra valores
    User->>Modal: Ajusta sliders (opcional)
    Modal->>Modal: Calcula score real-time
    
    User->>Modal: Click "Guardar"
    Modal->>Modal: Valida valores
    Modal->>Context: onConfirm(values)
    
    Context->>Context: dispatch addTask(newTask)
    Context->>Storage: saveToStorage('tareas', newTareas)
    Storage-->>Context: ✅ Guardado
    
    Context->>List: Triggers re-render
    List->>List: Ordena por score
    List-->>User: Tarea aparece en lista
    
    Modal->>Modal: Cierra (close modal)
    Form->>Form: Limpia input + focus
    User->>Form: ✅ Listo para siguente tarea
```

---

## 🧩 Diagrama 5: Com Tipos de Datos (TypeScript)

```mermaid
graph TD
    TASK["Task<br/>─────────<br/>id: string<br/>descripcion: string<br/>impact: 0-10<br/>confidence: 0-10<br/>ease: 1-10<br/>scoreICE: 0-100<br/>explanation: string<br/>createdAt: number"]
    
    ICE["ICEValues<br/>──────────<br/>impact: number<br/>confidence: number<br/>ease: number"]
    
    IARESP["IAResponse<br/>────────────<br/>impact: number<br/>confidence: number<br/>ease: number<br/>explanation: string"]
    
    CONTEXT["TaskContextValue<br/>──────────────<br/>tareas: Task[]<br/>cargando: bool<br/>error: string|null<br/>modals: ModalsState<br/><br/>crearTarea(desc)<br/>actualizarTarea(id)<br/>eliminarTarea(id)<br/>abrirModal()<br/>cerrarModal()"]
    
    MODAL["PriorityModalState<br/>─────────────────<br/>isOpen: bool<br/>iaResponse?: IAResponse<br/>isLoading?: bool<br/>error?: string"]
    
    DETAILMODAL["DetailModalState<br/>────────────────<br/>isOpen: bool<br/>taskId?: string<br/>mode: 'view'|'edit'"]
    
    TASK -->|contiene| ICE
    IARESP -->|convierte en| TASK
    CONTEXT -->|maneja| TASK
    CONTEXT -->|controla| MODAL
    CONTEXT -->|controla| DETAILMODAL
    
    style TASK fill:#f3e5f5
    style ICE fill:#b2dfdb
    style IARESP fill:#fff9c4
    style CONTEXT fill:#c8e6c9
    style MODAL fill:#ffccbc
    style DETAILMODAL fill:#f8bbd0
```

---

## 🔌 Diagrama 6: Services + Utilities

```mermaid
graph TD
    
    COMP["Components<br/>hacen requests"]
    
    COMP -->|calcularICE| IA["iaService.ts<br/>─────────────<br/>validar desc<br/>build prompt<br/>fetch Gemini<br/>parse response<br/>error handling"]
    
    COMP -->|crear/editar| TASK["taskService.ts<br/>──────────────<br/>generar ID<br/>validar valores<br/>calcular score<br/>merge updates"]
    
    COMP -->|guardar/cargar| STOR["storageService.ts<br/>───────────────<br/>stringify<br/>localStorage set<br/>parse<br/>localStorage get<br/>error handling"]
    
    COMP -->|validar| VAL["validationService.ts<br/>────────────────<br/>validarDescripcion<br/>validarICE<br/>validarTask"]
    
    TASK -->|calcula ICE| CALC["calculations.ts<br/>──────────────<br/>calcularScore()<br/>formatScore()"]
    
    COMP -->|formatea texto| FMT["formatting.ts<br/>────────────<br/>truncateText<br/>formatDate<br/>formatNumber"]
    
    COMP -->|constantes| CONST["constants.ts<br/>──────────<br/>MIN_LENGTH<br/>MAX_LENGTH<br/>API_KEY<br/>LIMITS"]
    
    COMP -->|maneja errores| ERR["errors.ts<br/>──────────<br/>CustomError<br/>errorMessages<br/>parseError()"]
    
    style IA fill:#e1f5ff
    style TASK fill:#f3e5f5
    style STOR fill:#fff9c4
    style VAL fill:#f8bbd0
    style CALC fill:#c8e6c9
    style FMT fill:#b2dfdb
    style CONST fill:#f0f4c3
    style ERR fill:#ffccbc
```

---

## 🎯 Diagrama 7: Hook Personalizados

```mermaid
graph TD
    
    COMP["Components"]
    
    COMP -->|acceso estado| USETASK["useTask()<br/>───────────<br/>return {<br/>  tareas,<br/>  cargando,<br/>  error,<br/>  modals<br/>}"]
    
    COMP -->|acciones| USEACT["useTaskActions()<br/>──────────────<br/>return {<br/>  crearTarea,<br/>  actualizarTarea,<br/>  eliminarTarea,<br/>  openModal,<br/>  closeModal<br/>}"]
    
    COMP -->|persistencia| USELOC["useLocalStorage<T><br/>────────────────<br/>return [data,<br/>setData]<br/>auto-sync"]
    
    COMP -->|async logic| USEASYNC["useAsync<T><br/>─────────────<br/>return {<br/>  data,<br/>  loading,<br/>  error<br/>}<br/>maneja promises"]
    
    COMP -->|debounce| USEDEB["useDebounce<T><br/>──────────────<br/>return debouncedValue<br/>delay 300ms"]
    
    USETASK --> CONTEXT["✓ Lee TaskContext"]
    USEACT --> CONTEXT["✓ Dispatch actions"]
    USELOC --> WINDOW["✓ Lee localStorage"]
    USEASYNC --> PROMISES["✓ Maneja promises"]
    USEDEB --> TIMER["✓ Usa setTimeout"]
    
    style USETASK fill:#fff9c4
    style USEACT fill:#c8e6c9
    style USELOC fill:#b2dfdb
    style USEASYNC fill:#f8bbd0
    style USEDEB fill:#ffccbc
    style CONTEXT fill:#e1f5ff
    style WINDOW fill:#e1f5ff
    style PROMISES fill:#e1f5ff
    style TIMER fill:#e1f5ff
```

---

## 📦 Diagrama 8: Dependencias entre Archivos

```mermaid
graph LR
    APP["App.tsx"]
    PROVIDER["TaskProvider"]
    CONTEXT["TaskContext"]
    LAYOUT["MainLayout"]
    FORM["TaskInputForm"]
    LIST["TaskList"]
    CARD["TaskCard"]
    PRIOR["PriorityModal"]
    
    TYPES["types/*"]
    HOOKS["hooks/*"]
    SERVICES["services/*"]
    UTILS["utils/*"]
    
    APP -->|importa| PROVIDER
    APP -->|importa| TYPES
    
    PROVIDER -->|crea| CONTEXT
    CONTEXT -->|usa| TYPES
    
    LAYOUT -->|renderiza| FORM
    LAYOUT -->|renderiza| LIST
    LAYOUT -->|renderiza| PRIOR
    
    FORM -->|usa| HOOKS
    FORM -->|usa| SERVICES
    
    LIST -->|mapea| CARD
    CARD -->|usa| HOOKS
    
    PRIOR -->|usa| HOOKS
    PRIOR -->|usa| UTILS
    
    FORM -->|usa| TYPES
    LIST -->|usa| TYPES
    CARD -->|usa| TYPES
    PRIOR -->|usa| TYPES
    
    SERVICES -->|usa| TYPES
    SERVICES -->|usa| UTILS
    
    style APP fill:#e1f5ff
    style PROVIDER fill:#fff9c4
    style CONTEXT fill:#c8e6c9
    style LAYOUT fill:#f0f4c3
    style FORM fill:#f3e5f5
    style LIST fill:#fce4ec
    style CARD fill:#fce4ec
    style PRIOR fill:#ffccbc
    style TYPES fill:#f3e5f5
    style HOOKS fill:#b2dfdb
    style SERVICES fill:#e1f5ff
    style UTILS fill:#f8bbd0
```

---

## 📊 Diagrama 9: Ciclo de Edición de Tarea

```mermaid
graph TD
    CARD["TaskCard<br/>Muestra tarea"]
    CARD -->|Click Editar| DETAIL["TaskDetailModal<br/>abre en modo EDIT"]
    
    DETAIL --> FORM["Form local<br/>copia datos<br/>de Task"]
    
    FORM -->|User ajusta valores| SLIDERS["Sliders I, C, E<br/>State: editForm"]
    
    SLIDERS -->|onChange| CALC["Calcula score<br/>en tiempo real<br/>render inmediato"]
    
    CALC --> DISPLAY["Muestra Score<br/>actulaizado"]
    
    USER1["Usuario<br/>click Guardar"]
    USER2["Usuario<br/>click Cancelar"]
    
    USER1 -->|onClick| VALIDATE["Valida editForm"]
    VALIDATE -->|✅ OK| SAVE["dispatch<br/>updateTask(id,<br/>editForm)"]
    VALIDATE -->|❌ Error| SHOW_ERR["Muestra error<br/>Usuario reintenta"]
    SHOW_ERR --> SLIDERS
    
    SAVE --> CONTEXT["TaskContext<br/>actualiza<br/>en estado"]
    CONTEXT --> STORAGE["storageService<br/>saveToStorage"]
    STORAGE --> RECALC["Recalcula score<br/>y reordena lista"]
    RECALC --> CLOSE["Modal cierra"]
    CLOSE --> CARD
    
    USER2 --> CLOSE
    
    style CARD fill:#fce4ec
    style DETAIL fill:#f8bbd0
    style FORM fill:# fff9c4
    style SLIDERS fill:#b2dfdb
    style CALC fill:#c8e6c9
    style DISPLAY fill:#e1f5ff
    style SAVE fill:#c8e6c9
    style STORAGE fill:#fff3e0
```

---

## ✨ Resumen Visual

| Aspecto | Componentes | Servicios | Estado |
|---------|-------------|-----------|--------|
| **Layout** | 3 | - | Global |
| **Formularios** | 2 | 1 | Local + Context |
| **Tareas** | 4 | 1 | Context |
| **Modales** | 5 | - | Context |
| **Shared** | 4 | - | Local |
| **Total** | **18** | **4** | **Context + Local** |

---

**Diagramas Completados**: ✅  
**Listo para Desarrollo**: ✅  
**Fecha**: 5 de Marzo de 2026
