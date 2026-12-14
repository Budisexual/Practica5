# Práctica 05 – Optimización de escenas en Unreal Engine 5

## 1. Información del proyecto

- **Entorno de FAB:** 70s Mafia Barn Asset Pack. Creador: Barsh
- **Enlace:** [70s Mafia Barn Asset Pack – FAB](https://www.fab.com/listings/ceb47361-d9c7-4c6c-a1ca-7755680bfb98)

## 2. Mediciones de rendimiento: antes y después
Antes:
https://universidaddeburgos-my.sharepoint.com/:i:/g/personal/hti1001_alu_ubu_es/IQACo851kUviS5DU-OgXn7quAX3NjV_lDDJmvYfOHDOBmJM?e=LYJtBt

Después:
https://universidaddeburgos-my.sharepoint.com/:i:/g/personal/hti1001_alu_ubu_es/IQBqBN2plGlhT4sFjMPDwG5MAXXCIE-d5dQYXRbOKhH20J4?e=EHZPI7


## 3. Técnicas de optimización aplicadas

### 3.1. Iluminación bakeada

Se preparó el proyecto para utilizar iluminación estática precalculada:

- Se habilitó **Allow Static Lighting** en Project Settings.
- Se desactivó Lumen estableciendo **Dynamic Global Illumination Method** y **Reflection Method** en `None`.
- Se revisó la movilidad de las luces: las que no necesitan cambiar durante la ejecución se configuraron como `Static`; las que requieren conservar algún comportamiento dinámico se mantuvieron como `Stationary`.
- Se añadió un **Lightmass Importance Volume** para delimitar la zona del granero en la que se concentra el cálculo de iluminación.
- Se revisaron las UVs de lightmap de las mallas y se ajustó su resolución según su tamaño e importancia visual.
- Se calculó la iluminación primero en calidad de prueba y después en calidad final mediante **Build Lighting Only**.


### 3.2. Optimización de texturas

Se revisaron las texturas del entorno para localizar las que tenían mayor consumo de memoria y ajustar su resolución según su importancia en pantalla.

- Se consultaron las estadísticas de texturas y se ordenaron por consumo de memoria.
- Se utilizó **Maximum Texture Size** y/o **LOD Bias** para limitar la resolución de las texturas seleccionadas.
- Se agruparon las texturas según la importancia de los objetos: elementos principales, objetos secundarios y decoración pequeña.
- Se revisaron los ajustes de compresión: `Default` para texturas de color, `Normalmap` para mapas normales y `Masks` para texturas de máscaras empaquetadas, cuando correspondía.
- Se comprobó que las dimensiones de las texturas fueran adecuadas y que la reducción no produjera una pérdida visual apreciable desde el punto de vista de juego.

**Resoluciones aplicadas:**

| Tipo de recurso | Resolución máxima aplicada |
|---|---:|
| Elementos principales | [2048] |
| Objetos secundarios | [1024] |
| Decoración pequeña o lejana | [512] |



### 3.3. Reducción de Draw Calls

Se revisó la distribución de los objetos estáticos del granero para reducir llamadas de dibujo sin fusionar indiscriminadamente toda la escena.

- Se identificaron grupos de mallas estáticas cercanas que aparecen juntas y se pueden tratar como una unidad.
- Se utilizó **Merge Actors** para fusionar los grupos seleccionados.
- Para objetos repetidos que comparten la misma Static Mesh, se utilizaron instancias (`Instanced Static Mesh` o `Hierarchical Instanced Static Mesh`) cuando correspondía.
- Se revisaron las ranuras de materiales de las mallas fusionadas para evitar un número innecesario de secciones/materiales.
- Se mantuvieron separadas las zonas que conviene que Unreal pueda descartar cuando no están visibles.

### 3.4. Configuración de LODs

Se prepararon las mallas del entorno para utilizar niveles de detalle tradicionales y reducir la geometría mostrada cuando los objetos ocupan una parte menor de la pantalla.

- Se desactivó **Nanite** en las Static Meshes del entorno seleccionadas para esta optimización.
- Se generaron LODs mediante la configuración de `Number of LODs` y/o la asignación de grupos de LOD apropiados.
- Se priorizaron las mallas con mayor número de triángulos y los objetos que aparecen repetidos.
- Se revisaron los valores de **Screen Size** para que los cambios entre niveles de detalle se produzcan progresivamente y resulten poco visibles.
- Se comprobó el comportamiento en el nivel mediante el modo de visualización **Level of Detail Coloration**.
