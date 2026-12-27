<div align="center">

**🇪🇸 Español** · [🇬🇧 English](readme.en.md)

# 📡 Albatastic

**Una familia de PCBs para montar tu propio nodo Meshtastic.**<br>
Desde un nodo de bolsillo de 39 × 25 mm hasta estaciones solares que viven a la intemperie.

![Placas](https://img.shields.io/badge/placas-5-2ea043)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)
![Potencia](https://img.shields.io/badge/LoRa-hasta%201%20W-1f6feb)

<img src="docs/familia.png" alt="Albapipe, Albatastic PRO, Scout, Compact y Micro, a la misma escala" width="100%">

<sub>Las cinco placas, a la misma escala.</sub>

### [🧩 Móntalas en 3D, paso a paso](https://sqtactical.github.io/mesh-configurator/)

Elige placa y piezas, y te da la lista de la compra y el montaje guiado.

[¿Cuál monto?](#-cuál-monto) · [Comparativa](#-comparativa) · [Placas](#-las-placas) · [Antes de empezar](#-antes-de-empezar) · [Autores](#-autores)

</div>

## 🧭 ¿Cuál monto?

| Quieres… | Placa |
|---|---|
| Un nodo para llevar en el bolsillo | **[Micro](#albatastic-micro)** |
| Un primer nodo fácil, que se pueda ampliar | **[Compact](#albatastic-compact)** |
| Un nodo solar pequeño, con radios intercambiables | **[Scout](#albatastic-scout)** |
| Un nodo solar dentro de un tubo de PVC, en un mástil | **[Albapipe](#albapipe)** |
| Una estación fija con sensores, pantalla y piezas a elegir | **[PRO](#albatastic-pro)** |

¿Sigues con dudas? El configurador tiene un [cuestionario corto](https://sqtactical.github.io/mesh-configurator/#asistente).

## 📊 Comparativa

| | Micro | Compact | Scout | Albapipe | PRO |
|---|:---:|:---:|:---:|:---:|:---:|
| **Tamaño (mm)** | 39 × 25 | 53 × 30 | 53 × 89 | 40 × 303 | 105 × 120<br>Mini: 100 × 100 |
| **Solar** | ❌ | Con su hat | ✅ | ✅ | ✅ |
| **Baterías** | 1S | 1S | 2 × 18650 | Hasta 3 × 18650 | 2 × 18650<br>Mini: 1 |
| **2,4 GHz** | ❌ | Según versión | ✅ | ❌ | Con el E80 |
| **GPS** | V1.1 | Opcional | ❌ | Opcional | Opcional |
| **Sensor ambiental** | ❌ | ❌ | Opcional | Opcional | Opcional |
| **Watchdog** | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Dificultad** | Fácil | Fácil | Media-alta | Alta | Media-alta |
| **Versión testeada** | V1.0 | V1.2 | v1.2 | V2 | V1.2 y V1.2 Mini |

Todas usan un **nRF52840** y admiten los Ebyte **E22** y **E22P**, de hasta 1 W. Las demás radios dependen de la placa.

## 🧩 Las placas

### Albatastic Micro

La más pequeña: mide lo mismo que el propio E22, con el Pro Micro debajo. Para nodos de bolsillo a batería.

**[📂 Ficheros y guía](https://github.com/sqtactical/PCB-Albatastic-micro)** · [🧩 Montaje 3D](https://sqtactical.github.io/mesh-configurator/?board=micro)

### Albatastic Compact

La más versátil. Funciona sola con una batería, o como nodo solar fijo con su hat.

**[📂 Ficheros y guía](https://github.com/sqtactical/Albatastic_Node)** · [🧩 Montaje 3D](https://sqtactical.github.io/mesh-configurator/?board=compact)

### Albatastic Scout

Un nodo solar con lo imprescindible y la mayor variedad de radios. Va bien en sitios temporales, como un campamento.

**[📂 Ficheros y guía](https://github.com/sqtactical/Albatastic-Scout)** · [🧩 Montaje 3D](https://sqtactical.github.io/mesh-configurator/?board=scout)

### Albapipe

Un nodo solar largo y estrecho que cabe en un tubo de PVC de Ø50 mm. Su watchdog lo reinicia si se cuelga.

**[📂 Ficheros y guía](https://github.com/miguelleonmanzano/Albapipe-Meshtastic-Node)** · [🧩 Montaje 3D](https://sqtactical.github.io/mesh-configurator/?board=albapipe)

### Albatastic PRO

La más completa, a medida de una caja Famatel 3072. Eliges microcontrolador, radio, cargador solar y sensores, y montas sólo lo que necesites.

**[📂 Ficheros y guía](https://github.com/EmilioAL-Git/PCB-Albatastic-PRO)** · [🧩 Montaje 3D](https://sqtactical.github.io/mesh-configurator/?board=albatasticpro)

## 🔧 Antes de empezar

- **Mira la versión.** Cada repositorio dice cuáles están testeadas. Si es tu primera placa, pide una de ésas.
- **Conecta siempre la antena antes de encender el nodo.** Transmitir sin ella puede quemar la radio.
- **Comprueba los límites de tu país.** No todas las bandas ni potencias están permitidas en todas partes.
- **Cada placa tiene sus propias condiciones de uso.** Léelas en su repositorio, y pregunta a su autor antes de venderla.

## 🤝 Autores

| Autor | Placas |
|---|---|
| [EmilioAL-Git](https://github.com/EmilioAL-Git) | Albatastic PRO |
| [miguelleonmanzano](https://github.com/miguelleonmanzano) | Albapipe |
| [sqtactical](https://github.com/sqtactical) | Scout, Compact y Micro |

¿Dudas o problemas con una placa? Abre un issue en su propio repositorio, si los tiene activados.

---

<sub>Se ofrece sin ninguna garantía. Cumplir la normativa de radio de tu país es responsabilidad tuya. Las imágenes 3D son del configurador y usan modelos simplificados. Proyecto independiente, sin relación con Meshtastic ni con los fabricantes de los módulos.</sub>
