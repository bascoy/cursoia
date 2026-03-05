# 🎨 Diagrama: Estructura de Pantallas y Componentes

## Descripción
Este diagrama muestra la jerarquía visual y funcional de todos los componentes (pantallas principales, modales, y sub-componentes) del Gestor de Tareas ICE.

---

```mermaid
graph TB
    subgraph "🎬 APP CONTAINER (SPA)"
        MainLayout["📦 Layout Principal<br/>Siempre visible"]
        
        subgraph "Main Screen"
            NAVBAR["🔝 NAVBAR<br/>─────────<br/>├─ Título App<br/>├─ API Status<br/>└─ Storage Status"]
            
            FORM["📝 FORM SECTION<br/>──────────────<br/>TaskInputForm<br/>├─ Input descripción<br/>├─ Char counter<br/>└─ Botón Analizar"]
            
            LIST["📋 TASK LIST SECTION<br/>─────────────────<br/>TaskList (Container)<br/>│<br/>└─ TaskCard (x N)<br/>   ├─ Título truncado<br/>   ├─ ICE Badges [I][C][E]<br/>   ├─ Score Bar<br/>   └─ Action Buttons<br/>       ├─ Ver<br/>       ├─ Editar<br/>       └─ Eliminar"]
            
            FOOTER["🔚 FOOTER<br/>─────────<br/>└─ Info API y Storage"]
        end
        
        MainLayout --> NAVBAR
        MainLayout --> FORM
        MainLayout --> LIST
        MainLayout --> FOOTER
    end
    
    subgraph "🪟 MODALS (Overlay)"
        LIST -->|Click Analizar| MODAL1["📲 PRIORITY MODAL<br/>─────────────────<br/>├─ Header:<br/>│  'Valores ICE Sugeridos'<br/>│<br/>├─ Content:<br/>│  ├─ Descripción (read-only)<br/>│  ├─ Impact Slider (0-10)<br/>│  ├─ Confidence Slider<br/>│  ├─ Ease Slider (1-10)<br/>│  ├─ Score Display<br/>│  │  └─ Fórmula: (I×C)/E<br/>│  └─ AI Explanation<br/>│     └─ Texto razonamiento<br/>│<br/>└─ Footer Actions:<br/>   ├─ Guardar ✅<br/>   ├─ Editar ✏️<br/>   └─ Cancelar ❌"]
        
        LIST -->|Click Ver| MODAL2["📖 TASK DETAIL MODAL<br/>─────────────────────<br/>├─ Header:<br/>│  'Detalles de la Tarea'<br/>│<br/>├─ Tabs/Modes:<br/>│  ├─ MODE VIEW:<br/>│  │  ├─ Descripción (read-only)<br/>│  │  ├─ I, C, E (display)<br/>│  │  ├─ Score (display)<br/>│  │  └─ Explicación IA<br/>│  │<br/>│  └─ MODE EDIT:<br/>│     ├─ Descripción (editable)<br/>│     ├─ Impact Slider<br/>│     ├─ Confidence Slider<br/>│     ├─ Ease Slider<br/>│     ├─ Live Score Calc<br/>│     └─ Explicación IA<br/>│<br/>└─ Footer Actions:<br/>   ├─ Guardar 💾<br/>   └─ Cancelar ⏹️"]
        
        LIST -->|Click Eliminar| MODAL3["🗑️ DELETE CONFIRMATION<br/>──────────────────<br/>├─ Icono alerta<br/>│<br/>├─ Texto:<br/>│  '¿Eliminar tarea:<br/>│   \"Completar...\"?'<br/>│<br/>└─ Actions:<br/>   ├─ Sí, Eliminar 🔴<br/>   └─ Cancelar ⏹️"]
        
        FORM -->|API Loading| LOADING["⏳ LOADING STATE<br/>────────────────<br/>├─ Spinner animation<br/>├─ 'Analizando...'<br/>└─ 30s timeout"]
        
        LOADING -->|Error| ERROR["⚠️ ERROR STATE<br/>──────────────<br/>├─ Icono error<br/>├─ Mensaje<br/>└─ Botón Reintentar"]
    end
    
    subgraph "🎯 SUB-COMPONENTES"
        BADGES["🏷️ BADGE (ICE)<br/>──────────<br/>├─ Valor 0-10<br/>├─ Color dinámico<br/>│  ├─ Rojo 0-3<br/>│  ├─ Amarillo 4-7<br/>│  └─ Verde 8-10<br/>├─ Tooltip hover<br/>└─ A11y aria-label"]
        
        SLIDER["🎚️ SLIDER<br/>─────────<br/>├─ Min/Max range<br/>├─ Real-time output<br/>├─ Visual feedback<br/>├─ Keyboard support<br/>└─ A11y compliant"]
        
        SCOREBAR["📊 SCORE BAR<br/>──────────<br/>├─ Progress bar<br/>├─ % relleno<br/>├─ Color gradiente<br/>│  ├─ Rojo 0-33<br/>│  ├─ Amarillo 34-66<br/>│  └─ Verde 67-100<br/>└─ Número overlay"]
        
        BUTTON["🔘 BUTTON<br/>────────<br/>├─ Primario/Secundario<br/>├─ Estados<br/>│  ├─ Normal<br/>│  ├─ Hover<br/>│  ├─ Disabled<br/>│  └─ Loading<br/>├─ Icono + texto<br/>└─ Feedback click"]
        
        TOAST["🔔 TOAST (opcional)<br/>──────────────<br/>├─ Éxito: Tarea creada<br/>├─ Error: API failed<br/>└─ Auto-dismiss"]
    end
    
    MODAL1 --> SLIDER
    MODAL2 --> SLIDER
    MODAL3 --> BUTTON
    LIST --> BADGES
    LIST --> SCOREBAR
    LIST --> BUTTON
    FORM --> BUTTON
    
    style MainLayout fill:#f0f4c3
    style NAVBAR fill:#e1f5ff
    style FORM fill:#f3e5f5
    style LIST fill:#fce4ec
    style FOOTER fill:#e0e0e0
    style MODAL1 fill:#fff9c4
    style MODAL2 fill:#f8bbd0
    style MODAL3 fill:#ffccbc
    style LOADING fill:#fff3e0
    style ERROR fill:#ffebee
    style BADGES fill:#c8e6c9
    style SLIDER fill:#b2dfdb
    style SCOREBAR fill:#d1c4e9
    style BUTTON fill:#bbdefb
    style TOAST fill:#ffe0b2
```

---

## 📁 Jerarquía de Carpetas (Propuesta)

```
src/
├── components/
│   ├── layout/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── Layout.jsx
│   │
│   ├── forms/
│   │   └── TaskInputForm.jsx
│   │
│   ├── tasks/
│   │   ├── TaskList.jsx
│   │   ├── TaskCard.jsx
│   │   ├── TaskBadges.jsx
│   │   └── ScoreBar.jsx
│   │
│   ├── modals/
│   │   ├── PriorityModal.jsx
│   │   ├── TaskDetailModal.jsx
│   │   ├── DeleteConfirmationModal.jsx
│   │   ├── LoadingState.jsx
│   │   ├── ErrorState.jsx
│   │   └── Toast.jsx
│   │
│   └── shared/
│       ├── Slider.jsx
│       ├── Button.jsx
│       └── Modal.jsx (Wrapper)
│
├── context/
│   ├── TaskContext.js
│   └── TaskProvider.jsx
│
├── services/
│   ├── iaService.js (Google Gemini API)
│   └── storageService.js (localStorage)
│
├── styles/
│   └── globals.css (TailwindCSS)
│
├── App.jsx (SPA Root)
└── index.jsx (Entry point)
```

---

## 🎬 Diagrama de Componentes Detallado

### **MAIN SCREEN - Vista General**

```
┌─────────────────────────────────────────────────────────────┐
│ NAVBAR                                                      │
│ Gestor de Tareas Inteligente        [API ✓] [Storage ✓]    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ FORM SECTION                                         │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │ Descripción                                    0/200  │   │
│  │ [____________________________________________] 🔍     │   │
│  │ [ Analizar con IA ] ← Disabled si < 10 cts           │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ TASK LIST SECTION (Scrolleable)                      │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │ ┌─ 9.33 ───────────────────────────────────────────┐ │   │
│  │ │ Completar proyecto React                         │ │   │
│  │ │ [I:8] [C:7] [E:6]     [Ver] [Editar] [Eliminar] │ │   │
│  │ └────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  │ ┌─ 6.25 ───────────────────────────────────────────┐ │   │
│  │ │ Estudiar para examen                             │ │   │
│  │ │ [I:5] [C:5] [E:8]     [Ver] [Editar] [Eliminar] │ │   │
│  │ └────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  │ ┌─ 2.14 ───────────────────────────────────────────┐ │   │
│  │ │ Organizar escritorio                             │ │   │
│  │ │ [I:3] [C:3] [E:9]     [Ver] [Editar] [Eliminar] │ │   │
│  │ └────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│ FOOTER                                                      │
│ API Gemini | localStorage | v1.0                           │
└─────────────────────────────────────────────────────────────┘
```

### **PRIORITY MODAL - Estados de Tarea**

```
Backdrop oscuro + Modal centered (500px desktop, 90% mobile)

┌──────────────────────────────────────────────────┐
│ ✕ Análisis IA - Confirmar Valores ICE            │
├──────────────────────────────────────────────────┤
│                                                  │
│ Descripción:                                    │
│ "Completar proyecto React para curso"          │
│                                                  │
│ ─────────────────────────────────────────────   │
│                                                  │
│ Impact (¿Cuánto impacta?)                       │
│ ▓▓▓▓▓▓▓░░ 8/10                                 │
│                                                  │
│ Confidence (¿Qué tan seguro?)                   │
│ ▓▓▓▓▓▓░░░ 7/10                                 │
│                                                  │
│ Ease (¿Qué tan fácil?)                          │
│ ▓▓▓▓▓▓░░░ 6/10                                 │
│                                                  │
│ ─────────────────────────────────────────────   │
│                                                  │
│ Score ICE: (8 × 7) / 6 = 9.33/100               │
│ ████████████████░░░░░ 93%                       │
│                                                  │
│ ─────────────────────────────────────────────   │
│                                                  │
│ 💡 Razonamiento IA:                             │
│ "Tarea de alta prioridad con impacto           │
│  significativo en tu educación. Factible        │
│  con dedicación. Recomendamos completarla       │
│  pronto."                                        │
│                                                  │
│ ─────────────────────────────────────────────   │
│                                                  │
│ [ Guardar Tarea ] [ Editar ] [ Cancelar ]      │
│                                                  │
└──────────────────────────────────────────────────┘
```

### **TASK DETAIL MODAL - Vista Detallada**

```
┌──────────────────────────────────────────────────┐
│ ✕ Detalles de la Tarea                           │
├──────────────────────────────────────────────────┤
│ [ VISTA ] [ EDITAR ]  ← Tabs                     │
├──────────────────────────────────────────────────┤
│                                                  │
│ MODO VIEW (lectura):                            │
│ ────────────────────                            │
│ Descripción:                                    │
│ "Completar proyecto React para curso"          │
│                                                  │
│ Impact: 8/10                                    │
│ "Tarea crítica para completar tu educación"    │
│                                                  │
│ Confidence: 7/10                                │
│ "Tienes recursos y tiempo para hacerlo"        │
│                                                  │
│ Ease: 6/10                                      │
│ "Requiere dedicación pero es factible"         │
│                                                  │
│ Score ICE: 9.33/100 ████████████████░░░        │
│                                                  │
│ Análisis Completo:                              │
│ "Esta es una tarea de alta prioridad que        │
│ impactará significativamente en tu carrera.     │
│ Aunque requiere esfuerzo, tienes la confianza  │
│ y los recursos para completarla. Deberías       │
│ priorizarla en tu agenda."                      │
│                                                  │
│ [ Cerrar ]                                       │
│                                                  │
│ ─────────────────────────────────────────────   │
│                                                  │
│ MODO EDIT (editable):                           │
│ ────────────────────                            │
│ [Todos los sliders editables]                   │
│ [Score recalcula en tiempo real]                │
│ [ Guardar Cambios ] [ Cancelar ]                │
│                                                  │
└──────────────────────────────────────────────────┘
```

### **DELETE CONFIRMATION MODAL**

```
┌──────────────────────────────────────────────────┐
│                                                  │
│         ⚠️  ELIMINAR TAREA                        │
│                                                  │
│  ¿Estás seguro de que quieres eliminar esta    │
│  tarea?                                          │
│                                                  │
│  "Completar proyecto React para curso"         │
│                                                  │
│  Esta acción no se puede deshacer.              │
│                                                  │
│  [ Sí, Eliminar ] [ Cancelar ]                  │
│     (Rojo)       (Gris)                         │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## 🎨 Especificaciones de Diseño

### **Paleta de Colores (TailwindCSS)**

| Elemento | Color | Uso |
|----------|-------|-----|
| **Primary** | Blue-500 | Botones principales, links |
| **Success** | Green-500 | Score alto, confirmaciones |
| **Warning** | Yellow-500 | Score medio, de importancia |
| **Danger** | Red-500 | Score bajo, eliminar |
| **Info** | Cyan-500 | Badges ICE, sliders |
| **Background** | Gray-50 | Main screen |
| **Surface** | White | Cards, modals |
| **Border** | Gray-200 | Divisiones |

### **Tipografía**

```
H1: 28px Bold   (Título app)
H2: 24px Bold   (Modal headers)
H3: 20px Bold   (Section titles)
Body: 16px Rg   (Contenido)
Small: 14px Rg  (Labels, helper text)
Mono: 12px      (Score, números)
```

### **Espaciado (TailwindCSS Scale)**

```
Gap: 4px (0.25rem)
Padding Pequeño: 8px
Padding Normal: 16px
Padding Grande: 24px
Margin: 16px
Border Radius: 8px (cards), 4px (buttons)
```

### **Sombras**

```
Card: shadow-md (0 4px 6px rgba)
Modal: shadow-2xl (0 25px 50px rgba)
Button Hover: shadow-lg
```

---

## 🔄 Estados de UI

### **Input States**
- ✅ Empty (Placeholder visible)
- ✅ Valid (Border verde, botón enabled)
- ✅ Invalid (Border rojo, botón disabled)
- ✅ Focused (Border azul, outline)
- ✅ Loading (Disabled, spinner)

### **Button States**
- ✅ Normal (Clickeable)
- ✅ Hover (Color más oscuro)
- ✅ Active (Presionado, feedback)
- ✅ Disabled (Opacidad 50%, no clickeable)
- ✅ Loading (Spinner, disabled)

### **Modal States**
- ✅ Closed (Oculto)
- ✅ Opening (Slide-up animation)
- ✅ Open (Visible, interactivo)
- ✅ Closing (Fade-out animation)

---

## ♿ Accesibilidad

✅ **Keyboard Navigation**   
- Tab entre inputs/botones  
- Enter para submit  
- Escape para cerrar modales  

✅ **Screen Readers**   
- aria-labels en activos  
- aria-describedby en inputs  
- role=dialog en modales  

✅ **Visual Accessibility**   
- Contraste 4.5:1 mínimo  
- 16px font size mínimo  
- No solo color para información  

✅ **Motion Preferences**   
- Respetar prefers-reduced-motion  
- Transiciones suaves (200ms)  

---

## 📱 Responsive Breakpoints

```
Mobile:   320px - 640px   (1 columna, modales full-screen)
Tablet:   641px - 1024px  (1-2 columnas, modales 90% ancho)
Desktop:  1025px+         (2-3 columnas, modales 500px)
```
