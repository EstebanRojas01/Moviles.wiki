# Medicion de #99 (Menus guardados con LazyVStack) y #101 (FoodArtwork reusa la URL)

Medido por Juan el 27 nov 2026.

## Como

- iPhone 16 Pro, iOS 27.2.1, build Release, cuenta de prueba con todos los menus de Hoy guardados (la lista de guardados necesita scroll)
- Antes: `main` 79a3a25 (ya con #98). Despues: 79a3a25 + el diff de #99 + el diff de #101, aplicados juntos (cada uno toca una vista distinta)
- Instruments, plantilla SwiftUI (grabada con `xctrace`), 50 s, una toma por version
- Recorrido igual en las dos: Hoy -> bajar hasta el ultimo menu y volver arriba -> Perfil -> Menus guardados -> bajar hasta el final y volver arriba
- Datos de la tabla `swiftui-updates` (View Body Updates), filtrados por nombre de vista del proceso UniEat
- Pruebas: 83/83 pasan en el iPhone con los dos cambios

## Resultado

| Vista | Antes (79a3a25) | Despues (#99 + #101) | Cambio |
|---|---|---|---|
| `SavedMenusView` (#99) | 160 actualizaciones, 4,11 ms | 128 actualizaciones, 3,16 ms | -20 % actualizaciones, -23 % tiempo |
| `FoodArtwork` (#101) | 48 actualizaciones, 1,20 ms | 41 actualizaciones, 1,32 ms | sin diferencia (ruido) |

Referencia del mismo recorrido: `CachedFoodPhoto` 814 -> 750 actualizaciones, 7,72 -> 7,73 ms; `MenuCard` 45 -> 57, 3,26 -> 3,03 ms. Sirven para ver cuanto varia una toma de otra.

## Lectura

- #99: baja algo el trabajo de la lista de guardados. Es una sola toma y el scroll a mano nunca es identico, asi que para afirmarlo con fuerza harian falta mas tomas (tu protocolo pedia 5).
- #101: el costo total de `FoodArtwork` en 50 s es ~1 ms; la diferencia queda dentro de la variacion. Se puede reportar asi.

## Trazas

`kevin-antes-base-2.trace` y `kevin-despues.trace` (~150 MB cada una) las tiene Juan, no van en el zip. Para las capturas: abrir en Instruments -> pista SwiftUI -> View Body -> buscar `SavedMenusView` o `FoodArtwork`.
