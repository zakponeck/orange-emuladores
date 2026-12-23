# Guía Orange desde tu teléfono — compilar, publicar y actualizar la página

Para Brandon (zakponeck). Sin computadora y sin depender de Frijol.
Página: https://zakponeck.github.io/orange-emuladores/
Todo gratis: GitHub compila, GitHub Releases guarda el APK y GitHub Pages muestra la página.

> Regla de oro: **nunca subas llaves de firma, contraseñas ni ROMs/BIOS a GitHub.**
> Las llaves ya están guardadas como *Secrets* en cada repo. Tú no las ves ni las pegas.

---

## Mapa rápido: qué repo es cada cosa

| App | Repo | Compila solo en GitHub |
|---|---|---|
| Orange GBA | `zakponeck/orange-gba` | Sí, Actions |
| Orange DS | `zakponeck/orange-ds` | Sí, Actions |
| Orange PSP | `zakponeck/orange-psp` | Sí, Actions |
| Orange NES+SNES | `zakponeck/orange-nes-snes` | Sí, Actions |
| Orange Arcade | `zakponeck/orange-arcade` | Sí, Actions |
| Orange Multi | `zakponeck/orange-multi` | Todavía no: se compila aparte |
| Orange Retro Tab | `zakponeck/orange-retro-tab44` | Todavía no: se compila aparte |
| Página web | `zakponeck/orange-emuladores` | Se publica sola al guardar |

---

## Parte 1 — Compilar un APK en GitHub Actions (desde el teléfono)

Ejemplo con Orange GBA. Igual para DS, PSP, NES+SNES y Arcade, solo cambia el repo.

1. Abre **github.com** en tu navegador e inicia sesión como **zakponeck**.
   - Consejo: activa **«Sitio para computadora / Vista de escritorio»** en el navegador. Se ve todo y no se esconden botones.
2. Entra al repo, ejemplo: `github.com/zakponeck/orange-gba`
3. Toca la pestaña **Actions** (arriba).
4. A la izquierda toca el flujo, ejemplo **«Build Orange GBA APK»**.
5. Toca el botón **Run workflow** → deja la rama **main** → toca el botón verde **Run workflow**.
6. Espera. Aparece una fila nueva con un círculo amarillo girando = compilando.
   - Tarda varios minutos. Puedes cerrar y volver luego.
   - ✅ Verde = compiló bien. ❌ Rojo = falló; entra y lee el paso en rojo.
7. Cuando esté verde, toca esa fila terminada.
8. Baja hasta **Artifacts** y toca el nombre, ejemplo **Orange-GBA-APK**. Se descarga un **ZIP**.
9. Abre el ZIP en tu teléfono (Archivos / Master Explorer) y saca el **APK** de adentro.
10. Instálalo en tu realme C75 y pruébalo **antes** de publicarlo: abre, entra a un juego tuyo, prueba controles y **Reiniciar juego**.

> ⚠️ **Ojo con la firma:** el APK de Actions sale firmado con tu llave de siempre (está en Secrets),
> así que instala encima de la versión anterior y conserva datos.
> Si un día el APK **no** instala encima, NO desinstales tu app: avisa antes, porque desinstalar borra datos.

---

## Parte 2 — Subir el APK a una Release (para que la página lo descargue)

La página no guarda APKs: solo enlaza a Releases. Por eso primero va la Release.

1. En el repo del emulador toca **Releases** (a la derecha o en el menú).
2. Toca **Draft a new release**.
3. En **Choose a tag** escribe la versión nueva, ejemplo `v1.33`, y toca **Create new tag: v1.33 on publish**.
   - La etiqueta **debe** coincidir con la versión del APK. Si el APK dice v1.33, la etiqueta es `v1.33`.
4. En **Release title** escribe, ejemplo: `Orange GBA v1.33`
5. En la descripción escribe qué cambió, en corto. Ejemplo:
   `Corrección de controles y Reiniciar juego visible. Sin juegos ni BIOS. Créditos zakponeck.`
6. Toca **Attach binaries by dropping them here or selecting them** y elige el **APK** que sacaste del ZIP.
   - El nombre del archivo importa: déjalo como salió, ejemplo `Orange-GBA-v1.33.apk`.
   - No subas el ZIP de Actions, sube el APK suelto.
7. Espera a que termine de subir y toca **Publish release**.
8. Prueba el enlace directo. Siempre tiene esta forma:

```
https://github.com/zakponeck/orange-gba/releases/download/v1.33/Orange-GBA-v1.33.apk
```

Patrón general:

```
https://github.com/zakponeck/<repo>/releases/download/<etiqueta>/<nombre-del-apk>
```

Si al tocarlo descarga el APK, la Release quedó bien.

### Nombres de APK por app (para no equivocarte)

| App | Repo | Nombre del APK |
|---|---|---|
| Orange GBA | orange-gba | `Orange-GBA-vX.Y.apk` |
| Orange DS | orange-ds | `Orange-DS-vX.Y.apk` |
| Orange PSP | orange-psp | `Orange-PSP-vX.Y.Z.apk` |
| Orange NES+SNES | orange-nes-snes | `Orange-NES-SNES-vX.Y.Z.apk` |
| Orange Arcade | orange-arcade | `Orange-Arcade-vX.Y.Z.apk` |
| Orange Multi | orange-multi | `Orange-Multi-vX.Y.Z.apk` |
| Orange Retro Tab | orange-retro-tab44 | `Orange-Retro-Tab-vX.Y.Z.apk` |

---

## Parte 3 — Actualizar la página web (index.html)

1. Entra a `github.com/zakponeck/orange-emuladores`
2. Toca el archivo **`index.html`**.
3. Toca el **lápiz ✏️** (Edit this file).
4. Busca la tarjeta de tu app. Cada app es **una línea larga** que empieza así:

```js
{n:'Orange GBA',i:'🟠',cat:'Portátil',v:'v1.32',s:'13.7 MB', ...
```

5. En esa línea cambia **solo estos 4 datos**:

| Campo | Qué es | Ejemplo |
|---|---|---|
| `v:'v1.32'` | Versión que se ve en la página | `v:'v1.33'` |
| `s:'13.7 MB'` | Tamaño aprox. del APK | `s:'13.9 MB'` |
| `d:'https://...apk'` | Enlace **directo** de descarga | el de la Parte 2 |
| `r:'https://.../tag/v1.32'` | Enlace a la Release | `.../releases/tag/v1.33` |

6. Si agregaste funciones nuevas, agrégalas en la lista `f:[ ... ]` de esa misma línea, entre comillas y separadas por comas. Si no, no toques nada más.
7. Baja y toca **Commit changes…**
8. En el mensaje escribe algo claro, ejemplo: `Actualizar Orange GBA a v1.33`
9. Toca **Commit changes** para guardar.
10. Espera 1–3 minutos y abre https://zakponeck.github.io/orange-emuladores/
    - Si se ve la versión vieja, recarga la página o ciérrala y ábrela de nuevo (caché del navegador).
    - Toca el botón de descarga de esa tarjeta y confirma que baja el APK nuevo.

> No borres comas ni comillas de la línea. Si la página queda en blanco tras editar,
> casi seguro se borró una coma o una comilla: entra al repo → **Commits** → abre el cambio
> y compara, o revierte ese commit.

---

## Parte 4 — Cambiar el número de versión dentro del APK

Compilar sin subir la versión hace que Android crea que es la misma app y la página se confunda.
Antes de compilar una versión nueva hay que subir **versionCode** (+1) y **versionName** (el número visible).

Dónde está en cada repo (se edita igual: abrir archivo → lápiz → guardar → luego Actions):

| App | Archivo a editar |
|---|---|
| GBA / DS / NES+SNES / Arcade | `app/src/main/AndroidManifest.xml` → `android:versionCode` y `android:versionName` |
| Orange PSP | configuración de Gradle del módulo Android (`versionCode` / `versionName`) |
| Orange Multi | `build.sh` → `VERSION` y `VERSION_CODE` (compilación aparte, aún sin Actions) |
| Orange Retro Tab | manifiesto de la app (compilación aparte, aún sin Actions) |

Ejemplo en el manifiesto:

```xml
android:versionCode="33"
android:versionName="1.33"
```

Reglas:
- `versionCode` siempre **sube**, nunca baja ni se repite.
- `versionName` es el que ve la gente: `1.33`, `2.24`, etc.
- La etiqueta de la Release lleva **v** adelante: `v1.33`.

---

## Parte 5 — Orden completo, de principio a fin

1. Sube la versión en el repo (Parte 4) y guarda el cambio.
2. Compila en **Actions → Run workflow** (Parte 1).
3. Descarga el ZIP de **Artifacts**, saca el APK e instálalo en tu teléfono.
4. Prueba en tu realme C75: abre, juego tuyo, controles, Reiniciar juego.
5. Si sirve, crea la **Release** con etiqueta `vX.Y` y adjunta el APK (Parte 2).
6. Prueba el enlace directo de descarga.
7. Actualiza **`index.html`** de la página: `v`, `s`, `d`, `r` (Parte 3).
8. Espera unos minutos, abre la página y prueba el botón de descarga.

---

## Problemas comunes

- **Actions no aparece / no deja Run workflow:** inicia sesión como zakponeck y usa vista de escritorio.
- **La compilación sale roja:** entra a la fila, toca el paso en rojo y lee el error. No publiques ese APK.
- **El APK no instala encima:** firma distinta. No desinstales tu app (pierdes datos); pide ayuda antes.
- **La página no se actualiza:** espera 1–3 minutos y recarga sin caché.
- **El botón descarga la versión vieja:** revisa que cambiaste `d:` y `r:` en la línea correcta de `index.html`.
- **Enlace directo da error 404:** la etiqueta o el nombre del APK no coinciden con la Release. Cópialos exactos.
- **Orange Multi / Retro Tab no compilan en Actions todavía:** esos dos se compilan aparte; su Release y la página se actualizan igual con las Partes 2 y 3 cuando tengas el APK.

## Seguridad

- Activa **2FA en GitHub** antes del 2027-02-04 y guarda los códigos de recuperación fuera del chat.
- Nunca pegues contraseñas, llaves de firma ni tokens en código, Releases o mensajes.
- Sin ROMs, sin juegos y sin BIOS en repos, Releases ni página.
- Arcade y Multi quedan fuera de tiendas por licencia no comercial de MAME/FBNeo; gratis en GitHub sí.
