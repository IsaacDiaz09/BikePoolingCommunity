# BikePoolingCommunity

## Configuración de Oracle

El proyecto usa Java 11 y Spring Boot. Antes de iniciar la aplicación, configura estas variables en el entorno del proceso (terminal, IDE o plataforma de despliegue):

| Variable | Valor esperado |
| --- | --- |
| `ORACLE_JDBC_URL` | URL JDBC completa de Oracle. Si usas un wallet, incluye la configuración `TNS_ADMIN` que corresponda a tu entorno. |
| `ORACLE_DB_USERNAME` | Usuario de la base de datos de Oracle. |
| `ORACLE_DB_PASSWORD` | Contraseña de ese usuario. |

Si la conexión requiere un wallet, guárdalo fuera del repositorio. No subas contraseñas, archivos de wallet ni valores reales a Git.

Con las variables configuradas y la base disponible, inicia la aplicación con `./mvnw spring-boot:run` (`mvnw.cmd spring-boot:run` en Windows).
