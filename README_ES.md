# Mobius Creator

[English version](README.md)

**Una impresora 3D Delta experimental, diseñada con foco en la reparabilidad, la fabricación accesible y una ingeniería mecánica cuidadosamente fundamentada.**

> **Estado actual:** Desarrollo y prototipado activo. Todavía no existe una versión liberada para fabricación.

![Estructura principal de Mobius Creator](images/renders/estructura%20principal.png)

## El proyecto

Mobius Creator es un proyecto de impresora 3D Delta de gran formato desarrollado en Argentina. Su objetivo no es simplemente reunir determinados componentes, sino explorar cómo pueden convivir el rendimiento, la facilidad de mantenimiento, la accesibilidad y el diseño industrial en una máquina reproducible.

Se priorizan los componentes estándar reemplazables, los procesos de fabricación prácticos y los mecanismos que puedan comprenderse, regularse y repararse. La disponibilidad importa: una pieza teóricamente ideal no siempre es la mejor elección si resulta difícil conseguirla o sustituirla.

Este enfoque también responde a la incertidumbre del comercio internacional y a los cambios en las políticas económicas y de importación de algunos países. No hay garantías de que una máquina, un repuesto propietario o un componente importado siga disponible con el paso del tiempo. Utilizar piezas estándar, intercambiables y fabricables localmente busca reducir esa dependencia y facilitar el mantenimiento de la máquina incluso cuando cambian las condiciones de abastecimiento.

El diseño sigue evolucionando. Las soluciones mecánicas, dimensiones y elecciones de componentes son hipótesis por comprobar, no afirmaciones definitivas sobre el rendimiento. Está prevista la publicación abierta de los archivos editables de diseño y fabricación cuando exista una configuración suficientemente estable, documentada y validada.

## ¿Por qué Delta?

La cinemática Delta ofrece una combinación atractiva de mecanismos repetidos y movimiento expresivo. Tres torres similares permiten compartir diseños, procesos de fabricación, repuestos y mejoras, en lugar de multiplicar conjuntos diferentes.

También hay una razón personal: desde que conocí las impresoras Delta me fascinaron sus movimientos fluidos, casi hipnóticos. Mobius Creator reúne ese interés con un desafío práctico de ingeniería.

<img width="3300" height="2550" alt="base_exploted" src="https://github.com/user-attachments/assets/f14d4419-6522-4f9f-90b8-c1aaa65ab211" />

## Enfoque de diseño

Mobius Creator busca equilibrar el rendimiento mecánico con la fabricación práctica, la disponibilidad de piezas, la reparabilidad y un diseño funcional claro. Combina impresión 3D, fabricación CNC y componentes estándar donde cada alternativa tiene sentido, sin depender de un único proceso.

Una distinción fundamental es la que existe entre **una mecánica estable y repetible** y **pequeñas desviaciones geométricas que pueden calibrarse**. Las decisiones y concesiones técnicas, incluidas las alternativas descartadas, se documentan por separado:

- [Principios de diseño](DESIGN_PRINCIPLES_ES.md) | [Design Principles](DESIGN_PRINCIPLES.md)
- [Decisiones de diseño](DESIGN_DECISIONS_ES.md) | [Design Decisions](DESIGN_DECISIONS.md)

![Tensor de correa](images/renders/tensor%20posicionado.png)

![Carro](images/renders/carro%20lado%20ruedas.png)

## Qué se está desarrollando

El concepto actual es una impresora Delta de gran formato con un objetivo aproximado de **350 mm de diámetro de impresión** y **al menos 350 mm de altura**, con **Klipper** como firmware previsto. Son objetivos de desarrollo, no especificaciones validadas.

El trabajo actual se concentra en la estructura de las torres y la base, los carros regulables, los tensores de correa, los brazos Delta y un efector compacto y fácil de mantener. La electrónica y los componentes de movimiento y extrusión pueden cambiar durante el prototipado.

En lugar de publicar cifras de velocidad o precisión sin comprobar, se documentarán resultados medidos cuando existan ensayos reproducibles.

## Estado del desarrollo y próximos pasos

La arquitectura y los diseños mecánicos preliminares están desarrollados, y el tensor de correa pasó por pruebas iniciales. La primera máquina completa **todavía no es una construcción validada**.

Las prioridades inmediatas son completar y montar el prototipo mecánico, fabricar y medir los brazos, y evaluar el movimiento de los carros, la tensión de las correas, la alineación y la rigidez. Después seguirán la integración electrónica y la configuración de Klipper, hasta llegar a las primeras pruebas de movimiento e impresión.

Antes de publicar una versión reproducible harán falta resultados documentados sobre repetibilidad de posicionamiento, precisión dimensional, estabilidad del movimiento, comportamiento térmico y mantenimiento. Los problemas conocidos y las alternativas fallidas también merecen quedar registrados.

Una futura versión incluirá lista de materiales, archivos editables de fabricación identificados por versión, instrucciones de montaje y resultados de validación. Hasta entonces, el contenido del repositorio debe considerarse material de desarrollo y no instrucciones listas para construir.

## Imágenes del desarrollo

### Soporte superior de la torre

![Soporte superior de la torre](images/prototipo/soporte%20superior%20torre.JPG)

### Detalle del carro

![Detalle del carro](images/prototipo/detalle%20carro.JPG)

## Participación

Son bienvenidos los comentarios sobre disponibilidad de componentes en Argentina, métodos alternativos de fabricación, reparabilidad, riesgos mecánicos y métodos de medición. El proyecto todavía no está en etapa de construcción pública; se prevén instrucciones formales para contribuir con la primera versión experimental reproducible.

## Licencias y marca

Todavía no se han definido las licencias de los diseños mecánicos, la electrónica, el software y la documentación. Salvo indicación expresa, publicar contenidos en este repositorio no concede permiso para reproducir, modificar, fabricar, distribuir o comercializar los archivos o diseños. Las licencias se anunciarán antes de la primera versión abierta y reproducible.

**Mobius Creator** es una marca registrada en Argentina. El nombre, el logotipo y otros elementos identificatorios no estarán incluidos automáticamente en futuras licencias abiertas. La autorización para utilizar los diseños no implicará autorización para comercializar productos bajo la marca Mobius Creator.

## Advertencia de seguridad

Este proyecto incluye mecanismos móviles, elementos calefaccionados, conexiones eléctricas y sistemas experimentales sin validar. Los archivos y prototipos no deben considerarse diseños terminados o listos para producción. Antes de fabricar o modificar piezas, verificá versiones, dimensiones, materiales, compatibilidad y problemas conocidos. No dejes un prototipo experimental funcionando sin supervisión.
