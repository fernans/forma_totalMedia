# forma_totalMedia (S3D / StoneTrip)

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

An interactive 3D slide presentation built with StoneTrip's S3D engine. `circulos.exe` loads the packed scene `circulos.stk` and runs the timeline in `data/doc.xml`, sequencing JPG stills, 3D cards and OGG audio tracks into an animated "forma" display. Demo screenshots and a slide JPG archive are kept in `docs/`.

For security reasons, some parts of the project may have been edited or removed. No credentials, keygens, serial numbers, private keys/certificates or obvious passwords were found, so no source or asset files were modified. Backup `Copia de ...` files, runtime caches and logs are excluded from publication.

## Requirements / How to run

- Windows x86 (originally Windows XP SP3); the bundled `circulos.exe` is the S3DClient player (config reports 2.1.8.2, log reports plugin 2.1.9.3).
- Visual C++ 2010 runtime (`MSVCR100.dll`) and OpenAL (`OpenAL32.dll`) are included next to the executable.
- Run `circulos.exe` from the project root so it can find `circulos.stk`, `data/doc.xml`, `data/*.stk`, `data/*.JPG` and `data/*.ogg`.
- `S3DClient.cfg` controls resolution, render/audio levels and cache size; `___S3DClient.cfg` is an alternate 1280x800 profile.
- No build step is required to run. Editing the `.stk` packs or rewriting the presentation requires the original StoneTrip S3D authoring tools, which are not included.

## Disclaimer

The software is provided "as is", without warranty of any kind. No liability is accepted for any errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

## Excluded and retained files

- Excluded from the repository (kept locally): `Copia de circulos.stk`, `data/Copia de doc.xml`, any other `Copia de ...` / `Backup_old` copies, `Cache/`, `4fbedcff/` and `*.log`.
- No keygens, cracks, serial numbers, private keys, certificates or obvious passwords were found or removed.
- Third-party strings and headers are preserved as-is: StoneTrip/OpenSSL contact data in `circulos.exe`, Microsoft/VeriSign CRL URLs in the bundled DLLs, and Adobe XMP namespaces in the JPEGs.
- No Release asset was needed: the largest individual file is `data/03.ogg` (66.63 MiB), below the 100 MB limit.

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). See `LICENSE`.

---

# forma_totalMedia (S3D / StoneTrip)

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Una presentación 3D interactiva de diapositivas creada con el motor S3D de StoneTrip. `circulos.exe` carga la escena empaquetada `circulos.stk` y ejecuta la secuencia definida en `data/doc.xml`, combinando imágenes JPG, tarjetas 3D y pistas de audio OGG en una muestra animada de "forma". En `docs/` se conservan capturas de demostración y un archivo ZIP con las diapositivas en JPG.

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas. No se encontraron credenciales, keygens, números de serie, claves/certificados privados ni contraseñas evidentes, por lo que no se modificó ningún archivo de código ni de recursos. Las copias de seguridad `Copia de ...`, las cachés de ejecución y los logs se excluyen de la publicación.

## Requisitos / Cómo ejecutar

- Windows x86 (originalmente Windows XP SP3); `circulos.exe` incluido es el reproductor S3DClient (la configuración indica 2.1.8.2 y el log indica plugin 2.1.9.3).
- Se incluyen el runtime de Visual C++ 2010 (`MSVCR100.dll`) y OpenAL (`OpenAL32.dll`) junto al ejecutable.
- Ejecuta `circulos.exe` desde la raíz del proyecto para que encuentre `circulos.stk`, `data/doc.xml`, `data/*.stk`, `data/*.JPG` y `data/*.ogg`.
- `S3DClient.cfg` controla resolución, niveles de render/audio y tamaño de caché; `___S3DClient.cfg` es un perfil alternativo a 1280x800.
- No hace falta compilar para ejecutarlo. Editar los paquetes `.stk` o rehacer la presentación requiere las herramientas originales de autoría S3D de StoneTrip, que no se incluyen.

## Aviso

El software se proporciona «tal cual», sin ningún tipo de garantía. No se acepta responsabilidad alguna por los errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).

## Archivos excluidos y conservados

- Excluidos del repositorio (se conservan localmente): `Copia de circulos.stk`, `data/Copia de doc.xml`, cualquier otra copia `Copia de ...` / `Backup_old`, `Cache/`, `4fbedcff/` y `*.log`.
- No se encontraron ni eliminaron keygens, cracks, números de serie, claves privadas, certificados ni contraseñas evidentes.
- Las cadenas y cabeceras de terceros se conservan tal cual: datos de contacto de StoneTrip/OpenSSL en `circulos.exe`, URLs de CRL de Microsoft/VeriSign en las DLL incluidas y espacios de nombres XMP de Adobe en los JPEG.
- No fue necesario crear un asset para Releases: el archivo individual más grande es `data/03.ogg` (66,63 MiB), por debajo del límite de 100 MB.

## Licencia

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). Consulta el archivo `LICENSE`.
