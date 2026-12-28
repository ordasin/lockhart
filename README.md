# Lockhart

**Capa de compatibilidad en Rust que ejecuta software de consola en Windows, con los gráficos en Vulkan.** [English below](#english)

> Este repositorio solo cuenta los avances. **El código será público en cuanto el proyecto esté acabado.** Mientras tanto seguirá siendo privado y aquí solo iré subiendo los avances. Todavía no hay nada que descargar.

## Cómo va

*Actualizado el 28 de diciembre de 2026.*

**Entra en un mundo abierto 3D, se ve y se oye, pero todavía no es jugable:** va a 2 o 3 imágenes por segundo y a veces la gráfica se bloquea.

| Parte | Estado |
|---|---|
| Carga del ejecutable, memoria y archivos | Funciona |
| Sistema de la consola (hilos, esperas, ventana) | Funciona lo necesario para llegar al mundo 3D |
| Traducción de sombreadores a Vulkan | Funciona, con errores de imagen |
| Sonido | Se oye |
| Mando | En pruebas |
| Luz, reflejos y textos | Incompletos |
| Estabilidad | Bloqueos de la gráfica sin resolver del todo |
| Velocidad | 2 o 3 FPS. Objetivo: 30 FPS estables |

Las pruebas se hacen con una AMD Radeon RX 6600 de 8 GB y 16 GB de RAM.

## Lo conseguido

- **3 de diciembre:** empieza el proyecto. Cargador, memoria y primeras funciones del sistema.
- **4 de diciembre:** el ejecutable arranca de forma nativa y la capa ya habla con la gráfica por Vulkan.
- **6 de diciembre:** primer sombreador gráfico real traducido a Vulkan.
- **24 de diciembre:** mejoras de sonido y de rendimiento, y primera integración de FSR 4.1 en Vulkan.
- **26 de diciembre:** entra en la ciudad y presenta imágenes, todavía con una luz provisional.
- **27 de diciembre:** vuelven los edificios, el suelo y los coches que faltaban.
- **28 de diciembre:** trabajo en los colores, las letras, los tiempos de carga y los bloqueos.

## Lo siguiente

1. Acabar con los bloqueos de la gráfica.
2. Corregir los reflejos, la escena demasiado oscura y las letras que faltan.
3. Reducir la carga de la ciudad, que tarda unos 4 minutos.
4. Llegar a 30 FPS estables.

## Qué no es

- No incluye juegos, claves ni archivos de ninguna consola, y no los facilito.
- No está asociado a ningún fabricante de consolas ni estudio de juegos.

## Colaborar

Si sabes de Vulkan, sombreadores, emulación o Rust, escríbeme a [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart) y cuéntame en qué trabajas.

---

## English

**A compatibility layer written in Rust that runs console software on Windows, with graphics on Vulkan.** **The code will be made public once the project is finished.** Until then it stays private and I will only post progress here. There is nothing to download yet.

**Status, 28 December 2026:** it reaches an open 3D world with image and sound, but it is not playable yet. It runs at 2 to 3 FPS and the GPU sometimes hangs. Lighting, reflections and text are still incomplete.

**Next:** fix the GPU hangs, correct lighting and missing text, shorten the 4-minute load, and reach a stable 30 FPS. Tested on an AMD Radeon RX 6600.

It includes no games, keys or console files, and I do not provide them. It is not affiliated with any console maker or game studio.

Want to help? Write to [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart).
