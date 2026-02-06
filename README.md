# 🧠 Sistema de Gestión de Conocimiento

Vault de Obsidian para organizar, desarrollar y enriquecer notas de estudio con un flujo de trabajo estructurado.

## 📁 Estructura del Proyecto

```
delphi_project/
├── 📁 00_plantillas/          # Plantillas para creación de notas
│   ├── nota_base.md          # Primer punto de entrada (borrador inicial)
│   └── nota_en_desarrollo.md # Nota enriquecida y profunda
├── 📁 01_borradores/          # Notas en etapa inicial
├── 📁 02_notas/               # Notas finales completadas
└── 📁 .obsidian/              # Configuración de Obsidian
```

## 🔄 Flujo de Trabajo

1. **Crear Borrador** (`01_borradores/`)
   - Usar plantilla `nota_base.md`
   - Capturar información inicial con el LLM
   - Definir contexto y conceptos básicos

2. **Desarrollar Profundidad** (`01_borradores/`)
   - Migrar a formato `nota_en_desarrollo.md`
   - Enriquecer con análisis profundo
   - Agregar ejemplos, aplicaciones y conexiones

3. **Finalizar** (`02_notas/`)
   - Completar todas las secciones
   - Verificar referencias y enlaces
   - Marcar como versión final

## 🚀 Uso

### Crear una nueva nota

1. Copiar `00_plantillas/nota_base.md` a `01_borradores/`
2. Completar metadatos: tema, fecha, curso
3. Usar el LLM para desarrollar el contenido inicial
4. Iterar hasta tener suficiente material

### Enriquecer una nota

1. Cambiar a plantilla `nota_en_desarrollo.md`
2. Desarrollar cada sección en profundidad:
   - Fundamentos teóricos
   - Análisis detallado
   - Aplicaciones prácticas
   - Conexiones con otros temas
3. Completar el plan de revisión

## 📝 Convenciones

- **Metadatos YAML**: Siempre incluir tema, fecha, curso, categoría y estado
- **Categorías**: `borrador`, `desarrollo`, `completa`
- **Estados**: `en_desarrollo`, `en_revision`, `finalizada`
- **Enlaces**: Usar sintaxis `[[nombre_nota]]` para conectar ideas
- **Tags**: Usar para clasificar por temas transversales

## 🛠️ Requisitos

- [Obsidian](https://obsidian.md/) - Editor de notas con grafo de conocimiento
- Git - Para control de versiones

## 📋 Plantillas Disponibles

### `nota_base.md`
Punto de entrada para nuevas notas. Incluye:
- Instrucción para el LLM
- Contexto y información brindada
- Respuesta del asistente
- Conceptos clave iniciales

### `nota_en_desarrollo.md`
Formato enriquecido para desarrollo profundo:
- Resumen ejecutivo
- Fundamentos teóricos con principios
- Análisis de componentes y mecanismos
- Tabla de conceptos clave
- Casos de uso detallados
- Errores comunes y limitaciones
- Evidencia y referencias
- Plan de revisión

## 📚 Recursos

- [Guía de Markdown](https://www.markdownguide.org/)
- [Sintaxis Wiki de Obsidian](https://help.obsidian.md/Linking+notes+and+files/Internal+links)

---

**Última actualización**: Febrero 2026
**Versión**: 1.0.0
