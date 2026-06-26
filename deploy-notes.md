# Pasos de Despliegue Simulado (Local con Docker)

Esta guía explica cómo ejecutar el proyecto localmente utilizando Docker Compose, simulando un entorno de despliegue.

## Requisitos Previos

- Docker instalado en su sistema.
- Docker Compose instalado.

## Instrucciones

1. **Clonar/Descargar el repositorio** (O navegar a la carpeta del proyecto si ya se tiene).
2. **Abrir una terminal** en la raíz del proyecto (donde se encuentra `docker-compose.yml`).
3. **Construir y levantar los contenedores**:
   Ejecutar el siguiente comando para construir la imagen de Django y levantar la base de datos PostgreSQL junto con la aplicación web:
   ```bash
   docker-compose up -d --build
   ```
   *El flag `-d` ejecuta los contenedores en segundo plano (detached mode).*
   *El flag `--build` asegura que se construya la imagen más reciente según el Dockerfile.*

4. **Validar la ejecución**:
   Puede verificar que los contenedores están corriendo con:
   ```bash
   docker-compose ps
   ```

5. **Acceder a la aplicación**:
   Abra su navegador web e ingrese a la siguiente dirección:
   [http://localhost:8000](http://localhost:8000)

   Debería ver la página de inicio de Django o la aplicación configurada.

6. **Detener los contenedores**:
   Cuando finalice la simulación, puede detener y remover los contenedores con:
   ```bash
   docker-compose down
   ```
