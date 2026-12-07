
# MyFramework

MyFramework es un framework diseñado para construir aplicaciones empresariales mediante una arquitectura modular, reutilizable y extensible, independiente de la tecnología del backend.

## Objetivo

Proporcionar una estructura común para desarrollar interfaces, componentes y funcionalidades empresariales, permitiendo conectar diferentes tecnologías de backend sin modificar el núcleo del framework.

## Principios de arquitectura

- **Independencia del backend:** el framework no depende de una tecnología específica.
- **Modularidad:** cada módulo tiene responsabilidades bien definidas.
- **Reutilización:** los componentes y motores pueden utilizarse en diferentes aplicaciones.
- **Extensibilidad:** permite incorporar nuevas funcionalidades sin modificar innecesariamente el núcleo.
- **Separación de responsabilidades:** cada capa cumple una función específica.
- **Contratos e interfaces:** los backends se adaptan a los contratos definidos por el framework.


## Arquitectura general

MyFramework se organiza en dos áreas principales dentro de su núcleo:

### Core UI

Contiene los elementos y motores necesarios para construir interfaces empresariales reutilizables, incluyendo componentes, formularios, vistas, layouts, navegación y sistema de diseño.

### Core Backend

Define los contratos, interfaces y capacidades que permiten al Core UI interactuar con los servicios y datos de una aplicación, sin depender de una tecnología de backend específica.

### Adapters

Implementan los contratos definidos por Core Backend para conectar tecnologías externas, como Django, Go o Node.js.

Esta separación permite que el framework mantenga un núcleo independiente de las tecnologías utilizadas por cada aplicación.


## Tecnologías

TypeScript será el lenguaje principal de desarrollo. Las tecnologías complementarias se definirán durante la construcción del proyecto.

## Estado del proyecto

En desarrollo.
