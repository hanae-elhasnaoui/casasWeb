# 🏠 Mini Reto Angular – Casas

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## 📖 Descripción

Proyecto académico desarrollado para el módulo de Desarrollo de Interfaces de segundo curso de Desarrollo de Aplicaciones Multiplataforma (2º DAM).

El objetivo es crear una aplicación web de consulta de viviendas basada en el tutorial oficial de Angular, adaptándolo a las versiones actuales del framework y aplicando los conocimientos adquiridos en clase.

El reto se divide en tres proyectos progresivos que permiten trabajar con diferentes fuentes de datos, componentes, navegación, formularios y almacenamiento local.

## 🎯 Objetivos

- Desarrollar aplicaciones web utilizando Angular.
- Crear componentes reutilizables.
- Utilizar interfaces y servicios.
- Implementar la navegación mediante Routing.
- Gestionar datos reactivos mediante Signals.
- Implementar filtros de búsqueda.
- Consumir una API REST mediante HttpClient.
- Trabajar con Observables y RxJS.
- Crear formularios con validaciones.
- Almacenar información mediante LocalStorage.
- Implementar un diseño responsive.

## 📂 Proyectos

### 1. casasArrayWeb

Aplicación que obtiene los datos de las viviendas desde un array definido en un servicio y carga las imágenes desde Internet.

Funcionalidades:

- Listado de diez viviendas.
- Tarjetas individuales de viviendas.
- Página de detalles.
- Búsqueda por ciudad.
- Navegación entre páginas.
- Diseño adaptable a diferentes pantallas.

### 2. casasArrayLocal

Segunda versión de la aplicación, utilizando imágenes almacenadas localmente en la carpeta `public/`.

Funcionalidades:

- Carga de imágenes locales.
- Gestión de recursos estáticos.
- Conservación de las funcionalidades del primer proyecto.

### 3. casasJson

Tercera versión de la aplicación, utilizando JSON Server como servidor de datos.

Funcionalidades:

- Consumo de datos mediante HttpClient.
- Gestión de Observables mediante `subscribe()`.
- Actualización reactiva mediante Signals.
- Búsqueda de viviendas por ciudad.
- Formulario de personas interesadas.
- Validación de campos obligatorios y correo electrónico.
- Almacenamiento de interesados mediante LocalStorage.
- Visualización de los interesados de cada vivienda.
- Persistencia de datos tras recargar la página.

## 🛠️ Tecnologías utilizadas

| Tecnología | Finalidad |
|---|---|
| Angular | Framework de desarrollo frontend |
| TypeScript | Lenguaje de programación |
| HTML5 | Estructura de las interfaces |
| CSS3 | Diseño y estilos |
| Angular Router | Navegación entre páginas |
| Signals | Gestión reactiva del estado |
| RxJS | Gestión de Observables |
| HttpClient | Peticiones HTTP |
| JSON Server | Simulación de una API REST |
| LocalStorage | Almacenamiento local |
| FormsModule | Gestión de formularios |
| Git y GitHub | Control de versiones |

## 📁 Estructura prevista del repositorio

```text
MiniReto-Angular-Casas/
│
├── casasArrayWeb/
├── casasArrayLocal/
├── casasJson/
│   └── casas.json
│
├── documentacion/
├── .gitignore
└── README.md
```

### Estructura de cada aplicación

```text
src/
└── app/
    ├── casa.ts
    ├── casas.ts
    ├── casa-lista/
    ├── casa-tarjeta/
    ├── casa-detalle/
    ├── app.ts
    ├── app.html
    ├── app.css
    ├── app.routes.ts
    └── app.config.ts

public/
```

## ⚙️ Requisitos previos

Para ejecutar los proyectos es necesario disponer de:

- Node.js.
- npm.
- Angular CLI.
- JSON Server para el tercer proyecto.

Instalación de Angular CLI:

```bash
npm install -g @angular/cli
```

## 🚀 Instalación y ejecución

### Proyecto 1 – casasArrayWeb

```bash
cd casasArrayWeb
npm install
ng serve -o
```

### Proyecto 2 – casasArrayLocal

```bash
cd casasArrayLocal
npm install
ng serve -o
```

### Proyecto 3 – casasJson

Instalar las dependencias:

```bash
cd casasJson
npm install
```

Instalar JSON Server:

```bash
npm install -g json-server
```

Iniciar el servidor de datos en una terminal:

```bash
json-server casas.json
```

En otra terminal, iniciar Angular:

```bash
ng serve -o
```

### Direcciones de acceso

| Servicio | Dirección |
|---|---|
| Aplicación Angular | `http://localhost:4200` |
| API de viviendas | `http://localhost:3000/casas` |
| Detalle de una vivienda | `http://localhost:3000/casas/2` |

## 🔄 Navegación

| Ruta | Descripción |
|---|---|
| `/` | Página principal con el listado de viviendas |
| `/detalle/:id` | Página de información de una vivienda |

## 💾 Almacenamiento local

En el tercer proyecto, la información de las personas interesadas se guarda mediante LocalStorage.

Cada registro contiene:

- Nombre.
- Apellido.
- Correo electrónico.
- Identificador de la vivienda.

Los datos permanecen almacenados después de recargar la página y se muestran únicamente en la vivienda correspondiente.

## 📚 Conceptos de Angular aplicados

- Componentes standalone.
- Inyección de dependencias.
- Interfaces.
- Servicios.
- `signal()`.
- `computed()`.
- `input.required()`.
- `@for`.
- `@if`.
- `@empty`.
- `RouterLink`.
- `RouterOutlet`.
- Parámetros de ruta.
- `HttpClient`.
- `Observable`.
- `subscribe()`.
- `[(ngModel)]`.
- Validación de formularios.
- `JSON.stringify()`.
- `JSON.parse()`.
- LocalStorage.

## 📋 Estado del proyecto

- [ ] Proyecto 1: casasArrayWeb.
- [ ] Proyecto 2: casasArrayLocal.
- [ ] Proyecto 3: casasJson.
- [ ] Validaciones y pruebas.
- [ ] Diseño responsive.
- [ ] Documentación.
- [ ] Funcionalidades adicionales.

## 📚 Referencias

- [Documentación oficial de Angular](https://angular.dev/)
- [Tutorial oficial de Angular](https://angular.dev/tutorials/first-app)
- [JSON Server](https://github.com/typicode/json-server)
- [Documentación de RxJS](https://rxjs.dev/)
- [MDN – LocalStorage](https://developer.mozilla.org/es/docs/Web/API/Window/localStorage)

## 👥 Autores

Proyecto académico realizado en parejas.

- Hanae El Hasnaoui.
- Hajar nassit.

## 🎓 Información académica

- **Centro:** CIFP Elorrieta-Erreka Mari.
- **Ciclo:** Desarrollo de Aplicaciones Multiplataforma.
- **Curso:** 2º DAM.
- **Módulo:** Desarrollo de Interfaces.
- **Año académico:** 2026–2027.
- **Duración del reto:** 10 horas.

---

Proyecto desarrollado con fines educativos para el aprendizaje de Angular y el desarrollo de aplicaciones web modernas.
