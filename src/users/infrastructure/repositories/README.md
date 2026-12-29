# Infrastructure Repositories

Esta carpeta contiene las implementaciones de los contratos de repositorio
definidos en el dominio. Su responsabilidad es resolver el almacenamiento
y la consulta de las entidades.

Inicialmente, los datos se almacenan en memoria. Más adelante, se puede
incorporar una implementación con base de datos sin modificar las reglas
del dominio ni los casos de uso, siempre que respete los mismos contratos.
La configuración de la aplicación deberá actualizarse para utilizar la
nueva implementación.
