# Generador de Firmas - Hospital Comunitario de Achao

Aplicacion web estatica que permite generar firmas de correo electronico institucionales para el Hospital Comunitario de Achao. Funciona completamente en el navegador, sin necesidad de servidor backend.

## Estructura del proyecto

```
FirmaHospitalAchao/
├── index.html          # Pagina principal
├── style.css           # Estilos
├── main.js             # Logica de generacion de firmas
├── assets/
│   ├── Achao.png       # Imagen institucional
│   └── Logo.svg        # Logo
├── gobCL/
│   ├── gobCL_Bold.otf
│   ├── gobCL_Heavy.otf
│   ├── gobCL_Light.otf
│   └── gobCL_Regular.otf
└── README.md
```

## Despliegue en GitHub Pages

A continuacion se describen dos metodos para subir el proyecto a GitHub y activar GitHub Pages.

---

### Metodo 1: Usando GitHub CLI (`gh`)

#### Requisitos previos

- [Git](https://git-scm.com/downloads) instalado
- [GitHub CLI](https://cli.github.com/) instalado
- Autenticarse con `gh auth login`

#### Pasos

```bash
# 1. Abrir terminal en la carpeta del proyecto
cd C:\dev\FirmaHospitalAchao

# 2. Inicializar el repositorio git
git init

# 3. Agregar todos los archivos
git add index.html style.css main.js README.md assets/ gobCL/

# 4. Crear el primer commit
git commit -m "Primer commit: Generador de Firmas Hospital Achao"

# 5. Crear el repositorio en GitHub y subir (publico)
gh repo create FirmaHospitalAchao --public --source=. --push

# Si prefieres repositorio privado (GitHub Pages requiere GitHub Pro para repos privados):
# gh repo create FirmaHospitalAchao --private --source=. --push

# 6. Activar GitHub Pages desde la rama main
gh api repos/{owner}/FirmaHospitalAchao/pages -X POST -f "build_type=workflow" 2>nul
# O activarlo manualmente (ver seccion "Activar GitHub Pages manualmente")
```

> Despues de esto, tu sitio estara disponible en:
> `https://TU-USUARIO.github.io/FirmaHospitalAchao/`

---

### Metodo 2: Usando Git (sin GitHub CLI)

#### Requisitos previos

- [Git](https://git-scm.com/downloads) instalado
- Una cuenta en [GitHub](https://github.com)

#### Paso 1: Crear el repositorio en GitHub

1. Ve a [github.com/new](https://github.com/new)
2. Nombre del repositorio: `FirmaHospitalAchao`
3. Visibilidad: **Public**
4. **NO** marques ninguna opcion (sin README, sin .gitignore, sin licencia)
5. Haz clic en **Create repository**

#### Paso 2: Subir el codigo

```bash
# 1. Abrir terminal en la carpeta del proyecto
cd C:\dev\FirmaHospitalAchao

# 2. Inicializar el repositorio git
git init

# 3. Agregar todos los archivos
git add index.html style.css main.js README.md assets/ gobCL/

# 4. Crear el primer commit
git commit -m "Primer commit: Generador de Firmas Hospital Achao"

# 5. Renombrar la rama a main (si no lo es ya)
git branch -M main

# 6. Agregar el repositorio remoto (reemplaza TU-USUARIO con tu usuario de GitHub)
git remote add origin https://github.com/TU-USUARIO/FirmaHospitalAchao.git

# 7. Subir el codigo
git push -u origin main
```

---

### Activar GitHub Pages manualmente

Despues de subir el codigo, activa GitHub Pages:

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** (Configuracion)
3. En el menu lateral izquierdo, haz clic en **Pages**
4. En **Source**, selecciona **Deploy from a branch**
5. En **Branch**, selecciona `main` y carpeta `/ (root)`
6. Haz clic en **Save**

El sitio tardara unos minutos en estar disponible en:

```
https://TU-USUARIO.github.io/FirmaHospitalAchao/
```

---

## Actualizaciones posteriores

Cada vez que hagas cambios y quieras actualizarlos en GitHub Pages:

```bash
git add .
git commit -m "Descripcion del cambio"
git push
```

GitHub Pages se actualizara automaticamente en 1-2 minutos.

## Uso

1. Accede al sitio desde el navegador
2. Completa los campos (nombre, cargo, departamento, contactos)
3. Personaliza la tipografia y tamaño de cada campo
4. Haz clic en **Descargar Firma** para obtener la imagen
5. O usa **Copiar al portapapeles** para pegarla directamente en Outlook
