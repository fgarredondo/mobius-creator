# Mobius Creator | Decisiones de diseño

## Propósito

Este documento registra decisiones de diseño importantes, alternativas consideradas y los motivos de cada elección. Una decisión justificada no es necesariamente una solución validada. Las decisiones pueden revisarse a medida que avanzan las pruebas.

## Estado de las decisiones

- **Propuesta:** Solución elegida a partir de una hipótesis técnica, todavía sin validar.
- **En validación:** Solución en desarrollo o evaluación frente a sus requisitos.
- **Validada:** Solución que ha demostrado cumplir criterios definidos, únicamente en las condiciones ensayadas.

## 1. Diseño mecánico y calibración Delta de Klipper

**Enfoque elegido:** Priorizar repetibilidad mecánica y estabilidad estructural, utilizando la calibración Delta de Klipper para compensar desviaciones geométricas compatibles.
**Estado:** Propuesta.

Klipper permite calibrar posiciones de finales de carrera, ángulos de las torres, radio Delta y longitudes de brazos.

La hipótesis es que pequeñas desviaciones geométricas constantes pueden compensarse mediante firmware, evitando exigir precisión mecánica excesiva donde aporta pocos beneficios prácticos.

El esfuerzo mecánico debe centrarse en rigidez, uniones estables, holguras mínimas y movimiento repetible. La calibración no corrige de forma fiable deformaciones impredecibles, juegos mecánicos o posicionamientos inconsistentes. Los límites aceptables deben determinarse mediante ensayos.

## 2. Sistema de movimiento lineal

**Elegido:** Varillas de acero endurecidas, rectificadas y pulidas, con precarga regulable de rodamientos.
**Alternativa:** Guías lineales MGN.
**Estado:** En validación.

Las MGN no se descartaron por considerarlas técnicamente inferiores. Influyeron la calidad incierta de opciones genéricas económicas, el coste de marcas como HIWIN, la falta de longitudes suficientes en kits disponibles y los plazos y costes de proveedores industriales.

La solución de varillas busca mejorar disponibilidad, reemplazo y mantenimiento. Todavía deben validarse alineación, rigidez, estabilidad de precarga y rendimiento del movimiento.

## 3. Precarga regulable de rodamientos

**Elegido:** Mecanismo de carro con regulación excéntrica.
**Estado:** En validación.

El diseño busca separar la regulación de la precarga de la fijación final, evitando que el ajuste cambie al apretar. Agrega componentes y puede ser sensible a deformaciones del carro. La repetibilidad y estabilidad del ajuste deben comprobarse.

## 4. Tensores de correa y poleas

**Elegido:** Tensor de dos piezas impresas, con posicionamiento y fijación separados, y dos rodamientos estándar con brida enfrentados formando la polea.
**Alternativa:** Polea dentada específica con rodamientos miniatura.
**Estado:** En validación.

El tensor se monta en el perfil 2020. Una corredera inclinada (aproximadamente 30° en el diseño actual) posiciona la polea para regular la tensión; después se fijan por separado el eje y la corredera. Se busca regular de manera controlada sin depender del apriete para establecer la posición.

Los dos rodamientos con brida permiten utilizar componentes estándar reemplazables. Deben probarse el guiado de la correa, las cargas, la retención de tensión y la repetibilidad del ajuste.

## 5. Chapas estructurales y mecanismos expuestos

**Elegido:** Chapas de aluminio funcionales con algunos mecanismos expuestos.
**Alternativa:** Exponer completamente el reticulado estructural interno.
**Estado:** Propuesta.

Cuatro chapas diferentes de aluminio de 2 mm cortadas por CNC buscan establecer distancias constantes entre agujeros y alineación paralela entre módulos de la base, reduciendo la acumulación de tolerancias de piezas impresas. También refuerzan la base, protegen la electrónica y aportan un acabado exterior coherente. Las chapas superiores incorporan aberturas para inspección de la electrónica.

Los recortes siguen el reticulado subyacente y dejan expuesta la polea del motor, sin añadir cortes puramente decorativos. La contribución estructural y los beneficios prácticos deben verificarse.

## 6. Materiales y acabados

**Orientación actual:** Piezas estructurales impresas en azul cobalto con textura; carros y ajustes con superficies lisas; perfiles de aluminio anodizado natural; chapas sin tratamiento decorativo adicional.
**Estado:** Propuesta.

Los acabados se eligen según la función y la claridad visual. Las texturas no deben interferir con superficies de contacto, ajustes o inspección. Las elecciones finales dependen de la fabricación y las pruebas de uso.

## 7. Materiales de los brazos Delta

**Alternativas consideradas:**
- Tubos de aluminio: 10 mm de diámetro exterior y 8 mm interior.
- Tubos de fibra de carbono: 8 mm exterior y 6 mm interior.

**Estado:** Propuesta. Todavía no hay material seleccionado definitivamente.

La hipótesis es que el aluminio aumenta la masa móvil, pero podría simplificar y mejorar la repetibilidad de la fijación de rótulas mediante insertos roscados sujetos mecánicamente. La fibra de carbono podría reducir la masa móvil, aunque requerir un método de unión más exigente.

Deben compararse masa, rigidez, fiabilidad de las uniones, repetibilidad del montaje, coste y fabricación. Estas ventajas y desventajas todavía no se han demostrado en ensayos comparativos.

## 8. Perfiles de longitud estándar

**Elegido:** Conservar perfiles comerciales de 1 m en lugar de cortarlos únicamente para alcanzar dimensiones ideales.
**Alternativa:** Longitudes cortadas a medida para optimizar la geometría.
**Estado:** Propuesta.

La decisión prioriza abastecimiento, sustitución y facilidad de montaje frente a una dimensión nominalmente perfecta. Queda por evaluar su efecto en las dimensiones finales, el montaje y el aprovechamiento del material.

## Nota final

Este registro explica por qué se consideran las soluciones, no pretende presentarlas como demostradas. Cada decisión deberá actualizarse con criterios de evaluación y evidencia experimental, incluidos los motivos para descartar alternativas.

[English version](DESIGN_DECISIONS.md)
