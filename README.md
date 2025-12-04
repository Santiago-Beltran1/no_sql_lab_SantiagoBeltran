# David Santiago Beltran Pedraza
# Ficha - 3203084
# Respuestas 10 Preguntas:

---

## 1. ¿Qué es una base de datos NoSQL y en qué se diferencia de una relacional?

R/ Una base de datos NoSQL es un motor que no usa un modelo de tablas, filas y columnas sino que
es diferente al SQL relacional, este permite estructuras más flexibles como documentos JSON, clave–valor, grafos o columnas anchas.

**Diferencias:**

- **Esquema flexible de NoSQL y el rígido de SQL**  
  En MongoDB puedo insertar documentos con campos diferentes.  
  En SQL debo definir la tabla antes hay que definir eso.

- **Escalabilidad horizontal**  
  MongoDB y otros NoSQL están diseñados para crecer agregando nodos.  
  En SQL también se puede, pero es más complejo.

---

## 2. ¿Cuál es el rol de MongoDB dentro del ecosistema NoSQL?

MongoDB es una base de datos orientada a documentos.  
Su unidad principal es un documento en formato JSON/BSON, en donde:

- BSON es muy rápido para leer y escribir.
- Permite anidar objetos, listas y estructuras complejas.
- Se adapta a modelos que cambian rápido, cosa que se notó mucho en los laboratorios.

---

## 3. ¿Qué son una base de datos, colección y documento en MongoDB?

- **Base de datos:** contenedor general como el ejemplo: `turnos_db` o `santiago_GPS` .  
- **Colección:**Es el conjunto de documentos creados en la base de datos, no es rigida y los documentos creados pueden tener campos distintos seria como las tablas SQL o el equivalente aunque con sus diferencias claramente.  
- **Documento:** es un registro individual en formato JSON/BSON que se crea dentro de una colección son básicamente esos datos que se crean o que van en la colección.

Ejemplo Documento:

 
{
  "_id": "usuario1",
  "nom": "david",
  "edad": "17",
}

---

## 4. Ventajas del esquema flexible de MongoDB

**Ventajas:**

- No requiere migraciones: puedo agregar campos sin alter table.  
- Se parece al objeto real del sistema: guardar un pedido, un usuario, un turno completo en un solo documento es natural.

**Riesgo:**

- Si no se controla, cada documento puede terminar con una estructura distinta y tener mucho desorden y mucho más si la cantidad de documentos o registros que se vayan creando aumenta más y sería muy complejo al consultar.

---

## 5. ¿Qué es Redis y por qué se dice que es un “data structure server” y no solo un almacén clave–valor simple?

Redis es una base de datos en memoria, extremadamente rápida.  
No solo almacena clave–valor, sino estructuras completas, por eso es un “data structure server”.

Ejemplos de estructuras soportadas:

- Strings  
- Hashes  
- Lists  
- Sets  
- Sorted Sets (ZSET)

---

## 6. Dos tipos de datos en Redis

### Lists

**Comandos básicos:**

- `LPUSH lista valor`  
- `RPUSH lista valor`  
- `LPOP lista`  
- `LRANGE lista 0 -1`

**Caso de uso:**  
Colas simples (tareas pendientes, historial de eventos).

### Sorted Sets (ZSET)

**Comandos básicos:**

- `ZADD clave score miembro`  
- `ZRANGE clave 0 -1 WITHSCORES`  
- `ZREVRANGE clave 0 -1 WITHSCORES`

**Caso de uso:**  
Rankings o clasificaciones, tops, puntajes. sirve para cosas así que se usen con tiempo real además.

---

## 7. Laboratorio de turnos – ¿Qué va en MongoDB y qué en Redis?

**MongoDB:**

- En Mongo básicamente se almacenan esos datos persistentes: historial, usuarios, turnos ya generados, estados.

**Redis:**

- Mientras que en redis eso datos rápidos: contador de turnos, valores volátiles y que cambian a cada segundo.

**Lógica:**  
MongoDB guarda la información “oficial”.  
Redis maneja lo inmediato para evitar que MongoDB se cargue con incrementos constantes.

---

## 8. Laboratorio del tamagochi – División entre MongoDB y Redis

**MongoDB almacena:**  
- Identidad del tamagochi  
- Nombre, especie  
- Configuración inicial  
- Información que no cambia cada segundo o almenos son datos que si cambian pero no tan frecuentemente o muy rara vez si lo ponemos en una situación real.

**Redis almacena:**  
- Estados dinámicos: hambre, energía, felicidad  
- Contadores que suben/bajan permanentemente  
- Timers  
- Datos que deben ser muy rápidos y que es muy probable que tengan muchos cambios a cada rato.

Así pensaría que se dividen esos datos en el tamagochi y que beneficia el rendimiento de la base de datos.

---

## 9. Criterio para decidir qué va en MongoDB y qué va en Redis

Para diseñar esta base de datos [santiago_GPS_Masc](santiago_GPS_Masc.mongodb)
 aplique el siguiente criterio:

**MongoDB:** se usa para datos persistentes, estructurados y con historial. Todo lo que necesita almacenamiento a largo plazo y relaciones entre entidades se guarda aquí.

**Redis:** se usa para datos temporales o que requieren acceso extremadamente rápido, como información en tiempo real, caché, colas o rankings.

**Ejemplo concreto:**

**MongoDB:** el historial completo de ubicaciones de cada mascota (`mascotas.historial`) se almacena en MongoDB. Esto permite consultar rutas pasadas, generar reportes históricos y relacionar datos con el propietario y el dispositivo.

**Redis:** la última ubicación de un dispositivo se almacena en Redis (`dispositivo:D-01:ultima_ubicacion`) con TTL, para poder mostrar rápidamente la ubicación actual sin consultar todo el historial en MongoDB. Además, los rankings de actividad (`ranking_actividad`) y la cola de alertas (`cola_alertas`) se gestionan en Redis para optimizar velocidad y procesamiento en tiempo real.

---

## 10. Reflexión final

Después de trabajar con ambos motores:

**MongoDB** es ideal para problemas donde los datos son estructurados, jerárquicos o con relaciones complejas y deben persistir a largo plazo. Por ejemplo, en mi base de datos, toda la información de mascotas, propietarios, dispositivos y alertas se guarda en MongoDB, porque necesitamos historial completo y consultas con filtros geoespaciales.

**Redis** es útil como apoyo para acceso rápido a datos volátiles o cálculos en tiempo real, donde se debe trabajar lo más eficaz y en este caso Redis se usó para:

- Mostrar la última ubicación de cada mascota sin consultar todo el historial.
- Mantener una cola de alertas que se procesan en tiempo real.
- Gestionar un ranking de actividad de mascotas para obtener top N rápidamente.
- Saber qué dispositivos están activos en un momento dado.

**En resumen**, MongoDB sirve como base de datos principal para almacenamiento persistente y análisis, mientras que Redis funciona como complemento que acelera operaciones críticas y maneja datos efímeros o de alta frecuencia.
---

Base de Datos creada con el caso de uso: [santiago_GPS_Masc](santiago_GPS_Masc.mongodb)