# 🏗️ ARQUITECTURA COMPLETA - Gestor Tareas ICE

**Rol**: Programador React Senior  
**Proyecto**: Gestor de Tareas Inteligente con IA  
**Stack**: React 18 + TypeScript + Context API + TailwindCSS + Vite  
**Estado**: ✅ Arquitectura Completa (Sin Código)  
**Fecha**: 5 de Marzo de 2026

---

## 📋 Resumen Ejecutivo

Se ha proyectado una arquitectura escalable, mantenible y con type-safety completo para un gestor de tareas con análisis de IA. La solución:

- ✅ **18 componentes** organizados por dominio
- ✅ **4 servicios** con lógica de negocio separada
- ✅ **Context API** sin librerías externas
- ✅ **Type-safe** con TypeScript strict
- ✅ **Performance optimizado** con memoización selectiva
- ✅ **100% documentado** con diagramas y flujos

---

## 📁 Archivos de Documentación Generados

```
design/
├── 📘 README.md                    (Guía principal)
├── 📘 INDICE-VISUAL.md             (Overview visual)
├── 📘 DOCUMENTACION.md             (Instrucciones uso)
├── 📘 DIAGRAMAS.md                 (Cómo convertir a PNG)
│
├── 🎯 01-flujo-crear-tareas.md     (Flujo UX - 18 pasos)
├── 🗺️ 02-flujo-navegacion.md       (Navegación - 25+ transiciones)
├── 🎨 03-estructura-pantallas.md   (Especificaciones visuales)
│
├── 🏗️ 04-arquitectura-react.md     (Arquitectura técnica) ← NUEVO
├── 📊 05-diagramas-arquitectura.md (9 diagramas técnicos) ← NUEVO
│
└── 06-arquitectura-resumen.md      (Este archivo)

📊 TOTAL: 9 archivos markdown | ~3000 líneas | 9 diagramas mermaid
```

---

## 🏛️ Propuesta: Estructura de Carpetas

```
src/
│
├── app/                          (Raíz de aplicación)
│   ├── App.tsx                   Componente principal
│   └── App.css                   Estilos raíz
│
├── components/                   (Componentes React - 18 total)
│   ├── layout/                   (3: Navbar, Footer, MainLayout)
│   ├── forms/                    (2: TaskInputForm + hook)
│   ├── tasks/                    (4: List, Card, Badge, ScoreBar)
│   ├── modals/                   (5: Base, Priority, Detail, Delete, States)
│   └── shared/                   (4: Slider, Button, Badge, Toast)
│
├── context/                      (State Management)
│   ├── TaskContext.tsx           Definición contexto
│   ├── TaskProvider.tsx          Provider wrapper
│   ├── types/                    Tipos específicos
│   └── hooks/                    useTask, useTaskActions
│
├── types/                        (TypeScript - Type Safety)
│   ├── Task.ts                   Interfaz Task
│   ├── ICE.ts                    Tipos ICE
│   ├── API.ts                    Tipos Gemini API
│   ├── UI.ts                     Estados de UI
│   └── index.ts                  Barrel exports
│
├── services/                     (Lógica de Negocio - 4 servicios)
│   ├── iaService.ts              Google Gemini API
│   ├── storageService.ts         localStorage
│   ├── taskService.ts            Operaciones CRUD
│   └── validationService.ts      Validaciones
│
├── hooks/                        (Custom Hooks - Reutilizables)
│   ├── useLocalStorage.ts        Persistencia
│   ├── useDebounce.ts            Debouncing
│   └── useAsync.ts               Async management
│
├── utils/                        (Utilidades)
│   ├── calculations.ts           Cálculo ICE
│   ├── formatting.ts             Formateo texto
│   ├── constants.ts              Constantes
│   ├── errors.ts                 Manejo errores
│   └── logger.ts                 Logging
│
├── styles/                       (Estilos globales)
│   ├── globals.css               TailwindCSS imports
│   ├── variables.css             CSS custom props
│   └── animations.css            Animaciones
│
├── config/                       (Configuración)
│   ├── env.ts                    Variables entorno
│   └── constants.ts              Config global
│
├── main.tsx                      (Entry point)
└── vite-env.d.ts                 (Tipos Vite)
```

---

## 🧩 División de Componentes (18 Total)

### **Componentes de Layout (3)**

| Componente | Props | State | Responsabilidades |
|-----------|-------|-------|-------------------|
| **Navbar** | (none) | (none) | Info API, Storage status |
| **Footer** | (none) | (none) | Links, versión |
| **MainLayout** | children | (none) | Estructura: Navbar+Content+Footer |

### **Componentes de Formulario (2 + 1 hook)**

| Componente | Props | State | Responsabilidades |
|-----------|-------|-------|-------------------|
| **TaskInputForm** | onSubmit, isLoading, error | value, counter | Input controlado, validación, submit |
| **useTaskInput** | - | - | Lógica reutilizable de input |

### **Componentes de Tareas (4)**

| Componente | Props | State | Responsabilidades |
|-----------|-------|-------|-------------------|
| **TaskList** | tareas, actions | - | Mapea y ordena tareas |
| **TaskCard** | task, actions | - | Renderiza tarea individual |
| **TaskBadge** | value, label | - | Badge I/C/E individual |
| **ScoreBar** | score (0-100) | - | Barra visual de score |

### **Componentes Modal (5)**

| Componente | Props | State | Responsabilidades |
|-----------|-------|-------|-------------------|
| **Modal** | isOpen, onClose, children | - | Base modal reutilizable |
| **PriorityModal** | isOpen, data, actions | sliders (local) | Valores IA, edit, save |
| **TaskDetailModal** | isOpen, task, mode, actions | editForm (local) | View/Edit mode |
| **DeleteConfirmation** | isOpen, task, onConfirm | - | Confirmación sencilla |
| **LoadingState** | message | - | Spinner + mensaje |
| **ErrorState** | error, onRetry | - | Error + retry button |

### **Componentes Compartidos (4)**

| Componente | Props | State | Responsabilidades |
|-----------|-------|-------|-------------------|
| **Slider** | value, min, max, onChange | - | Input rango controlado |
| **Button** | type, disabled, onClick, children | - | Botón primario/secondary |
| **Badge** | value, color, size | - | Badge genérico |
| **Toast** | message, type, onClose | - | Notificación (opcional) |

---

## 🧠 Gestión de Estado (Context API)

### **TaskContextValue Interface**

```typescript
interface TaskContextValue {
  // STATE
  tareas: Task[];
  cargando: boolean;
  error: string | null;
  modals: {
    priority: { isOpen, data?, isLoading?, error? };
    detail: { isOpen, mode: 'view'|'edit', taskId? };
    delete: { isOpen, taskId? };
  };

  // ACTIONS
  crearTarea(desc): Promise<void>;
  actualizarTarea(id, updates): Promise<void>;
  eliminarTarea(id): Promise<void>;
  abrirModalPriority(response): void;
  cerrarModalPriority(): void;
  abrirModalDetail(id, mode): void;
  cerrarModalDetail(): void;
  abrirModalDelete(id): void;
  cerrarModalDelete(): void;
}
```

### **Patrón: useReducer + Hooks**

```
App.tsx
  ├─ TaskProvider
  │   ├─ useReducer() → dispatch actions
  │   ├─ useEffect() → localStorage sync
  │   └─ Context.Provider → wraps app
  │
  └─ Components
      ├─ useTask() → acceden estado
      └─ useTaskActions() → disparan acciones
```

---

## 📊 4 Servicios (Lógica Separada)

### **1. iaService.ts** - Google Gemini API

```
calcularICE(descripcion)
├─ Valida descripción
├─ Construye prompt
├─ Fetch a Gemini API
├─ Parsea JSON response
├─ Retorna: { impact, confidence, ease, explanation }
└─ Maneja errores + timeout
```

**Responsabilidad**: Única

### **2. storageService.ts** - localStorage

```
saveToStorage(key, data)
├─ JSON.stringify()
├─ localStorage.setItem()
└─ Manejo de errores

getFromStorage(key)
├─ localStorage.getItem()
├─ JSON.parse()
├─ Validación
└─ Retorna Task[] o []
```

**Responsabilidad**: Única

### **3. taskService.ts** - Operaciones CRUD

```
crearTarea(descripcion, iceValues)
├─ Genera ID único
├─ Calcula score
└─ Retorna Task

actualizarTarea(task, updates)
├─ Merge datos
├─ Recalcula score
└─ Retorna Task actualizado

eliminarTarea(id, tareas)
└─ Filtra array
```

**Responsabilidad**: Única

### **4. validationService.ts** - Validaciones

```
validarDescripcion(desc): boolean
├─ Longitud 10-200
└─ Retorna boolean

validarICE(values): boolean
├─ impact, confidence: 0-10
├─ ease: 1-10 (no cero)
└─ Retorna boolean

validarTask(task): boolean
└─ Valida objeto completo
```

**Responsabilidad**: Única

---

## 🔄 Patrones de Arquitectura

### **1. Separación por Dominio**
```
components/
├─ layout/       (Estructura)
├─ forms/        (Input)
├─ tasks/        (Listado)
├─ modals/       (Dialogs)
└─ shared/       (Reutilizables)
```

### **2. Smart vs Dumb Components**

**Smart (Contenedores)**:
- TaskList (consume contexto)
- PriorityModal (estado local + context)
- TaskDetailModal (estado local + context)

**Dumb (Presentacionales)**:
- TaskCard (props only)
- Button, Badge, Slider (props only)
- Navbar, Footer (props only)

### **3. Custom Hooks**

```
useTask()               → Estado global
useTaskActions()        → Acciones globales
useLocalStorage<T>()    → Persistencia reutilizable
useAsync<T>()          → Async management
useDebounce<T>()       → Debouncing
```

### **4. Servicios Agnósticos**

Servicios NO conocen React:
- Se pueden testear fácilmente
- Reutilizar en otras apps
- Fácil hacer mocking

---

## 📈 Flujo de Datos (Unidireccional)

```
User Interaction
     ↓
Component Handler (onClick, onChange)
     ↓
Dispatch Action to Context
     ↓
Reducer actualiza estado
     ↓
Side Effect (localStorage sync)
     ↓
Components re-renderize
     ↓
UI actualizada
```

**Ventajas**:
- ✅ Predecible
- ✅ Debuggeable
- ✅ Testeable

---

## 🌳 Tipado TypeScript

### **Niveles de Type Safety**

```
1. Interfaces de datos
   └─ Task, ICEValues, IAResponse

2. Props typing
   └─ interface ComponentProps { ... }

3. Context typing
   └─ TaskContextValue interface

4. Service typing
   └─ Funciones con tipos entradas/salidas

5. Hook typing
   └─ Retorno tipado de hooks
```

### **Configuración tsconfig**

```json
{
  "compilerOptions": {
    "strict": true,           ✅ Máxima seguridad
    "noImplicitAny": true,    ✅ No any implícito
    "strictNullChecks": true, ✅ Null safety
    "esModuleInterop": true
  }
}
```

---

## ⚡ Performance Considerations

### **Optimizaciones Incluidas**

1. **Memoización selectiva** (React.memo)
   - TaskCard (lista grande)
   - TaskBadge (render múltiple)

2. **State splitting** (Context)
   - tareas en contexto global
   - editForm en componente local
   - Evita re-renders innecesarios

3. **Derivaciones eficientes**
   - scoreICE calculado on-demand
   - Sorting en TaskList (no en reducer)

4. **Lazy loading*** (Futuro)
   - Modales podrían cargarse lazy
   - useCallback para evitar re-creates

---

## 🧪 Testabilidad

### **Estructura Test-Friendly**

```
services/
├─ iaService.ts      → Unit tests (mocking API)
├─ storageService.ts → Unit tests (mock localStorage)
├─ taskService.ts    → Unit tests (función pura)
└─ validationService → Unit tests (función pura)

components/
├─ Dumb components   → Snapshot + props tests
├─ Smart components  → Integration tests
└─ Modales          → Interaction tests (userEvent)

context/
├─ Reducer logic     → Pure function tests
└─ Full app         → E2E tests
```

---

## 📋 Checklist de Implementación

### **Fase 0: Setup (1 día)**
- [ ] Crear estructura de carpetas
- [ ] Setup TypeScript strict
- [ ] Instalar dependencias (React, Vite, TailwindCSS)
- [ ] Crear tipos base

### **Fase 1: Context (1 día)**
- [ ] Crear TaskContext.tsx
- [ ] Crear TaskProvider.tsx
- [ ] Crear useTask() hook
- [ ] Crear useTaskActions() hook

### **Fase 2: Services (1 día)**
- [ ] Implementar iaService
- [ ] Implementar storageService
- [ ] Implementar taskService
- [ ] Implementar validationService

### **Fase 3: Componentes Base (2 días)**
- [ ] Navbar + Footer + MainLayout
- [ ] TaskInputForm
- [ ] TaskList + TaskCard + TaskBadge + ScoreBar
- [ ] Componentes shared

### **Fase 4: Modales (1 día)**
- [ ] Modal base
- [ ] PriorityModal
- [ ] TaskDetailModal
- [ ] DeleteConfirmationModal
- [ ] LoadingState + ErrorState

### **Fase 5: Integración (1 día)**
- [ ] Conectar flujos end-to-end
- [ ] Testing
- [ ] Debugging

### **Fase 6: Polish (1 día)**
- [ ] Styling con TailwindCSS
- [ ] Animaciones
- [ ] Error handling refinado
- [ ] Accesibilidad

**Total**: ~8 días | **1 desarrollador**

---

## 🚀 Ventajas de esta Arquitectura

✅ **Escalabilidad**: Fácil agregar features nuevas sin tocar código existente  
✅ **Mantenibilidad**: Separación clara de responsabilidades  
✅ **Type-Safe**: TypeScript strict previene errores  
✅ **Testeable**: Services y hooks son fácil de testear  
✅ **Performance**: Optimizado sin exceso de librerías  
✅ **Educativo**: Excelente para aprender React patterns  

---

## ⚠️ Decisiones Arquitectónicas

### **Por qué NO usar Redux/Zustand**
- Context API es suficiente para este scope
- Agregar complejidad innecesaria
- Más fácil de entender para principiantes

### **Por qué useReducer**
- Más predecible que useState directo
- Patrón estándar de React
- Fácil de debuggear con Redux DevTools

### **Por qué Services agnósticos**
- Separación de concerns
- Reutilizable en otras tecnologías
- Más testeable

### **Por qué TypeScript strict**
- Evita bugs sutiles
- Mejor autocompletion en IDE
- Código más mantenible

---

## 📞 Referencias Cruzadas

| Necesito | Archivo |
|----------|---------|
| Estructura carpetas | 04-arquitectura-react.md |
| Diagramas técnicos | 05-diagramas-arquitectura.md |
| Flujos UX | 01-flujo-crear-tareas.md |
| Navegación | 02-flujo-navegacion.md |
| Especificaciones UI | 03-estructura-pantallas.md |

---

## ✨ Resumen Final

```
ARQUITECTURA DEFINIDA:
├─ 18 Componentes React
├─ 4 Servicios
├─ 1 Context para estado global
├─ 5 Custom Hooks
├─ TypeScript strict
├─ Sin dependencias externas (excepto React, Vite, TailwindCSS)
└─ 100% documentado

LISTO PARA:
✅ Code generation
✅ Development
✅ Testing
✅ Deployment
```

---

**Arquitectura Completada**: ✅  
**Propuesta Técnica Final**: ✅  
**Listo para Programar**: ✅  
**Fecha**: 5 de Marzo de 2026

**Próximo paso**: Generar código basado en esta arquitectura 🚀
