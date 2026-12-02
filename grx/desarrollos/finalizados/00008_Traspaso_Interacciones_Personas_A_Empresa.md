---
id: 00008
titulo: "CRM: pasar a su empresa las interacciones grabadas a una persona (Pharma y Manviel), con el nombre de la persona en la descripción"
repo: GRX_Enteco_Fix
rama: master
estado: finalizado
modo: conversada
creado: 2026-12-02
modificado: 2026-12-02
proyecto: ENTECO CRM Fase 2
commits:
  - "2026-12-02 9a73634 [00008] Ficha: finalizada y movida a finalizados"
  - "2026-12-02 3850fe4 [00008] Ficha: destilada; ficha 00031 de MigracionBC creada"
  - "2026-12-02 f1de6c8 [00008] Ficha: commits al día"
  - "2026-12-02 fd2811b [00008] Ficha: ejecutado en producción, desplegado"
  - "2026-12-02 bf07311 [00008] Ficha: Simular en producción"
  - "2026-12-02 7796647 [00008] Ficha: publicada la 26.12.2.1 en producción"
  - "2026-12-02 7b70aae [00008] Ficha: pruebas 3 a 5 en BC25_DESARROLLO"
  - "2026-12-02 2a24436 [00008] Ficha: pruebas con Simular en BC25_DESARROLLO"
  - "2026-12-02 3ae5347 [00008] Ficha: se traspasan las 46 interacciones"
  - "2026-12-02 2b8d378 [00008] Ficha: publicada la 26.12.2.1 en BC25_DESARROLLO, en pruebas"
  - "2026-12-02 882782f [00008] Traspaso a la empresa de las interacciones grabadas a una persona; versión 26.12.2.1"
---

## Objetivo
En el CRM de Enteco las visitas y videollamadas se graban a la empresa, nunca a una persona de la empresa: así salen en la ficha del contacto y en todos los informes por cliente. Hay 46 interacciones grabadas a una persona que hay que pasar a su empresa. Se deja el nombre de la persona en la descripción para no perder con quién fue.

## Contexto
Sale de la incidencia «Visitas que desaparecen en el CRM» (Joss Ramel, 30-11-2026; Manuel Escudero lo pasa a Daniel el 01-12). La decisión es de la tarea del 02-12-2026 del proyecto «ENTECO CRM Fase 2» de la bóveda. Decidido por Daniel el 02-12: «las visitas deben ser solo a las empresas». El arreglo va por esta extensión y no por SQL: los cambios de datos por SQL solo se hacen con autorización expresa.

Qué pasaba: Joss creía que se habían borrado visitas de MARGAFRIQUE (CONT5000001026), ASTA GROUPE - CAFÉS SAHARA (CONT5000001425) y SPA TOMOCA LABELLE (CONT5000001474). No se borró ninguna: en Enteco_Manviel los movimientos de interacción van del 1 al 227 sin huecos, y los comentarios están todos. Las que no veía estaban grabadas a una persona de la empresa (Bacem SAIDANE en MARGAFRIQUE, Achraf AMRICHE en TOMOCA). El bloque «Interacciones» de las fichas de contacto real y potencial (Pages 50144 y 50160 de MigracionBC) filtra por `"Contact No." = field("No.")`: solo enseña las grabadas a la propia empresa.

Cifras de producción (SQL, solo lectura, 02-12-2026; tabla `Interaction Log Entry` con `Contact No.` distinto de `Contact Company No.`):

| Empresa | Vendedor | Interacciones | Fechas |
| --- | --- | --- | --- |
| Enteco_Manviel | 144 Joss | 31 | 21-05 a 23-10 |
| Enteco_Manviel | 133 Cesar | 1 | 23-02 |
| Enteco_Manviel | 137 Fernando | 2 | 02-04 y 04-05 |
| Enteco_Pharma | 132 Alfonso | 1 | 03-03 |
| Enteco_Pharma | 137 Fernando | 5 | 10-03 a 03-06 |
| Enteco_Pharma | 145 Pedro | 8 | 29-09 a 30-11 |

- Total, 48: 34 en Manviel y 14 en Pharma. En Extremadura, Gestión y Grupo_Enteco no hay interacciones.
- Se traspasan 46. Quedan fuera 2 de Pharma (Fernando) que no tienen empresa: la 66 (CONT0000004940 LARDJANE SPA) y la 142 (CONT0000004984 SANICO). Son contactos de tipo Persona sin empresa; lo que toca ahí es corregir el tipo del contacto, que no es de esta ficha.
- En las 46, la persona sigue perteneciendo a la empresa que figura en la interacción (`Contact."Company No."` = `"Contact Company No."`), y ninguna lleva `Contact Alt. Address Code`.
- `Description` es de 100 caracteres; con « · » y el nombre de la persona, ninguna pasa de 100.
- Foto previa de las 48 (empresa, nº de movimiento, contacto, empresa, descripción y persona), para poder deshacerlo: `02_TRABAJO/CLIENTES/ENTECO/01_PROYECTOS/CRM/2026-12-02 ENTECO Interacciones a personas antes del traspaso.txt` de OneDrive.

## Diseño
- Procedimiento nuevo y público en la `Codeunit 50089 "GRX Main"`: `TraspasarInteraccionesAEmpresa(Simular: Boolean)`. El `Report 50025 "GRX Fix"` pasa a llamarlo en `OnPreReport` en lugar de `CorregirFormatoMod353Gestion`. Sin objetos nuevos ni campos.
- Trabaja en la empresa en la que se lanza el report: se lanza una vez en Enteco_Manviel y otra en Enteco_Pharma.
- Recorre `Interaction Log Entry` con `"Contact Company No." <> ''`; descarta en el bucle las que tienen `"Contact No." = "Contact Company No."` (no hay filtro entre campos). Para cada una:
  1. Lee la persona (`Contact.Get("Contact No.")`). Si no existe, no es de tipo Persona o su `"Company No."` no coincide con `"Contact Company No."`, no la toca y la apunta en el Excel como «revisar».
  2. Nueva descripción = `CopyStr(Description + ' · ' + Contact.Name, 1, MaxStrLen(Description))`.
  3. `"Contact No." := "Contact Company No."`, la descripción nueva y `Modify(false)`, como manda el `CLAUDE.md` del repo. Con Simular, no graba.
  4. Una fila en el Excel de resultado por interacción, con `AnadirResultado`: nº de movimiento, fecha, vendedor, contacto anterior y nuevo, descripción anterior y nueva, y resultado («traspasada», «se traspasaría» o «revisar»).
- Las de `"Contact Company No." = ''` (las 2 de Pharma) no entran por el filtro. Van al Excel como «sin empresa, no se toca».
- Todo o nada por empresa: si alguna sale «revisar», no graba ninguna (como en la 00005). Las de «sin empresa» no cuentan.
- No toca: los comentarios (`Inter. Log Entry Comment Line`, por nº de movimiento), los adjuntos (`Attachment No.`), la oportunidad, la campaña, el vendedor ni las fechas.
- No cambia el CRM: que las interacciones nuevas se graben siempre a la empresa va en otra ficha, en MigracionBC.

## Casos
1. Interacción grabada a una persona de la empresa: pasa a la empresa, con « · <persona>» al final de la descripción.
2. Interacción ya grabada a la empresa: no se toca y no sale en el Excel.
3. Contacto Persona sin empresa (`"Contact Company No." = ''`): no se toca; sale en el Excel como «sin empresa, no se toca».
4. La persona ya no pertenece a esa empresa, o el contacto no existe: «revisar», y no se graba ninguna de esa empresa.
5. Descripción más el nombre de más de 100 caracteres: se corta a 100 (hoy no hay ninguna).
6. Se lanza dos veces: la segunda no encuentra nada que traspasar.

## Pruebas de aceptación
En `BC25_DESARROLLO` (PRE) o `BC25_INCIDENCIAS`, si su copia de producción ya tiene las interacciones de noviembre; si no, con las que tenga, contándolas antes por SQL con la misma consulta.
1. Simular en Enteco_Manviel: el Excel trae 34 filas «se traspasaría», ninguna «revisar», y no cambia nada (contarlo por SQL antes y después).
2. Simular en Enteco_Pharma: 12 «se traspasaría» y 2 «sin empresa, no se toca» (movimientos 66 y 142).
3. Sin Simular en Manviel: en la ficha del contacto potencial MARGAFRIQUE (CONT5000001026) sale la visita del 22-07-2026 con la descripción «Visita presencial · Bacem SAIDANE» y sus 6 líneas de comentario. En SPA TOMOCA LABELLE (CONT5000001474) salen 3 interacciones: 01-09, 22-09 y 23-11.
4. Después, por SQL: 0 interacciones con `Contact No.` distinto de `Contact Company No.` y con empresa, en Manviel y en Pharma; el total de movimientos sigue igual (227 en Manviel y 248 en Pharma en producción).
5. Volver a lanzarlo: 0 filas que traspasar.
6. En producción, lo mismo que en las pruebas 1 a 5, con el sí de Daniel antes de quitar Simular.

## Después
- Publicar con la skill `accion-publicar-extension-bc` (producción solo desde `master`) y lanzarlo en producción con el sí de Daniel, primero con Simular.
- Contestar a Joss (lo hace Daniel desde la sesión de la incidencia, que tiene el texto preparado) cuando esté hecho en producción.
- Ficha aparte en MigracionBC para que no vuelva a pasar: creada el 02-12-2026, la 00031 (Interacciones siempre a la empresa).
- Las 2 de Pharma sin empresa (LARDJANE SPA y SANICO): corregir el tipo del contacto, fuera de esta ficha.
- Al revisar salió que P.CID (Pedro Cid) tiene el vendedor 144, el de Joss, en Enteco_Extremadura, Enteco_Gestión y Grupo_Enteco. Es configuración, no de esta ficha.
- Decidido por Daniel el 02-12-2026: se traspasan las 46, no solo las 31 de Joss, porque la regla vale para todos los comerciales.

## Desviaciones del plan
- Producción se publicó por el canal dev, como la 00007: el canal admin pide una credencial de Windows del servidor que no está en `_publicacion` y el paso de Dev a Global no está ensayado.
- El Excel de resultado no se revisó: el navegador de la sesión no guarda la descarga. Se comprobó con el mensaje final y con SQL antes y después.
- El mensaje final dice «traspasadas» también con Simular; queda así porque el proceso ya está ejecutado.

## Resultado
- `TraspasarInteraccionesAEmpresa(Simular)` en la `Codeunit 50089 "GRX Main"`, con `RecorrerInteraccionesAPersona` (dos pasadas: cuenta y luego anota y graba si no hay nada que revisar), `AnotarInteraccionesSinEmpresa` y `ClaveInteraccion`. El `Report 50025 "GRX Fix"` lo llama en `OnPreReport`. Sin objetos ni campos nuevos. Versión 26.12.2.1.
- Excel: una fila por interacción con tabla, «Mov. N · fecha · vendedor», «Contacto / Descripción», contacto y descripción anteriores y nuevos, y resultado («Traspasada», «Se traspasaría», «Revisar: …», «Sin empresa, no se toca»); al final, una fila de total.
- Probado en BC25_DESARROLLO el 02-12-2026 (pruebas 1 a 5): Simular sin cambios en SQL; ejecución en Manviel 34 y en Pharma 4 (la copia no tiene las de Pedro de octubre y noviembre), 2 sin empresa sin tocar; después, 0 interacciones a persona con empresa y los mismos movimientos (208 y 220); MARGAFRIQUE muestra la visita del 22-07-2026 «Visita presencial · Bacem SAIDANE» con sus 6 comentarios; TOMOCA, las del 01-09 y 22-09 (la del 23-11 no está en la copia); segunda pasada, 0.
- Producción (BC252), 02-12-2026: publicada la 26.12.2.1 por el canal dev (tag v26.12.2.1). Simular y ejecución: Manviel 34 traspasadas, Pharma 12 y 2 sin empresa sin tocar (movimientos 66 y 142), ninguna a revisar. Por SQL después: 0 interacciones a persona con empresa, mismos movimientos (227 y 248), 34 y 12 descripciones con « · persona». MARGAFRIQUE: la visita del 22-07-2026 «Visita presencial · Bacem SAIDANE» con sus 6 comentarios. SPA TOMOCA LABELLE: 01-09, 22-09 y 23-11 (la del 23-11 ya estaba grabada a la empresa). Segunda pasada, 0 en las dos.

## Historial
- 2026-12-02 Claude Code: ficha creada desde la sesión de la incidencia «Visitas que desaparecen en el CRM».
- 2026-12-02 Claude Code: implementado `TraspasarInteraccionesAEmpresa` en la codeunit 50089 y el report 50025 lo llama; compila sin warnings nuevos de CodeCop. Versión 26.12.2.1.
- 2026-12-02 Claude Code: publicada la 26.12.2.1 en BC25_DESARROLLO. Antes de probar, por SQL en BC25_DESARROLLO: Enteco_Manviel 208 movimientos, 34 grabados a una persona con empresa; Enteco_Pharma 220 movimientos, 4 a una persona con empresa y 2 sin empresa (la copia es anterior a las de Pedro de octubre y noviembre).
- 2026-12-02 Claude Code: Daniel decide traspasar las 46 interacciones, no solo las 31 de Joss.
- 2026-12-02 Claude Code: pruebas 1 y 2 en BC25_DESARROLLO con Simular. Manviel: 34 a traspasar, 0 a revisar, 0 sin empresa. Pharma: 4 a traspasar (la copia no tiene las de Pedro de octubre y noviembre), 0 a revisar, 2 sin empresa. Por SQL, mismo número de movimientos (208 y 220) y misma huella de nº de movimiento, contacto, empresa y descripción antes y después: Simular no grabó nada. El Excel se revisa en la ejecución real, porque el navegador de la sesión no guarda la descarga.
- 2026-12-02 Claude Code: pruebas 3 a 5 en BC25_DESARROLLO sin Simular: Manviel 34 traspasadas, Pharma 4 y 2 sin empresa; por SQL 0 a persona con empresa y mismos movimientos; MARGAFRIQUE y TOMOCA comprobadas en la ficha del contacto y por SQL; la segunda pasada no encuentra nada.
- 2026-12-02 Claude Code: con el sí de Daniel, push de master y publicada la 26.12.2.1 en producción (BC252) por el canal dev, como la 00007 (antes 26.11.26.1); tag v26.12.2.1. Por SQL antes de lanzar: Manviel 227 movimientos, 34 a persona con empresa; Pharma 248, 12.
- 2026-12-02 Claude Code: prueba 6, Simular en producción: Manviel 34 a traspasar, 0 a revisar; Pharma 12 a traspasar, 0 a revisar, 2 sin empresa. Por SQL, misma huella antes y después: no grabó nada.
- 2026-12-02 Claude Code: con el sí de Daniel, ejecutado sin Simular en producción (BC252): Manviel 34 y Pharma 12 traspasadas, 2 sin empresa sin tocar. Comprobado por SQL y con la segunda pasada (0). Estado `desplegado`.
- 2026-12-02 Claude Code: destilado a «ENTECO CRM» (interacciones siempre a la empresa) y creada la ficha 00031 de MigracionBC para que no vuelva a pasar.
- 2026-12-02 Claude Code: finalizada por Daniel (destilada antes a «ENTECO CRM»); movida a finalizados/.
