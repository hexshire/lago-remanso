# Lago Remanso

Juego de pesca en 3D por la Argentina. Empezás en un muelle del Lago Traful y, a medida que subís de nivel, abrís nuevos lugares en el mapa: una laguna pampeana, la escollera de Mar del Plata, los esteros del Iberá, el río Chimehuín frente al volcán Lanín y el Río Grande en Tierra del Fuego. Cada lugar tiene su escena, sus peces y su leyenda. Y dicen que hay un lago que no figura en ningún mapa.

**Jugar:** https://hexshire.github.io/lago-remanso/

## Cómo se juega

1. **Lanzá:** mantené apretado (click o Espacio) para cargar el lance y soltá. Con el mouse apuntás. Cuanto más lejos tirás, más profundo es el agua y más raros son los peces.
2. **Clavá el anzuelo:** cuando aparece el **!**, hacé click enseguida. Si tardás, el pez se va.
3. **Peleá:** mantené apretado para subir la zona verde y soltá para que baje. Mantené al pez adentro hasta llenar el medidor. Si nunca sale de la zona, la pesca es **perfecta** y sube la calidad.
4. **Vendé y mejorá:** lo que pescás va a la conservadora. Vendelo y comprá cañas, equipo y carnadas.
5. **Viajá:** en el mapa ves qué lugares se abren con tu nivel. El pasaje se paga una sola vez y llegás a la mañana siguiente.

### Lugares, equipo y bestiario

| Lugar | Qué se descubre ahí |
|---|---|
| Lago Traful (Neuquén) | Lombriz y equipo de mosca |
| Laguna de Chascomús (Buenos Aires) | Línea de flote y mojarra viva |
| Mar del Plata (Buenos Aires) | Línea de fondo y calamar |
| Esteros del Iberá (Corrientes) | Cable de acero, equipo pesado y morena viva |
| Río Chimehuín (Neuquén) | Caja de streamers |
| Río Grande (Tierra del Fuego) | Caña spey |

Con lo que descubrís en cada lugar podés volver a los anteriores y pescar especies que antes no picaban: el pejerrey necesita línea de flote, la tararira corta la línea común si no tenés cable de acero, el salmón encerrado del Traful solo persigue streamers. La **bitácora** tiene una pestaña por lugar y te dice qué te falta para cada especie. Si completás un lugar, ganás su **sello**.

### Pesca con mosca

1. **Falsos lances:** mantené apretado y la caña va y viene; cada ida y vuelta suma línea. Soltá con el marcador en la zona verde y la mosca se posa suave. Si soltás fuera de tiempo, cae de golpe y espanta a los peces.
2. **En lagos, lagunas y el mar:** recogé a tirones parejos. Un pez empieza a seguir la mosca y ves su sombra. Si apurás se asusta; si parás mucho pierde interés.
3. **En los ríos:** la mosca deriva con la corriente. Si el pez solo la mira y tirás, se asusta. Esperá el **!**.

| Control | Qué hace |
|---|---|
| Mantener click o Espacio | Cargar el lance / subir la zona verde / falsos lances |
| Mouse o ← → | Apuntar |
| Click o Espacio | Clavar el anzuelo, recoger a tirones |
| N / T / B / P | Conservadora, tienda, bitácora y mapa |
| C | Cambiar carnada |
| M | Cambiar entre spinning y mosca |
| H | Cómo se juega |
| Esc | Cerrar el panel |

En celular, mantené el dedo apretado sobre el agua.

## Qué tiene

- **Siete lugares** con escena propia: lago de montaña con bosque, laguna pampeana con juncales y eucaliptos, mar con oleaje, escollera, faro y ciudad, río ancho color té con palmeras, camalotes y carpinchos, río de montaña con álamos y el volcán Lanín, y la estepa fueguina con estancia, molino y ovejas.
- **Agua en 3D** con reflejo real, corriente en los ríos, oleaje en el mar, espuma en las orillas y gotas de lluvia.
- **Ciclo de día y noche**, clima propio de cada lugar y **cuatro estaciones** de cinco días.
- **Más de cincuenta especies**, la mayoría reales, cada una con su lugar, su zona, su horario, su estación, su clima y lo que hace falta para pescarla. Cada lugar tiene una leyenda.
- **Minijuego de pesca** con cinco formas de moverse según el pez, cofres y calidad común, fina o excelente.
- **Sonido sintetizado** de cada lugar: gaviotas y olas en Mar del Plata, teros y benteveos en la laguna, chajás y ranas en el Iberá, caiquenes y viento en Tierra del Fuego.
- La partida se guarda sola en el navegador.

## Técnica

Todo está en un solo `index.html` con [Three.js](https://threejs.org/) r128. El terreno, la vegetación, los peces y los sonidos se generan por código: no hay imágenes ni audios externos. Cada lugar arma y desarma su propio mundo al viajar. El agua usa un render del reflejo a una textura con un plano de recorte oblicuo y un mapa de profundidad para la orilla.

Para jugarlo local, abrí `index.html` en el navegador (necesita internet para cargar Three.js y las fuentes).

## Licencia

MIT. Ver [LICENSE](LICENSE).
