# Guía técnica: componentes de un ordenador

Esta guía explica cuáles son los principales componentes de un ordenador, para qué sirve cada uno y cómo identificarlos de forma básica. Está dirigida a personas que quieren conocer el interior de un PC y entender sus piezas principales.

## Índice

- [1. Introducción](#1-introducción)
- [2. Seguridad y requisitos previos](#2-seguridad-y-requisitos-previos)
- [3. Componentes principales](#3-componentes-principales)
  - [3.1 Placa base](#31-placa-base)
  - [3.2 Procesador](#32-procesador-cpu)
  - [3.3 Memoria RAM](#33-memoria-ram)
  - [3.4 Almacenamiento](#34-almacenamiento)
  - [3.5 Tarjeta gráfica](#35-tarjeta-gráfica-gpu)
  - [3.6 Fuente de alimentación y refrigeración](#36-fuente-de-alimentación-y-refrigeración)
- [4. Cómo identificar los componentes](#4-cómo-identificar-los-componentes)
- [5. Comprobación en el sistema operativo](#5-comprobación-en-el-sistema-operativo)
- [6. Problemas habituales](#6-problemas-habituales)
- [7. Mantenimiento preventivo](#7-mantenimiento-preventivo)
- [8. Referencias](#8-referencias)

---

## 1. Introducción

Un ordenador está formado por distintos componentes que trabajan conjuntamente para ejecutar programas, guardar información y mostrar resultados. Conocer estas piezas ayuda a comprender cómo funciona el equipo y facilita tareas básicas de mantenimiento.

En esta guía se describen los componentes internos más importantes de un ordenador de sobremesa. También se explica cómo consultar información básica del hardware desde el sistema operativo.

## 2. Seguridad y requisitos previos

Antes de abrir la caja del ordenador, ten en cuenta estas recomendaciones:

- Apaga el equipo completamente y desconecta el cable de alimentación.
- Trabaja sobre una superficie limpia, seca y estable.
- Toca una parte metálica sin pintar de la caja para reducir la electricidad estática antes de tocar componentes.
- Sujeta las piezas por los bordes y evita tocar los contactos.
- No abras nunca la fuente de alimentación: puede conservar tensiones peligrosas incluso desconectada.

> **Aviso de seguridad:** si no tienes experiencia, limita la actividad a observar los componentes sin desmontarlos. Pide ayuda a una persona responsable del mantenimiento.

## 3. Componentes principales

La siguiente imagen muestra algunos de los componentes que podemos encontrar dentro de un ordenador.

![Esquema de los componentes principales de un ordenador](imagenes/componentes-ordenador.svg)

### 3.1 Placa base

La **placa base** es la tarjeta principal del ordenador. En ella se conectan el procesador, la memoria RAM, las unidades de almacenamiento y otras tarjetas. Permite que los componentes se comuniquen entre sí.

### 3.2 Procesador (CPU)

La *CPU* o procesador ejecuta instrucciones y realiza gran parte de los cálculos del equipo. Su rendimiento depende, entre otros factores, de su arquitectura, frecuencia y número de núcleos.

### 3.3 Memoria RAM

La **memoria RAM** guarda temporalmente los datos y programas que se están utilizando. Es una memoria rápida, pero su contenido se pierde cuando se apaga el ordenador. Tener más RAM puede ayudar a trabajar con varios programas a la vez.

La capacidad de la memoria RAM se mide normalmente en gigabytes (GB). Si la memoria disponible se agota, el sistema puede utilizar parte del almacenamiento como memoria virtual, que suele ser más lenta. Antes de ampliar la RAM hay que comprobar qué tipo de memoria admite la placa base, cuántas ranuras están libres y cuál es la capacidad máxima compatible.

### 3.4 Almacenamiento

El almacenamiento conserva los archivos incluso cuando el equipo está apagado. Los tipos más habituales son:

- **HDD:** utiliza discos magnéticos y suele ofrecer mucha capacidad a un precio reducido.
- **SSD:** utiliza memoria flash y normalmente ofrece mayor velocidad que un HDD.
- **SSD NVMe:** es una unidad SSD que se conecta normalmente mediante una ranura M.2 y utiliza el protocolo NVMe.

### 3.5 Tarjeta gráfica (GPU)

La **GPU** procesa gráficos e imágenes y envía la señal de vídeo al monitor. Puede estar integrada en el procesador o instalada como una tarjeta independiente.

### 3.6 Fuente de alimentación y refrigeración

La fuente de alimentación convierte la corriente eléctrica para suministrar energía a los componentes. Los ventiladores y disipadores ayudan a mantener una temperatura adecuada.

**Resumen de los componentes:**

| Componente | Función principal | Ejemplo o característica |
|---|---|---|
| Placa base | Conecta los componentes | Formato ATX o Micro-ATX |
| CPU | Ejecuta instrucciones | Núcleos y frecuencia |
| RAM | Guarda datos temporales | Capacidad en GB |
| HDD / SSD | Guarda archivos | Capacidad y velocidad |
| GPU | Procesa gráficos | Integrada o dedicada |
| Fuente | Suministra energía | Potencia en vatios (W) |
| Refrigeración | Disipa el calor | Ventilador o disipador |

---

## 4. Cómo identificar los componentes

Para reconocer los componentes de un ordenador de sobremesa, sigue estos pasos:

1. Apaga el ordenador y desconéctalo de la corriente.
2. Coloca la caja sobre una superficie estable y retira el panel lateral siguiendo las instrucciones del fabricante.
3. Localiza la **placa base**, que es la tarjeta grande donde se conectan las demás piezas.
4. Identifica el **procesador**: normalmente está debajo de un disipador o ventilador.
5. Busca los módulos de **RAM**, que son tarjetas alargadas colocadas en ranuras junto al procesador.
6. Localiza la unidad de almacenamiento: puede ser una unidad de 2,5 o 3,5 pulgadas o una tarjeta pequeña M.2.
7. Identifica la **tarjeta gráfica**, si existe: suele estar conectada a una ranura de expansión y tiene salidas de vídeo.
8. Observa la fuente de alimentación y los ventiladores sin desmontarlos.

### 4.1 Qué no se debe hacer

- No fuerces conectores ni piezas.
- No toques los contactos dorados de las tarjetas.
- No retires el disipador del procesador para una simple identificación.
- No desmontes ni abras la fuente de alimentación.

## 5. Comprobación en el sistema operativo

También puedes consultar información del hardware sin abrir el ordenador. En Windows, pulsa `Windows + R`, escribe `msinfo32` y acepta para abrir Información del sistema. También puedes abrir el Administrador de tareas y consultar la pestaña **Rendimiento** para ver datos de CPU, memoria, discos y GPU.

En Linux, algunos comandos permiten consultar datos de la CPU, la memoria y los discos. Abre un terminal y ejecuta los siguientes comandos por separado:

Ejemplos de comandos en Linux:

```bash
lscpu
free -h
lsblk
lspci
```

| Comando | Información que muestra | Uso |
|---|---|---|
| `lscpu` | Datos del procesador | Consultar CPU |
| `free -h` | Uso y capacidad de memoria | Consultar RAM |
| `lsblk` | Discos y particiones | Consultar almacenamiento |
| `lspci` | Dispositivos PCI | Identificar hardware conectado |

Después de ejecutar cada comando, revisa la información que aparece y cierra el terminal cuando termines. Estos comandos consultan información; no modifican la configuración del equipo.

## 6. Problemas habituales

Algunos problemas pueden estar relacionados con los componentes:

- **El ordenador no enciende:** comprueba que el cable de alimentación y las conexiones externas estén bien colocados. No abras la fuente.
- **El equipo funciona muy lento:** puede faltar memoria RAM o quedar poco espacio de almacenamiento.
- **La temperatura es elevada:** puede haber polvo acumulado o una ventilación insuficiente.
- **No aparece imagen en el monitor:** comprueba el cable de vídeo y que el monitor esté encendido.

> **Importante:** estas comprobaciones son orientativas. Si el problema continúa, apaga el equipo y solicita ayuda técnica.

## 7. Mantenimiento preventivo

El mantenimiento preventivo ayuda a reducir averías y a conservar el ordenador en buenas condiciones. Algunas tareas sencillas son:

1. Mantener despejadas las entradas y salidas de aire de la caja.
2. Limpiar el polvo exterior con el equipo apagado y desconectado.
3. Comprobar periódicamente que los ventiladores giran sin ruidos extraños.
4. Mantener actualizado el sistema operativo y los controladores desde fuentes oficiales.
5. Realizar copias de seguridad de los archivos importantes.

> **Consejo:** antes de limpiar el interior del equipo, apágalo, desconéctalo y consulta las indicaciones del fabricante. No utilices líquidos directamente sobre los componentes.

## 8. Referencias

- [Crucial: guía sobre memoria y almacenamiento](https://www.crucial.com/articles)
- [Intel: información sobre procesadores](https://www.intel.com/content/www/us/en/products/details/processors.html)
- [Microsoft: abrir Información del sistema en Windows](https://support.microsoft.com/windows)

---

*Fin de la guía técnica.*


## Publicación y sincronización del proyecto

Este proyecto se ha publicado en GitHub para facilitar su almacenamiento, consulta y sincronización entre diferentes equipos.

El repositorio remoto permite compartir los cambios y mantener una copia del proyecto en Internet.


## Edición realizada desde GitHub

Esta modificación se ha realizado directamente desde la plataforma web de GitHub.

## Recomendaciones de seguridad

- Mantener el sistema operativo y los programas actualizados.
- Utilizar contraseñas seguras para proteger los equipos y las cuentas.
- Realizar copias de seguridad periódicas para evitar la pérdida de información.