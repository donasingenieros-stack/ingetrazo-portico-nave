# Acero: nave de pórticos — extensión para IngeTrazo

Genera en [IngeTrazo](https://ingetrazo.com) una nave industrial de pórticos
metálicos a dos aguas, paramétrica y editable.

![Nave generada con Pórtico de nave 1.2](captura.webp)

## Contenido del modelo

- Pilares y dinteles con perfiles europeos IPE, HEA y HEB.
- Dintel opcionalmente distinto en los pórticos extremos (primero y último).
- Alturas de alero independientes en cada fachada: la pendiente es común y la
  cumbrera se desplaza hacia la fachada más alta.
- Cartelas de alero y de cumbrera (alma y ala inferior en chapa).
- Correas C o Z conformadas, o IPE, repartidas por faldón con una separación
  máxima.
- Canalón en U apoyado sobre el dintel, junto al ala interior del pilar.
- Puente grúa opcional: ménsulas en los pilares y viga carril, con aviso de
  interferencia con el dintel y la cartela.
- Cruces de San Andrés en redondo macizo, en cubierta y en fachadas
  laterales, en los vanos extremos o en todos.
- Fachadas de paneles de hormigón en las cuatro fachadas, cada una con su
  altura de fachada y su altura de placa. Piñones (pórticos primero y último):
  perfil U (UPE o UPN) en las esquinas, con el alma enrasada con la cara
  exterior del pilar, y perfiles HEA, HEB o IPE intermedios por delante del
  pórtico. Laterales: paneles de pilar a pilar dentro de la H del pilar.
  Medición de paneles (unidades, m² y m³) por fachada.

- Huecos en las placas de fachada: puertas basculantes, puertas correderas
  (colgadas por el exterior con su guía) y ventanas, definidas en una tabla
  con fachada, posición, ancho, alto y alféizar. Las placas se recortan y el
  hueco lleva su carpintería. Avisos si el hueco coincide con un perfil o con
  un vano arriostrado.
- Cubierta de panel sándwich sobre las correas, en módulos del ancho útil
  indicado, con entrega en el canalón y vuelo sobre los piñones.
- Medición de cerramientos y carpinterías: placas de hormigón descontados los
  huecos, puertas y ventanas por tipo y medida, y panel de cubierta.

Cada pórtico es un componente: los interiores comparten una definición y los
extremos otra (una sola si el dintel es el mismo). Dentro de ellos, pilares,
dinteles, cartelas y ménsulas son también componentes. Las piezas llevan
etiquetas (Estructura, Correas, Canalones, Puente grúa, Arriostramientos,
Fachada perfiles, Fachada paneles) y
clase BIM (IfcColumn, IfcBeam, IfcMember, IfcWall), de modo que la exportación IFC
sale clasificada.

Interfaz en español e inglés: el idioma se elige en el cuadro de parámetros y
se conserva para las sesiones siguientes.

Los parámetros se guardan en la nave, dentro del `.igz`: **Editar nave…** la
regenera en el mismo lugar aunque se haya movido o girado, en un solo paso de
deshacer. **Medición de acero…** da la tabla de pesos por elemento y la copia
al portapapeles para Excel.

## Instalación

1. En IngeTrazo: **Extensiones ▸ Abrir carpeta de complementos**
   (Windows: `%APPDATA%\ingetrazo\plugins\`; Linux:
   `~/.local/share/ingetrazo/plugins/`).
2. Copie `portico_nave.py` en esa carpeta y reinicie IngeTrazo.
3. Órdenes en **Extensiones ▸ Acero: nave de pórticos** y en el menú contextual de una
   nave seleccionada.

También puede instalarse desde **Extensiones ▸ Gestionar extensiones…** una
vez publicada en el catálogo.

## Convenios

- Luz: distancia entre caras exteriores de pilares.
- Altura de alero: cota de la cara superior del dintel en la cara exterior del
  pilar, en cada fachada.
- Unión pilar–dintel: el pilar sube 5 cm (ajustable) sobre la cara superior
  del dintel y el dintel arranca en la cara interior del pilar.
- Correas: la primera, a la distancia indicada del extremo del dintel (cara
  interior del pilar) hasta el borde de la correa; la última, a la distancia
  indicada de la cumbrera hasta su borde.
- Cruces de fachada en el plano del eje de pilares; cruces de cubierta en un
  plano paralelo al faldón, bajo la cara superior del dintel.
- Cota de ménsula: cara superior (apoyo de la viga carril). Vuelo: de la cara
  interior del pilar al eje de la viga carril.
- Pesos nominales de catálogo, sin uniones, placas ni rigidizadores.

El modelo es geométrico: no sustituye al cálculo estructural (CTE DB SE-A /
EN 1993-1-1).

Probada con IngeTrazo 0.6.2.1. La API de extensiones de IngeTrazo no es aún
estable (serie 0.x).

## Historial de versiones

- **1.9** — «Verificar piezas con el cursor»: al pasar el ratón por una pieza
  de la nave se ven su nombre, clase IFC, perfil y medidas de la sección,
  longitud, peso por metro y peso (en paneles y otras piezas, peso por
  volumen y medidas). Las piezas guardan sus características al generarse
  (30 de noviembre de 2026). Apertura (%) también en las puertas correderas:
  la hoja corre por la guía superior hacia el lado libre (0 = cerrada,
  100 = abierta del todo) (1 de diciembre de 2026). Autoría a nombre de
  Donas-Engineers.
- **1.8.1** — Autoría a nombre de Donas Ingenieros (30 de noviembre de 2026).
- **1.8** — Clave interna fija «portico_nave» (antes salía del nombre del
  archivo y, instalada desde el catálogo, era «__init__»). Las naves, los
  últimos parámetros y el idioma guardados con la clave antigua se siguen
  leyendo, y la nave pasa a la clave nueva al editarla.
- **1.7** — Opciones propias de cada hueco: apertura y puerta de paso de
  hombre en cada basculante, barrotes en cada ventana. Chapa tipo Pegaso con
  nervios verticales y puerta de paso centrada en la hoja. La rueda del ratón
  tampoco modifica los valores dentro del campo de texto.
- **1.6** — Modelo de cada hueco: ventana corredera, practicable de 1 o 2
  hojas, oscilobatiente, abatible de eje superior o fija; puerta basculante
  no desbordante (abierta, la hoja queda entera dentro, horizontal bajo el
  dintel) o desbordante. Los valores solo cambian con las flechas o el
  teclado (no con la rueda del ratón) y se aplican al pulsar Intro o salir
  del campo.
- **1.5** — Fachadas en peto por encima del alero; cubierta hasta la cara
  interior de la placa del piñón; vista previa en tiempo real y panel lateral
  de nave; puerta basculante de chapa tipo Pegaso con apertura regulable y
  puerta de paso de hombre; puerta peatonal.
- **1.4** — Huecos en las placas (puerta basculante, corredera y ventana) y
  cubierta de panel sándwich.
- **1.3** — Nombre «Acero: nave de pórticos».
- **1.2** — Fachadas de paneles en las cuatro fachadas, perfiles U de
  esquina, canalón sobre el dintel y correas referidas al extremo del dintel.
- **1.1** — Cruces de San Andrés, aleros distintos, interfaz en inglés y
  dintel de pórticos extremos.
- **1.0** — Primera versión publicada.

La versión instalada figura en el título del cuadro de parámetros, del
panel lateral y de la medición, y en el Explorador al seleccionar la nave.

## Licencia

GPL-3.0-or-later. © 2026 Donas-Engineers.
