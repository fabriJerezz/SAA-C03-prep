# Ecosistema de AWS: dónde está cada cosa

Guía para ubicarse entre los sitios, cuentas y herramientas de AWS que vamos a usar para preparar la certificación. Revisada el 10 de diciembre de 2026. AWS cambia precios y contenidos seguido: ante la duda, manda lo que diga el sitio oficial.

## Las tres cuentas que hay que tener claras

Son tres cosas distintas, con usuarios y contraseñas separados, aunque usen el mismo email.

| Cuenta | Para qué sirve | Dónde se entra |
| --- | --- | --- |
| Cuenta de AWS | Crear y pagar recursos: instancias, buckets, bases de datos. Es donde hacemos los labs | [console.aws.amazon.com](https://console.aws.amazon.com) |
| AWS Builder ID | Perfil personal, independiente de cualquier cuenta de AWS. Es el login de Skill Builder y de Builder Center. Es gratis y no pide tarjeta | Se crea la primera vez que entrás a [skillbuilder.aws](https://skillbuilder.aws) |
| AWS Certification Account | Reservar el examen, ver resultados y usar el descuento del 50% para el próximo examen una vez certificado | Botón "Schedule an exam" en la [página de la certificación](https://aws.amazon.com/certification/certified-solutions-architect-associate/) |

Dentro de la cuenta de AWS hay dos tipos de identidad:

- Usuario root: el email con el que se creó la cuenta. Tiene acceso total, incluida la facturación. Se usa solo para tareas de cuenta, con MFA activado.
- Usuarios IAM o de IAM Identity Center: los que se usan para trabajar todos los días, con permisos limitados. Saber cuál usar en cada caso es tema de examen (dominio 1).

Si la cuenta se creó con la experiencia nueva de AWS (registro con Google o GitHub), el Builder ID también puede funcionar como credencial de la cuenta.

## Sitios de AWS y para qué sirve cada uno

| Sitio | Qué es |
| --- | --- |
| [AWS Skill Builder](https://skillbuilder.aws) | Plataforma oficial de capacitación: cursos, labs, juegos y preparación de exámenes. Detalle más abajo |
| [Página de la certificación SAA](https://aws.amazon.com/certification/certified-solutions-architect-associate/) | Datos del examen, plan de preparación oficial en 4 pasos y botón para reservar |
| [Documentación](https://docs.aws.amazon.com) | Referencia de cada servicio: guías de usuario, límites y FAQs. Las FAQs de cada servicio sirven para repasar |
| [AWS Builder Center](https://builder.aws.com) | Comunidad: artículos de otros builders (incluidas experiencias con el SAA-C03), perfil público y grupos |
| [AWS re:Post](https://repost.aws) | Preguntas y respuestas con la comunidad y con gente de AWS |
| [AWS Architecture Center](https://aws.amazon.com/architecture/) | Arquitecturas de referencia con diagramas |
| [AWS Pricing Calculator](https://calculator.aws) | Estimar cuánto cuesta una arquitectura antes de armarla |
| [AWS en Twitch](https://www.twitch.tv/aws) | Shows en vivo y grabados, incluidos repasos de exámenes |

## AWS Skill Builder

Es el centro de capacitación oficial de AWS. Se entra con el Builder ID.

### Qué es gratis y qué es pago

| Plan | Precio | Qué incluye |
| --- | --- | --- |
| Gratis | USD 0 | Cientos de cursos digitales a ritmo propio, learning plans, Official Practice Question Set, microcredentials y webinars de preparación |
| Individual mensual | USD 29 por mes | Todo lo gratis, más labs, juegos, AWS Jam, preparación completa de exámenes, Official Practice Exam, personalized learning tracks y un sandbox de AWS sin costo |
| Individual anual | USD 449 por año | Todo lo del mensual, más Digital Classroom |
| Team | USD 449 por asiento por año, mínimo 5 asientos | Para empresas. Somos 4, así que no nos sirve |

- La suscripción se cobra a una cuenta de AWS y se renueva sola.
- Hay 3 días desde la compra para cancelar con reembolso total. Después se cancela la renovación y el acceso sigue hasta el fin del período pago.
- No se pueden comprar cursos sueltos: el contenido pago viene solo con la suscripción.

### Formatos de aprendizaje

| Formato | Qué es | Acceso |
| --- | --- | --- |
| Cursos digitales | Videos y lecturas a ritmo propio | Gratis |
| Learning plans | Colecciones de cursos sobre un rol o un dominio, ordenadas de menor a mayor dificultad | Gratis. Con suscripción suman labs |
| Personalized learning tracks | Un asistente con IA arma un recorrido según tu objetivo, lo que ya sabés y el tiempo que tenés. Las lecciones se agrupan en milestones y cada milestone termina con una evaluación que pide 90% o más, con reintentos ilimitados. Para una certificación, el recorrido se arma por dominios e incluye práctica oficial. Una vez guardado no se puede editar. Se arma en [skillbuilder.aws/personalization](https://skillbuilder.aws/personalization) | Suscripción |
| AWS Builder Labs | Más de 200 labs guiados paso a paso en la consola real, dentro de una cuenta temporal que pone AWS. No generan costo en tu cuenta | Suscripción |
| AWS Cloud Quest | Juego de rol en un mundo virtual: resolvés pedidos de clientes y construís la solución en AWS. Tiene recorridos por rol y da insignias | Suscripción. Algunas versiones son gratis |
| AWS SimuLearn | Conversás con un cliente virtual con IA para entender su problema y después construís la solución en un entorno de AWS. Entrena lo mismo que el examen: pasar de requisitos a arquitectura | Suscripción |
| AWS Jam | Desafíos sin instrucciones paso a paso: hay que resolver problemas reales en la consola y se suman puntos | Suscripción |
| AWS Escape Room | Juego con más de 100 preguntas tipo examen, labs y desafíos organizados por dominio. Tiene versión para Solutions Architect Associate | Parte de la preparación del examen. Verificar si pide suscripción |
| Microcredentials | Validan que sabés hacer una tarea concreta con un desafío práctico cronometrado en un entorno real de AWS. Temas actuales: serverless (AWS Serverless Demonstrated), IA agéntica, networking de aplicaciones y respuesta a incidentes. Complementan la certificación, no la reemplazan | Gratis |
| Digital Classroom | Cursos de aula con instructor, grabados para hacer a ritmo propio | Solo suscripción anual |
| AWS Card Clash y Trivia | Juegos livianos para repasar | Card Clash es una app gratis |

### Preparación del examen SAA-C03

La página de [exam prep del SAA-C03](https://skillbuilder.aws/category/exam-prep/solutions-architect-associate-SAA-C03) sigue el plan oficial de 4 pasos:

| Paso | Qué propone AWS | En nuestro roadmap |
| --- | --- | --- |
| 1. Conocer el examen | Leer la guía, revisar los nombres cortos de los servicios y hacer el Official Practice Question Set (gratis) | Semana 1, diagnóstico |
| 2. Refrescar conocimientos | Cursos digitales donde haya huecos, y práctica con Builder Labs, Cloud Quest y Jam | Fases 1 a 3 |
| 3. Repasar y practicar | Alcance de cada dominio, preguntas tipo examen, flashcards, instructores que resuelven preguntas y explican estrategias, y práctica con Builder Labs, SimuLearn y Escape Room | Fases 3 y 4 |
| 4. Medir si estás listo | Official Practice Exam, con el mismo estilo, dificultad y puntaje que el examen real (suscripción) | Simulacro 3 |

Official Practice Question Set y Official Practice Exam no son lo mismo. El Question Set es un conjunto corto de preguntas para conocer el estilo del examen. El Practice Exam reproduce el examen completo.

### Recomendación para el grupo

- Desde ya, sin pagar: crear el Builder ID, hacer el Official Practice Question Set y usar los cursos gratis donde el curso de video no alcance.
- Un solo mes de suscripción individual (USD 29) desde el 1 de marzo: cubre el Official Practice Exam del simulacro 3, y Builder Labs y SimuLearn para reforzar los dominios flojos. Cancelar la renovación apenas se paga.

## La consola y las otras formas de manejar AWS

La AWS Management Console es la interfaz web. Es la forma más cómoda de aprender, pero no la única. Todo en AWS funciona a través de una API: la consola, la CLI, los SDKs y las herramientas de infraestructura como código llaman a la misma API. Por eso un recurso creado con la CLI aparece en la consola y al revés.

| Herramienta | Qué es | Cuándo usarla | En el examen |
| --- | --- | --- | --- |
| Management Console | Interfaz web | Explorar, aprender y ver el estado de los recursos | Sí |
| AWS CLI | Comandos en la terminal, por ejemplo `aws s3 ls` | Automatizar tareas y scripts | Sí |
| AWS CloudShell | Terminal en el navegador, dentro de la consola, con la CLI ya autenticada | Correr comandos sin instalar nada | No |
| SDKs | Librerías para programar contra AWS, por ejemplo boto3 en Python | Aplicaciones | No |
| CloudFormation | Infraestructura como código de AWS, en YAML o JSON | Crear y destruir entornos repetibles | Sí |
| Terraform | Infraestructura como código de HashiCorp, no de AWS | Lo mismo que CloudFormation, para varias nubes | No |
| AWS CDK | Infraestructura como código con lenguajes de programación | Equipos de desarrollo | No |

Reglas prácticas:

- La consola muestra los recursos de una sola Región, la que está elegida arriba a la derecha. Si "desapareció" una instancia, casi siempre es porque estás mirando otra Región. Algunos servicios son globales y no tienen Región: IAM, Route 53 y CloudFront.
- CloudTrail registra cada llamada a la API, sin importar si vino de la consola, la CLI o un SDK.
- Lo que se crea a mano en la consola no queda escrito en ningún lado. Para repetir un lab o borrarlo completo, conviene hacerlo con CloudFormation o Terraform.
- Algunas tareas solo las puede hacer el usuario root, como cerrar la cuenta o cambiar ciertos datos de facturación. Es tema de examen.

## La cuenta de AWS para los labs

Las cuentas nuevas eligen entre dos planes:

- Plan gratuito: USD 100 de crédito al registrarse y hasta USD 100 más por completar actividades, como crear una alarma en Budgets o lanzar una instancia EC2. Dura hasta 6 meses o hasta que se acabe el crédito. Solo da acceso a algunos servicios y no cobra nada salvo que pases al plan pago. Algunos labs pueden necesitar servicios que el plan gratuito no habilita.
- Plan pago: acceso a todos los servicios. Se cobra lo que exceda el crédito.

Del plan pago no se puede volver al gratuito. Si el plan gratuito vence, hay 90 días para pasar al pago antes de que AWS borre la cuenta y su contenido. La fecha de vencimiento del crédito figura en la sección de facturación de la consola.

Antes del primer lab: MFA en el usuario root y una alarma de presupuesto baja (por ejemplo USD 5), como pide el roadmap.

## El examen y la certificación

- Se reserva desde la página de la certificación, con "Schedule an exam". Se rinde en un centro Pearson VUE o online con supervisión.
- Cuesta USD 150, dura 130 minutos y tiene 65 preguntas.
- Se puede rendir en español (Latinoamérica). La acomodación ESL +30 solo tiene sentido si lo rinden en inglés.
- La certificación dura 3 años. Se renueva rindiendo la versión vigente del examen o aprobando la Solutions Architect Professional.
- Una vez certificado, el próximo examen de AWS tiene 50% de descuento, que se usa desde la Certification Account.

## Fuentes

- [Página de la certificación SAA](https://aws.amazon.com/certification/certified-solutions-architect-associate/): formato, idiomas, plan de 4 pasos, validez y descuento.
- [AWS Training FAQ](https://aws.amazon.com/training/faqs/): planes de Skill Builder, precios, cancelación y Builder ID.
- [AWS Skill Builder](https://aws.amazon.com/training/digital/) y [aprendizaje inmersivo](https://aws.amazon.com/training/digital/immersive-learning/): formatos, microcredentials y Escape Room.
- [Personalized learning tracks](https://docs.aws.amazon.com/awstraining/latest/user-guide/personalized-learning-tracks-get-started.html): cómo funcionan y quién puede usarlos.
- [Builder ID y otras credenciales](https://docs.aws.amazon.com/signin/latest/userguide/differences-builder-id.html): diferencia entre Builder ID y usuario root.
- [Planes del Free Tier](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html): plan gratuito, plan pago y créditos.
