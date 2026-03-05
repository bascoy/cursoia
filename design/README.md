# 📊 Design System - Gestor de Tareas ICE

**Versión:** 1.0 UX Design  
**Fecha:** 5 de Marzo de 2026  
**Estado:** ✅ Documentación Visual Completa

---

## 📑 Índice de Documentos

Este carpeta contiene toda la documentación visual y funcional del diseño:

| Documento | Descripción | Contenido |
|-----------|-------------|-----------|
| **01-flujo-crear-tareas.md** | 🎯 Diagrama de flujo | Proceso completo de creación de tareas, desde input hasta confirmación |
| **02-flujo-navegacion.md** | 🗺️ Diagrama de navegación | Todas las pantallas, modales y transiciones posibles |
| **03-estructura-pantallas.md** | 🎨 Estructura visual | Jerarquía de componentes, layout, y especificaciones |
| **README.md** (este archivo) | 📘 Guía de diseño | Índice, overview, y instrucciones |

---

## 🎯 Resumen Ejecutivo

El **Gestor de Tareas ICE** es una aplicación React de una sola página (SPA) con:

- ✅ **1 Pantalla Principal**: Entrada de tareas + lista ordenada
- ✅ **3 Modales Superpuestos**: Priorización, Detalle, Confirmación de eliminación
- ✅ **7 Componentes Principales**: Navbar, Form, List, Card, + 4 Modales
- ✅ **Flujo Lineal Simple**: Input → IA → Revisar → Guardar → Lista

---

## 📐 Estructura de Pantallas

```
┌─────────────────────────────────┐
│     APP (SPA - Single Page)     │
├─────────────────────────────────┤
│                                 │
│  MAIN SCREEN (Siempre visible)  │
│  ├─ Navbar                      │
│  ├─ Form Input                  │
│  ├─ Task List                   │
│  └─ Footer                      │
│                                 │
│  MODALS (Overlay)               │
│  ├─ Priority Modal              │
│  ├─ Task Detail Modal           │
│  ├─ Delete Confirmation         │
│  ├─ Loading State               │
│  └─ Error State                 │
│                                 │
└─────────────────────────────────┘
```

---

## 🔄 Flujo Principal (Happy Path)

```
Usuario escribe descripción
        ↓
Click "Analizar con IA"
        ↓
API Gemini responde (2-5s)
        ↓
Modal de valores sugeridos
        ↓
Usuario revisa/ajusta (opcional)
        ↓
Click "Guardar"
        ↓
Tarea aparece en lista (ordenada por score)
        ↓
Input se limpia, listo para siguiente tarea
```

**Tiempo total**: ~30 segundos | **Clicks**: 3-5 | **Complejidad cognitiva**: Baja ✅

---

## 🧩 7 Componentes Mayores

```
1. NAVBAR              → Información estática arriba
2. TASK INPUT FORM    → Entrada de descripción
3. TASK LIST          → Contenedor de tareas
   └─ TASK CARD       → Tarjeta individual (repetida)
       ├─ Badges ICE
       └─ Score Bar
4. PRIORITY MODAL     → IA sugiere valores
5. TASK DETAIL MODAL  → Ver/editar detalles
6. DELETE MODAL       → Confirmación de eliminación
7. LOADING/ERROR      → Estados transitorios
```

---

## 🎨 Especificaciones Clave

### **Paleta Visual**
- **Primario**: Azul (Acciones principales)
- **Éxito**: Verde (Score alto)
- **Advertencia**: Amarillo (Score medio)
- **Peligro**: Rojo (Score bajo, eliminar)

### **Tipografía**
- Titles: 24-28px Bold
- Body: 16px Regular
- Labels: 14px Regular
- Mono (números): 12px

### **Espaciado**
- Padding estándar: 16px
- Gap entre componentes: 12px
- Border radius: 8px

### **Responsive**
- Mobile: 320-640px (full-screen modales)
- Tablet: 641-1024px (90% ancho)
- Desktop: 1025px+ (500px modales)

---

## 📱 Pantalla Principal - Layout

```
┌─────────────────────────────────────────┐
│ NAVBAR (Fixed)                          │
│ "Gestor de Tareas"      [API ✓][Store] │
├─────────────────────────────────────────┤
│                                         │
│ INPUT: "Descripción..."        0/200    │
│ [Analizar con IA] (disabled/enabled)    │
│                                         │
│ ─────────────────────────────────────── │
│                                         │
│ LISTA DE TAREAS (Scrolleable)           │
│                                         │
│ [TaskCard 1] - Score 9.33               │
│ [TaskCard 2] - Score 6.25               │
│ [TaskCard 3] - Score 2.14               │
│                                         │
│ ─────────────────────────────────────── │
│                                         │
│ FOOTER                                  │
│ "API Gemini | localStorage"             │
└─────────────────────────────────────────┘
```

---

## 🪟 Modales - Especificación

### **PRIORITY MODAL** (Cuando IA responde)
- Tamaño: 500px desktop, 90% mobile
- Contenido:
  - Descripción (read-only)
  - 3 Sliders: Impact, Confidence, Ease
  - Score ICE calculado (I×C)/E
  - Explicación IA
- Acciones: Guardar | Editar | Cancelar

### **DETAIL MODAL** (Ver/editar tarea)
- Tamaño: 500px desktop, 90% mobile
- Modos: VIEW (lectura) | EDIT (edición)
- Contenido:
  - Descripción (view: read-only | edit: editable)
  - Sliders editables
  - Score en tiempo real
  - Explicación detallada
- Acciones: Guardar | Cancelar

### **DELETE MODAL** (Confirmación)
- Tamaño: 400px desktop
- Contenido:
  - Icono de alerta
  - Pregunta de confirmación
  - Descripción de tarea
- Acciones: Sí, Eliminar | Cancelar

---

## ⚙️ Estados y Validaciones

### **Input Validation**
```
✓ Longitud: 10-200 caracteres
✓ Botón habilitado solo si válido
✓ Counter visual (X/200)
✓ Mensaje de error si inválido
```

### **Valores ICE**
```
✓ Impact (I): 0-10
✓ Confidence (C): 0-10
✓ Ease (E): 1-10 (mínimo 1 para evitar división por 0)
✓ Score: (I × C) / E = 0-100
```

### **Score Coloreado**
```
✓ 0-33: Rojo (Baja prioridad)
✓ 34-66: Amarillo (Media prioridad)
✓ 67-100: Verde (Alta prioridad)
```

---

## 🔐 Persistencia & Datos

**Storage**: localStorage  
**Key**: `gestor-tareas-ice`  
**Formato**: JSON array de objetos Tarea  
**Capacidad**: ~5-10MB (1000+ tareas)  
**Trigger**: Auto-save en cada cambio  

```javascript
// Estructura guardada
{
  id: "task_${timestamp}",
  descripcion: "...",
  impact: 8,
  confidence: 7,
  ease: 6,
  scoreICE: 9.33,
  explanation: "..."
}
```

---

## 🎬 Transiciones & Animaciones

| Transición | Tipo | Duración |
|-----------|------|----------|
| Modal abre | Slide-up + Backdrop fade | 300ms |
| Modal cierra | Fade-out + Slide-down | 200ms |
| Tarea aparece | Fade-in + Slide-right | 300ms |
| Tarea se elimina | Fade-out + Slide-left | 200ms |
| Score recalcula | Color flash | 100ms |
| Loading spinner | Rotate infinito | Continuo |

---

## ♿ Accesibilidad Incluida

✅ **Teclado**
- Tab navigation
- Enter para submit
- Escape para cerrar modales
- Arrow keys en sliders

✅ **Pantalla**
- Contraste 4.5:1 (WCAG AA)
- Font 16px mínimo
- Iconos + texto

✅ **Lectores de Pantalla**
- aria-labels semánticos
- role=dialog en modales
- aria-disabled en botones

✅ **Movimiento**
- prefers-reduced-motion respetado
- Animaciones suaves

---

## 📋 Checklist para Desarrollo

### **Componentes**
- [ ] Navbar
- [ ] TaskInputForm
- [ ] TaskList
- [ ] TaskCard
- [ ] PriorityModal
- [ ] TaskDetailModal
- [ ] DeleteConfirmationModal

### **Funcionalidad**
- [ ] Crear tarea → API Gemini
- [ ] Guardar en localStorage
- [ ] Editar tarea
- [ ] Eliminar tarea
- [ ] Reordenar por score
- [ ] Manejo de errores

### **Testing**
- [ ] Happy path (crear, guardar)
- [ ] Error scenarios (API fail)
- [ ] Edge cases (valor 0, localStorage lleno)
- [ ] Responsiveness (mobile, tablet, desktop)

---

## 🚀 Próximos Pasos

1. **→ Aprobación de diseño** (UX review)
2. **→ Setup proyecto React** (Vite + TailwindCSS)
3. **→ Implementar componentes** (Bottom-up)
4. **→ Integrar Gemini API** (iaService.js)
5. **→ Testing & Refinement**
6. **→ Deployment**

---

## 📞 Referencias

- [01-flujo-crear-tareas.md](./01-flujo-crear-tareas.md) - Detalles del flujo
- [02-flujo-navegacion.md](./02-flujo-navegacion.md) - Navegación completa
- [03-estructura-pantallas.md](./03-estructura-pantallas.md) - Componentes y especificaciones

---

**Diseño completado**: ✅  
**Listo para desarrollo**: ✅  
**Fecha**: 5 de Marzo de 2026
