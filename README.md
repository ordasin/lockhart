# Lockhart

**Capa de compatibilidad en Rust que ejecuta software de consola en Windows, con los gráficos en Vulkan.** [English below](#english)

> Este repositorio solo cuenta los avances. **El código será público en cuanto el proyecto esté acabado.** Mientras tanto seguirá siendo privado y aquí solo iré subiendo los avances. Todavía no hay nada que descargar.

## Cómo va

*Actualizado el 28 de diciembre de 2026 por la noche.*

**Entra en un mundo abierto 3D, se ve y se oye, pero todavía no es jugable:** va a 2 o 3 imágenes por segundo y a veces la gráfica se bloquea.

| Parte | Estado |
|---|---|
| Carga del ejecutable, memoria y archivos | Funciona |
| Sistema de la consola (hilos, esperas, ventana) | Funciona lo necesario para llegar al mundo 3D |
| Traducción de sombreadores a Vulkan | Funciona, con errores de imagen |
| Sonido | Se oye |
| Mando | En pruebas |
| Luz y reflejos | Incompletos: la escena sale oscura y rojiza |
| Textos | Ya salen letras que faltaban |
| Estabilidad | Sin resolver: a veces se bloquea la gráfica o se acaba la memoria |
| Velocidad | 2 o 3 FPS, cerca de 4 en la mejor prueba. Objetivo: 30 FPS estables |

Las pruebas se hacen con una AMD Radeon RX 6600 de 8 GB y 16 GB de RAM.

## Lo conseguido

- **3 de diciembre:** empieza el proyecto. Cargador, memoria y primeras funciones del sistema.
- **4 de diciembre:** el ejecutable arranca de forma nativa y la capa ya habla con la gráfica por Vulkan.
- **6 de diciembre:** primer sombreador gráfico real traducido a Vulkan.
- **24 de diciembre:** mejoras de sonido y de rendimiento, y primera integración de FSR 4.1 en Vulkan.
- **26 de diciembre:** entra en la ciudad y presenta imágenes, todavía con una luz provisional.
- **27 de diciembre:** vuelven los edificios, el suelo y los coches que faltaban.
- **28 de diciembre:**
  - La mejor prueba en la ciudad baja a unos 270 ms por imagen, cerca de 4 FPS. Es sin las protecciones contra bloqueos, así que aún no es estable.
  - Mover memoria ya no obliga a vaciar la gráfica: esa espera pasa de unos 150-200 ms por imagen a casi cero.
  - Vuelven a salir letras que faltaban en los textos.
  - Las imágenes que comparten memoria ocupan menos: de 1.453 a 1.152 MB en una prueba.
  - Descartadas varias causas de los bloqueos de la gráfica. La definitiva sigue sin encontrarse.

## Lo siguiente

1. Que aguante: acabar con los bloqueos de la gráfica y los cierres por falta de memoria.
2. Quitar trabajo al procesador, que ahora es lo que más frena.
3. Corregir la luz, los reflejos y los árboles, que salen como bloques.
4. Reducir la carga de la ciudad, que tarda unos 4 minutos.
5. Llegar a 30 FPS estables.

## Qué no es

- No incluye juegos, claves ni archivos de ninguna consola, y no los facilito.
- No está asociado a ningún fabricante de consolas ni estudio de juegos.

## Colaborar

Si sabes de Vulkan, sombreadores, emulación o Rust, escríbeme a [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart) y cuéntame en qué trabajas.

---

## English

**A compatibility layer written in Rust that runs console software on Windows, with graphics on Vulkan.** **The code will be made public once the project is finished.** Until then it stays private and I will only post progress here. There is nothing to download yet.

**Status, 28 December 2026:** it reaches an open 3D world with image and sound, but it is not playable yet. It runs at 2 to 3 FPS, close to 4 in the best test, and it can still hang the GPU or run out of memory. Lighting and reflections are still incomplete.

**Latest:** moving memory no longer stalls the GPU, missing text is starting to show up, and images that share memory take less space.

**Next:** fix the hangs and memory use, cut CPU work, correct the lighting, shorten the 4-minute load, and reach a stable 30 FPS. Tested on an AMD Radeon RX 6600.

It includes no games, keys or console files, and I do not provide them. It is not affiliated with any console maker or game studio.

Want to help? Write to [misterios903@proton.me](mailto:misterios903@proton.me?subject=Lockhart).
