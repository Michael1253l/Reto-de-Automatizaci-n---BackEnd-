
🧱 Diagrama de Arquitectura del Proyecto

src
└── test 
    └── java
        └── examples
            ├── data
            │   ├── usuario.js
            │   └── usuario.json
            ├── users
            │   ├── ListarUsuariosServeRest.feature
            │   ├── CrearUsuariosServeRest.feature
            │   ├── BusquedaIDServeRest.feature
            │   ├── ModificaUsuariosServeRest.feature
            │   └── EliminaUsuariosServeRest.feature
            ├── UsersRunner.java
            └── ExamplesTest.java
⚙️ Tecnologías utilizadas
Java 17
Maven
Karate DSL
JUnit 5
🚀 Configuración del proyecto
1. Clonar el repositorio
   git clone 
   cd TU-REPO
2. Instalar dependencias
   mvn clean install
   ▶️ Ejecución de pruebas
   Ejecutar todos los tests
   mvn clean test
   Ejecutar por tag
   mvn clean test "-Dkarate.options=--tags @prueba -Dkarte.env=dev"
   Ejecutar en ambiente específico
   mvn clean test "-Dkarate.env=dev"
   📊 Reportes

Luego de ejecutar las pruebas, se genera automáticamente un reporte en:

target/karate-reports/karate-summary.html

Abrir en navegador para visualizar resultados.

📋 Casos cubiertos

Se implementan pruebas para los siguientes endpoints:

GET /usuarios → Listar usuarios
POST /usuarios → Crear usuario
GET /usuarios/{id} → Buscar usuario
PUT /usuarios/{id} → Actualizar usuario
DELETE /usuarios/{id} → Eliminar usuario

✅ Estrategia de Automatización
Uso de Karate DSL para simplificar pruebas API
Separación por features (uno por endpoint)
Uso de Background para configuración común
Datos de prueba centralizados en carpeta /data
Implementación de escenarios:
✔ Positivos
✔ Negativos
Uso de validaciones:
Status code
Estructura JSON
Datos de respuesta


👤 Autor

Michael Huamani
QA Automation Engineer