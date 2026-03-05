# 🖼️ Archivos de Diagrama Mermaid

Aquí están guardados los 3 diagramas principales en formato `.mermaid` que pueden ser convertidos a imágenes.

---

## 📁 Archivos Disponibles

```
design/
├── diagrama-01-flujo-crear-tareas.mermaid      📊 Flujo detallado de creación
├── diagrama-02-flujo-navegacion.mermaid        🗺️ Navegación global
└── diagrama-03-estructura-componentes.mermaid  🎨 Jerarquía de componentes
```

---

## 🔄 Cómo Convertir a Imágenes (PNG/SVG)

### **Opción 1: Herramienta Online (Más Fácil)**

1. Ir a: **https://mermaid.live**
2. Copiar contenido del archivo `.mermaid`
3. Pegar en el editor de Mermaid Live
4. Click en ⬇️ **Download** → PNG o SVG
5. Guardar imagen en carpeta `images/`

### **Opción 2: Con Node.js (CLI)**

```bash
# Instalar globalmente
npm install -g @mermaid-js/mermaid-cli

# Convertir a PNG
mmdc -i diagrama-01-flujo-crear-tareas.mermaid -o diagrama-01-flujo-crear-tareas.png

# Convertir a SVG
mmdc -i diagrama-01-flujo-crear-tareas.mermaid -o diagrama-01-flujo-crear-tareas.svg -t default
```

### **Opción 3: GitHub (Automático)**

Si subes los `.mermaid` a GitHub, los renderiza automáticamente. O usa:
- https://kroki.io (soporta Mermaid)
- https://app.diagrams.net (importar)

---

## 📊 Contenido de Cada Diagrama

### **01 - Flujo Crear Tareas** (`diagrama-01-flujo-crear-tareas.mermaid`)

**Tipo**: Flowchart  
**Pasos**: 18  
**Decisiones**: 3  
**Caminos**: 3 (Éxito, Error, Cancelar)  

```
INPUT → VALIDACIÓN → LOAD → API → MODAL → REVISAR → GUARDAR → LISTA
```

**Usa**: Para entender el happy path completo

---

### **02 - Flujo Navegación** (`diagrama-02-flujo-navegacion.mermaid`)

**Tipo**: Graph  
**Nodos**: 22  
**Transiciones**: 25+  
**Modales**: 4  

```
MAIN SCREEN ↔ [Priority Modal | Detail Modal | Delete Modal | Error Modal]
```

**Usa**: Para QA, testing de todos los flujos

---

### **03 - Estructura Componentes** (`diagrama-03-estructura-componentes.mermaid`)

**Tipo**: Hierarchy  
**Componentes Mayores**: 7  
**Sub-componentes**: 4  
**Conexiones**: 12  

```
APP → [Main Screen + Modals Layer + Sub-componentes]
```

**Usa**: Para entender la jerarquía arquitectónica

---

## 🎨 Especificaciones de Colores

Los diagramas usan colores para legibilidad:

| Color | Significado | Ejemplos |
|-------|-------------|----------|
| Azul claro (`#e1f5ff`) | Inicio/Estado | Usuario entra |
| Amarillo (`#fff3e0`) | Carga/Espera | Loading state |
| Morado (`#f3e5f5`) | Proceso externo | API call |
| Amarillo fuerte (`#fff9c4`) | Modal/Interacción | Priority Modal |
| Rosa (`#f8bbd0`) | Edición | Detail Modal |
| Naranja (`#ffccbc`) | Peligro/Delete | Delete Modal |
| Verde (`#c8e6c9`) | Éxito | Tarea guardada |
| Turquesa (`#b2dfdb`) | Completado | Fin de flujo |
| Gris (`#e0e0e0`) | Info | Reload |

---

## 📱 Vista Previa Desde VS Code

Si tienes la extensión **Markdown Preview Mermaid Support** instalada:

1. Abre cualquiera de los archivos `.mermaid`
2. O abre los `.md` que contienen los diagramas
3. Verás renderización en vivo

---

## 🚀 Recomendación para Documentación

Una vez convertidos a PNG/SVG, crea carpeta::

```
design/
├── images/
│   ├── diagrama-01-flujo-crear-tareas.png
│   ├── diagrama-02-flujo-navegacion.png
│   └── diagrama-03-estructura-componentes.png
├── README.md (con links a imágenes)
└── ...
```

Y actualiza los markdown:

```markdown
## Flujo de Crear Tareas

![Flujo crear tareas](./images/diagrama-01-flujo-crear-tareas.png)
```

---

## 📥 Descarga Rápida Recomendada

Use **Mermaid Live**: https://mermaid.live

1. Copiar cada `.mermaid`
2. Pegar en Mermaid Live
3. Download PNG
4. Crear `/images/` y guardar

**Tiempo total**: ~5 minutos para los 3 diagramas

---

## ✅ Archivo Checklist

- [x] diagrama-01-flujo-crear-tareas.mermaid
- [x] diagrama-02-flujo-navegacion.mermaid
- [x] diagrama-03-estructura-componentes.mermaid
- [ ] Convertir a PNG (Opcionalmente)
- [ ] Crear carpeta `/images/`
- [ ] Actualizar `.md` con referencias

---

**Diagramas guardados**: ✅  
**Listos para convertir**: ✅  
**Fecha**: 5 de Marzo de 2026
