# Atril de flauta

Página web para practicar partituras de flauta transversa: las escuchas y tocas al mismo tiempo.

- Incluye ya transcritos el **Ejercicio melódico Nº 4** (dúo, Andantino 6/8) y los **Six Duos Faciles op. 145 de Giuseppe Gariboldi** (1833–1905, dominio público) para dos flautas, y **Noche de Paz** (Gruber).
- Eliges qué voz escuchar y cuál seguir. La nota que suena se pinta y la partitura avanza sola.
- Tempo ajustable, metrónomo, cuenta de entrada, bucle por compases y nombres de notas (Do, Re, Mi…).
- **Escribir partituras** en notación ABC, con vista previa en vivo.
- **Importar MusicXML** (.musicxml, .xml, .mxl): se convierte en el navegador, sin IA ni claves. Sirve para partituras exportadas de MuseScore, Finale, Sibelius o de un lector OMR como Audiveris.
- **Importar un PDF o una foto**: un modelo de IA lee la partitura y la convierte en ABC. Fuera de Claude se usa tu propia clave de **Google Gemini** (tiene nivel gratuito), **OpenAI** o **Azure OpenAI**. La clave se guarda solo en tu navegador y se envía directo al proveedor. Dentro de Claude se usa Claude.

Las partituras que guardas se quedan en el navegador (localStorage).

Es un solo archivo, `index.html`, sin compilación. Usa [abcjs](https://www.abcjs.net/) para dibujar la partitura y Web Audio para el sonido.

Creado por Jair Betancourt.
