<div align="center">

  <!-- Banner o Logo Principal -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:2ea44f&height=200&section=header&text=Markdown-Test&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Laboratorio%20de%20sintaxis,%20componentes%20visuales%20y%20diseño%20en%20GitHub&descAlignY=60&descSize=16" width="100%" />

  <!-- Badges Dinámicos -->
  <p>
    <img src="https://img.shields.io/github/repo-size/242099/Markdown-Test?style=for-the-badge&color=2ea44f&logo=github" alt="Repo Size" />
    <img src="https://img.shields.io/github/last-commit/242099/Markdown-Test?style=for-the-badge&color=0969da&logo=git" alt="Last Commit" />
    <img src="https://img.shields.io/badge/Markdown-100%25-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown" />
    <img src="https://img.shields.io/badge/Estado-En%20Pruebas-success?style=for-the-badge" alt="Status" />
  </p>

  <!-- Menú de navegación rápido -->
  <p>
    <a href="#-descripción">Descripción</a> •
    <a href="#-características-probadas">Características</a> •
    <a href="#-ejemplos-de-sintaxis">Ejemplos</a> •
    <a href="#-diagrama-de-flujo">Diagrama</a> •
    <a href="#-autor">Autor</a>
  </p>

</div>

---

## 📌 Descripción

**Markdown-Test** es un espacio de experimentación para probar, validar y documentar el comportamiento visual del motor **GitHub Flavored Markdown (GFM)**, etiquetas HTML permitidas, alertas nativas y diagramas integrados.

> [!TIP]
> **¿Sabías qué?** GitHub soporta bloques de alerta especiales (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`) y renderizado automático de diagramas **Mermaid** sin instalar plugins.

---

## ✨ Características probadas

| Elemento | Soporte en GitHub | Nivel de impacto visual | Estado |
| :--- | :---: | :---: | :---: |
| **Badges (Shields.io)** | ✅ Nativo | ⭐⭐⭐⭐⭐ | Probado |
| **Alertas / Callouts** | ✅ Nativo | ⭐⭐⭐⭐ | Probado |
| **HTML embebido (`align`, `details`)** | ✅ Parcial | ⭐⭐⭐⭐ | Probado |
| **Diagramas Mermaid** | ✅ Nativo | ⭐⭐⭐⭐⭐ | Probado |
| **Fórmulas matemáticas (LaTeX)** | ✅ Nativo | ⭐⭐⭐ | Pendiente |

---

## 🧪 Ejemplos de sintaxis

### 1. Alertas nativas de GitHub

> [!NOTE]
> Información útil que los usuarios deben conocer, incluso cuando leen por encima.

> [!IMPORTANT]
> Información clave necesaria para que los usuarios logren su objetivo.

> [!WARNING]
> Contenido urgente que requiere atención inmediata para evitar problemas.

### 2. Sección desplegable (Acordeón)

<details>
  <summary><b>📂 Haz clic aquí para ver un bloque de código con resaltado de sintaxis</b></summary>
  <br>

  ```csharp
  // Ejemplo de código C# con resaltado automático en GitHub
  using System;

  namespace MarkdownTest
  {
      class Program
      {
          static void Main(string[] args)
          {
              Console.WriteLine("¡Hola desde Markdown-Test!");
          }
      }
  }
