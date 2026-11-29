# GPU: Graphics Processing Unit

```Profesor: Ezequiel Llarena Borges · Módulo MME · 1º SMR```  

## 1. Qué es una GPU y para qué sirve

La GPU (Graphics Processing Unit, unidad de procesamiento gráfico) es un procesador especializado en hacer la misma operación sobre muchísimos datos a la vez. Nació para dibujar imágenes en pantalla, pero hoy también acelera el vídeo, el cálculo científico y la inteligencia artificial. La CPU (Central Processing Unit, unidad central de procesamiento) es, en cambio, el procesador general del equipo.

|  | CPU | GPU |
| --- | --- | --- |
| Núcleos | Pocos y muy potentes | Miles y sencillos |
| Tipo de trabajo | Tareas variadas y secuenciales | Mismo cálculo sobre muchos datos (paralelismo) |
| Ejemplos | Sistema operativo, programas, lógica | Píxeles, vértices, matrices, redes neuronales |

Funciones principales de la GPU:

- Render 3D y juegos.
- Decodificar y codificar vídeo.
- Cálculo de propósito general (GPGPU: General-Purpose computing on GPU).
- Inteligencia artificial.

## 2. Elementos de una GPU

- **Núcleos de sombreado (shaders: programas de sombreado):** hacen la mayor parte del cálculo gráfico. En NVIDIA se llaman CUDA cores y en AMD stream processors.
- **Unidades de texturas (TMU, Texture Mapping Unit) y ROP (Render Output Unit):** aplican texturas y componen el píxel final antes de enviarlo a pantalla.
- **Núcleos especializados:** aceleran el trazado de rayos y la inteligencia artificial en las gamas actuales.
- **VRAM (Video RAM) y bus de memoria:** memoria propia de la tarjeta, de tipo GDDR (Graphics Double Data Rate). Su cantidad y el ancho del bus marcan cuántos datos puede mover.
- **Reguladores de tensión (VRM, Voltage Regulator Module):** convierten la corriente de la fuente en la tensión estable que necesitan la GPU y la VRAM.
- **Refrigeración:** disipador y ventiladores que evacúan el calor (TDP, Thermal Design Power).
- **Salidas de vídeo:** HDMI (High-Definition Multimedia Interface) y DisplayPort (DP) hacia el monitor.
- **Interfaz PCIe (PCI Express):** el conector dorado que se inserta en la placa base.

Los elementos de refrigeración, VRM y VRAM propia solo existen en la tarjeta dedicada. Una GPU integrada es una parte más del procesador.

### HDMI frente a DisplayPort

|  | HDMI (High-Definition Multimedia Interface) | DisplayPort (DP) |
| --- | --- | --- |
| Qué comparten | Imagen y sonido digitales por un solo cable | Imagen y sonido digitales por un solo cable |
| Uso típico | Televisores, consolas y proyectores | Monitores y portátiles de PC |
| Varios monitores | Una salida, un monitor | Permite encadenar monitores (MST, Multi-Stream Transport) |

Con un adaptador se puede pasar de un conector al otro, aunque conviene comprobar que admita la resolución y la frecuencia de imagen deseadas.

## 3. Relación entre CPU y GPU

1. La **CPU** ejecuta el programa o el juego y prepara las órdenes de dibujo.
2. El **controlador (driver) y la API gráfica** (API = Application Programming Interface: DirectX, Vulkan u OpenGL) traducen esas órdenes al idioma de la GPU.
3. La **GPU** calcula la imagen en paralelo usando su memoria.
4. El fotograma sale hacia el **monitor** por HDMI o DisplayPort.

Si la CPU no prepara los datos a tiempo, la GPU se queda esperando. Es el llamado **cuello de botella**: una CPU lenta limita a una GPU potente.

## 4. GPU integrada frente a dedicada

|  | Integrada (iGPU) | Dedicada (dGPU) |
| --- | --- | --- |
| Dónde está | Dentro del procesador (mismo chip) | Tarjeta propia en una ranura PCIe |
| Memoria | Comparte la RAM del sistema | VRAM propia (GDDR, Graphics Double Data Rate) |
| Rendimiento | Básico a medio: ofimática, vídeo, juegos ligeros | Alto: juegos, 3D, IA y edición |
| Consumo y calor | Muy bajo | Alto: refrigeración y alimentación propias |
| Coste | Incluida en la CPU | Se compra aparte |
| Ejemplos | Intel UHD / Iris Xe, AMD Radeon integrada (APU) | NVIDIA GeForce, AMD Radeon RX, Intel Arc |

Muchos portátiles llevan las dos y cambian de una a otra según la carga de trabajo. iGPU = GPU integrada (integrated GPU); dGPU = GPU dedicada (discrete GPU); APU = Accelerated Processing Unit, el nombre que da AMD a sus procesadores con gráficos integrados.

## 5. Cómo afecta cada opción a la CPU y a la RAM

### Con gráfica integrada

- Comparte chip, energía y calor con la CPU: ambas se reparten el mismo presupuesto térmico.
- Usa parte de la RAM del sistema, así que queda menos memoria libre para programas.
- Usa el ancho de banda de la RAM. Por eso conviene tener la memoria en **doble canal**: duplica los datos por segundo que puede mover.

### Con gráfica dedicada

- Libera a la CPU del trabajo gráfico pesado.
- No resta RAM al sistema: la GPU usa su propia VRAM.
- Pide una CPU capaz de alimentarla (si no, aparece el cuello de botella), una fuente adecuada y buena refrigeración.

## 6. VRAM frente a RAM compartida

|  | VRAM | RAM compartida |
| --- | --- | --- |
| Tipo de memoria | GDDR (Graphics DDR), en la propia tarjeta | DDR (Double Data Rate), la del sistema |
| Quién la usa | Solo la GPU | La CPU y la iGPU |
| Reserva | Fija, la tiene la tarjeta | Se reserva en la BIOS (Basic Input/Output System) o la asigna Windows dinámicamente |
| Ancho de banda | Cientos de GB/s en gamas medias y altas | Decenas de GB/s |

Cálculo del ancho de banda teórico:

- **RAM:** velocidad (MT/s, millones de transferencias por segundo) × 8 bytes × número de canales. DDR4-3200 en doble canal: 3200 × 8 × 2 = 51,2 GB/s. DDR5-5600 en doble canal: 89,6 GB/s.
- **VRAM:** (bus en bits ÷ 8) × velocidad en Gbps (gigabits por segundo). Un bus de 128 bits a 18 Gbps da 288 GB/s. Uno de 256 bits a 21 Gbps da 672 GB/s.

Si la VRAM de una tarjeta dedicada se llena, la GPU recurre a la RAM del sistema por PCIe y el rendimiento cae notablemente.

## 7. Ranuras de expansión

| Ranura | Uso | Nota |
| --- | --- | --- |
| AGP (Accelerated Graphics Port) | Años 90 y 2000 | Ya desaparecida (hasta ≈ 2 GB/s en 8x) |
| PCIe (PCI Express) x16 | Estándar actual de sobremesa | Retrocompatible entre versiones |
| x8 o x4 eléctrico | Ranura x16 física con menos carriles | Menos ancho de banda |
| M.2 (formato compacto de ranura), OCuLink, Thunderbolt | Gráficas externas (eGPU, GPU externa) y mini PC | Limitado a x4 |
| Portátiles | GPU soldada a la placa | No se puede cambiar |

Ancho de banda aproximado de PCIe por sentido:

| Versión | x4 | x8 | x16 |
| --- | --- | --- | --- |
| PCIe 3.0 | ≈ 3,9 GB/s | ≈ 7,9 GB/s | ≈ 15,8 GB/s |
| PCIe 4.0 | ≈ 7,9 GB/s | ≈ 15,8 GB/s | ≈ 31,5 GB/s |
| PCIe 5.0 | ≈ 15,8 GB/s | ≈ 31,5 GB/s | ≈ 63 GB/s |

PCIe es retrocompatible: una tarjeta 4.0 funciona en una ranura 3.0, pero con menos ancho de banda. Una ranura x16 física puede estar cableada eléctricamente como x8 o x4, y conviene comprobarlo en el manual de la placa.

## 8. Alimentación de la tarjeta

- Ranura PCIe: hasta 75 W.
- Conector de 6 pines: 75 W.
- Conector de 8 pines: 150 W.
- 12VHPWR (12 V High Power) / 12V-2x6: hasta 600 W, en las gamas más altas.

Al elegir una dedicada hay que revisar que la fuente tenga la potencia y los conectores necesarios.

## 9. Cómo comprobar la GPU en Windows 11

- **Administrador de tareas › Rendimiento › GPU:** modelo, memoria de GPU dedicada y memoria de GPU compartida.
- **dxdiag:** modelo de la gráfica y versión del controlador.
- **GPU-Z o HWiNFO:** sensores, versión y carriles PCIe, cantidad y tipo de VRAM.

## 10. Glosario

- **API gráfica (Application Programming Interface):** conjunto de funciones (DirectX, Vulkan, OpenGL) con el que los programas piden dibujar a la GPU.
- **APU (Accelerated Processing Unit):** nombre que da AMD a sus procesadores con gráficos integrados.
- **BIOS (Basic Input/Output System):** firmware de la placa base; en él se puede fijar la memoria reservada a la iGPU.
- **CPU (Central Processing Unit):** unidad central de procesamiento, el procesador general del equipo.
- **Cuello de botella:** componente que limita el rendimiento del conjunto.
- **DDR (Double Data Rate):** tipo de memoria del sistema.
- **dGPU / iGPU:** GPU dedicada (discrete GPU) / GPU integrada (integrated GPU).
- **DisplayPort (DP):** conector digital de imagen y sonido, habitual en monitores de PC.
- **eGPU (external GPU):** gráfica externa conectada por Thunderbolt u OCuLink.
- **GDDR (Graphics Double Data Rate):** tipo de memoria diseñado para gráficas.
- **GPGPU (General-Purpose computing on GPU):** uso de la GPU para cálculo general, no solo gráfico.
- **GPU (Graphics Processing Unit):** unidad de procesamiento gráfico.
- **HDMI (High-Definition Multimedia Interface):** conector digital de imagen y sonido, habitual en televisores y consolas.
- **MST (Multi-Stream Transport):** función de DisplayPort que permite encadenar varios monitores.
- **PCIe (PCI Express):** bus de expansión de alta velocidad formado por carriles (x1, x4, x8, x16).
- **ROP (Render Output Unit):** unidad que compone el píxel final.
- **TDP (Thermal Design Power):** calor máximo que genera el chip, que condiciona la refrigeración.
- **TMU (Texture Mapping Unit):** unidad que aplica las texturas.
- **VRAM (Video RAM):** memoria propia de la tarjeta gráfica.
- **VRM (Voltage Regulator Module):** reguladores que dan la tensión estable a la GPU.

## 11. Revisión de conceptos

1. ¿Qué memoria usa una gráfica integrada?
2. ¿Qué ranura es la estándar actual para una gráfica dedicada de sobremesa?
3. ¿Qué ocurre si se llena la VRAM?
4. ¿Qué ventaja da el doble canal a una iGPU?
5. ¿Cuánta energía suministra un conector de 8 pines?
6. ¿Qué es un cuello de botella entre CPU y GPU?
7. ¿Qué significa VRAM?
8. Sobre HDMI y DisplayPort, ¿qué tienen en común y en qué se diferencian?
9. ¿Qué ancho de banda tiene una gráfica con bus de 128 bits y memoria a 18 Gbps?
10. ¿Qué ancho de banda aproximado ofrece PCIe 4.0 x16 por sentido?
<!--
**Soluciones:** 1) La RAM del sistema. 2) PCI Express x16. 3) La GPU usa la RAM del sistema por PCIe y el rendimiento cae. 4) Duplica el ancho de banda de la RAM. 5) 150 W. 6) La CPU no prepara los datos a tiempo y la GPU espera. 7) Video RAM: la memoria propia de la tarjeta gráfica. 8) Los dos llevan imagen y sonido digitales por un solo cable; HDMI es lo habitual en televisores y DisplayPort en monitores de PC, y este último permite encadenar monitores (MST). 9) (128 ÷ 8) × 18 = 288 GB/s. 10) ≈ 32 GB/s.
-->
