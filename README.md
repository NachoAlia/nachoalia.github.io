# nachoalia.github.io — sitio de Titann

Sitio estático de **Titann**, la actividad de desarrollo de software y aplicaciones
Android de Ignacio Alianiello. Es el sitio que se declara como *sitio web de la
organización* en Google Play Console y que se verifica con Google Search Console.

HTML + CSS puro. Sin frameworks, sin dependencias, sin build step: lo que está en
`main` es exactamente lo que se publica.

---

## 1. Estructura

```
.
├── .nojekyll               Desactiva el procesado Jekyll de GitHub Pages
├── app-ads.txt             ⚠ NO BORRAR — verificación de AdMob
├── googlef62306a0fcd983ad.html   ⚠ NO BORRAR — verificación de Search Console
├── index.html              Inicio (ES) — acá va la meta tag de Search Console
├── contacto.html           Contacto (ES)
├── terms.html              Términos de uso (ES)
├── delete-account.html     Eliminación de datos y de la cuenta (ES)
├── 404.html                Página de error
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── css/styles.css      Hoja única, compartida por todas las páginas
│   └── img/
│       ├── favicon.svg
│       ├── favicon-32.png
│       ├── apple-touch-icon.png
│       ├── og-image.png            1200×630, para Open Graph
│       └── apps/
│           ├── anotador-generala.png
│           └── app-icon-placeholder.svg
└── en/                     Versión en inglés
    ├── index.html
    ├── contact.html
    ├── privacy.html
    ├── terms.html
    └── delete-account.html
```

### La política de privacidad vive en OTRO repo

`https://nachoalia.github.io/privacy-policy/` **no** se sirve desde este repositorio:
la sirve el repo **[`NachoAlia/privacy-policy`](https://github.com/NachoAlia/privacy-policy)**,
que tiene GitHub Pages activado como *project page*.

Esa URL es la que está enlazada desde la ficha de **Anotador Generala** en Google
Play, así que **no hay que romperla**.

> Mientras ese repo tenga Pages activo, GitHub le da prioridad sobre la ruta
> `/privacy-policy/`. Un archivo `privacy-policy/index.html` puesto en *este* repo
> **no se serviría nunca**. Por eso acá no existe ese directorio, y todos los links
> a la política apuntan a `/privacy-policy/`.

Para editar la política, editá `index.html` en el repo `privacy-policy`. Ese archivo
es autocontenido: lleva el CSS embebido, así que se ve bien aunque este repo cambie.
Si rediseñás el sitio, volcá el CSS nuevo dentro de su `<style>`.

### ⚠ app-ads.txt

```
google.com, pub-3820665978664026, DIRECT, f08c47fec0942fa0
```

Lo lee Google AdMob para verificar que el inventario publicitario de tus apps es
legítimo. Si el archivo desaparece de la raíz del sitio, AdMob puede dejar de
servir anuncios y perdés ingresos. **No lo borres ni le cambies el contenido.**

### ⚠ googlef62306a0fcd983ad.html

```
google-site-verification: googlef62306a0fcd983ad.html
```

Es la verificación de Google Search Console por el método «Archivo HTML». Google
la revalida periódicamente: si el archivo desaparece de la raíz, se pierde la
verificación de la propiedad y, con ella, la vinculación del sitio con Play
Console. **No lo borres ni lo muevas de la raíz.**

---

## 2. Crear el repo y activar GitHub Pages

El repo `NachoAlia/nachoalia.github.io` ya existe. Para subir el sitio:

```bash
cd "ruta/a/site"
git init
git remote add origin https://github.com/NachoAlia/nachoalia.github.io.git
git fetch origin
git checkout -b main origin/main       # trae el app-ads.txt que ya está publicado
git add .
git commit -m "Sitio de Titann: inicio, contacto, términos y eliminación de datos"
git push origin main
```

Si preferís empezar de cero, acordate de que `app-ads.txt` ya está incluido en esta
carpeta, así que no se pierde.

Después, en GitHub:

1. Entrá en **Settings › Pages**.
2. En *Build and deployment*, **Source**: `Deploy from a branch`.
3. **Branch**: `main`, carpeta `/ (root)`. Guardá.
4. Esperá uno o dos minutos y abrí `https://nachoalia.github.io/`.

Para comprobar que quedó todo bien:

| URL | Debe dar |
|---|---|
| `https://nachoalia.github.io/` | el inicio |
| `https://nachoalia.github.io/app-ads.txt` | la línea de AdMob |
| `https://nachoalia.github.io/googlef62306a0fcd983ad.html` | la línea `google-site-verification:` |
| `https://nachoalia.github.io/privacy-policy/` | la política (del otro repo) |
| `https://nachoalia.github.io/en/` | el inicio en inglés |

### Probarlo antes, en local

```bash
cd "ruta/a/site"
python3 -m http.server 8000
```

Y abrí `http://localhost:8000`. Hace falta un servidor (no abrir el archivo con
doble clic) porque los links son absolutos, del estilo `/assets/css/styles.css`.

---

## 3. Verificar el sitio en Google Search Console

Usá **la misma cuenta de Google con la que entrás a Play Console**. Si verificás con
otra cuenta, Play Console no va a reconocer el sitio.

1. Entrá en [Google Search Console](https://search.google.com/search-console).
2. **Agregar propiedad** → elegí **Prefijo de la URL** (no «Dominio»: esa opción pide
   DNS y con `github.io` no se puede).
3. Escribí exactamente `https://nachoalia.github.io/` y dale a *Continuar*.
4. **Ya está hecho por el método del archivo HTML.** En la raíz del repo está
   `googlef62306a0fcd983ad.html`, que responde en
   `https://nachoalia.github.io/googlef62306a0fcd983ad.html`. Si la propiedad ya
   figura verificada en Search Console, saltá al punto 6. Los métodos de abajo
   quedan documentados por si alguna vez hay que rehacerlo:

   **Opción A — Etiqueta HTML (la más simple)**

   Search Console te da una línea así:

   ```html
   <meta name="google-site-verification" content="XXXXXXXXXXXXXXXXXXXXXXXXXX">
   ```

   Pegala en el `<head>` de `index.html`, en el bloque de comentario que ya está
   marcado para eso, arriba del `<title>`. Commiteá, pusheá, esperá a que Pages
   despliegue y volvé a Search Console a darle **Verificar**.

   **Opción B — Archivo HTML**

   Descargá el archivo `googleXXXXXXXXXXXX.html` que te ofrece Search Console,
   ponelo en la **raíz** de este repo (al lado de `index.html`), commiteá y pusheá.
   Comprobá que `https://nachoalia.github.io/googleXXXXXXXXXXXX.html` se abre, y
   dale a **Verificar**.

5. **No borres nunca** la meta tag ni el archivo: Google revalida cada tanto y, si
   no los encuentra, pierde la verificación.
6. Ya verificado, mandá el sitemap: en Search Console, **Sitemaps** →
   `sitemap.xml` → *Enviar*.

### Declararlo en Google Play Console

Con el sitio verificado en Search Console, en **Play Console → Configuración →
Detalles de la cuenta de desarrollador** (o en el apartado de verificación de la
organización) cargá `https://nachoalia.github.io/` como sitio web. Google comprueba
contra Search Console que esa cuenta controla el dominio.

---

## 4. Agregar un dominio propio más adelante

### 4.1. Archivo CNAME

GitHub Pages necesita un archivo llamado `CNAME` (sin extensión) en la raíz del
repo, con **una sola línea**: el dominio, sin `https://` y sin barra final.

```
# Ejemplo de contenido de ./CNAME — copiá SOLO la línea del dominio,
# sin este comentario, porque el archivo no admite comentarios:
#
# titann.com.ar
```

Lo más práctico es no crearlo a mano: en **Settings › Pages › Custom domain**
escribís el dominio y GitHub commitea el `CNAME` por vos.

### 4.2. DNS en tu proveedor de dominio

Para un **subdominio** (`www.titann.com.ar`), un solo registro:

| Tipo | Nombre | Valor |
|---|---|---|
| CNAME | `www` | `nachoalia.github.io.` |

Para el **dominio raíz** (`titann.com.ar`), cuatro registros A (y, si tu proveedor
soporta IPv6, los cuatro AAAA):

| Tipo | Nombre | Valor |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

| Tipo | Nombre | Valor |
|---|---|---|
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

Verificá las IP vigentes en la
[documentación de GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)
antes de cargarlas: GitHub las actualiza muy de vez en cuando.

Cuando el DNS propague, activá **Enforce HTTPS** en Settings › Pages.

### 4.3. Verificar el dominio por registro TXT

Con dominio propio sí podés usar la propiedad de tipo **Dominio** en Search Console,
que cubre todos los subdominios y los dos protocolos:

1. Search Console → **Agregar propiedad** → **Dominio** → `titann.com.ar`.
2. Te da un registro TXT:

   | Tipo | Nombre | Valor |
   |---|---|---|
   | TXT | `@` | `google-site-verification=XXXXXXXXXXXXXXXX` |

3. Cargalo en el DNS de tu proveedor, esperá la propagación (de minutos a 48 h) y
   dale **Verificar**.
4. Conviene además **verificar el dominio en GitHub** (Settings de tu cuenta →
   Pages → *Verified domains*), también con un TXT, para que nadie pueda apropiarse
   del dominio si algún día lo sacás de este repo.

### 4.4. Qué hay que actualizar en el código si cambiás de dominio

Las URLs absolutas están en:

- El `<link rel="canonical">`, los `hreflang` y los `og:url` / `og:image` de **cada**
  página HTML (las 5 en español, las 5 en inglés y la del repo `privacy-policy`).
- `sitemap.xml` (las 10 URLs).
- `robots.txt` (la línea `Sitemap:`).
- El JSON-LD del `<head>` de `index.html`.

Reemplazo en bloque, desde la raíz del repo:

```bash
grep -rl "nachoalia.github.io" --include="*.html" --include="*.xml" --include="*.txt" . \
  | xargs sed -i 's|https://nachoalia.github.io|https://titann.com.ar|g'
```

Y acordate de hacer lo mismo en el repo `privacy-policy`.

**Importante:** si movés la política a un dominio nuevo, actualizá primero el link de
la política de privacidad en la ficha de Google Play, y recién después dejes de servir
la URL vieja. Lo más seguro es dejar la vieja redirigiendo durante unos meses.

---

## 5. Mantenimiento

### Agregar una app al inicio

En `index.html` y en `en/index.html`, dentro de la sección `#apps`, al final de las
tarjetas hay un comentario con la plantilla: copiá cualquier `<article class="card
app-card">` de arriba y reemplazá los cuatro valores: el ícono, el nombre, la
descripción y el link de Play. Una tarjeta se borra eliminando el `<article>` entero.

Si la app todavía no está publicada, agregale la clase `is-placeholder` al `<article>`
y dejá el botón como `<a class="btn btn-sm" href="#" aria-disabled="true">Próximamente</a>`:
se dibuja con borde punteado y texto apagado. Al publicarla, sacá la clase y poné el
botón `btn-primary` con el link de Play.

El ícono va en `assets/img/apps/`, PNG de 256×256.

### Bloques TODO

Las páginas legales tienen recuadros amarillos con la clase `.todo`: son
recordatorios de lo que hay que ajustar según cada app. Se eliminan borrando el
`<div class="todo">…</div>`. La política de privacidad del repo `privacy-policy`
**no** tiene recuadros visibles (está publicada y enlazada desde Play); ahí los
pendientes están como comentarios HTML.

### Qué NO poner en este sitio

Por decisión expresa, el sitio publica únicamente **nombre, actividad y correo
electrónico**. No incluyas CUIT, DNI, domicilio, teléfono, número D-U-N-S, ciudad ni
datos fiscales, ni en el HTML visible, ni en los metadatos, ni en el JSON-LD, ni en
este README.

---

## Licencia

Contenido y código © 2026 Ignacio Alianiello. Todos los derechos reservados.
