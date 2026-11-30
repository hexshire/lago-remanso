# Lago Remanso

Juego de pesca tranquilo en un lago de montaña en 3D. Lanzás desde el muelle, esperás la picada y le ganás al pez en una barra donde tenés que mantenerlo dentro de tu zona. El lago cambia con la hora, el clima y las estaciones, y cada especie tiene su momento.

**Jugar:** https://hexshire.github.io/lago-remanso/

## Cómo se juega

1. **Lanzá:** mantené apretado (click o Espacio) para cargar el lance y soltá. Con el mouse apuntás a izquierda o derecha. Cuanto más lejos tirás, más profundo es el agua y más raros son los peces.
2. **Clavá el anzuelo:** cuando aparece el **!** sobre la boya, hacé click enseguida. Si tardás, el pez se va.
3. **Peleá:** mantené apretado para subir la zona verde y soltá para que baje. Mantené al pez adentro hasta llenar el medidor. Si nunca sale de la zona, la pesca es **perfecta** y sube la calidad.
4. **Vendé y mejorá:** lo que pescás va a la nevera. Vendelo y comprá cañas, accesorios y carnada en la tienda.

### Pesca con mosca

Con el equipo de mosca de la tienda (después cambiás de caña con la tecla M):

1. **Falsos lances:** mantené apretado y la caña va y viene; cada ida y vuelta suma línea. Soltá cuando el marcador llega a la zona verde y la mosca se posa suave. Si soltás fuera de tiempo, cae de golpe y espanta a los peces. Si seguís de más, la línea se enreda.
2. **Recogé a tirones:** cada toque (click o Espacio) es un tirón que acerca la mosca. Con tirones parejos, ni muy rápidos ni muy lentos, un pez empieza a seguirla y ves su sombra detrás. Si recogés muy rápido se asusta; si parás mucho pierde interés. Si la mosca llega al muelle sin picada, volvés a lanzar.
3. **Clavá:** cuando la muerde aparece el **!**; el siguiente toque clava el anzuelo.
4. **Pelea:** la zona es más chica pero más ágil, el pez sale más rápido y la calidad sube más.

Tres especies solo pican con mosca: el tímalo, la trucha marrón y la trucha dorada.

| Control | Qué hace |
|---|---|
| Mantener click o Espacio | Cargar el lance / subir la zona verde |
| Mouse o ← → | Apuntar |
| Click o Espacio con el **!** | Clavar el anzuelo |
| N / T / B | Nevera, tienda y bitácora |
| C | Cambiar carnada |
| M | Cambiar entre spinning y mosca |
| H | Cómo se juega |
| Esc | Cerrar el panel |

En celular, mantené el dedo apretado sobre el lago.

## Qué tiene

- **Lago en 3D** con reflejo real del cielo, los árboles y las montañas, ondas que se mueven, sombras y espuma en la orilla.
- **Ciclo de día y noche** de las 06:00 a las 02:00: amanecer, atardecer, estrellas, luna, el farol del muelle y la cabaña con la luz encendida.
- **Clima:** despejado, nublado y lluvia con gotas sobre el agua. En invierno nieva.
- **Cuatro estaciones** de cinco días cada una, que cambian el paisaje: flores en primavera, hojas naranjas en otoño, nieve y árboles pelados en invierno.
- **21 especies** con su zona (orilla, aguas medias, aguas profundas), su horario, su estación y su clima, más alguna bota vieja o una botella con nota. Algunas brillan de noche y hay una leyenda que solo pica con lluvia y a pescadores de nivel 6.
- **Minijuego de pesca** con cinco formas de moverse según el pez (calmo, mixto, nervioso, de fondo y de superficie), cofres con premios y calidad común, fina o excelente.
- **Pesca con mosca:** falsos lances con ritmo, recogida a tirones, peces que siguen la mosca y especies propias.
- **Progreso:** cuatro cañas que llegan más lejos y agrandan la zona, equipo de mosca, accesorios (cascabel, boya de corcho, imán de tesoros, anzuelo afilado), dos carnadas, niveles del 1 al 10 y una bitácora con pistas de cada especie.
- **Sonido sintetizado:** agua, lluvia, grillos, una música suave que se arma sola y pájaros con ocho cantos distintos que suenan de un lado u otro: coro al amanecer, menos al mediodía, casi nada en invierno o con lluvia, y una lechuza de noche.
- La partida se guarda sola en el navegador.

## Técnica

Todo está en un solo `index.html` con [Three.js](https://threejs.org/) r128. El terreno, los árboles, los peces y los sonidos se generan por código: no hay imágenes ni audios externos. El agua usa un render del reflejo a una textura con un plano de recorte oblicuo, y un mapa de profundidad para el color de la orilla.

Para jugarlo local, abrí `index.html` en el navegador (necesita internet para cargar Three.js y las fuentes).

## Licencia

MIT. Ver [LICENSE](LICENSE).
