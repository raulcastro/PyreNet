# PyreNet: Sistema Autónomo de Detección Temprana y Monitoreo de Incendios Forestales

Proyecto desarrollado para el Examen #2 de la asignatura Introducción a la Ingeniería en Computación (Semestre 2027-1).

## Integrantes del Equipo
* Raúl David Castro Silva (No. Cuenta: 427255269)
* Johann Emmanuel Mendoza Núñez (No. Cuenta: 427356782)
* Gerardo Gael Domínguez Ley (No. Cuenta: 427382927)

---

## Estructura del Repositorio
* `README.md`: Documentación general del proyecto y bitácora de comandos Git.
* `infografia.jpeg`: Infografía oficial del proyecto PyreNet.
* `documento/`: Carpeta que contiene el código fuente en LaTeX (`.tex`), el logotipo (`Logo-ENES.jpeg`) y el reporte compilado en formato PDF (`reporte_pyrenet.pdf`).
* `poster/`: Materiales e infografía para la presentación en clase.

---

## Enlace al Repositorio Remoto
Puedes acceder al código fuente y al historial completo del proyecto en el siguiente enlace de GitHub:
[https://github.com/raulcastro/PyreNet](https://github.com/raulcastro/PyreNet)

---

## Instrucciones para Compilar el Reporte en LaTeX

Si deseas compilar nuevamente el documento en formato PDF a partir del código fuente, asegúrate de tener instalado un entorno de TeX (como TeX Live o MiKTeX) con los paquetes necesarios (incluyendo `babel`, `geometry`, `fancyhdr`, `tocloft`, etc.), y sigue estos pasos desde la terminal:

```bash
# 1. Entrar a la carpeta del documento
cd documento/

# 2. Compilar con pdflatex (se recomienda ejecutar dos veces para generar correctamente el índice y las referencias cruzadas)
pdflatex reporte_pyrenet.tex
pdflatex reporte_pyrenet.tex
```

---

## Comandos Git Utilizados en el Proyecto

La rúbrica del examen solicita mostrar las ramas creadas y el historial de comandos ejecutados durante el desarrollo del proyecto por parte del equipo. A continuación se enlistan los comandos utilizados:

### 1. Configuración de identidad de los colaboradores
Cada integrante configuró su entorno local en Git para registrar sus contribuciones al repositorio:

**Configuración de Raúl:**
```bash
git config --global user.name "Raul David Castro Silva"
git config --global user.email "427255269@enesmerida.unam.mx"
```

**Configuración de Johann:**
```bash
git config --global user.name "Johann Emmanuel Mendoza Núñez"
git config --global user.email "427356782@enesmerida.unam.mx"
```

**Configuración de Gael:**
```bash
git config --global user.name "Gerardo Gael Domínguez Ley"
git config --global user.email "427382927@enesmerida.unam.mx"
```

### 2. Clonación del repositorio remoto
```bash
# Clonar el repositorio remoto desde GitHub
git clone https://github.com/raulcastro/PyreNet.git

# Entrar al directorio del proyecto
cd PyreNet
```

### 3. Creación y gestión de ramas (Branching Strategy)
Para cumplir con el requerimiento de control de versiones y trabajo colaborativo, se crearon distintas ramas de trabajo:
```bash
# Crear y cambiar a la rama de desarrollo (develop)
git checkout -b develop

# Crear una rama específica para la documentación en LaTeX
git checkout -b feature/documentacion-latex

# Volver a la rama develop para integrar avances
git checkout develop
```

### 4. Registro de cambios, confirmaciones (Commits) y envíos (Push)
```bash
# Verificar el estatus del repositorio
git status

# Añadir archivos al área de preparación (staging area)
git add .

# Confirmar los cambios con un mensaje descriptivo
git commit -m "docs: add initial project README and git workflow documentation"

# Subir los cambios de la rama develop al repositorio remoto
git push origin develop

# Cambiar a master para la integración y entrega final
git checkout master
git merge develop
git push origin master
```

---
*“Por mi raza hablará el espíritu”*
