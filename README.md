# 🃏 Cambio – Juego de Cartas

## 👥 Jugadores
- De **3 a 7 jugadores**
- **Baraja española sin comodines**

---

## ⚙️ Preparación
1. Cada jugador recibe **4 cartas boca abajo**.
2. Las cartas se colocan **sobre la mesa, frente al jugador**, visibles para todos pero **sin ver su valor**.
3. El resto de las cartas forma el **mazo** en el centro.
4. Antes de comenzar:
   - Cada jugador puede **mirar 2 de sus cartas** (las que quiera).
   - Luego las vuelve a dejar boca abajo.
   - Durante todo el juego se pueden **reordenar libremente** las cartas propias para confundir a los demás.

---

## 🎯 Objetivo
- Tener **5 puntos o menos** en la suma de tus cartas.
- Valor de las cartas:
  - Cada carta vale su número.
  - El **12 vale −1 punto**.
- Cuando un jugador cree cumplir el objetivo, grita **“¡Cambio!”**.

---

## 🔄 Desarrollo del turno
En su turno, el jugador:

1. **Roba una carta del mazo**.
2. Con esa carta puede elegir una opción:
   - **Cambiarla** por una de sus cartas (la haya visto o no) y descartar la reemplazada.
   - **Descartarla** y usar su **poder** (si corresponde).

---

## ✨ Poderes
Si la carta robada y descartada es:

- **5** → Ver una carta propia.
- **6 o 7** → Ver una carta de otro jugador.
- **10** → Intercambiar una carta propia por una de otro jugador **sin ver ninguna**.
- **11** → Intercambiar una carta propia por una de otro jugador **viéndolas ambas** y eligiendo.

> El poder se ejecuta **antes** de cualquier descarte por memoria.

---

## 🧠 Descarte por memoria
Luego de que una carta se descarta (con o sin poder):

- Cualquier jugador puede intentar **descartar cartas del mismo valor**.
- Se pueden descartar:
  - Cartas propias.
  - Cartas de otros jugadores (reemplazándolas por una carta propia).
- Si el descarte es correcto, la carta se elimina.
- Si el jugador se equivoca:
  - La carta vuelve a su lugar.
  - Roba **una carta del mazo sin mirarla** y la agrega a sus cartas.
- Se pueden hacer **tantos descartes como se quiera**, hasta que:
  - El siguiente jugador juegue **una carta distinta** en su turno.
- Si un jugador descarta **durante su propio turno**, **pierde el turno**.
- Si descarta fuera de su turno, no pierde nada.

---

## 🔁 Turno siguiente – Robar del descarte
El jugador puede:
- Robar del **mazo**, o
- Robar la **última carta descartada**.

Si roba del descarte:
- **Debe cambiarla obligatoriamente** por una carta propia.
- Si la carta reemplazada resulta ser del **mismo valor** que la carta robada:
  - Puede descartarla inmediatamente.

**Ejemplo:**  
Se descarta un 2. Un jugador lo levanta, lo cambia por una carta propia sin ver.  
Si esa carta resulta ser otro 2, puede descartarla también.

---

## 🚨 Regla de “Cambio”
- Cuando un jugador dice **“¡Cambio!”**:
  - Sus cartas quedan **congeladas**.
  - Nadie puede usarlas para descartar ni intercambiar.
- Los demás jugadores juegan **una ronda más completa** con normalidad.

---

## 📊 Cálculo de puntos
Al finalizar la última ronda:

### ✔️ Caso 1: el jugador que dijo “Cambio” tiene **5 puntos o menos**
- Ese jugador **resta 10 puntos** a su puntaje total.
- Los demás jugadores:
  - Suman los puntos de sus cartas.
  - Ejemplos:
    - 8 + 12 → suma **7 puntos**
    - solo un 12 → **resta 1 punto**
    - un As → suma **1 punto**

### ❌ Caso 2: el jugador que dijo “Cambio” tiene **más de 5 puntos**
- Ese jugador suma los puntos del **jugador que tenga más puntos** en la mesa.
- Los demás jugadores **no suman ni restan puntos**.

**Ejemplo (4 jugadores):**  
El que dijo Cambio tiene 6.  
Los otros tienen 7, 3 y 8.  
El que dijo Cambio suma **8 puntos**.

---

## 🏁 Fin del juego
- El juego termina cuando un jugador alcanza un límite acordado:
  - **50, 100 o 150 puntos**.
- Gana el jugador que en ese momento tenga **menos puntos acumulados**.

---

## 🧩 Notas
- El juego se basa en **memoria, engaño y timing**.

## 🧱 Stack Tecnológico

### Backend
- **Python**
- **FastAPI**
- Comunicación en tiempo real mediante **WebSockets** (nativos de FastAPI)

---

### Base de Datos
- **PostgreSQL**
  - Persistencia de usuarios, partidas e historial
- **Estado del juego en vivo**
  - Manejado inicialmente **en memoria**
  - Preparado para futura migración a **Redis** si se requiere escalar

---

### Frontend
- **React (básico)** o **HTML / JavaScript vainilla**
- Enfocado en probar y consumir **WebSockets** sin complejidad innecesaria

---

### Arquitectura (Resumen)
- Backend asíncrono
- Comunicación en tiempo real
- Separación entre persistencia y estado de juego

