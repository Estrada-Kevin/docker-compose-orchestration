Docker Orchestration Project (Compose + Swarm)

Proyecto de práctica DevOps que demuestra el uso de Docker Compose y Docker Swarm para levantar, orquestrar y operar una aplicación multi-contenedor con reverse proxy, base de datos persistente, escalado, load balancing y auto-recovery.

## Arquitectura

El proyecto está compuesto por los siguientes servicios:

-Nginx: Reverse proxy y único punto de entrada desde el host.
-Whoami: Servicio HTTP de prueba para validar routing y load balancing.
-Mongo: Base de datos con persistencia mediante Docker Volumes.
-Mongo-express: Interfaz Web para administrar MongoDB.

El flujo de request seria el siguiente: 
Browser -> nginx -> (whoami | mongo-express)

## Requisitos:
-Docker Desktop
-Docker Compose v2
-Docker Swarm (incluido en Docker Desktop)

## Levantar en local (Docker Compose):

1. clonar el repositorio
2. Crear el archivo '.env' en la raíz del proyecto (evita hardcodeo de usuarios y contraseñas)
3. Ejecutar: 
	a. docker compose up -d
	b. App principal: http://localhost:8080/
	c. Mongo Express: http://localhost:8080/mongo/
4. En el caso de Mongo Express está protegido con basic auth configurado por variables de entorno.

## Persistencia de datos: 

MongoDB utiliza un Docker Volume ('mongo-data') para persistir los datos. Separación entre contenedores (efímeros) y estado (volúmenes), si usamos:
	a. Docker compose down -> los datos persisten.
	b. Docker compose down -v -> los datos se eliminan. 

## Variables de entorno:

Las configuraciones sensibles se manejan mediante un archivo '.env', evitando hardcodearlos en el 'docker-compose.yml'
Ejemplos:
	.Credenciales de MongoDB
	.Configuración de Mongo Express
	.Credenciales de acceso a la UI

## Levantar el proyecto con Docker Swarm (Demo):

Inicializar Swarm con: 

Docker swarm init

Deployar el stack:

Docker stack deploy -c docker-compose.yml myapp

Ver servicios:

Docker stack services myapp

Escalado y load balancing (Orquestación):

El servicio 'whoami' puede escalarse horizontalmente para que Docker swarm distribuya el tráfico automáticamente entre las réplicas mediante un Virtual IP (VIP) sin necesidad de configuración adicional en Nginx para eso usar:

Docker service scale myapp_whoami=3 

## Operación y auto-recovery

Al eliminar un contenedor manualmente, Swarm crea uno nuevo automáticamente ya que el sistema converge siempre al estado deseado definido por el servicio, esto demuestra capacidades de
	.Self-Healing
	.Alta disponibilidad
	.reconciliación de estado



## Resumen:
¿Qué demuestra este proyecto?

Docker compose para entornos locales
Reverse proxy con nginx
Redes internas y DNS de Docker
Persistencia con Docker Volumes
Uso de variables de entorno
Docker Swarm: Services & Tasks, Réplicas, Load balancing, Drain de nodos, Auto-recovery.



##Aclaración:
En este proyecto solo tenemos un docker-compose.yml y es usado para probar ambos conceptos (Compose/Swarm) pero estos no son 100% compatibles ya que:

Docker stack deploy no maneja .env
Docker swarm, depends_on no verifica la disponibilidad ni el estado operativo del servicio dependiente.
Secrets es Swarm-only

Debido a esto en este proyecto el Swarm solo esta para probar el modo orquestación demostrando el escalado, Load Balancing y Self-healing; No busca ser un diseño completo de secrets/configs y no se persigue un acceso funcional completo al frontend.



