# PyreNet: Sistema Autonomo de Deteccion Temprana y Monitoreo de Incendios Forestales

Proyecto desarrollado para el Examen #2 de la asignatura Introduccion a la Ingenieria en Computacion (Semestre 2027-1).

## Integrantes del Equipo
* Raul David Castro Silva (No. Cuenta: 427255269)
* Johann Emmanuel Mendoza Nunez (No. Cuenta: 427356782)
* Gerardo Gael Dominguez Ley (No. Cuenta: 427382927)

---

## Estructura del Repositorio
* `README.md`: Documentacion general del proyecto y bitacora de comandos Git.
* `documento/`: Carpeta que contiene el codigo fuente en LaTeX (`.tex`) y el reporte compilado en formato PDF.
* `poster/`: Materiales e infografia para la presentación en clase.

---

## Comandos Git Utilizados en el Proyecto

La rubrica del examen solicita mostrar las ramas creadas y el historial de comandos ejecutados durante el desarrollo del proyecto por parte del equipo. A continuacion se enlistan los comandos utilizados:

### 1. Configuracion de identidad de los colaboradores
Cada integrante configuro su entorno local en Git para registrar sus contribuciones al repositorio:

**Configuracion de Raul:**
```bash
git config --global user.name "Raul David Castro Silva"
git config --global user.email "427255269@enesmerida.unam.mx"
```

<<<<<<< Updated upstream
**Configuracion de Johan:**
=======
**Configuración de Johann:**
>>>>>>> Stashed changes
```bash
git config --global user.name "Johann Emmanuel Mendoza Nunez"
git config --global user.email "427356782@enesmerida.unam.mx"
```

**Configuracion de Gael:**
```bash
git config --global user.name "Gerardo Gael Dominguez Ley"
git config --global user.email "427382927@enesmerida.unam.mx"
```

### 2. Clonacion del repositorio remoto
```bash
# Clonar el repositorio remoto desde GitHub
git clone https://github.com/raulcastro/PyreNet.git

# Entrar al directorio del proyecto
cd PyreNet
```

### 3. Creacion y gestion de ramas (Branching Strategy)
Para cumplir con el requerimiento de control de versiones y trabajo colaborativo, se crearon distintas ramas de trabajo:
```bash
# Crear y cambiar a la rama de desarrollo (develop)
git checkout -b develop

# Crear una rama especifica para la documentacion en LaTeX
git checkout -b feature/documentacion-latex

# Volver a la rama develop para integrar avances
git checkout develop
```

### 4. Registro de cambios, confirmaciones (Commits) y envios (Push)
```bash
# Verificar el estatus del repositorio
git status

# Anadir archivos al area de preparacion (staging area)
git add .

# Confirmar los cambios con un mensaje descriptivo
git commit -m "docs: add initial project README and git workflow documentation"

# Subir los cambios de la rama develop al repositorio remoto
git push origin develop

# Cambiar a master para la integracion y entrega final
git checkout master
git merge develop
git push origin master
```
