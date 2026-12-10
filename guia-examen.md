# Guía del examen SAA-C03

Resumen de la [guía oficial del examen](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf), versión 1.1 del 29 de octubre de 2026. La guía aclara que sus listas no son exhaustivas y que pueden cambiar. AWS publica cada actualización de la guía alrededor de un mes antes de que llegue al examen.

## Formato y puntaje

- 65 preguntas: 50 puntúan y 15 no. Las que no puntúan no se distinguen de las demás.
- Opción única: 1 respuesta correcta y 3 distractores.
- Respuesta múltiple: 2 o más respuestas correctas entre 5 o más opciones.
- Una pregunta sin responder cuenta como incorrecta. Adivinar no resta.
- Puntaje escalado de 100 a 1000. Se aprueba con 720.
- Modelo compensatorio: alcanza con aprobar el total, no hace falta aprobar cada dominio. El reporte puede mostrar el desempeño por sección, pero la guía pide interpretarlo con cautela.
- Candidato objetivo: al menos 1 año de experiencia práctica diseñando soluciones en AWS.
- El examen usa nombres cortos de los servicios (Amazon SNS, no Amazon Simple Notification Service). El botón Help de cada pregunta tiene la lista de nombres completos. Algunas abreviaturas nunca se expanden, como Amazon API Gateway o Amazon EMR.

## Dominios y tareas

| Dominio | Peso | Tareas |
| --- | --- | --- |
| 1. Diseñar arquitecturas seguras | 30% | 1.1 Acceso seguro a recursos · 1.2 Cargas y aplicaciones seguras · 1.3 Controles de seguridad de datos |
| 2. Diseñar arquitecturas resilientes | 26% | 2.1 Arquitecturas escalables y desacopladas · 2.2 Alta disponibilidad y tolerancia a fallos |
| 3. Diseñar arquitecturas de alto rendimiento | 24% | 3.1 Almacenamiento · 3.2 Cómputo · 3.3 Bases de datos · 3.4 Redes · 3.5 Ingesta y transformación de datos |
| 4. Diseñar arquitecturas optimizadas en costos | 20% | 4.1 Almacenamiento · 4.2 Cómputo · 4.3 Bases de datos · 4.4 Redes |

En cada tarea, "Conocer" son los conocimientos y "Saber" son las habilidades que la guía evalúa. Los servicios entre paréntesis son los ejemplos que da la guía.

### Dominio 1 · Diseñar arquitecturas seguras (30%)

**1.1 Acceso seguro a recursos de AWS**

- Conocer: control de acceso en varias cuentas; acceso federado y servicios de identidad (IAM, IAM Identity Center); infraestructura global (AZs, Regiones); buenas prácticas de seguridad (mínimo privilegio); modelo de responsabilidad compartida.
- Saber: aplicar buenas prácticas a usuarios IAM y al usuario root (MFA); armar un modelo de autorización con usuarios, grupos, roles y políticas; control de acceso basado en roles (STS, cambio de rol, acceso entre cuentas); estrategia de seguridad para varias cuentas (Control Tower, SCPs); cuándo usar políticas de recursos; cuándo federar un servicio de directorio con roles IAM.

**1.2 Cargas y aplicaciones seguras**

- Conocer: seguridad de la configuración y las credenciales de la aplicación; endpoints de los servicios de AWS; control de puertos, protocolos y tráfico; acceso seguro a aplicaciones; servicios de seguridad y sus casos de uso (Cognito, GuardDuty, Macie); amenazas externas a AWS (DDoS, inyección SQL).
- Saber: diseñar VPCs con componentes de seguridad (security groups, route tables, network ACLs, NAT gateways); segmentar la red con subredes públicas y privadas; integrar Shield, WAF, IAM Identity Center y Secrets Manager; asegurar las conexiones externas (VPN, Direct Connect).

**1.3 Controles de seguridad de datos**

- Conocer: acceso y gobierno de datos; recuperación de datos; retención y clasificación; cifrado y gestión de claves.
- Saber: cumplir requisitos de compliance con servicios de AWS; cifrar en reposo (KMS) y en tránsito (ACM con TLS); políticas de acceso a las claves; backups y replicación; políticas de acceso, ciclo de vida y protección de datos; rotar claves y renovar certificados.

### Dominio 2 · Diseñar arquitecturas resilientes (26%)

**2.1 Arquitecturas escalables y desacopladas**

- Conocer: creación y gestión de APIs (API Gateway, REST); servicios administrados y sus casos de uso (Transfer Family, SQS, Secrets Manager); estrategias de caché; microservicios (cargas stateless frente a stateful); arquitecturas orientadas a eventos; escalado horizontal y vertical; aceleradores de borde (CDN); migrar aplicaciones a contenedores; balanceo de carga (ALB); arquitecturas multicapa; colas y mensajería (publish/subscribe); serverless (Fargate, Lambda); tipos de almacenamiento (objeto, archivo, bloque); orquestación de contenedores (ECS, EKS); cuándo usar read replicas; orquestación de flujos (Step Functions).
- Saber: diseñar arquitecturas orientadas a eventos, de microservicios o multicapa según los requisitos; elegir la estrategia de escalado de cada componente; elegir los servicios que logran el desacople; decidir cuándo usar contenedores y cuándo serverless; recomendar cómputo, almacenamiento, red y base de datos según los requisitos; usar servicios de propósito específico.

**2.2 Alta disponibilidad y tolerancia a fallos**

- Conocer: infraestructura global (AZs, Regiones, Route 53); servicios administrados y sus casos de uso (Comprehend, Polly); redes básicas (route tables); estrategias de DR (backup and restore, pilot light, warm standby, active-active failover, RPO, RTO); patrones de diseño distribuido; estrategias de failover; infraestructura inmutable; balanceo de carga (ALB); proxies (RDS Proxy); cuotas de servicio y throttling (por ejemplo, configurar las cuotas de un entorno standby); durabilidad y replicación del almacenamiento; visibilidad de las cargas (X-Ray).
- Saber: automatizar para mantener la integridad de la infraestructura; elegir servicios para alta disponibilidad entre Regiones o AZs; definir métricas según los requisitos del negocio; eliminar puntos únicos de falla; asegurar la durabilidad y disponibilidad de los datos (backups); elegir la estrategia de DR; mejorar la confiabilidad de aplicaciones legadas que no se pueden modificar; usar servicios de propósito específico.

### Dominio 3 · Diseñar arquitecturas de alto rendimiento (24%)

**3.1 Almacenamiento**

- Conocer: almacenamiento híbrido; casos de uso de S3, EFS y EBS; tipos objeto, archivo y bloque.
- Saber: elegir servicio y configuración según el rendimiento pedido; elegir servicios que escalen con las necesidades futuras.

**3.2 Cómputo**

- Conocer: casos de uso de Batch, EMR y Fargate; cómputo distribuido con la infraestructura global y los servicios de borde; colas y mensajería (publish/subscribe); escalado (EC2 Auto Scaling, AWS Auto Scaling); serverless (Lambda, Fargate); orquestación de contenedores (ECS, EKS).
- Saber: desacoplar para que cada componente escale por separado; definir métricas y condiciones de escalado; elegir tipos de instancia EC2; dimensionar recursos (por ejemplo, la memoria de Lambda).

**3.3 Bases de datos**

- Conocer: infraestructura global; caché (ElastiCache); patrones de acceso (lectura intensiva frente a escritura intensiva); planificación de capacidad (capacity units, tipos de instancia, Provisioned IOPS); conexiones y proxies; motores y migraciones homogéneas o heterogéneas; replicación (read replicas); tipos de base (serverless, relacional frente a no relacional, en memoria).
- Saber: configurar read replicas; diseñar la arquitectura de datos; elegir motor (MySQL frente a PostgreSQL) y tipo de base (Aurora, DynamoDB); integrar caché.

**3.4 Redes**

- Conocer: servicios de borde (CloudFront, Global Accelerator); diseño de red (capas de subredes, ruteo, direccionamiento IP); balanceo de carga (ALB); opciones de conexión (VPN, Direct Connect, PrivateLink).
- Saber: armar topologías globales, híbridas y multicapa; diseñar redes que escalen a futuro; ubicar los recursos según los requisitos; elegir la estrategia de balanceo.

**3.5 Ingesta y transformación de datos**

- Conocer: analítica y visualización (Athena, Lake Formation, Amazon Quick); patrones de ingesta (frecuencia); transferencia de datos (DataSync, Storage Gateway); transformación (Glue); acceso seguro a los puntos de ingesta; tamaños y velocidades; streaming (Kinesis).
- Saber: construir y asegurar data lakes; diseñar arquitecturas de streaming; diseñar soluciones de transferencia; implementar visualización; elegir el cómputo para procesar datos (EMR); configurar la ingesta; convertir formatos (de .csv a .parquet).

### Dominio 4 · Diseñar arquitecturas optimizadas en costos (20%)

Las cuatro tareas comparten estos conocimientos: funciones de gestión de costos (cost allocation tags, facturación multicuenta) y herramientas de costos (Cost Explorer, Budgets, Cost and Usage Report).

**4.1 Almacenamiento**

- Conocer: opciones de acceso (bucket S3 con Requester Pays); casos de uso de FSx, EFS, S3 y EBS; estrategias de backup; volúmenes HDD frente a SSD; ciclos de vida de datos; almacenamiento híbrido (DataSync, Transfer Family, Storage Gateway); patrones de acceso; tiering (capas frías en almacenamiento de objetos); tipos objeto, archivo y bloque.
- Saber: diseñar la estrategia de carga (subidas por lotes a S3 frente a subidas individuales); dimensionar el almacenamiento; elegir el método más barato para transferir datos a AWS; decidir cuándo hace falta auto scaling de almacenamiento; gestionar el lifecycle de S3; elegir backup o archivo; elegir el servicio de migración; elegir tier y ciclo de vida; elegir el servicio más rentable para cada carga.

**4.2 Cómputo**

- Conocer: infraestructura global; opciones de compra (Spot, Reserved Instances, Savings Plans); cómputo distribuido (procesamiento en el borde); cómputo híbrido (Outposts); familias, tipos y tamaños de instancia (optimizadas para memoria o para cómputo, virtualización); optimizar el uso (contenedores, serverless, microservicios); escalado (auto scaling, hibernación).
- Saber: elegir el balanceador (ALB en capa 7, NLB en capa 4, GWLB); elegir escalado horizontal o vertical e hibernación de EC2; elegir entre Lambda, EC2 y Fargate por costo; definir la disponibilidad según la clase de carga (producción frente a no producción); elegir familia y tamaño de instancia.

**4.3 Bases de datos**

- Conocer: caché; políticas de retención; planificación de capacidad (capacity units); conexiones y proxies; motores y migraciones homogéneas o heterogéneas; read replicas; tipos de base (relacional frente a no relacional, Aurora, DynamoDB).
- Saber: diseñar políticas de backup y retención (frecuencia de snapshots); elegir motor (MySQL frente a PostgreSQL); elegir el servicio más rentable (DynamoDB frente a RDS, serverless); elegir tipos de base rentables (series temporales, formato columnar); migrar esquemas y datos a otra ubicación u otro motor.

**4.4 Redes**

- Conocer: balanceo de carga (ALB); NAT gateways (costo de una NAT instance frente a un NAT gateway); conectividad (líneas privadas, líneas dedicadas, VPN); ruteo, topología y peering (Transit Gateway, VPC peering); servicios de red (DNS).
- Saber: elegir entre un NAT gateway compartido y uno por AZ; elegir entre Direct Connect, VPN e internet; armar rutas que bajen el costo de transferencia (entre Regiones, entre AZs, de privado a público, Global Accelerator, VPC endpoints); decidir cuándo conviene una CDN y caché de borde; revisar cargas existentes para optimizar la red; elegir la estrategia de throttling; elegir el ancho de banda (una VPN frente a varias, velocidad de Direct Connect).

## Temas generales

La guía lista estos temas sin orden de importancia: cómputo, gestión de costos, bases de datos, recuperación ante desastres, alto rendimiento, gestión y gobierno, microservicios y entrega de componentes, migración y transferencia de datos, redes y conectividad, resiliencia, seguridad, diseño serverless y orientado a eventos, almacenamiento.

## Servicios dentro del alcance

| Categoría | Servicios |
| --- | --- |
| Analítica | Athena, AWS Data Exchange, AWS Data Pipeline, EMR, Glue, Kinesis, Lake Formation, MSK, OpenSearch Service, Amazon Quick, Redshift |
| Integración de aplicaciones | AppFlow, EventBridge, Amazon MQ, SNS, SQS, Step Functions |
| Gestión de costos | Budgets, Cost and Usage Report, Cost Explorer, Savings Plans |
| Cómputo | Batch, EC2, EC2 Auto Scaling, Elastic Beanstalk, Outposts, Serverless Application Repository, VMware Cloud on AWS, Wavelength |
| Contenedores | ECR, ECS, ECS Anywhere, EKS, EKS Anywhere, EKS Distro |
| Bases de datos | Aurora, Aurora Serverless, DocumentDB, DynamoDB, ElastiCache, Keyspaces, Neptune, RDS, Redshift |
| Herramientas de desarrollo | X-Ray |
| Front-end web y mobile | Amplify, API Gateway, Device Farm |
| Machine learning | Comprehend, Lex, Polly, Rekognition, SageMaker AI, Textract, Transcribe, Translate |
| Gestión y gobierno | AWS Auto Scaling, AWS CLI, CloudFormation, CloudTrail, CloudWatch, Compute Optimizer, Config, Control Tower, AWS Health Dashboard, License Manager, Managed Grafana, Managed Service for Prometheus, Management Console, Organizations, Proton, Service Catalog, Systems Manager, Well-Architected Tool |
| Medios | Kinesis Video Streams |
| Migración y transferencia | Application Discovery Service, Application Migration Service, DataSync, DMS, Snow Family, Transfer Family |
| Redes y entrega de contenido | Client VPN, CloudFront, Direct Connect, ELB, Global Accelerator, PrivateLink, Route 53, Site-to-Site VPN, Transit Gateway, VPC |
| Seguridad, identidad y compliance | Artifact, ACM, CloudHSM, Cognito, Detective, Directory Service, Firewall Manager, GuardDuty, IAM Identity Center, Inspector, KMS, Macie, Network Firewall, RAM, Secrets Manager, Security Hub, Shield, WAF, IAM |
| Serverless | Fargate, Lambda |
| Almacenamiento | AWS Backup, EBS, EFS, FSx (todos los tipos), S3, S3 Glacier, Storage Gateway |

## Servicios fuera del alcance

No aparecen en el examen. No vale la pena estudiarlos para esta certificación.

| Categoría | Servicios |
| --- | --- |
| Integración de aplicaciones | Managed Workflows for Apache Airflow (MWAA) |
| Cómputo | Lightsail |
| Bases de datos | RDS on VMware |
| Herramientas de desarrollo | CDK, CloudShell, CodeArtifact, CodeBuild, CodeCommit, CodeDeploy, Corretto, Fault Injection Service, Tools and SDKs |
| Front-end web y mobile | Location Service |
| Juegos | GameLift |
| IoT | Todos los servicios |
| Machine learning | Apache MXNet, Deep Learning AMIs, Deep Learning Containers, HealthLake, Inferentia, Personalize, PyTorch on AWS, TensorFlow on AWS |
| Gestión y gobierno | Console Mobile Application, Distro for OpenTelemetry |
| Medios | Elemental (Appliances and Software, MediaConnect, MediaConvert, MediaLive, MediaPackage, MediaTailor), Interactive Video Service (IVS) |
| Migración y transferencia | Migration Evaluator |
| Redes | Cloud Map |
| Computación cuántica | Braket |
| Satélites | Ground Station |

Cambios de la versión 1.1: Elastic Transcoder salió de la lista dentro del alcance. DeepComposer, DevOps Guru, Elastic Inference, Managed Blockchain y Sumerian salieron de la lista fuera del alcance.

## Cruce con el roadmap

### Servicios dentro del alcance que el roadmap no nombra

Semana sugerida para sumarlos a la sesión que ya trata el tema más cercano. Alcanza con saber qué problema resuelve cada uno y cuándo elegirlo.

| Semana | Sesión | Servicios |
| --- | --- | --- |
| 5 | B (conectividad) | Client VPN, RAM (compartir subredes y Transit Gateways entre cuentas) |
| 8 | A (contenedores) | Elastic Beanstalk, Batch, ECS Anywhere, EKS Anywhere, EKS Distro, Outposts, Wavelength, VMware Cloud on AWS |
| 8 | B (serverless) | Amplify, Device Farm, Serverless Application Repository, X-Ray |
| 9 | A (analítica) | AppFlow, Data Exchange, Data Pipeline, Kinesis Video Streams |
| 9 | B (monitoreo y gobierno) | CloudFormation, Systems Manager (más allá de Parameter Store), Service Catalog, Proton, License Manager, AWS Health Dashboard, Managed Grafana, Managed Service for Prometheus, Well-Architected Tool |
| 11 | A (seguridad) | Network Firewall, Detective, Artifact, Directory Service |
| 11 | B (DR, migración, ML y costos) | Application Discovery Service, Cost and Usage Report. Servicios de ML: Comprehend, Lex, Polly, Rekognition, SageMaker AI, Textract, Transcribe, Translate |

### Temas del roadmap que no figuran en las listas

- App Runner, Timestream y Trusted Advisor no aparecen en ninguna de las dos listas. Las listas no son exhaustivas, así que conviene verlos sin profundizar.
- La guía nombra Amazon Quick, no QuickSight. El roadmap usa el nombre anterior.

### Detalles de las tareas para practicar

Puntos que la guía nombra en forma explícita y que el roadmap no menciona.

| Detalle | Tarea | Semana |
| --- | --- | --- |
| Modelo de responsabilidad compartida | 1.1 | 1 |
| Hibernación de EC2 | 4.2 | 1 |
| Auto scaling de almacenamiento | 4.1 | 4 |
| NAT instance frente a NAT gateway, y un NAT gateway compartido frente a uno por AZ | 4.4 | 5 |
| Ancho de banda: una VPN frente a varias, velocidad de Direct Connect | 4.4 | 5 |
| Requester Pays en S3 | 4.1 | 6 |
| Subidas por lotes a S3 frente a subidas individuales | 4.1 | 6 |
| Memoria de Lambda para ajustar el rendimiento | 3.2 | 8 |
| Estrategias de throttling | 2.2, 4.4 | 8 |
| Conversión de formatos con Glue (.csv a .parquet) | 3.5 | 9 |
| Federar un servicio de directorio con roles IAM | 1.1 | 9 |
| Infraestructura inmutable | 2.2 | 9 |
| Cost allocation tags y facturación multicuenta | Dominio 4 | 9 |
| RPO y RTO, cuotas de servicio en el entorno standby | 2.2 | 11 |
| Aplicaciones legadas que no se pueden modificar | 2.2 | 11 |
