Evaluación Parcial 3 - Ingeniería DevOps (DOY0101)
Integrantes: Javier Barrios
Sección: 801D

1. Introducción y Arquitectura: En este proyecto evolucionamos nuestro flujo DevOps sumando observabilidad y controles de seguridad. Para lograrlo, desplegamos una arquitectura de tres microservicios (Frontend, Backend1 y Backend2) en Amazon ECS Fargate, asegurando que el sistema sea escalable y fácil de supervisar.

2. Despliegue y Monitoreo (IE1 e IE2): Levantamos los microservicios en un entorno orquestado con ECS Fargate y activamos Container Insights para tener visibilidad completa. Luego, creamos un dashboard personalizado en Amazon CloudWatch (doy0101-microservicios-Barrios) donde centralizamos el estado de salud de toda la infraestructura.
(Pegar aquí la captura del Dashboard)

3. Métricas Clave (IE3): Para comprobar el monitoreo en tiempo real, simulamos carga de usuarios hacia los servicios. En los gráficos del dashboard pudimos observar directamente cómo ese tráfico elevó el consumo de procesador (CpuUtilized) y el flujo de datos entrantes (NetworkRxBytes), validando que las alertas y métricas responden al instante.
(Pegar aquí la tabla de métricas de la Parte 7)

4. Cumplimiento y Bloqueo del Pipeline (IE5 e IE6): Automatizamos la calidad del software mediante un pipeline en GitHub Actions con dos controles clave:
• IE5 (Prevención): Protegimos la rama principal e integramos análisis estático de código para detectar vulnerabilidades o malas prácticas antes de integrar cambios.
• IE6 (Bloqueo automático): Configuramos el flujo como un «guardián» estricto; si el análisis detecta un error, el pipeline se detiene en rojo al instante, impidiendo que código defectuoso llegue a producción.
(Pegar aquí la captura de GitHub Actions en ROJO)

5. Conclusiones: Este laboratorio me permitió entender que desplegar una aplicación en la nube es solo la mitad del trabajo; la verdadera madurez DevOps está en saber qué pasa dentro de ella y protegerla antes de cada despliegue. Aprender a conectar microservicios con ECS, ver en vivo cómo reaccionan las métricas ante el tráfico real y lograr que un pipeline frene un error de forma automática me dio una visión mucho más práctica y profesional de cómo se mantiene estable un sistema en producción.
