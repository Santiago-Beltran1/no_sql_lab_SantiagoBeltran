# Comandos Redis - David Santiago Beltran Pedraza

---

## Conexión a Redis:
```
connecting......
127.0.0.1@6379 connected!
ping
PONG
```

---

## Establecer última ubicación con y sin TTL (tiempo de expiración)
```
SET dispositivo:D-01:ultima_ubicacion "-74.9999, 8.1111"
```
OK
```
SET dispositivo:D-01:ultima_ubicacion "-74.9999, 8.1111" EX 600
```
OK

---

## Hash para estado, batería y última vez visto
```
HSET dispositivo:D-01 estado "activo" bateria 55 ultima_vez "2025-09-15T12:30:00Z"
```
3
```
HGETALL dispositivo:D-01
```
estado
activo
bateria
55
ultima_vez
2025-09-15T12:30:00Z

---

## Uso de listas como colas para alertas
```
LPUSH cola_alertas "ALERTA: D-02 batería baja"
LPUSH cola_alertas "ALERTA: D-01 fuera de zona segura"
```
4

```
RPOP cola_alertas
```
ALERTA: D-02 batería baja

---

## Sets para dispositivos activos
```
SADD dispositivos_activos "D-01"
```
1
```
SADD dispositivos_activos "D-02"
```
1
```
SMEMBERS dispositivos_activos
```

"D-01"

"D-02"

```
SREM dispositivos_activos "D-02"
```
1

---

## Sorted Sets para ranking de actividad
```
ZADD ranking_actividad 15 "Sirius"
```
1
```
ZADD ranking_actividad 8 "Toby"
```
1
```
ZRANGE ranking_actividad 0 -1 WITHSCORES
```
- Muestra:

"Toby"

"8"

"Sirius"

"15"

---

Estos vienen y estan basados de la base de datos: [santiago_GPS_Masc](santiago_GPS_Masc.mongodb)