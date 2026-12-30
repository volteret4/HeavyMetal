# Heavy Metal

Timeline interactivo de *Heavy Metal: The Music and Its Culture*, de Deena Weinstein: el metal como música y como subcultura. Con las influencias entre géneros y escenas, y los discos y canciones que cita, con portada y vídeo.

Es una de las webs de [libros](https://volteret4.github.io/libros/).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/heavymetal/)

## Instalación

Es una web estática, sin dependencias ni compilación.

```bash
git clone --depth 1 https://github.com/volteret4/HeavyMetal.git && cd HeavyMetal
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>. También funciona con doble clic en `index.html`, pero así YouTube no deja reproducir los vídeos dentro de la página.

## Uso

**Versión pública:** <https://volteret4.github.io/HeavyMetal/>. La copia local se usa igual.

- **Timeline**: los géneros o escenas en el tiempo. El desplegable de menciones añade una fila por artista citado.
- **Mapa de influencias**: qué viene de qué.
- **Capítulos**: el contenido del libro, capítulo a capítulo.
- **Portadas**: rejilla con todos los discos; al pulsar uno sale su ficha, con el artista, los enlaces y los vídeos.

★ marca los discos clave.
