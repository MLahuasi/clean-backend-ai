# Application

Esta capa contiene los casos de uso de la aplicación. Cada caso de uso
representa una acción que el sistema puede realizar y coordina las
entidades y reglas del dominio para cumplir un objetivo.

También define los contratos que necesita para interactuar con
componentes externos, como repositorios o servicios. Las implementaciones
concretas de esos contratos se encuentran en las capas externas.

La capa de aplicación depende del dominio y permanece independiente de
detalles como la base de datos, la interfaz de usuario y los frameworks.
