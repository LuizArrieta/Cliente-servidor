# Sistema Cliente-Servidor IMC — Sockets TCP/IP en Java

Aplicación distribuida de ejemplo desarrollada en Java, que implementa una arquitectura **cliente-servidor** usando **sockets TCP/IP** para calcular el Índice de Masa Corporal (IMC) de forma remota.

**Autor:** Luis Camilo Arrieta Muriel

---

## Descripción general

El sistema está compuesto por dos aplicaciones Java independientes que se comunican entre sí a través de la red:

- **`ServidorTcpImc`** — abre un puerto de red y espera conexiones de clientes. Recibe el peso y la altura, calcula el IMC, y devuelve el resultado.
- **`ClienteTcpImc`** — se conecta al servidor, envía el peso y la altura ingresados por el usuario, y muestra el resultado recibido.

Ambas aplicaciones tienen interfaz gráfica desarrollada con **Java Swing**.

---

## Requisitos

- **Java JDK 8** o superior
- **Apache NetBeans IDE 12.2** o superior (recomendado, ya que el proyecto usa Ant como sistema de build)

---

## Estructura del repositorio

```
├── ServidorTcpImc/
│   ├── src/luisarrieta/imc/
│   │   ├── Principal.java
│   │   ├── modelo/CalculoImc.java
│   │   ├── servidor/ServidorTcp.java
│   │   ├── servidor/SubProcesoCliente.java
│   │   └── vistas/VentanaPrincipal.java
│   ├── nbproject/
│   ├── build.xml
│   └── manifest.mf
│
└── ClienteTcpImc/
    ├── src/luisarrieta/imc/cliente/
    │   ├── Principal.java
    │   └── vistas/VentanaPrincipal.java
    ├── nbproject/
    ├── build.xml
    └── manifest.mf
```

---

## Cómo ejecutar el proyecto

### Opción A — Desde NetBeans (recomendado)

1. Clona o descarga este repositorio.
2. Abre NetBeans → **File → Open Project** → selecciona la carpeta `ServidorTcpImc`.
3. Repite el paso anterior para `ClienteTcpImc`.
4. **Primero ejecuta el servidor:**
   - Clic derecho sobre `ServidorTcpImc` → **Run**.
   - En la ventana que se abre, verifica el puerto (por defecto `9007`) y presiona **INICIAR**.
5. **Luego ejecuta el cliente:**
   - Clic derecho sobre `ClienteTcpImc` → **Run**.
   - En la pestaña **Conexión**, verifica la IP (`localhost` si pruebas en la misma máquina) y el puerto (`9007`), y presiona **Conectar**.
6. Ve a la pestaña **Calcular IMC**, ingresa el peso (kg) y la altura (m), y presiona **Calcular**.

### Opción B — Desde línea de comandos (Ant)

```bash
cd ServidorTcpImc
ant run
```
En otra terminal:
```bash
cd ClienteTcpImc
ant run
```

---

## Cómo funciona (resumen técnico)

1. El **servidor** abre un `ServerSocket` en el puerto configurado y queda escuchando conexiones (`accept()`).
2. Cuando un **cliente** se conecta (`new Socket(ip, puerto)`), el servidor crea un hilo independiente (`SubProcesoCliente`) para atenderlo — esto permite atender múltiples clientes simultáneamente sin bloquearse.
3. El cliente envía el **peso** y la **altura** usando `DataOutputStream`.
4. El servidor los recibe con `DataInputStream`, y delega el cálculo a la clase `CalculoImc`, que aplica la fórmula:

   ```
   IMC = peso / (altura × altura)
   ```

5. El servidor devuelve el resultado numérico y un mensaje interpretativo según el rango del IMC.
6. El cliente muestra el resultado en pantalla.
7. Todo el proceso queda registrado en el **Log de Conexiones** del servidor, con IP, fecha y hora de cada evento.

---

## Notas

- Ambas direcciones dentro del rango `127.0.0.0` – `127.255.255.255` corresponden a *loopback* (la propia máquina), por lo que el cliente puede usar `localhost`, `127.0.0.1` o cualquier variante de ese rango para probar en un mismo equipo.
- Para probar en dos computadoras distintas dentro de la misma red, el cliente debe usar la IP real del servidor (mostrada automáticamente en la ventana del servidor al iniciar).

---

## Licencia

Proyecto desarrollado con fines académicos.
