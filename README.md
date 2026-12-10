# Roadmap AWS Solutions Architect Associate (SAA-C03)

Dec 10, 2026 · @Fabricio Jerez

## Resumen

Son 15 semanas, del 14 de diciembre a fines de marzo, con 2 sesiones grupales de 2 a 3 horas por semana. Se reparten en 10 semanas de contenido, 1 semana comodín para la defensa del proyecto final, 3 semanas de simulacros y la del examen, unas 24 sesiones en total. La meta es rendir entre el 18 y el 23 de marzo de 2027.

| Dato | Valor |
| --- | --- |
| Versión vigente | SAA-C03 (guía oficial v1.1, octubre 2026). AWS no publicó ninguna SAA-C04, aunque hay cursos que usan ese nombre |
| Preguntas | 65 (50 puntúan y 15 no), de opción única o respuesta múltiple |
| Duración | 130 minutos |
| Aprobación | 720 sobre 1000, compensatorio (no hace falta aprobar cada dominio) |
| Costo | USD 150 |
| Dominios | Seguridad 30% · Resiliencia 26% · Alto rendimiento 24% · Costos 20% |

Fechas a tener en cuenta

- Semanas del 21 y del 28 de diciembre: una sola sesión por las fiestas.
- Carnaval: lunes 8 y martes 9 de febrero.
- Semana comodín: por defecto del 15 al 21 de febrero; se mueve a la semana real de las mesas del proyecto final.
- Reservar el examen a fines de enero (ver Criterio para rendir).
- Evitar la semana del 24 de marzo: feriado del 24 y Semana Santa el 25 y 26.

## Estructura del repo

Los apuntes se ordenan por tema y no por semana, porque los temas se vuelven a repasar en la fase de simulacros. Las carpetas `temas/` y `labs/` se crean al arrancar el primer tema.

```
SAA-C03-prep/
├── README.md                  # este roadmap
├── guia-examen.md             # resumen de la guía oficial y cruce con el roadmap
├── ecosistema-aws.md          # cuentas, sitios, Skill Builder y formas de manejar AWS
├── cheatsheet-servicios.md    # mapa y diagramas de los servicios del examen
├── comparaciones.md           # cuándo usar cada servicio frente a sus alternativas
├── temas/                     # un .md por tema, en el orden del roadmap (01-infra-global-iam.md, 02-ec2.md...)
│   └── img/                   # imágenes de los temas, con el número del tema como prefijo
├── labs/                      # una carpeta por lab, independiente de las demás
│   └── 07-vpc-desde-cero/
│       ├── README.md          # objetivo, pasos, costo estimado y cómo destruir los recursos
│       └── main.tf
└── simulacros/                # puntajes por dominio y revisión de cada simulacro
```

Cada archivo de `temas/` sigue la misma plantilla:

- Qué es y qué problema resuelve.
- Cuándo elegirlo frente a las alternativas.
- Números que hay que saber: límites, tamaños y tiempos.
- Trampas de examen: la restricción que decide la respuesta (costo, esfuerzo operativo, latencia).
- Link al lab, si lo hay.
- Recursos: los links del tema.

Convenciones

- Links: en la sección Recursos de cada tema. Los recursos generales están en este README.
- Imágenes: Mermaid dentro del .md para diagramas simples; draw.io guardado como `.drawio.svg` para arquitecturas. Evitar capturas de la consola, porque la interfaz cambia seguido.
- Código: los labs usan Terraform o CloudFormation. El examen evalúa CloudFormation y no Terraform, así que conviene hacer al menos un lab con CloudFormation. Las políticas JSON (IAM, buckets, SCPs) van como bloques de código dentro del tema.
- Preguntas de simulacros: anotar el tema y la regla aprendida, nunca el texto de la pregunta. Los bancos pagos no permiten copiarlo.

Cómo trabajamos

- Commits directos a `main`, sin pull requests. Hacer `git pull` antes de empezar a editar.
- Cada tema lo escribe el presentador de esa sesión. Los demás suman sus notas al final del archivo, en una sección con su nombre.
- Antes de subir un lab, probar que `terraform destroy` deja la cuenta limpia.

## Cómo funcionan las sesiones

Las sesiones son de clase invertida. Cada uno mira o lee el tema antes de juntarse (unas 2 o 3 horas individuales por semana con el curso de video), y la sesión se usa para discutir, hacer el lab y practicar preguntas. Ver videos juntos es la forma más cara de usar el tiempo grupal.

| Bloque | Duración | Qué se hace |
| --- | --- | --- |
| Calentamiento | 15 min | 10 preguntas rápidas del tema anterior, sin apuntes |
| Explicación | 45 a 60 min | El responsable del tema lo presenta con un diagrama de arquitectura. El resto pregunta por qué se usa ese servicio y no otro |
| Lab | 40 a 50 min | Se arma en la consola lo del día, cada uno en su cuenta, y se destruye al terminar |
| Preguntas de práctica | 25 a 30 min | 10 a 15 preguntas tipo examen del tema. Se discute por qué cada opción incorrecta es incorrecta |
| Cierre | 5 min | Se anota qué quedó flojo y quién presenta en la próxima |

Roles que rotan en cada sesión

- Presentador: prepara la explicación y el diagrama del tema.
- Encargado de preguntas: trae las preguntas de práctica y el calentamiento de la sesión siguiente.
- Abogado del diablo: busca el caso en que la respuesta obvia es la incorrecta (costo, esfuerzo operativo, latencia).

Reglas de la cuenta AWS

- Cada uno usa su propia cuenta, con MFA en el usuario root y una alarma de presupuesto baja (por ejemplo USD 5) configurada en la semana 1.
- Al cerrar cada lab se borran NAT Gateways, instancias, bases RDS, IPs elásticas y balanceadores, que son lo que más cobra si queda prendido.

Registro de errores compartido

- Una planilla común con cada pregunta fallada: tema, servicio, por qué fallaste y la regla que te llevás. En la fase de simulacros es el material de repaso más valioso.

## Roadmap semana a semana

El orden va de lo básico (cómputo, red, almacenamiento) a lo que combina servicios (desacoplamiento, serverless, seguridad, recuperación ante desastres). VPC está a mitad de enero y no al final porque casi todas las preguntas de arquitectura la dan por sabida.

Son 4 fases con 3 controles. Cada control es un punto para mirar cómo vienen: si el quiz de mitad sale flojo, la semana comodín sirve para recuperar.

### Fase 1 · Fundamentos (14 dic a 10 ene)

| Semana | Fechas | Sesión A | Sesión B |
| --- | --- | --- | --- |
| 1 | 14 a 20 dic | Arranque. Leer la guía del examen, armar cuentas con MFA y alarma de presupuesto, diagnóstico con el Official Practice Question Set. Infraestructura global, IAM (usuarios, grupos, roles, políticas) y CLI | EC2. Tipos de instancia, opciones de compra (On-Demand, Reserved, Savings Plans, Spot, Dedicated), Security Groups, user data. Lab: EC2 con un servidor web |
| 2 | 21 a 27 dic | Almacenamiento de EC2. EBS (gp3, io2, st1, sc1, snapshots), instance store, EFS, AMIs, ENI, placement groups | Sin sesión (Navidad) |
| 3 | 28 dic a 3 ene | ELB (ALB, NLB, GWLB, sticky sessions, cross-zone, SNI) y Auto Scaling (políticas, cooldown). Lab: ALB con ASG | Sin sesión (Año Nuevo) |
| 4 | 4 a 10 ene | RDS, Aurora y ElastiCache. Multi-AZ frente a read replicas, backups, RDS Proxy | Route 53. Tipos de registro, políticas de ruteo, health checks. Cierre: arquitectura web clásica de tres capas |

### Fase 2 · Núcleo (11 ene a 7 feb)

| Semana | Fechas | Sesión A | Sesión B |
| --- | --- | --- | --- |
| 5 | 11 a 17 ene | VPC base. CIDR, subredes públicas y privadas, Internet Gateway, NAT Gateway, route tables, Security Groups frente a NACLs, flow logs. Lab: VPC desde cero | Conectividad. Peering, VPC endpoints (gateway e interface), PrivateLink, Transit Gateway, Site-to-Site VPN, Direct Connect, costos de transferencia |
| 6 | 18 a 24 ene | S3. Clases de almacenamiento, lifecycle, versionado, replicación, notificaciones de eventos, performance, Object Lock y Glacier | Seguridad de S3 (bucket policies, cifrado SSE-S3, SSE-KMS y SSE-C, URLs prefirmadas, Access Points), CloudFront y Global Accelerator |
| 7 | 25 a 31 ene | Almacenamiento híbrido y migración de datos. Snow Family, Storage Gateway, FSx, DataSync, Transfer Family, AWS Backup | Desacoplamiento. SQS (standard, FIFO, visibility timeout, DLQ), SNS y fan-out, Kinesis Data Streams y Firehose, Amazon MQ, EventBridge. Control de mitad de camino: quiz de 40 preguntas de lo visto |
| 8 | 1 a 7 feb | Contenedores. ECS sobre EC2 y Fargate, EKS, ECR, App Runner | Serverless. Lambda (límites, concurrencia, dentro de una VPC), API Gateway, DynamoDB (modos de capacidad, DAX, streams, global tables), Step Functions, Cognito |

### Fase 3 · Profundización (8 a 28 feb)

| Semana | Fechas | Sesión A | Sesión B |
| --- | --- | --- | --- |
| 9 | 8 a 14 feb (Carnaval 8 y 9) | Elegir la base de datos correcta (Aurora, DynamoDB, Redshift, DocumentDB, Neptune, Keyspaces, Timestream) y analítica (Athena, Glue, EMR, OpenSearch, QuickSight, Lake Formation, MSK) | Monitoreo y gobierno. CloudWatch, CloudTrail, Config, Organizations y SCPs, Control Tower, IAM Identity Center, evaluación de políticas, permission boundaries, STS |
| 10 | 15 a 21 feb | Semana comodín por la defensa. Sin tema nuevo; si hay ganas, una sesión corta con preguntas mezcladas | Sin sesión |
| 11 | 22 a 28 feb | Seguridad y cifrado. KMS, CloudHSM, Secrets Manager frente a Parameter Store, ACM, WAF, Shield, Firewall Manager, GuardDuty, Inspector, Macie, Security Hub | Recuperación ante desastres (backup and restore, pilot light, warm standby, multi-site), DMS y Application Migration Service, servicios de ML de un vistazo, herramientas de costos (Cost Explorer, Budgets, Compute Optimizer, Trusted Advisor) y los 6 pilares de Well-Architected |

### Fase 4 · Simulacros (1 mar al examen)

| Semana | Fechas | Sesión A | Sesión B |
| --- | --- | --- | --- |
| 12 | 1 a 7 mar | Simulacro 1. 65 preguntas en 130 minutos, cronometrado e individual. Después, 30 minutos de revisión | Revisión por dominio. Cada uno trae sus 5 preguntas falladas más difíciles y las explica al grupo |
| 13 | 8 a 14 mar | Simulacro 2 y revisión | Repaso de comparaciones clave: cuándo usar cada base de datos, cada tipo de almacenamiento y cada opción de conectividad |
| 14 | 15 a 21 mar | Simulacro 3 (idealmente el Official Practice Exam) y revisión | Repaso liviano del registro de errores y logística del examen |
| 15 | 22 y 23 mar | Examen (si no lo rindieron el 18 o 19) |  |

## Recursos

Con un curso de video, un banco de simulacros y la guía oficial alcanza. Sumar más fuentes suele dispersar más de lo que ayuda.

| Recurso | Para qué | Costo |
| --- | --- | --- |
| [Guía oficial del examen SAA-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf) | Lista de servicios dentro y fuera del alcance. Repasarla al cerrar cada fase. Resumen y cruce con este plan en [guia-examen.md](guia-examen.md) | Gratis |
| Curso de Stephane Maarek en Udemy (Ultimate AWS Certified Solutions Architect Associate) | Base del estudio individual. El orden del roadmap se parece bastante al suyo | Pago, Udemy suele tenerlo en oferta |
| Curso de Adrian Cantrill (SAA-C03) | Alternativa más profunda y larga, para quien quiera entender a fondo | Pago |
| [Simulacros de Tutorials Dojo](https://portal.tutorialsdojo.com/courses/aws-certified-solutions-architect-associate-practice-exams/) | Simulacros de la fase 4 y quizzes por tema durante las fases 2 y 3 | Pago |
| AWS Skill Builder, Official Practice Question Set | Diagnóstico de la semana 1 | Gratis |
| AWS Skill Builder, Official Practice Exam | Tercer simulacro, el más parecido al examen real | Revisar si lo incluye el plan gratuito |
| Whitepaper AWS Well-Architected Framework | Los 6 pilares, base de las preguntas de costos y resiliencia | Gratis |

Conviene que cada uno tenga su propio curso y sus simulacros, porque el progreso y las estadísticas por dominio son personales.

## Criterio para rendir y logística

Están listos cuando cada uno saca 80% o más en dos simulacros completos seguidos y ningún dominio queda debajo de 70% en el último.

- Reservar a fines de enero para el 18, 19 o 23 de marzo. Tener la fecha puesta es lo que sostiene el ritmo en febrero. AWS permite reprogramar con anticipación; revisen las condiciones al reservar.
- Si en el simulacro 2 alguien queda cerca de 70% o menos, mover su fecha dos o tres semanas. Es más barato que pagar el examen dos veces.
- Si lo rinden en inglés, pedir la acomodación ESL +30 (30 minutos extra) antes de reservar.
- Modalidad: en un centro Pearson VUE o online supervisado desde casa, con habitación despejada, webcam y buena conexión.
- Durante el examen, buscar en cada enunciado la restricción que decide la respuesta (menor costo, menor esfuerzo operativo, alta disponibilidad, menor latencia). Marcar las dudosas y volver; no dejar nada en blanco, porque no resta.

## Fuentes

- [Guía oficial del examen SAA-C03, AWS](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf): formato, puntaje y dominios.
- [Pluralsight, AWS SAA-C03](https://www.pluralsight.com/resources/blog/cloud/AWS-saa-c03-exam): costo de USD 150.
- [ComputingForGeeks, ¿existe la SAA-C04?](https://computingforgeeks.com/best-aws-saa-books/): sin anuncio de SAA-C04 a noviembre 2026.
- [Server Academy, guía del examen](https://www.serveracademy.com/blog/aws-solutions-architect-associate): 65 preguntas y SAA-C03 como única versión.
