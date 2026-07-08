# Agenda React

## Descripción

Aplicación web desarrollada con **React**, **JavaScript (ES6+)**, **HTML5** y **CSS3** para la gestión de contactos. La aplicación permite visualizar el listado de contactos registrados y agregar nuevos contactos mediante el consumo de una API REST utilizando la **Fetch API**.

El proyecto implementa una arquitectura basada en componentes, donde la interfaz se divide en un componente para mostrar los contactos, otro para registrar nuevos contactos y un componente principal encargado de gestionar el estado de la aplicación.

## Características

- Visualización del listado de contactos.
- Registro de nuevos contactos (Nombre, Apellido y Teléfono).
- Arquitectura basada en componentes de React.
- Consumo de servicios web mediante Fetch API.
- Actualización dinámica de la interfaz sin recargar la página.
- Validación básica de los campos del formulario.
- Diseño responsivo y amigable para el usuario.

## Tecnologías Utilizadas

- React
- JavaScript (ES6+)
- HTML5
- CSS3
- Fetch API (Consumo de API REST)

## Componentes

- **App:** Componente principal que administra el estado de la aplicación.
- **ContactList:** Muestra el listado de contactos obtenidos desde la API.
- **AddContact:** Contiene el formulario para registrar nuevos contactos.

## Funcionamiento

1. Al iniciar la aplicación, React obtiene el listado de contactos mediante una petición HTTP **GET** utilizando Fetch API.
2. Los contactos recibidos se almacenan en el estado de la aplicación y se muestran en el componente **ContactList**.
3. El usuario completa el formulario del componente **AddContact** con el nombre, apellido y teléfono.
4. Al enviar el formulario, los datos se envían en formato JSON mediante una petición HTTP **POST**.
5. Una vez agregado el contacto correctamente, el listado se actualiza automáticamente mostrando la información más reciente sin necesidad de recargar la página.

## API Utilizada

**URL:** http://www.raydelto.org/agenda.php

### Métodos HTTP

- **GET:** Obtiene el listado de contactos.
- **POST:** Registra un nuevo contacto enviando un objeto JSON con los siguientes campos:
  - `nombre`
  - `apellido`
  - `telefono`

## Autor

**Emely Nicole Almonte Solano**

Instituto Tecnológico de las Américas (ITLA)

## Licencia

Proyecto académico desarrollado con fines educativos.
