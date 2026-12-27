<!-- DOCTOC SKIP -->

<p><picture><source media="(max-width: 860px)" srcset=".github/img/portada-movil.svg"><img src=".github/img/portada.svg" width="100%" alt="DevSecOps. Una aplicación mínima y siete puertas antes de publicarla. El circuito es del curso. Yo aprendí de cada parada."></picture></p>

**[Lo que pasó](#lo-que-pasó)** &nbsp;·&nbsp; [Las siete puertas](#las-siete-puertas) &nbsp;·&nbsp; [Probarlo](#probarlo) &nbsp;·&nbsp; [English](#in-english)

Práctica de la clase de DevSecOps del bootcamp de KeepCoding, del 11 de mayo de 2026. La aplicación, las pruebas y la cadena son de [Xoán Mallón](https://github.com/xoanmm), profesor de KeepCoding. Yo la puse en marcha en mi cuenta, arreglé lo que no la dejaba publicar y aprendí de lo que rompí al hacerlo.

## Lo que pasó

Cada cambio pasa por unas puertas. Si una falla, no se publica.

<p><picture><source media="(max-width: 860px)" srcset=".github/img/pasadas-movil.svg"><img src=".github/img/pasadas.svg" width="100%" alt="Diez pasadas, seis paradas. A las 19:37 se para en seguridad. A las 20:07, con mi arreglo, pasa entera y sale la 1.0.0. La 1.0.1 se queda a medias al publicar. A las 21:28 y 21:37 se para al arrancar la imagen. A las 21:48 y 22:05, en seguridad. A las 22:12 pasa entera y sale la 1.0.2."></picture></p>

1. **19:37, seguridad.** La aplicación escuchaba en todas las interfaces de red (`0.0.0.0`). La cerré para que solo se oyera a sí misma (`127.0.0.1`), pasó y salió la 1.0.0.
2. **21:28, imagen.** El profesor añadió una prueba que arranca el contenedor y le pregunta si está vivo. No contestaba. Dentro de un contenedor, `127.0.0.1` es hablar solo: mi arreglo lo había dejado incomunicado y ninguna puerta lo había visto.
3. **21:48, seguridad otra vez.** Varias piezas de otros se pedían por su etiqueta (`@v4`), y una etiqueta se puede mover. Fijé una por su huella, él fijó las demás y salió la 1.0.2.

La 1.0.1 se quedó a medias: se puso el número y falló antes de terminar.

## Lo que me llevo

- **Que un aviso deje de salir no significa que esté bien arreglado.** Antes de cerrar algo hay que mirar quién lo usa.
- **Cerrado por defecto y abierto solo donde hace falta.** Fue la solución del profesor: la dirección se elige desde fuera, con [`HOST`](application/app.py), y solo el [contenedor](Dockerfile) la abre.
- **Mirar desde dentro engaña.** El contenedor se preguntaba a sí mismo si estaba vivo y decía que sí. Desde fuera no entraba nadie.

## Por qué le importa a un SOC

- **Las etiquetas se mueven.** En marzo de 2025 cambiaron las de `tj-actions/changed-files` para que apuntaran a código que volcaba claves en los registros ([aviso de CISA, CVE-2025-30066](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-github-action-cve-2025-30066)). Una huella no se puede mover.
- **Una firma dice quién publicó algo, no que funcione.** La 1.0.0 salió firmada y no contestaba a nadie.
- **El inventario ahorra horas.** Cuando aparece un fallo en una librería, dice qué versiones la llevan dentro.

## Las siete puertas

| Puerta | Con qué |
|:--|:--|
| Estilo | pre-commit y pylint |
| Pruebas | pytest, con cobertura |
| Imagen | Docker y una llamada a `/health` |
| Seguridad | SonarCloud, que puede parar todo |
| Versión | semantic-release, según los cambios |
| Firma | cosign |
| Inventario | la lista de piezas de la imagen (SBOM), con Anchore |

Las cuatro primeras están en [ci.yaml](.github/workflows/ci.yaml) y las tres últimas en [release.yaml](.github/workflows/release.yaml).

## Lo que cambiaría

- **El contenedor funciona como administrador.** Le basta un usuario sin permisos.
- **La imagen lleva cosas de más:** `pytest`, `pylint`, `npm` y las herramientas de compilar.
- **Faltan dos puertas:** una que busque fallos conocidos en la imagen y otra que busque claves olvidadas.
- **Las piezas oficiales de GitHub siguen por etiqueta.** Las fijaría también por su huella.

## Probarlo

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest --cov
python3 application/app.py
```

Son dos pruebas y cubren todo menos la línea que arranca el servidor. Con la aplicación en marcha, desde otra ventana:

```bash
curl http://127.0.0.1:8081/health
```

```json
{"health":"ok"}
```

## In English

<details>
<summary><b>A DevSecOps pipeline, and what I broke while fixing it</b><br></summary>
<br>

Lab from the DevSecOps class at KeepCoding's cybersecurity bootcamp, 11 May 2026. The app, the tests and the pipeline are by [Xoán Mallón](https://github.com/xoanmm), an instructor at KeepCoding. I ran it on my account, fixed what stopped it from publishing, and learned from what my fix broke.

The security gate stopped the first run because the app listened on every network interface. I bound it to `127.0.0.1`, the gate passed and 1.0.0 was released, signed. An hour later a new test started the container and asked if it was alive. It did not answer: inside a container, `127.0.0.1` means talking to yourself. The instructor's solution was closed by default, open only inside the container.

What I take to a SOC: a warning that stops showing is not always fixed, a signature says who published something and not that it works, and third-party actions should be pinned by hash, because tags can be moved (CVE-2025-30066).

</details>

<br>

<a href="https://nicolasnavares.es"><picture><source media="(max-width: 860px)" srcset=".github/img/pie-movil.svg"><img src=".github/img/pie.svg" width="100%" alt="Nicolás Navares, analista de ciberseguridad junior. Busco mi primer puesto en un SOC o en un Blue Team. nicolasnavares.es"></picture></a>
