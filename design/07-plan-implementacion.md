# Plan de Implementación — Gestor de Tareas ICE
## 8 Tareas para Generación Automatizada

**Arquitectura de referencia:** `ARQUITECTURA_REACT_GESTOR_ICE.md`  
**Diseño de referencia:** `design/03-estructura-pantallas.md`, `design/01-flujo-crear-tareas.md`  
**MVP de referencia:** `MVP_Gestor_de_Tareas_Inteligente.md`

> Cada tarea es atómica, autocontenida y describe exactamente qué generar. Las dependencias son estrictamente secuenciales: la tarea N siempre puede leer los archivos de las tareas 1…N-1.

---

## Convenciones globales aplicables a todas las tareas

- **Lenguaje:** React 18 + TypeScript strict (`"strict": true` en tsconfig)
- **Estilos:** TailwindCSS utility classes únicamente (sin CSS Modules, sin estilos inline)
- **Variables entorno:** la API key de Gemini se lee de `import.meta.env.VITE_GEMINI_API_KEY`
- **Tipo `scoreICE`:** nunca se almacena ni persiste — se calcula en render con `calcularScore()`
- **Nomenclatura:** archivos de componentes en PascalCase; hooks y utils en camelCase
- **Sin librerías de estado externas** (sin Redux, sin Zustand, sin Context global)

---

## TAREA 1 — Scaffolding del proyecto

### Objetivo
Crear la estructura base del proyecto con todas las dependencias instaladas y las carpetas vacías listas para recibir código.

### Archivos que debe generar esta tarea

```
gestor-tareas-ice/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tsconfig.node.json
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── .env.example
├── .gitignore
└── src/
    ├── main.tsx           (punto de entrada mínimo — solo monta <App />)
    ├── index.css          (directivas @tailwind base/components/utilities)
    └── App.tsx            (placeholder: solo devuelve <div>ICE App</div>)
```

### Especificación técnica

**`package.json` — dependencias exactas:**
```json
{
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.1",
    "@types/react-dom": "^18.3.1",
    "@vitejs/plugin-react": "^4.3.1",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.14",
    "typescript": "^5.5.3",
    "vite": "^5.4.8"
  }
}
```

**`tsconfig.json` — flags obligatorios:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  }
}
```

**`.env.example`:**
```
VITE_GEMINI_API_KEY=tu_api_key_aqui
```

**Carpetas vacías a crear** (sin archivos dentro aún):
```
src/types/
src/constants/
src/utils/
src/services/
src/hooks/
src/components/
```

### Criterios de aceptación
- [ ] `npm install && npm run dev` arranca sin errores
- [ ] La página muestra el texto "ICE App"
- [ ] TypeScript compila sin errores (`npm run build` pasa)
- [ ] Tailwind está activo (añadir una clase `bg-blue-500` al div y verificar que aplica)

---

## TAREA 2 — Tipos, constantes y utilidades puras

### Objetivo
Definir todos los contratos TypeScript de la aplicación y las funciones puras sin dependencias de React.

### Archivos que debe generar esta tarea

```
src/
├── types/
│   └── index.ts
├── constants/
│   └── index.ts
└── utils/
    └── ice.ts
```

### Especificación técnica

**`src/types/index.ts` — todas las interfaces de la app:**
```typescript
export type TaskStatus = 'pending' | 'in_progress' | 'done'

export interface Task {
  id: string            // formato: "task_" + Date.now()
  description: string   // máx 200 chars
  impact: number        // 1–10 (entero)
  confidence: number    // 1–10 (entero)
  ease: number          // 1–10 (entero)
  status: TaskStatus
  explanation: string   // texto de la IA o escrito a mano
  createdAt: number     // timestamp Unix (Date.now())
}

// Respuesta normalizada del servicio Gemini
export interface GeminiAnalysis {
  impact: number
  confidence: number
  ease: number
  explanation: string
}

// Payload de acciones del TaskCard (event delegation)
export type TaskAction =
  | { type: 'edit';         taskId: string }
  | { type: 'delete';       taskId: string }
  | { type: 'changeStatus'; taskId: string; newStatus: TaskStatus }
  | { type: 'viewReason';   taskId: string }
```

**`src/constants/index.ts`:**
```typescript
export const STORAGE_KEY = 'ice_tasks_v1'

export const ICE_MIN = 1
export const ICE_MAX = 10
export const DESCRIPTION_MAX_LENGTH = 200

export const STATUS_LABELS: Record<TaskStatus, string> = {
  pending:     'Esperando',
  in_progress: 'En Curso',
  done:        'Hecha',
}

export const SCORE_THRESHOLDS = {
  high:   67,   // score >= 67 → verde
  medium: 34,   // score >= 34 → amarillo
                // score < 34  → rojo
} as const
```

> Nota: importar `TaskStatus` en constants/index.ts desde `../types`.

**`src/utils/ice.ts` — funciones puras, sin React:**
```typescript
// Fórmula ICE: (Impact × Confidence × 10) / Ease
// Resultado redondeado sin decimales, rango 0-100
export function calcularScore(impact: number, confidence: number, ease: number): number

// Devuelve el color Tailwind según los umbrales SCORE_THRESHOLDS
// Ejemplo: "text-green-600", "text-yellow-500", "text-red-500"
export function scoreColor(score: number): string

// Valida que una descripción sea apta para enviar
// Retorna null si es válida, o el string del error si no
export function validarDescripcion(description: string): string | null

// Ordena un array de Task por scoreICE descendente (no muta el original)
export function ordenarPorScore(tasks: Task[]): Task[]
```

### Criterios de aceptación
- [ ] `calcularScore(8, 7, 6)` devuelve `13` (Math.round((8×7×10)/6))
- [ ] `calcularScore(10, 10, 1)` devuelve `100`
- [ ] `validarDescripcion('')` devuelve un mensaje de error no vacío
- [ ] `validarDescripcion('a'.repeat(201))` devuelve un mensaje de error (supera 200 chars)
- [ ] `validarDescripcion('Crear landing page')` devuelve `null`
- [ ] TypeScript compila sin errores en estos archivos

---

## TAREA 3 — Servicio Gemini y hook de persistencia

### Objetivo
Implementar la capa de acceso a datos externos (API IA) y la persistencia local genérica.

### Archivos que debe generar esta tarea

```
src/
├── services/
│   └── gemini.ts
└── hooks/
    └── useLocalStorage.ts
```

### Especificación técnica

**`src/services/gemini.ts`:**

Función pública (no hook, no componente):
```typescript
export async function analyzeTask(description: string): Promise<GeminiAnalysis>
```

Contrato de la llamada HTTP:
- **URL:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${apiKey}`  
- **Método:** `POST`  
- **Content-Type:** `application/json`
- **API key:** leída de `import.meta.env.VITE_GEMINI_API_KEY`

Prompt que debe enviar (dentro de `parts[0].text`):
```
Analiza esta tarea y devuelve un JSON con exactamente estas 4 claves:
- impact (1-10): impacto en el objetivo principal
- confidence (1-10): probabilidad de éxito
- ease (1-10): facilidad de implementación (10 = muy fácil)
- explanation (string): razonamiento breve en español (máx 150 palabras)

Tarea: "${description}"

Responde SOLO con el JSON, sin markdown ni texto adicional.
```

Parsing de la respuesta:
1. Extraer `candidates[0].content.parts[0].text`
2. Limpiar posibles bloques de código markdown (` ```json ` ... ` ``` `)
3. `JSON.parse()` al texto limpio
4. Validar que `impact`, `confidence`, `ease` sean enteros entre 1 y 10; si no, lanzar `Error`
5. Para cada valor, aplicar `Math.max(1, Math.min(10, Math.round(value)))` como sanitización

Manejo de errores: si la API falla o el JSON no es parseable, lanzar un `Error` con mensaje legible en español.

---

**`src/hooks/useLocalStorage.ts`:**

```typescript
function useLocalStorage<T>(key: string, initialValue: T): [T, (value: T) => void]
```

Contrato:
- En la inicialización: leer `localStorage.getItem(key)`, parsear con `JSON.parse`; si falla o es `null`, usar `initialValue`
- El setter: serializa con `JSON.stringify` y escribe en `localStorage.setItem`
- El setter también actualiza el estado React (para que los componentes re-rendericen)
- Tipar correctamente para que el setter acepte `T` (no `T | undefined`)

### Criterios de aceptación
- [ ] `analyzeTask('Crear landing page')` devuelve un objeto con `{ impact, confidence, ease, explanation }` todos con tipos correctos
- [ ] Si `VITE_GEMINI_API_KEY` no está definida, la función lanza un error en lugar de hacer la llamada
- [ ] `useLocalStorage('test', [])` devuelve `[]` la primera vez
- [ ] Tras llamar al setter, `localStorage.getItem('test')` contiene el valor serializado
- [ ] TypeScript: el generic `<T>` funciona sin `any` explícito

---

## TAREA 4 — Hooks de dominio y estado de UI

### Objetivo
Implementar la fuente única de verdad de las tareas y el estado del modal.

### Archivos que debe generar esta tarea

```
src/hooks/
├── useTareas.ts
└── useModal.ts
```

### Especificación técnica

**`src/hooks/useTareas.ts`:**

Interfaz pública del hook:
```typescript
interface UseTareasReturn {
  tasks: Task[]
  addTask:    (data: Omit<Task, 'id' | 'createdAt' | 'status'>) => void
  updateTask: (id: string, changes: Partial<Omit<Task, 'id' | 'createdAt'>>) => void
  deleteTask: (id: string) => void
}

export function useTareas(): UseTareasReturn
```

Implementación:
- Usa internamente `useLocalStorage<Task[]>(STORAGE_KEY, [])` para estado inicial y persistencia
- `addTask`: genera `id = 'task_' + Date.now()`, define `status: 'pending'`, `createdAt: Date.now()`; añade al array y persiste
- `updateTask`: inmutable — crea nuevo array con el ítem modificado (spread del objeto + changes); persiste
- `deleteTask`: filtra el id; persiste
- **No expone `loading` ni `error`** — el CRUD es síncrono; la IA es responsabilidad de `FormCrearTarea`
- La lista devuelta pasa por `ordenarPorScore()` antes de retornarse (orden descendente por score ICE)

---

**`src/hooks/useModal.ts`:**

Interfaz pública:
```typescript
interface UseModalReturn {
  open: boolean
  selectedTask: Task | null
  openModal:  (task: Task) => void
  closeModal: () => void
}

export function useModal(): UseModalReturn
```

Implementación:
- Estado: `open: boolean` (init `false`) y `selectedTask: Task | null` (init `null`)
- `openModal(task)`: pone `open = true` y `selectedTask = task`
- `closeModal()`: pone `open = false`; NO limpiar `selectedTask` inmediatamente (evita flicker en cierre animado)
- Sin dependencias externas — solo `useState` de React

### Criterios de aceptación
- [ ] `addTask` con descripción vacía no añade la tarea (validar antes de llamar — o hacerlo en FormCrearTarea; documentarlo en comentario)
- [ ] Tras `addTask` + `deleteTask`, `tasks` vuelve a la longitud original
- [ ] Tras `updateTask`, el ítem actualizado refleja los `changes` y el `id` no cambia
- [ ] `tasks` devuelto siempre está ordenado por score descendente
- [ ] `openModal(task)` → `open === true` y `selectedTask === task`
- [ ] `closeModal()` → `open === false`

---

## TAREA 5 — Componentes presentacionales: Navbar, TaskList y TaskCard

### Objetivo
Implementar los tres componentes sin estado propio que forman el esqueleto visual de la lista de tareas.

### Archivos que debe generar esta tarea

```
src/components/
├── Navbar.tsx
├── TaskList.tsx
└── TaskCard.tsx
```

### Especificación técnica

**`src/components/Navbar.tsx`:**

Props:
```typescript
interface NavbarProps {
  totalTasks: number
}
```

Estructura visual:
- Barra superior fija (`sticky top-0 z-10`)
- Fondo `bg-blue-600`, texto blanco
- Izquierda: título "Gestor ICE" en `font-bold text-xl`
- Derecha: badge con `totalTasks` (fondo `bg-white text-blue-600 rounded-full px-2 py-0.5 text-sm font-semibold`)
- Si `totalTasks === 0`, no mostrar el badge

---

**`src/components/TaskList.tsx`:**

Props:
```typescript
interface TaskListProps {
  tasks: Task[]
  onAction: (action: TaskAction) => void
}
```

Estructura visual:
- Si `tasks.length === 0`: mensaje centrado "Aún no hay tareas. ¡Crea la primera arriba!" con icono o emoji
- Si hay tareas: lista ordenada (ya llegan ordenadas desde `useTareas`); mapear cada tarea a `<TaskCard />`
- Pasar `key={task.id}` y `onAction` a cada `TaskCard`

---

**`src/components/TaskCard.tsx`:**

Props:
```typescript
interface TaskCardProps {
  task: Task
  onAction: (action: TaskAction) => void
}
```

Estructura visual por secciones:
1. **Cabecera:** score ICE calculado en render con `calcularScore(task.impact, task.confidence, task.ease)` → mostrar como número grande con color de `scoreColor(score)` + chip de estado usando `STATUS_LABELS[task.status]`
2. **Cuerpo:** `task.description` truncada a 2 líneas (`line-clamp-2`)
3. **Pie de acciones** (3 botones):
   - "Ver razón" → `onAction({ type: 'viewReason', taskId: task.id })`
   - "Editar" → `onAction({ type: 'edit', taskId: task.id })`
   - "Eliminar" → `onAction({ type: 'delete', taskId: task.id })`

El cambio de estado (`changeStatus`) se implementa como un `<select>` con las 3 opciones de `STATUS_LABELS`, que dispara `onAction({ type: 'changeStatus', taskId, newStatus })`.

Card con sombra leve: `rounded-xl shadow-sm border border-gray-100 p-4 bg-white hover:shadow-md transition-shadow`.

### Criterios de aceptación
- [ ] `Navbar` con `totalTasks={0}` no renderiza el badge
- [ ] `Navbar` con `totalTasks={5}` muestra "5" en el badge
- [ ] `TaskList` con array vacío muestra el mensaje de estado vacío
- [ ] `TaskCard` calcula el score en render (no recibe `scoreICE` como prop)
- [ ] Clicar "Editar" en `TaskCard` llama a `onAction` con `{ type: 'edit', taskId: task.id }`
- [ ] TypeScript no requiere ningún `as any` en estos componentes

---

## TAREA 6 — FormCrearTarea

### Objetivo
Implementar el formulario de creación de tareas con estado local, integración con la IA y cálculo de score ICE en tiempo real.

### Archivos que debe generar esta tarea

```
src/components/
└── FormCrearTarea.tsx
```

### Especificación técnica

Props:
```typescript
interface FormCrearTareaProps {
  onAddTask: (data: Omit<Task, 'id' | 'createdAt' | 'status'>) => void
}
```

Estado local del componente (todo con `useState`):
```typescript
const [description, setDescription] = useState('')
const [impact,      setImpact]      = useState(5)
const [confidence,  setConfidence]  = useState(5)
const [ease,        setEase]        = useState(5)
const [explanation, setExplanation] = useState('')
const [loading,     setLoading]     = useState(false)
const [error,       setError]       = useState<string | null>(null)
```

Secciones del formulario:

**1. Campo descripción:**
- `<textarea>` con `maxLength={200}`
- Contador de caracteres: `{description.length}/200` (en rojo si `>= 180`)
- Llama a `validarDescripcion()` para mostrar error inline

**2. Botón "Analizar con IA":**
- Deshabilitado si `loading === true` o descripción inválida
- Al pulsar: llama a `analyzeTask(description)` (de `services/gemini.ts`)
- Durante la llamada: `loading = true`, `error = null`
- Al resolver: rellena `impact`, `confidence`, `ease`, `explanation` con la respuesta
- Al rechazar: `error = err.message` (mostrar debajo del botón)
- Siempre: `loading = false` en el bloque `finally`

**3. Sliders I, C, E:**
- Tres sliders `<input type="range" min={1} max={10} step={1}>`
- Etiquetas: "Impacto", "Confianza", "Facilidad"
- Valor numérico visible junto a cada slider

**4. Score ICE en vivo:**
- `const score = calcularScore(impact, confidence, ease)` — calculado directamente en render
- Mostrar con el color de `scoreColor(score)`

**5. Campo explicación:**
- `<textarea>` con `maxLength={500}` para la explicación (rellena la IA o edita el usuario)

**6. Botón "Añadir tarea":**
- Deshabilitado si `loading` o `validarDescripcion(description) !== null`
- Al pulsar: llama a `onAddTask({ description, impact, confidence, ease, explanation })`; luego resetea todo el estado local al valor inicial

### Criterios de aceptación
- [ ] Al pulsar "Analizar", los sliders se actualizan con los valores de la IA
- [ ] Si la API falla, se muestra el mensaje de error sin romper la UI
- [ ] El score ICE se recalcula en tiempo real al mover cualquier slider
- [ ] "Añadir tarea" está deshabilitado con descripción vacía
- [ ] Tras añadir, el formulario vuelve al estado inicial (campos limpios, sliders a 5)
- [ ] La llamada a la IA muestra feedback visual de carga (texto del botón o spinner)

---

## TAREA 7 — PriorityModal

### Objetivo
Implementar el modal de edición/detalle que muestra el razonamiento ICE y permite ajustar los valores manualmente.

### Archivos que debe generar esta tarea

```
src/components/
└── PriorityModal.tsx
```

### Especificación técnica

Props:
```typescript
interface PriorityModalProps {
  open:       boolean
  task:       Task | null
  onSave:     (id: string, changes: Partial<Omit<Task, 'id' | 'createdAt'>>) => void
  onClose:    () => void
}
```

Estado local del modal:
```typescript
const [impact,      setImpact]      = useState(task?.impact      ?? 5)
const [confidence,  setConfidence]  = useState(task?.confidence  ?? 5)
const [ease,        setEase]        = useState(task?.ease        ?? 5)
const [explanation, setExplanation] = useState(task?.explanation ?? '')
```

Sincronización: usar `useEffect` con `[task]` como dependencia para resetear el estado local cuando cambie la tarea seleccionada.

Estructura visual:
1. **Overlay** semi-transparente (`fixed inset-0 bg-black/50 z-50`) — clicar el overlay llama a `onClose()`
2. **Dialog** centrado (`max-w-lg w-full rounded-2xl bg-white p-6 shadow-xl`)
3. **Cabecera:** título "Prioridad ICE" + botón × para cerrar
4. **Descripción de la tarea** (solo lectura, texto en gris)
5. **Score ICE en vivo:** `calcularScore(impact, confidence, ease)` — igual que en el formulario
6. **Sliders I, C, E** — idénticos al formulario (estado local)
7. **Explicación editable** (`<textarea>`)
8. **Pie:**
   - Botón "Cancelar" → `onClose()`
   - Botón "Guardar" → `onSave(task.id, { impact, confidence, ease, explanation })` + `onClose()`

Si `open === false` o `task === null`, el componente devuelve `null` (no renderiza nada).

Accesibilidad: `role="dialog"`, `aria-modal="true"`, `aria-labelledby` apuntando al título. Pulsar `Escape` llama a `onClose()` (`useEffect` con evento `keydown`).

### Criterios de aceptación
- [ ] Con `open={false}` el modal no está en el DOM
- [ ] Con `open={true}` el modal es visible y `task` se muestra
- [ ] Al abrir el modal con una tarea diferente, los sliders se resetean a los valores de esa tarea
- [ ] "Guardar" llama a `onSave` con los valores actuales de los sliders (no los originales)
- [ ] Pulsar `Escape` cierra el modal
- [ ] Clicar el overlay cierra el modal

---

## TAREA 8 — App.tsx: composición e integración final

### Objetivo
Cablear todos los hooks y componentes; producir la aplicación funcional de extremo a extremo.

### Archivos que debe generar esta tarea (modificar, no crear de cero)

```
src/
├── App.tsx        (reemplazar el placeholder de Tarea 1)
└── index.css      (ajustes menores de estilos globales si necesario)
```

### Especificación técnica

**`src/App.tsx` — lógica de composición:**

```typescript
export default function App() {
  const { tasks, addTask, updateTask, deleteTask } = useTareas()
  const { open, selectedTask, openModal, closeModal } = useModal()

  function handleAction(action: TaskAction) {
    switch (action.type) {
      case 'edit':
      case 'viewReason': {
        const task = tasks.find(t => t.id === action.taskId)
        if (task) openModal(task)
        break
      }
      case 'delete':
        deleteTask(action.taskId)
        break
      case 'changeStatus':
        updateTask(action.taskId, { status: action.newStatus })
        break
    }
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <Navbar totalTasks={tasks.length} />
      <main className="max-w-2xl mx-auto px-4 py-8 space-y-8">
        <FormCrearTarea onAddTask={addTask} />
        <TaskList tasks={tasks} onAction={handleAction} />
      </main>
      <PriorityModal
        open={open}
        task={selectedTask}
        onSave={updateTask}
        onClose={closeModal}
      />
    </div>
  )
}
```

**`src/index.css` — estilos globales mínimos:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Smooth scrolling global */
html { scroll-behavior: smooth; }

/* Truncado de texto utilitario (si la versión de Tailwind no incluye line-clamp) */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

### Flujo de datos completo verificado en esta tarea

| Acción del usuario | Ruta exacta |
|--------------------|-------------|
| Crear tarea        | `FormCrearTarea` → `onAddTask` → `useTareas.addTask` → `useLocalStorage` → re-render `TaskList` |
| Analizar con IA    | `FormCrearTarea` → `gemini.analyzeTask()` → estado local del form → score recalculado |
| Editar tarea       | `TaskCard.onAction({edit})` → `App.handleAction` → `openModal(task)` → `PriorityModal` → `updateTask` |
| Ver razón ICE      | `TaskCard.onAction({viewReason})` → `App.handleAction` → `openModal(task)` (mismo modal, modo solo lectura) |
| Cambiar estado     | `TaskCard select onChange` → `onAction({changeStatus})` → `updateTask` |
| Eliminar           | `TaskCard.onAction({delete})` → `App.handleAction` → `deleteTask` |

### Criterios de aceptación — E2E
- [ ] Crear una tarea sin usar la IA (valores manuales) → aparece en la lista
- [ ] Pulsar "Analizar" → los sliders se rellenan y el score se recalcula
- [ ] Añadir la tarea → aparece en la lista ordenada por score
- [ ] Al recargar la página, las tareas persisten (localStorage)
- [ ] Editar una tarea desde el modal → score se actualiza en la tarjeta
- [ ] Eliminar una tarea → desaparece de la lista
- [ ] Cambiar estado de una tarea → el chip de la tarjeta refleja el nuevo estado
- [ ] La app no muestra errores en la consola del navegador en ninguno de los pasos anteriores

---

## Mapa de dependencias entre tareas

```
Tarea 1 (setup)
    └── Tarea 2 (tipos, constantes, utils)
            ├── Tarea 3 (services, useLocalStorage)   ← necesita GeminiAnalysis, Task
            │       └── Tarea 4 (useTareas, useModal) ← necesita useLocalStorage, Task
            │               ├── Tarea 5 (Navbar, TaskList, TaskCard)  ← necesita Task, TaskAction
            │               ├── Tarea 6 (FormCrearTarea)              ← necesita analyzeTask, calcularScore
            │               ├── Tarea 7 (PriorityModal)               ← necesita Task, calcularScore
            │               └── Tarea 8 (App.tsx)                     ← integra todo lo anterior
```

> **Regla para el agente generador:** ejecutar las tareas en orden estricto 1→8. Antes de generar la tarea N, leer los archivos producidos por las tareas 1…N-1 como contexto.
