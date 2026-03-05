# 🏗️ Arquitectura React + TypeScript - Gestor de Tareas ICE

**Papel**: Programador React Senior  
**Proyecto**: Gestor de Tareas Inteligente con IA  
**Stack**: React 18 + TypeScript + Context API + TailwindCSS  
**Fecha**: 5 de Marzo de 2026

---

## 📋 Contenido

1. [Estructura de Carpetas](#estructura-de-carpetas)
2. [División de Componentes](#división-de-componentes)
3. [Gestión de Estado](#gestión-de-estado-context-api)
4. [Tipado TypeScript](#tipado-typescript)
5. [Flujo de Datos](#flujo-de-datos)
6. [Arquitectura Detallada](#arquitectura-detallada)

---

## 🗂️ Estructura de Carpetas

```
src/
│
├── app/
│   ├── App.tsx                    (Componente raíz, configuración global)
│   └── App.css                    (Estilos globales)
│
├── components/                    (Componentes React)
│   │
│   ├── layout/
│   │   ├── Navbar.tsx             (Header con info de API & storage)
│   │   ├── Footer.tsx             (Información sobre API y términos)
│   │   └── MainLayout.tsx         (Layout wrapper - Navbar + Content + Footer)
│   │
│   ├── forms/
│   │   ├── TaskInputForm.tsx      (Input para descripción + validación)
│   │   ├── TaskInputForm.module.css
│   │   └── hooks/
│   │       └── useTaskInput.ts    (Custom hook - lógica input)
│   │
│   ├── tasks/
│   │   ├── TaskList.tsx           (Contenedor lista de tareas)
│   │   ├── TaskList.module.css
│   │   ├── TaskCard.tsx           (Tarjeta individual)
│   │   ├── TaskCard.module.css
│   │   ├── TaskBadge.tsx          (Badge ICE individual)
│   │   ├── TaskBadge.module.css
│   │   ├── ScoreBar.tsx           (Barra visual del score)
│   │   └── ScoreBar.module.css
│   │
│   ├── modals/
│   │   ├── Modal.tsx              (Wrapper base para modales)
│   │   ├── Modal.module.css
│   │   ├── PriorityModal.tsx      (Modal de valores IA)
│   │   ├── PriorityModal.module.css
│   │   ├── TaskDetailModal.tsx    (Modal de detalles)
│   │   ├── TaskDetailModal.module.css
│   │   ├── DeleteConfirmationModal.tsx
│   │   ├── DeleteConfirmationModal.module.css
│   │   ├── LoadingState.tsx       (Estado de carga)
│   │   └── ErrorState.tsx         (Estado de error)
│   │
│   └── shared/
│       ├── Slider.tsx            (Slider reutilizable)
│       ├── Slider.module.css
│       ├── Button.tsx            (Button primario/secundario)
│       ├── Button.module.css
│       ├── Badge.tsx             (Badge genérico)
│       ├── Badge.module.css
│       └── Toast.tsx             (Notificaciones opcionales)
│
├── context/                       (Gestión de estado global)
│   ├── TaskContext.tsx            (Definición de contexto)
│   ├── TaskProvider.tsx           (Provider wrapper)
│   ├── types/
│   │   └── TaskContextTypes.ts   (Tipos e interfaces)
│   └── hooks/
│       ├── useTask.ts            (Hook para acceder al contexto)
│       └── useTaskActions.ts     (Hook para acciones)
│
├── types/                         (Tipos TypeScript globales)
│   ├── index.ts
│   ├── Task.ts                   (Interfaz Task)
│   ├── API.ts                    (Tipos de API Gemini)
│   ├── UI.ts                     (Tipos de UI/Modal states)
│   └── ICE.ts                    (Tipos específicos de ICE)
│
├── services/                      (Lógica de negocio)
│   ├── iaService.ts              (Google Gemini API)
│   ├── storageService.ts         (localStorage)
│   ├── taskService.ts            (Operaciones de tarea)
│   └── validationService.ts      (Validaciones)
│
├── hooks/                         (Custom hooks reutilizables)
│   ├── useLocalStorage.ts        (Persistencia)
│   ├── useDebounce.ts            (Debouncing)
│   └── useAsync.ts               (Manejo async)
│
├── utils/                         (Funciones de utilidad)
│   ├── calculations.ts           (Cálculo de ICE Score)
│   ├── formatting.ts             (Formato de texto)
│   ├── constants.ts              (Constantes de la app)
│   ├── errors.ts                 (Manejo de errores)
│   └── logger.ts                 (Logging de debug)
│
├── styles/                        (Estilos globales)
│   ├── globals.css               (TailwindCSS imports)
│   ├── variables.css             (CSS custom properties)
│   └── animations.css            (Animaciones globales)
│
├── config/                        (Configuración)
│   ├── env.ts                    (Variables de entorno)
│   └── constants.ts              (Configuración global)
│
├── main.tsx                       (Entry point)
├── index.css                      (Estilos de entry)
└── vite-env.d.ts                 (Tipos de Vite)

root/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
├── .env.example
├── .env.local
└── tailwind.config.ts
```

---

## 🧩 División de Componentes

### **Nivel 1: Componentes Contenedores (Smart Components)**

```
┌─────────────────────────────────────┐
│ App.tsx (Container Principal)       │
├─────────────────────────────────────┤
│ - Inicialización de contexto        │
│ - Carga de datos localStorage       │
│ - Manejo de errors globales         │
└─────────────────────────────────────┘
            ↓
┌─────────────────────────────────────┐
│ MainLayout.tsx (Layout Wrapper)     │
├─────────────────────────────────────┤
│ - Estructura: Navbar | Content | FF │
│ - Props: children                    │
└─────────────────────────────────────┘
            ↓
    ┌───────────┬───────────┐
    ↓           ↓           ↓
 Navbar      Content      Footer
```

---

### **Nivel 2: Componentes Inteligentes (Smart)**

**TaskList**
- ✅ Recibe tareas del contexto
- ✅ Maneja filtrado y ordenamiento
- ✅ Dispara acciones: editar, eliminar
- ✅ Abre modales

**PriorityModal**
- ✅ Recibe respuesta de IA
- ✅ State local de sliders
- ✅ Cálculo en tiempo real
- ✅ Dispara acción guardar

**TaskDetailModal**
- ✅ Modo VIEW y EDIT
- ✅ State local de edición
- ✅ Validación de cambios

---

### **Nivel 3: Componentes Presentacionales (Dumb)**

**TaskCard**
- ⚪ Solo recibe props
- ⚪ Renderiza datos
- ⚪ onClick callbacks

**Button, Badge, Slider**
- ⚪ Reutilizables
- ⚪ Sin lógica de negocio
- ⚪ Controlados por props

---

## 🧠 Gestión de Estado (Context API)

### **Árbol de Estado Global**

```typescript
TaskContextState = {
  // Datos principales
  tareas: Task[];
  
  // Estados de carga
  cargando: boolean;
  
  // Errores
  error: string | null;
  
  // Modal states
  modals: {
    priorityModal: {
      isOpen: boolean;
      data?: IAResponse;  // Respuesta de IA pendiente
    };
    detailModal: {
      isOpen: boolean;
      mode: 'view' | 'edit';
      taskId?: string;
    };
    deleteModal: {
      isOpen: boolean;
      taskId?: string;
    };
  };
};
```

### **Acciones (Reducers Mentales)**

```
CREAR TAREA:
  Input → Validar → Enviar IA → Guardar → Actualizar lista → localStorage

EDITAR TAREA:
  Click editar → Abrir modal → Ajustar valores → Guardar → Refetch list

ELIMINAR TAREA:
  Click eliminar → Confirmar → Eliminar → Actualizar lista → localStorage

CARGAR DATOS:
  App monta → Lee localStorage → Restaura estado
```

---

## 📝 Tipado TypeScript

### **Interfaces Principales**

```typescript
// Archivo: types/Task.ts
export interface Task {
  id: string;
  descripcion: string;
  impact: number;        // 0-10
  confidence: number;    // 0-10
  ease: number;          // 1-10
  scoreICE: number;      // 0-100
  explanation: string;
  createdAt: number;     // timestamp
  updatedAt?: number;
}

// Archivo: types/ICE.ts
export interface ICEValues {
  impact: number;
  confidence: number;
  ease: number;
}

export interface IAResponse {
  impact: number;
  confidence: number;
  ease: number;
  explanation: string;
}

// Archivo: types/UI.ts
export type ModalState = 'closed' | 'opening' | 'open' | 'closing';
export type EditMode = 'view' | 'edit';

export interface PriorityModalState {
  isOpen: boolean;
  iaResponse?: IAResponse;
  isLoading?: boolean;
  error?: string;
}

// Archivo: context/types/TaskContextTypes.ts
export interface TaskContextValue {
  // Estado
  tareas: Task[];
  cargando: boolean;
  error: string | null;
  modals: ModalsState;
  
  // Acciones
  crearTarea: (descripcion: string) => Promise<void>;
  actualizarTarea: (id: string, updates: Partial<Task>) => Promise<void>;
  eliminarTarea: (id: string) => Promise<void>;
  abrirModalPriority: (iaResponse: IAResponse) => void;
  cerrarModalPriority: () => void;
  // ... más acciones
}
```

---

## 🔄 Flujo de Datos

### **Circulación de Props y Contexto**

```
App
├── TaskProvider (Context)
│   ├── MainLayout
│   │   ├── Navbar                (consume: cargando)
│   │   │   └─ Muestra estado API
│   │   │
│   │   ├── TaskInputForm         (consume + dispara)
│   │   │   └─ onClick "Analizar" → Service IA → setError o abrirModalPriority()
│   │   │
│   │   ├── TaskList              (consume)
│   │   │   └─ map(tareas) → TaskCard
│   │   │       ├─ onClick "Ver" → abrirModalDetail()
│   │   │       ├─ onClick "Editar" → abrirModalDetail(edit)
│   │   │       └─ onClick "Eliminar" → abrirModalDelete()
│   │   │
│   │   └── Footer                (consume: info)
│   │
│   └── Modals (Overlay)
│       ├─ PriorityModal          (consume: modals.priorityModal + actions)
│       │  ├─ Input de sliders (state local)
│       │  └─ onClick Guardar → guardarTarea() + cerrarModal()
│       │
│       ├─ TaskDetailModal        (consume: task + actions)
│       │  ├─ Modo VIEW (read-only)
│       │  ├─ Modo EDIT (sliders editables)
│       │  └─ onClick Guardar → actualizarTarea() + cerrarModal()
│       │
│       └─ DeleteConfirmationModal (consume + actions)
│          └─ onClick Confirmar → eliminarTarea() + cerrarModal()
```

---

## 🏛️ Arquitectura Detallada

### **Componente: TaskInputForm**

**Responsabilidades**:
- ✅ Input controlado
- ✅ Validación (longitud 10-200)
- ✅ Counter visual
- ✅ Botón habilitado/deshabilitado
- ✅ Estado de carga (spinner)
- ✅ Manejo de errores

**Props**:
```typescript
interface TaskInputFormProps {
  isLoading?: boolean;
  error?: string;
  onSubmit: (descripcion: string) => Promise<void>;
}
```

**State Local**:
```typescript
const [value, setValue] = useState('');
const [error, setError] = useState<string | null>(null);
```

**Flujo**:
```
User tipea → onChange → setValue + validate
User click → onClick → validate(descripción)
           → isValid → onSubmit(descripción)
           → Service llama IA
           → setError o success callback
```

---

### **Componente: PriorityModal**

**Responsabilidades**:
- ✅ Mostrar valores sugeridos por IA
- ✅ Sliders editables para I, C, E
- ✅ Cálculo en tiempo real de Score
- ✅ Mostrar explicación

**Props**:
```typescript
interface PriorityModalProps {
  isOpen: boolean;
  descripcion: string;
  suggestedValues: IAResponse;
  onConfirm: (values: ICEValues) => Promise<void>;
  onCancel: () => void;
  isLoading?: boolean;
}
```

**State Local**:
```typescript
const [impact, setImpact] = useState(suggestedValues.impact);
const [confidence, setConfidence] = useState(suggestedValues.confidence);
const [ease, setEase] = useState(suggestedValues.ease);
const [isDirty, setIsDirty] = useState(false);
```

**Computed**:
```typescript
const scoreICE = (impact * confidence) / ease;
```

---

### **Componente: TaskDetailModal**

**Responsabilidades**:
- ✅ Modo VIEW: lectura
- ✅ Modo EDIT: edición
- ✅ Live scoring
- ✅ Validación

**Props**:
```typescript
interface TaskDetailModalProps {
  isOpen: boolean;
  task: Task;
  mode: 'view' | 'edit';
  onSave?: (updates: Partial<Task>) => Promise<void>;
  onCancel: () => void;
}
```

**State Local** (Solo si mode='edit'):
```typescript
const [editForm, setEditForm] = useState<Partial<Task>>({
  descripcion: task.descripcion,
  impact: task.impact,
  confidence: task.confidence,
  ease: task.ease
});
```

---

## 📊 Services (Capas de Lógica)

### **iaService.ts**
```
calcularICE(descripcion: string): Promise<IAResponse>
├─ Valida descripción
├─ Construye prompt
├─ Fetch a Gemini API
├─ Parsea respuesta
├─ Retorna { impact, confidence, ease, explanation }
└─ Maneja errores
```

### **storageService.ts**
```
saveToStorage(key: string, data: Task[]): void
├─ JSON.stringify()
├─ localStorage.setItem()
└─ Maneja errores

getFromStorage(key: string): Task[]
├─ localStorage.getItem()
├─ JSON.parse()
├─ Validación
└─ Retorna tareas o []
```

### **taskService.ts**
```
crearTarea(descripcion: string, iceValues: ICEValues): Task
├─ Valida inputs
├─ Genera ID único (timestamp)
├─ Calcula score
├─ Retorna objeto Task

actualizarTarea(task: Task, updates: Partial<Task>): Task
├─ Merge con datos existentes
├─ Recalcula score si cambió ICE
└─ Retorna Task actualizado

eliminarTarea(id: string, tareas: Task[]): Task[]
└─ Filtra y retorna array sin la tarea
```

### **validationService.ts**
```
validarDescripcion(desc: string): boolean
├─ Longitud 10-200
└─ Retorna true/false

validarICE(values: ICEValues): boolean
├─ impact, confidence: 0-10
├─ ease: 1-10 (no cero)
└─ Retorna true/false
```

---

## 🔌 Hooks Personalizados

### **useTask**
```typescript
const { tareas, cargando, error } = useTask();
// Acceso al estado global
```

### **useTaskActions**
```typescript
const {
  crearTarea,
  actualizarTarea,
  eliminarTarea,
  abrirModalPriority,
  cerrarModalPriority
} = useTaskActions();
// Acceso a actions del contexto
```

### **useLocalStorage**
```typescript
const [data, setData] = useLocalStorage<Task[]>('tareas', []);
// Hook reutilizable para persistencia
```

### **useAsync**
```typescript
const { data, loading, error } = useAsync(
  () => iaService.calcularICE(descripcion),
  [descripcion]
);
// Manejo de promises de forma simplificada
```

---

## 🔀 Patrón de Eventos

### **Flujo Crear Tarea**

```
TaskInputForm.onChange
    ↓
TaskInputForm.onSubmit
    ↓
useTaskActions.crearTarea()
    ↓
TaskContext.dispatch({ type: 'SET_LOADING', payload: true })
    ↓
iaService.calcularICE(descripcion)
    ↓
API Gemini responde
    ↓
TaskContext.dispatch({ type: 'OPEN_PRIORITY_MODAL', payload: iaResponse })
    ↓
PriorityModal abre
    ↓
Usuario ajusta valores y click "Guardar"
    ↓
PriorityModal.onConfirm(values)
    ↓
taskService.crearTarea(descripcion, values) → Task
    ↓
TaskContext.dispatch({ type: 'ADD_TASK', payload: task })
    ↓
storageService.saveToStorage('tareas', newTareas)
    ↓
TaskList re-renderiza y ordena por score
    ↓
TaskInputForm.limpiar() y focus
```

---

## 📦 Recomendaciones de Estructura Avanzada

### **Por qué esta estructura es óptima:**

1. **Separación de Concerns**
   - Logic en services
   - Render en components
   - Estado en context

2. **Type Safety**
   - Archivo types/ centralizado
   - Interfaces específicas
   - IntelliSense en editor

3. **Reutilización**
   - Componentes dumb compartidos
   - Hooks reutilizables
   - Services agnósticos

4. **Mantenibilidad**
   - Escalabilidad sin Context Hell
   - Fácil de debuggear
   - Testing simplificado

5. **Performance**
   - Context bien particionado
   - Componentes memoizados opcionally
   - Renders optimizados

---

## 🚀 Plan de Implementación

### **Fase 1: Setup (Day 1)**
```
├─ Crear estructura de carpetas
├─ Setup tipos TypeScript
├─ Crear TaskContext + Provider
└─ Crear MainLayout
```

### **Fase 2: Componentes Base (Days 2-3)**
```
├─ Navbar + Footer
├─ TaskInputForm
├─ TaskCard + TaskList
└─ Modal wrapper base
```

### **Fase 3: Lógica (Days 4-5)**
```
├─ Services (IA, storage, task)
├─ Hooks personalizados
└─ Context actions se integran
```

### **Fase 4: Modales (Days 5-6)**
```
├─ PriorityModal
├─ TaskDetailModal
└─ DeleteConfirmationModal
```

### **Fase 5: Integración & Polish (Days 7-8)**
```
├─ Conectar flujos end-to-end
├─ Styling con TailwindCSS
├─ Error handling
└─ Testing & debugging
```

---

## ✅ Checklist Arquitectónico

- [ ] Estructura de carpetas creada
- [ ] Tipos TypeScript definidos
- [ ] TaskContext implementado
- [ ] Services creados
- [ ] Componentes creados
- [ ] Hooks creados
- [ ] Flujos conectados
- [ ] Testing básico
- [ ] Error handling
- [ ] Performance review

---

## 📌 Notas Importantes

**State Management**: 
- Sin Redux/Zustand (mantener simple)
- Context API + useReducer si crece
- Custom hooks para encapsulación

**Styling**:
- TailwindCSS para utilidades
- CSS Modules para scoping
- Animations en CSS puro

**TypeScript**:
- `strict: true` en tsconfig
- No usar `any`
- Interfaces explícitas

**Performance**:
- Memoizar componentes grandes
- Lazy loading de modales si crecen
- Debounce en inputs

---

**Arquitectura Completada**: ✅  
**Listo para Desarrollo**: ✅  
**Fecha**: 5 de Marzo de 2026
