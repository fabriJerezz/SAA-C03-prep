# Cheatsheet de servicios SAA-C03

Repaso rápido de los servicios que más aparecen en el examen. Tiene tres partes:

1. Un mapa con los servicios agrupados por categoría.
2. Cuatro diagramas que muestran cómo se conectan en las arquitecturas típicas del examen.
3. Tablas por categoría: qué es cada servicio, cuándo elegirlo y con qué no confundirlo.

La lista completa de servicios dentro y fuera del alcance está en [guia-examen.md](guia-examen.md).

## 1. Mapa de servicios

```mermaid
mindmap
  root((SAA-C03))
    Cómputo
      EC2 y Auto Scaling
      Lambda
      ECS, EKS y Fargate
      Elastic Beanstalk
      Batch
      Outposts y Wavelength
    Almacenamiento
      S3 y S3 Glacier
      EBS e instance store
      EFS
      FSx
      Storage Gateway
      AWS Backup
    Bases de datos
      RDS y Aurora
      DynamoDB
      ElastiCache
      Redshift
      DocumentDB, Neptune y Keyspaces
    Redes
      VPC
      ELB
      Route 53
      CloudFront y Global Accelerator
      Transit Gateway y peering
      VPN y Direct Connect
      PrivateLink y VPC endpoints
    Integración
      SQS y SNS
      EventBridge
      Kinesis y Data Firehose
      Step Functions
      API Gateway
      Amazon MQ
    Analítica
      Athena y Glue
      EMR
      Lake Formation
      OpenSearch
      Amazon Quick
      MSK
    Seguridad
      IAM e IAM Identity Center
      Organizations y Control Tower
      KMS y CloudHSM
      Secrets Manager
      Cognito
      WAF, Shield y Firewall Manager
      GuardDuty, Inspector y Macie
    Operación
      CloudWatch
      CloudTrail y Config
      Systems Manager
      CloudFormation
      X-Ray
    Costos
      Cost Explorer y Budgets
      Savings Plans y Spot
      Compute Optimizer
    Migración
      DMS
      Application Migration Service
      DataSync y Snow Family
      Transfer Family
```

## 2. Cómo se conectan

### Aplicación web en tres capas

La arquitectura base del examen. Muchas preguntas parten de esta y cambian una pieza.

```mermaid
flowchart LR
  U([Usuarios]) --> R53[Route 53]
  R53 --> CF[CloudFront]
  WAF[WAF y Shield] -.->|protegen| CF
  CF --> S3web[(S3 contenido estático)]
  CF --> ALB
  subgraph VPC["VPC en 2 o más AZs"]
    subgraph PUB["Subredes públicas"]
      ALB[ALB]
      NAT[NAT Gateway]
    end
    subgraph APP["Subredes privadas de aplicación"]
      ASG[EC2 en Auto Scaling group]
    end
    subgraph DATA["Subredes privadas de datos"]
      EC[(ElastiCache)]
      RDS[(RDS o Aurora Multi-AZ)]
    end
  end
  ALB --> ASG
  ASG --> EC
  ASG --> RDS
  ASG -->|salida a internet| NAT
  NAT --> IGW[Internet Gateway]
  ASG -.->|gateway endpoint| S3data[(S3)]
  SM[Secrets Manager] -.->|credenciales de la base| ASG
  KMS[KMS] -.->|cifra en reposo| RDS
  CW[CloudWatch] -.->|métricas para escalar| ASG
```

### Serverless y orientado a eventos

Desacoplar componentes para que cada uno escale y falle por separado.

```mermaid
flowchart LR
  C([Cliente]) --> APIGW[API Gateway]
  COG[Cognito] -.->|autentica| APIGW
  APIGW --> L1[Lambda]
  L1 --> DDB[(DynamoDB)]
  DDB -->|DynamoDB Streams| L2[Lambda]
  L1 --> SNS[SNS]
  SNS -->|fan-out| Q1[SQS cola A]
  SNS -->|fan-out| Q2[SQS cola B]
  Q1 --> W[Lambda o tareas ECS]
  Q1 -.->|mensajes que fallan| DLQ[SQS dead-letter queue]
  S3in[(S3)] -->|evento de objeto creado| EB[EventBridge]
  EB --> SF[Step Functions]
  SF --> L3[Lambda]
```

### Datos y analítica

Ingesta, data lake en S3 y consulta.

```mermaid
flowchart LR
  SRC([Apps, sensores y logs]) --> KDS[Kinesis Data Streams]
  SRC --> FH[Data Firehose]
  KDS -->|tiempo real| LK[Lambda]
  KDS --> FH
  ONP[(Base on-premises)] -->|DMS| LAKE
  FH -->|casi tiempo real| LAKE[(S3 data lake)]
  LF[Lake Formation] -.->|permisos| LAKE
  LAKE --> GLUE[Glue: crawlers y ETL]
  GLUE --> CAT[Glue Data Catalog]
  CAT --> ATH[Athena]
  CAT --> RS[Redshift]
  LAKE --> EMR[EMR]
  ATH --> QS[Amazon Quick]
  RS --> QS
```

### Híbrido y multicuenta

Conectar el centro de datos con AWS y gobernar varias cuentas.

```mermaid
flowchart LR
  subgraph DC["Centro de datos"]
    SRV[Servidores]
    NAS[File server]
  end
  subgraph ORG["AWS Organizations: SCPs, Control Tower e IAM Identity Center"]
    subgraph NET["Cuenta de red"]
      TGW[Transit Gateway]
    end
    subgraph PROD["Cuenta de producción"]
      VPCP[VPC]
      STO[(S3, EFS o FSx)]
    end
    subgraph DEV["Cuenta de desarrollo"]
      VPCD[VPC]
    end
    subgraph LOG["Cuenta de logs"]
      AUD[CloudTrail y Config de toda la organización]
    end
  end
  SRV -->|Direct Connect o Site-to-Site VPN| TGW
  TGW --> VPCP
  TGW --> VPCD
  NAS -->|DataSync o Storage Gateway| STO
```

## 3. Servicios por categoría

### Cómputo

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| EC2 | Máquinas virtuales | Necesitás control del sistema operativo o la carga corre todo el tiempo |
| EC2 Auto Scaling | Agrega y quita instancias según métricas o un horario | La carga varía y querés alta disponibilidad entre AZs |
| Lambda | Funciones que corren ante un evento, sin servidores. Máximo 15 minutos por ejecución | Tareas cortas y orientadas a eventos, con tráfico irregular |
| ECS | Orquestador de contenedores de AWS | Contenedores sin la complejidad de Kubernetes |
| EKS | Kubernetes administrado | Ya usan Kubernetes o necesitan portabilidad |
| Fargate | Ejecuta contenedores de ECS o EKS sin administrar servidores | Contenedores con el menor esfuerzo operativo |
| ECR | Registro de imágenes de contenedores | Guardar las imágenes que usan ECS y EKS |
| Elastic Beanstalk | Subís el código y AWS arma balanceador, escalado e instancias | Desplegar una aplicación web rápido sin diseñar la infraestructura |
| Batch | Ejecuta trabajos por lotes a escala, sobre EC2, Spot o Fargate | Procesamiento por lotes largo o masivo |
| Outposts | Hardware de AWS instalado en tu centro de datos | Los datos o la latencia exigen quedarse on-premises |
| Wavelength | AWS dentro de las redes 5G de las operadoras | Latencia mínima para dispositivos móviles |

No confundir:

- Opciones de compra de EC2. On-Demand: sin compromiso. Reserved Instances: compromiso de 1 o 3 años con una configuración. Savings Plans: compromiso de gasto por hora, más flexible. Spot: hasta 90% de descuento, pero AWS puede interrumpir la instancia con 2 minutos de aviso. Dedicated Hosts: servidor físico propio, para licencias por socket o núcleo.
- Escalado horizontal (más instancias) frente a vertical (instancia más grande). El examen casi siempre prefiere el horizontal.

### Almacenamiento

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| S3 | Almacenamiento de objetos, durabilidad de 11 nueves | Archivos, backups, sitios estáticos, data lakes |
| S3 Glacier | Clases de S3 para archivo: Instant Retrieval, Flexible Retrieval y Deep Archive | Datos que casi no se leen y pueden esperar minutos u horas |
| EBS | Disco de bloque para una instancia EC2, en una sola AZ | Disco del sistema operativo o de una base de datos en EC2 |
| Instance store | Disco físico de la instancia, muy rápido. Se pierde al detener o terminar la instancia | Caché o datos temporales |
| EFS | Sistema de archivos NFS para Linux, en varias AZs, compartido entre muchas instancias | Varias instancias Linux leen y escriben los mismos archivos |
| FSx | Sistemas de archivos administrados: Windows File Server (SMB y Active Directory), Lustre (HPC), NetApp ONTAP y OpenZFS | Windows, cómputo de alto rendimiento o migrar un NAS existente |
| Storage Gateway | Conecta almacenamiento on-premises con S3, como archivos, volúmenes o cintas virtuales | Las aplicaciones on-premises siguen usando sus protocolos pero los datos van a AWS |
| AWS Backup | Políticas centralizadas de backup para muchos servicios, entre Regiones y cuentas | Backups automáticos y auditables de todo |

No confundir:

- Clases de S3. Standard: acceso frecuente. Intelligent-Tiering: acceso desconocido o variable. Standard-IA: acceso poco frecuente pero inmediato. One Zone-IA: lo mismo en una sola AZ, para datos que se pueden regenerar. Glacier: archivo, de más barato a más lento.
- EBS, EFS y S3: bloque para una instancia, archivos compartidos y objetos por HTTP.

### Bases de datos

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| RDS | Bases relacionales administradas: MySQL, PostgreSQL, MariaDB, Oracle y SQL Server | Aplicación relacional clásica |
| Aurora | Relacional de AWS compatible con MySQL y PostgreSQL. Guarda 6 copias en 3 AZs | Más rendimiento y disponibilidad que RDS. Aurora Global Database para varias Regiones |
| Aurora Serverless | Aurora que ajusta la capacidad sola | Carga relacional impredecible o intermitente |
| DynamoDB | NoSQL clave-valor, serverless, con latencia de milisegundos | Escala masiva y acceso por clave. Global Tables para varias Regiones activas |
| DAX | Caché en memoria para DynamoDB, con latencia de microsegundos | Lecturas repetidas sobre DynamoDB |
| ElastiCache | Caché en memoria con Redis OSS, Valkey o Memcached | Bajar la carga de lectura de una base o guardar sesiones |
| Redshift | Data warehouse columnar | Consultas analíticas sobre grandes volúmenes (OLAP) |
| DocumentDB | Base de documentos compatible con MongoDB | Migrar una aplicación MongoDB |
| Neptune | Base de grafos | Relaciones complejas: redes sociales, recomendaciones, fraude |
| Keyspaces | Compatible con Apache Cassandra | Migrar una aplicación Cassandra |
| RDS Proxy | Pool de conexiones delante de RDS o Aurora | Muchas conexiones cortas, por ejemplo desde Lambda |

No confundir:

- Multi-AZ frente a read replicas. Multi-AZ replica en forma sincrónica a otra AZ para alta disponibilidad, con failover automático. Las read replicas replican en forma asincrónica para escalar lecturas, incluso en otra Región.
- Para OLTP (muchas transacciones chicas) se usa RDS, Aurora o DynamoDB. Para OLAP (consultas analíticas grandes) se usa Redshift.

### Redes

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| VPC | Red privada en AWS: subredes, route tables, Internet Gateway y NAT Gateway | Siempre: casi todo vive dentro de una VPC |
| Security groups | Firewall de la instancia. Stateful, solo reglas de permitir | Controlar el tráfico de cada recurso |
| Network ACLs | Firewall de la subred. Stateless, reglas de permitir y denegar | Bloquear una IP o un rango específico |
| NAT Gateway | Salida a internet para subredes privadas | Instancias privadas que necesitan descargar actualizaciones. Uno por AZ para alta disponibilidad |
| VPC peering | Conexión entre dos VPCs. No es transitiva | Pocas VPCs para conectar |
| Transit Gateway | Hub que conecta muchas VPCs y redes on-premises | Muchas VPCs o cuentas |
| VPC endpoints | Acceso privado a servicios de AWS sin pasar por internet. Gateway endpoint (gratis): solo S3 y DynamoDB. Interface endpoint (PrivateLink): el resto | Subredes privadas que usan servicios de AWS sin NAT |
| PrivateLink | Expone un servicio a otras VPCs en forma privada | Ofrecer un servicio a otras cuentas sin peering |
| Site-to-Site VPN | Túnel IPsec cifrado sobre internet | Conexión híbrida rápida de armar y barata |
| Client VPN | VPN para usuarios individuales | Gente que trabaja remoto y necesita entrar a la VPC |
| Direct Connect | Línea dedicada privada entre tu centro de datos y AWS. Tarda semanas en instalarse y no cifra por defecto | Ancho de banda alto y latencia estable |
| ELB | Balanceadores. ALB: capa 7, HTTP, ruteo por path o host. NLB: capa 4, TCP y UDP, IP fija, muy alto rendimiento. GWLB: appliances de terceros, como firewalls | Repartir tráfico entre instancias, contenedores o IPs |
| Route 53 | DNS con políticas de ruteo: simple, weighted, latency, failover, geolocation, geoproximity, multivalue e IP-based | Ruteo global y failover por DNS |
| CloudFront | CDN: caché en ubicaciones de borde | Contenido estático o dinámico por HTTP cerca de los usuarios |
| Global Accelerator | IPs anycast fijas que entran a la red de AWS en el borde más cercano | Tráfico que no es HTTP, o failover regional rápido sin depender de DNS |

No confundir:

- CloudFront cachea contenido HTTP. Global Accelerator no cachea: acelera cualquier tráfico TCP o UDP.
- VPN frente a Direct Connect. La VPN se arma en minutos, va cifrada y usa internet. Direct Connect tarda semanas y es privado y estable. Para tener las dos ventajas se usa una VPN sobre Direct Connect.

### Integración y mensajería

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| SQS | Cola de mensajes. Standard: entrega al menos una vez, sin orden garantizado. FIFO: orden estricto y procesamiento exactamente una vez | Desacoplar productor y consumidor, absorber picos |
| SNS | Publicación y suscripción: un mensaje llega a muchos suscriptores | Notificar a varios sistemas a la vez (fan-out a varias colas SQS) |
| EventBridge | Bus de eventos con reglas, integraciones SaaS y tareas programadas | Arquitecturas orientadas a eventos, reaccionar a eventos de AWS |
| Kinesis Data Streams | Streaming en tiempo real con retención y relectura | Muchos eventos por segundo que varios consumidores procesan en tiempo real |
| Data Firehose | Entrega datos en streaming a S3, Redshift u OpenSearch, sin código | Cargar streams en un destino, en casi tiempo real |
| Amazon MQ | ActiveMQ o RabbitMQ administrados | Migrar aplicaciones que usan protocolos estándar como AMQP, MQTT o JMS |
| Step Functions | Orquestación de flujos con pasos, reintentos y ramas | Procesos de varios pasos con lógica de errores |
| API Gateway | APIs REST, HTTP y WebSocket administradas, con throttling y autenticación | Exponer Lambda u otros backends como API |
| AppFlow | Transfiere datos entre aplicaciones SaaS, como Salesforce, y AWS | Integrar SaaS sin escribir código |

No confundir:

- SQS frente a SNS. En SQS el consumidor busca los mensajes (pull) y cada mensaje lo procesa uno solo. SNS empuja cada mensaje a todos los suscriptores (push).
- Kinesis Data Streams frente a Data Firehose. Data Streams es tiempo real, con consumidores propios. Firehose es casi tiempo real, totalmente administrado, y solo entrega a un destino.

### Analítica

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| Athena | SQL serverless sobre archivos en S3. Se paga por datos escaneados | Consultas puntuales sobre un data lake |
| Glue | ETL serverless, crawlers y Data Catalog | Transformar datos, por ejemplo de .csv a .parquet, y catalogarlos |
| EMR | Clusters administrados de Spark y Hadoop | Big data con frameworks de código abierto |
| Lake Formation | Arma un data lake y administra permisos finos sobre él | Gobernar quién ve qué tabla o columna |
| OpenSearch Service | Búsqueda y análisis de logs | Búsqueda de texto completo, dashboards de logs |
| Amazon Quick | Visualización y dashboards. Antes se llamaba QuickSight | Reportes de negocio |
| MSK | Apache Kafka administrado | Migrar o usar Kafka |

### Seguridad, identidad y cumplimiento

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| IAM | Usuarios, grupos, roles y políticas de una cuenta | Siempre. A los servicios se les dan roles, no credenciales |
| IAM Identity Center | Login único para la gente de la empresa en varias cuentas | Acceso centralizado de empleados a muchas cuentas |
| Organizations y SCPs | Agrupa cuentas. Las SCPs ponen límites que ni el administrador de una cuenta puede pasar | Gobierno multicuenta y facturación consolidada |
| Control Tower | Arma un entorno multicuenta con reglas de seguridad ya configuradas | Empezar con varias cuentas siguiendo buenas prácticas |
| Cognito | Login para los usuarios de tu aplicación. User pools: registro e inicio de sesión. Identity pools: credenciales temporales de AWS | Apps web o mobile con usuarios propios |
| KMS | Claves de cifrado administradas, integradas con casi todos los servicios | Cifrado en reposo |
| CloudHSM | HSM dedicado a un solo cliente. AWS no tiene acceso a las claves | Requisitos de cumplimiento que exigen control total del hardware de claves |
| Secrets Manager | Guarda secretos y los rota en forma automática | Credenciales de bases de datos con rotación |
| Parameter Store | Parte de Systems Manager: guarda configuración y secretos. El nivel estándar es gratis y no rota solo | Configuración y secretos simples |
| ACM | Certificados TLS gratuitos que se renuevan solos | HTTPS en ALB, CloudFront o API Gateway |
| WAF | Firewall de aplicación: inyección SQL, XSS, límite de pedidos, bloqueo por país | Proteger CloudFront, ALB o API Gateway de ataques web |
| Shield | Protección DDoS. Standard: gratis y automática. Advanced: pago, con equipo de respuesta y protección de costos | Ataques DDoS |
| Firewall Manager | Administra reglas de WAF, Shield, security groups y Network Firewall en toda la organización | Políticas de firewall centralizadas en muchas cuentas |
| Network Firewall | Firewall stateful a nivel de VPC, con detección de intrusiones y filtro de dominios | Inspeccionar tráfico de red de la VPC |
| GuardDuty | Detección de amenazas analizando CloudTrail, VPC Flow Logs y DNS | Detectar actividad maliciosa sin instalar agentes |
| Inspector | Escaneo de vulnerabilidades en EC2, imágenes de ECR y Lambda | Encontrar software con vulnerabilidades conocidas |
| Macie | Encuentra datos sensibles, como información personal, en S3 | Clasificar datos y cumplir normas de privacidad |
| Detective | Investiga la causa de un hallazgo de seguridad | Analizar un incidente después de detectarlo |
| Security Hub | Junta los hallazgos de todos los servicios de seguridad y revisa cumplimiento | Vista central de la seguridad |
| Artifact | Descarga de reportes de cumplimiento de AWS, como SOC o PCI | Un auditor pide los certificados de AWS |
| RAM | Comparte recursos entre cuentas, como subredes o Transit Gateways | Compartir red en una organización |
| Directory Service | Active Directory administrado, o conector a un AD propio | Aplicaciones que dependen de Active Directory |

No confundir:

- KMS frente a CloudHSM: claves administradas por AWS frente a hardware dedicado que controlás vos.
- Secrets Manager frente a Parameter Store: el primero rota secretos solo y cuesta por secreto. El segundo es más simple y tiene un nivel gratis.
- GuardDuty detecta amenazas, Inspector busca vulnerabilidades, Macie encuentra datos sensibles y Detective investiga.

### Operación y monitoreo

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| CloudWatch | Métricas, logs, alarmas y dashboards | Monitorear rendimiento y disparar acciones |
| CloudTrail | Registro de cada llamada a la API: quién hizo qué y cuándo | Auditoría |
| Config | Historial de configuración de los recursos y reglas de cumplimiento | Saber cómo estaba configurado un recurso y detectar desvíos |
| X-Ray | Trazas de un pedido a través de varios servicios | Encontrar dónde se demora una aplicación distribuida |
| Systems Manager | Administra flotas de instancias: Session Manager, Patch Manager, Run Command y Parameter Store | Entrar a instancias sin SSH ni bastion, aplicar parches |
| CloudFormation | Infraestructura como código. StackSets para varias cuentas y Regiones | Entornos repetibles e infraestructura inmutable |

No confundir:

- CloudWatch mide cómo funciona un recurso. CloudTrail registra quién hizo cada cambio. Config registra cómo quedó configurado el recurso.

### Costos

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| Cost Explorer | Gráficos y pronóstico de gastos | Analizar en qué se gasta |
| Budgets | Alertas cuando el gasto o el uso pasan un umbral | Evitar sorpresas en la factura |
| Cost and Usage Report | El detalle más completo de la facturación | Análisis detallado, por ejemplo con Athena |
| Savings Plans | Descuento a cambio de un compromiso de gasto por hora de 1 o 3 años | Uso constante de EC2, Fargate o Lambda |
| Compute Optimizer | Recomienda el tamaño correcto de instancias y otros recursos | Recursos sobredimensionados |

Para repartir costos por equipo o proyecto se usan las cost allocation tags. Para juntar la factura de varias cuentas se usa la facturación consolidada de Organizations.

### Migración y recuperación ante desastres

| Servicio | Qué es | Elegilo cuando |
| --- | --- | --- |
| Application Discovery Service | Inventario de servidores on-premises y sus dependencias | Planificar una migración |
| Application Migration Service | Replica servidores completos a AWS (lift-and-shift) | Mover servidores sin modificarlos |
| DMS | Migra bases de datos con la base de origen funcionando. Para cambiar de motor, el esquema se convierte antes con DMS Schema Conversion | Migrar o replicar bases de datos |
| DataSync | Transfiere y sincroniza archivos por la red hacia S3, EFS o FSx | Mover muchos archivos por red, en forma programada |
| Snow Family | Dispositivos físicos para mover datos sin usar la red | Muchos datos y poca conexión |
| Transfer Family | SFTP, FTPS y FTP administrados sobre S3 o EFS | Socios que intercambian archivos por SFTP |

Estrategias de recuperación ante desastres, de más barata a más cara:

| Estrategia | Qué hay en la Región de respaldo | RPO y RTO |
| --- | --- | --- |
| Backup and restore | Solo backups | Horas |
| Pilot light | Datos replicados y el núcleo mínimo listo para encender | Decenas de minutos |
| Warm standby | Una copia completa, más chica, funcionando | Minutos |
| Multi-site active-active | Una copia completa que también recibe tráfico | Casi cero |

El RPO es cuántos datos se pueden perder. El RTO es cuánto tiempo puede estar caído el sistema.

### Machine learning

Solo hay que saber qué hace cada uno:

- Rekognition: analiza imágenes y video.
- Textract: extrae texto y formularios de documentos.
- Comprehend: analiza texto, por ejemplo sentimiento y entidades.
- Transcribe: voz a texto.
- Polly: texto a voz.
- Translate: traducción.
- Lex: chatbots de voz y texto.
- SageMaker AI: construir, entrenar y desplegar modelos propios.
