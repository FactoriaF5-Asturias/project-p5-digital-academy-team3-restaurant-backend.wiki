# Índice Docker

 - [Arranque de entorno](#arranque-de-entorno)
 - [Properties](#ficheros-properties)
 - [Arranque automático de Docker en Spring](#arranque-automático-contenedor)
 - [TestContainers](#testcontainers)


## Arranque-de-entorno

1. Iniciamos docker desktop
2. Ejecutamos Run Java desde el fichero de arranque

Si Run Java no nos funciona, realizaremos el siguiente workflow.

1. Iniciamos docker desktop
2. Realizamos los siguientes comandos:
```bash
docker compose up -d #Esto inicializa el contenedor, deben salir 3 nodos, Container, Volume y Network
```
**NOTA: ** Revisa que el estado del contenedor es healthy
```bash
docker ps  #Lista de contenedores activos, debe salir el que está configurado en el docker-compose.yaml
```
Si tiene otro tipo de estado, no te va a funcionar.

Luego ejecutarás el comando de arranque del sistema (Lo encontrarás en endpoints.md)
Con esto ya tendrás ambos servicios activos.

### Cerrar servicio

Tienes 2 formas de hacerlo:

Con permanencia de datos no pre-integrados en migraciones:
```bash
docker compose down  #Te cerrará 2 servicios pero mantendrá el volume
```
Sin permanencia de datos, todos los datos "volátiles" serán borrados al cerrarse el contenedor
```bash
docker compose down -v  #Cierra y elimina toda la metadata, te saldrán los 3 servicios cerrados
```
Usa el que mas te convenga.

## Ficheros-properties

Ahora tenemos 3 ficheros properties. **¿Por que?**

Antes trabajabamos con un applicaction.properties global que contenía todo. Que pasa con esto, que un proyecto cuando está en estado de desarrollo vas a trabajar con unas cosas, y en producción con otras, por es hemos implementado:

- application.properties - Fichero con la configuración global
- application-dev.properties - Fichero con la configuración específica para desarrollo
- application-prod.properties - Fichero con la configuración específica para producción.

Para que el proyecto utilice application-dev.properties:
Hay que añadir a la aplicación en: `.vscode\launch.json`
```java
"args": "--spring.profiles.active=dev"
```

## Arranque-automático-contenedor

Para lograr esto necesitas:

1. Tener una carpeta vscode/ con:
    * launch.json: Opciones de VisualStudioCode > Run > Add Configuration | Esto creará una carpeta .vscode/ con un launch.json
    * settings.json: `Ctrl + Shift + P` > Preferences: Open Workspace Settings (JSON)
    * task.json: `Ctrl + Shift + P` > Tasks: Configure Task > create task JSON file from template > others

2. **task.json** - Aqui definimos que queremos que haga Docker, en este caso, arrancar y finalizar junto a Spring
```java
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Docker: PostgreSQL",
            "type": "shell",
            "command": "docker compose up -d",
            "problemMatcher":[]
        },
        {
            "label": "Docker: PostgreSQL Down",
            "type": "shell",
            "command": "docker compose down",
            "problemMatcher":[]
        }
    ]
}
```
3. **launch.json** - Añadimos estas 2 lineas a la aplicación
```java
"preLaunchTask": "Docker: PostgreSQL",
"postDebugTask": "Docker: PostgreSQL Down"
```
4. **settings.json** - Si tienes problemas con el compilador de VSCode en target/, prueba a agregar esto
```java
{
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.autobuild.enabled": false
}
```

## TestContainers
El objetivo de implementar esto es poder generar un contenedor postgreSQL para ejecutar los test tanto unitarios como integrales que requieran del uso de la base de datos.

### Workflow

1. Se realiza el testing
2. Se inicia contenedor
3. Se ejecutan test
4. Se cierra contenedor

Para conseguir esto, creamos 3 ficheros: 
- Situados en: `src\test\java\restaurante\team3\Giacobello\infrastructure`
    - TestContainers.java: Crea y configura el contenedor PostgreSQL para los test
    - IntegrationTest.java: Configuración para implementar el servicio en los test
- Situado en: `src\test\resources\application-test.yml`
    - application-test.yml: Levanta el contexto Spring para que compruebe que las entidades coinciden con el esquema de la DB sin modificarlo.

---

Para que la clase use este servicio simplemente tienes que extenderla. Adjunto Ejemplo:
```java
class ClaseDeEjemploTest extends IntegrationTest {
    // tests
}
```

**IMPORTANTE:** No todos los test deben utilizar este servicio. Razona si lo necesitas o no para no añadir carga innecesaria al proceso.


