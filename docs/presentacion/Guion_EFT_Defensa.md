# Guion del video · Defensa EFT · SecureVault AI

DSY1107 Desarrollo Cloud Native I · Sección 003V · Presenta: Hernan Richasse · Duración: 5 minutos

PPT: `SecureVault_EFT_Defensa.pptx` (9 láminas). Este mismo guion está en las notas del orador de cada lámina.
Las líneas **[PANTALLA: …]** indican qué mostrar en la grabación en ese momento.

## Antes de grabar

- [ ] **Supabase**: tener abierto el proyecto en *Authentication → Users* (y *Providers → Google*, por si lo preguntan).
- [ ] **SecureVault en producción** (https://securevault-ai.azurewebsites.net) con la sesión cerrada, para mostrar el login con Google.
- [ ] **Azure Portal**: App Service `securevault-ai` en *Información general*.
- [ ] **GitHub**: pestaña *Actions* con el último workflow en verde.
- [ ] **Service Bus**: el namespace en Azure Portal. Si no está creado en Azure, levantar el emulador con `npm run mq:up` y mostrarlo en Docker.
- [ ] **Terminal** con los dos curl listos (abajo).
- [ ] **Kafka**: Docker abierto, `npm run kafka:up`, `npm run kafka:producer`, `npm run kafka:consumer` y `npm run dev` para el panel en http://localhost:3000/admin/streaming.
- [ ] **Kafka UI** en http://localhost:8080 (si el 8080 lo ocupa otro proyecto, detenerlo antes de `npm run kafka:up`).

Comandos para la lámina 4:

```bash
curl -i https://securevault-ai.azurewebsites.net/api/documents
```

```bash
curl -i -H "Cookie: sb-x-auth-token=token-falso" https://securevault-ai.azurewebsites.net/api/auth/me
```

Los dos responden **401**. Ya los probé en producción.

## Ojo con la rúbrica

La pauta pide algunas piezas que SecureVault resuelve de otra forma. El guion las presenta tal como están:

- **API Manager (35 %)**: no hay un Azure API Management. El guion muestra que la capa API de la app valida el JWT en cada endpoint (401 sin token o con token falso) y deja API Management como siguiente paso.
- **RabbitMQ (24 %)**: usamos Azure Service Bus. El guion explica la equivalencia: el topic con filtros hace de exchange topic, la cola punto a punto hace de exchange direct, y hay tres colas con su DLQ. No hay un clúster de dos nodos que mostrar.
- **Kafka (9 %)**: es un broker local con 1 tópico de 3 particiones y factor de réplica 1. Para 2 tópicos con 3 réplicas hacen falta 3 brokers, y queda como siguiente paso.

## Guion por lámina

### 1 · Portada

PORTADA (0:00 – 0:15)
**[PANTALLA: esta lámina]**

Hola, soy Hernan Richasse, de la sección 003V de Desarrollo Cloud Native I. En este video defiendo SecureVault AI, la plataforma que desarrollamos con Francisco Levipil para que las empresas guarden y controlen sus documentos confidenciales en la nube.

### 2 · SecureVault en la nube

ARQUITECTURA (0:15 – 0:50)
**[PANTALLA: esta lámina]**

Esta es la arquitectura. El frontend y el backend son una aplicación Next.js desplegada en Azure App Service. La identidad la resuelve Supabase Auth, nuestro IDaaS, junto con la base PostgreSQL y el almacenamiento de archivos. Las tareas en segundo plano van por Azure Service Bus, y los eventos de negocio se transmiten por Apache Kafka, que levantamos con docker-compose. Todo se despliega automáticamente con GitHub Actions. Ahora muestro cada pieza funcionando.

### 3 · IDaaS: tenant en Supabase y login con OpenID Connect

IDENTIDAD (0:50 – 1:45)
**[PANTALLA: Supabase → Authentication → Users]**

Primero, la identidad. Este es nuestro tenant en Supabase: aquí están los usuarios registrados, con correo o con Google.

**[PANTALLA: login de SecureVault → «Continuar con Google»]**
Para iniciar sesión usamos OpenID Connect. Google entrega un ID token firmado, con un nonce para evitar ataques de repetición, y el backend lo valida en Supabase, que emite la sesión: un JWT de acceso y un token de refresco, que viajan en la cookie de sesión por 6 horas.

**[PANTALLA: DevTools → Application → Cookies, o el token pegado en jwt.io]**
Aquí se ve el JWT: trae el id del usuario, su correo, la expiración y el nivel de autenticación. Si el usuario activó el segundo factor, la app exige ese nivel antes de dar acceso.

### 4 · La API valida el JWT en cada endpoint

API Y JWT (1:45 – 2:35)
**[PANTALLA: terminal con los curl a producción]**

Segundo, la API. SecureVault expone 40 endpoints REST bajo /api, y esa capa cumple el rol de gateway: cada endpoint valida el JWT en el servidor contra Supabase antes de tocar la base de datos. Si llamo a /api/documents sin token, responde 401. Si le mando un token falso, también 401.

**[PANTALLA: navegador con sesión → DevTools → Network → /api/documents]**
Y desde el frontend, con un JWT válido, responde 200 con los documentos de mi empresa. Además, la API autoriza por rol —administrador del sistema, administrador de empresa, usuario y notario— y responde 403 cuando el rol no corresponde.

### 5 · Frontend y backend desplegados en Azure

DESPLIEGUE (2:35 – 3:05)
**[PANTALLA: Azure Portal → App Service «securevault-ai» → Información general, estado «En ejecución»]**

Tercero, el despliegue. El frontend y el backend están en Azure App Service, integrados en un mismo despliegue, y la base de datos, la autenticación y los archivos en Supabase.

**[PANTALLA: GitHub → Actions → último workflow en verde]**
Cada merge a main dispara GitHub Actions: instala, corre los tests, compila y recién ahí despliega. Si un test falla, no se publica.

### 6 · Colas con DLQ y enrutamiento topic y direct

MENSAJERÍA (3:05 – 3:50)
**[PANTALLA: Azure Portal → Service Bus → topic sv-events y sus suscripciones**
**(si el namespace no está en Azure: terminal con «npm run mq:up» y el emulador en Docker)]**

Cuarto, la mensajería. Usamos Azure Service Bus, un broker administrado. El topic sv-events funciona como un exchange de tipo topic: cada mensaje lleva un subject y las suscripciones filtran por él. Hay tres colas de trabajo: el indexador de documentos para el asistente de IA, el notificador de avisos y la cola de peticiones del worker, que funciona como un exchange direct, punto a punto. Cada una tiene su propia cola de mensajes muertos: un mensaje que falla se reintenta con espera creciente y, si sigue fallando, pasa a la DLQ y se avisa al administrador.

**[PANTALLA: SecureVault → Mensajería → «Probar worker»]**

### 7 · Kafka con docker-compose y Kafka UI

KAFKA (3:50 – 4:25)
**[PANTALLA: terminal → «npm run kafka:up»]**

Quinto, el streaming con Kafka. Con docker-compose levantamos el broker de Kafka en modo KRaft, un servicio que crea el tópico y Kafka UI.

**[PANTALLA: Kafka UI → Brokers, luego Topics → securevault.eventos-negocio]**
En Kafka UI administramos el broker y el tópico securevault.eventos-negocio, con 3 particiones. La clave de cada mensaje es la empresa, así sus eventos quedan en orden. Lo alimentan dos productores: un simulador y un relay que publica las acciones reales desde la auditoría.

### 8 · Consumidores: métricas y alertas en tiempo real

CONSUMIDORES (4:25 – 4:45)
**[PANTALLA: SecureVault → Streaming (Kafka), y la terminal con «npm run kafka:consumer»]**

Dos consumidores, cada uno con su grupo, leen el flujo completo: la terminal y este panel, que se actualiza cada segundo. Calculan métricas del último minuto y detectan alertas, como una posible fuga cuando alguien ve 6 documentos sensibles en 5 segundos.

### 9 · Cierre

CIERRE (4:45 – 5:00)
**[PANTALLA: esta lámina]**

En resumen: SecureVault autentica con OpenID Connect, protege su API con JWT, está desplegada en Azure, procesa tareas con colas y DLQ, y transmite eventos con Kafka. Como siguientes pasos, pondremos Azure API Management delante de la API y llevaremos Kafka a tres brokers para replicar los tópicos. Gracias.
