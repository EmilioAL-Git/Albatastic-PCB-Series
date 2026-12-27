<div align="center">

[🇪🇸 Español](readme.md) · **🇬🇧 English**

# 📡 Albatastic

**A family of PCBs for building your own Meshtastic node.**<br>
From a 39 × 25 mm pocket node to solar stations that live outdoors.

![Boards](https://img.shields.io/badge/boards-5-2ea043)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)
![Power](https://img.shields.io/badge/LoRa-up%20to%201%20W-1f6feb)

<img src="docs/familia.png" alt="Albapipe, Albatastic PRO, Scout, Compact and Micro, shown to the same scale" width="100%">

<sub>All five boards, to the same scale.</sub>

### [🧩 Build them in 3D, step by step](https://sqtactical.github.io/mesh-configurator/?lang=en)

Pick a board and its parts, and get the shopping list and a guided build.

[Which one?](#-which-one-should-i-build) · [Comparison](#-comparison) · [Boards](#-the-boards) · [Before you start](#-before-you-start) · [Authors](#-authors)

</div>

## 🧭 Which one should I build?

| You want… | Board |
|---|---|
| A node to carry in your pocket | **[Micro](#albatastic-micro)** |
| An easy first node, with room to grow | **[Compact](#albatastic-compact)** |
| A small solar node with swappable radios | **[Scout](#albatastic-scout)** |
| A solar node inside a PVC tube, on a mast | **[Albapipe](#albapipe)** |
| A fixed station with sensors, a screen and a choice of parts | **[PRO](#albatastic-pro)** |

Still unsure? The configurator has a [short quiz](https://sqtactical.github.io/mesh-configurator/?lang=en#asistente).

## 📊 Comparison

| | Micro | Compact | Scout | Albapipe | PRO |
|---|:---:|:---:|:---:|:---:|:---:|
| **Size (mm)** | 39 × 25 | 53 × 30 | 53 × 89 | 40 × 303 | 105 × 120<br>Mini: 100 × 100 |
| **Solar** | ❌ | With its hat | ✅ | ✅ | ✅ |
| **Batteries** | 1S | 1S | 2 × 18650 | Up to 3 × 18650 | 2 × 18650<br>Mini: 1 |
| **2.4 GHz** | ❌ | Some versions | ✅ | ❌ | With the E80 |
| **GPS** | V1.1 | Optional | ❌ | Optional | Optional |
| **Environment sensor** | ❌ | ❌ | Optional | Optional | Optional |
| **Watchdog** | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Difficulty** | Easy | Easy | Medium-high | High | Medium-high |
| **Tested version** | V1.0 | V1.2 | v1.2 | V2 | V1.2 and V1.2 Mini |

They all use an **nRF52840** and take the Ebyte **E22** and **E22P**, up to 1 W. Other radios depend on the board.

## 🧩 The boards

### Albatastic Micro

The smallest: the size of the E22 itself, with the Pro Micro underneath. For battery-powered pocket nodes.

**[📂 Files and guide](https://github.com/sqtactical/PCB-Albatastic-micro)** · [🧩 3D build](https://sqtactical.github.io/mesh-configurator/?board=micro&lang=en)

### Albatastic Compact

The most versatile. It works on its own with a battery, or as a fixed solar node with its hat.

**[📂 Files and guide](https://github.com/sqtactical/Albatastic_Node)** · [🧩 3D build](https://sqtactical.github.io/mesh-configurator/?board=compact&lang=en)

### Albatastic Scout

A solar node with just the essentials and the widest choice of radios. Good for temporary spots such as a campsite.

**[📂 Files and guide](https://github.com/sqtactical/Albatastic-Scout)** · [🧩 3D build](https://sqtactical.github.io/mesh-configurator/?board=scout&lang=en)

### Albapipe

A long, narrow solar node that fits inside a Ø50 mm PVC tube. Its watchdog restarts it if it hangs.

**[📂 Files and guide](https://github.com/miguelleonmanzano/Albapipe-Meshtastic-Node)** · [🧩 3D build](https://sqtactical.github.io/mesh-configurator/?board=albapipe&lang=en)

### Albatastic PRO

The most complete, sized for a Famatel 3072 box. You choose the microcontroller, radio, solar charger and sensors, and fit only what you need.

**[📂 Files and guide](https://github.com/EmilioAL-Git/PCB-Albatastic-PRO)** · [🧩 3D build](https://sqtactical.github.io/mesh-configurator/?board=albatasticpro&lang=en)

## 🔧 Before you start

- **Check the version.** Each repository says which ones are tested. Order that one if it is your first board.
- **Always connect the antenna before powering the node.** Transmitting without it can destroy the radio.
- **Check your country's limits.** Not every band or power level is allowed everywhere.
- **Each board has its own terms of use.** Read them in its repository, and ask its author before selling it.

## 🤝 Authors

| Author | Boards |
|---|---|
| [EmilioAL-Git](https://github.com/EmilioAL-Git) | Albatastic PRO |
| [miguelleonmanzano](https://github.com/miguelleonmanzano) | Albapipe |
| [sqtactical](https://github.com/sqtactical) | Scout, Compact and Micro |

Questions or problems with a board? Open an issue in its own repository, where it has them enabled.

---

<sub>Provided without any warranty. Complying with your country's radio regulations is your responsibility. The 3D images come from the configurator and use simplified models. Independent project, not affiliated with Meshtastic or the module manufacturers.</sub>
