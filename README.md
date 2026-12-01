# Cyber Predictions Audit

Material de investigación para **“¿Acertaron los escenarios del futuro cyber? Auditoría retrospectiva de predicciones explícitas en conferencias de ciberseguridad, 2005–2018”**.

- **Sitio público:** [cyberpredictionsaudit.org](https://cyberpredictionsaudit.org/) · [www.cyberpredictionsaudit.org](https://www.cyberpredictionsaudit.org/) · [cpa.federicopacheco.com](https://cpa.federicopacheco.com/)
- **Alojamiento:** Cloudflare Pages (`cyber-predictions-audit`).
- **Publicación vigente.** La adenda factual retrospectiva v2.4 se publicó el 29 de noviembre de 2026. El registro reúne las adendas en español e inglés y el suplemento reproducible. [DOI 10.5281/zenodo.24661785](https://doi.org/10.5281/zenodo.24661785) · [Registro público en Zenodo](https://zenodo.org/records/24661785)
- **Análisis metodológico publicado:** v2.0 (13 de octubre de 2026), [español](https://doi.org/10.5281/zenodo.23342918) e [inglés](https://doi.org/10.5281/zenodo.23341844). Las versiones 1.5 y 1.6 se conservan como antecedentes.
- **Estrategia editorial y de venues:** 1.7 (18 de septiembre de 2026)
- **Propuesta RSAC vigente:** 2.0; contraste RSAC y otros venues: 1.9 (18 de septiembre de 2026)
- **Estado académico:** resultados originales congelados; revisión focal del autor completada con apoyo de cuatro IAs; validación humana independiente pendiente. El sitio público enlaza la edición metodológica v2.0 y distingue sus resultados del corpus histórico.
- **Citación.** `CITATION.cff` identifica el conjunto de datos histórico y contiene las referencias del preprint metodológico v2.0 y de la adenda factual v2.4.
- **Licencias:** MIT para software; CC BY 4.0 para aportes originales de investigación y base de datos. Las citas literales y recursos de terceros quedan excluidos; ver `RIGHTS.md`.

## Resultados de la revisión factual v2.4

De las 120 predicciones, 50 quedaron cumplidas, 4 incumplidas y 66 indeterminadas. Se cumplieron 50 de las 54 con desenlace binario (92,6 %). La cobertura binaria bajó de 89/120 en el histórico a 54/120 en la revisión. [Ficha de metadatos](outputs/metadatos_borrador_zenodo_v2_4.json) · [Comprobante de publicación](outputs/borrador_zenodo_v2_4_2026-11-29.json)

## Resultados históricos

- 120 predicciones con horizonte vencido.
- 54 cumplidas, 35 incumplidas y 31 indeterminadas.
- Tasa descriptiva entre los 89 casos resolubles: 60,7%.
- IC Wilson descriptivo: 50,3–70,2%; extremos con indeterminados: 45,0–70,8%.
- Bootstrap exploratorio por sesión: 47,0–72,1%.
- La familia `Security Nightmares` concentra 73/120 casos.
- Diagnóstico exploratorio al excluir una sesión: 58,5–63,5% entre resolubles.
- La indeterminación por dificultad proxy va de 18,2% (baja) a 32,6% (alta); no se imputan resultados.
- Auditoría v1.4: un incumplimiento y 17 indeterminados sin URL probatoria; 14 indeterminados con URL para revisión de suficiencia.
- Consulta de encabezados a 218 localizadores: 161 accesibles, 13 no encontrados, 23 bloqueados/limitados, 18 fallos de red y 3 otros errores. No se archivó contenido.
- Siete predicciones usan `CCC-2013-034` frente a `CCC-2013-043` en el orden S3; orden y URL coinciden. Los originales no se corrigen silenciosamente.
- Otra serie de siete casos (`CCC-2018-085`) usa una URL de predicción 404; el orden S3 contiene una alternativa oficial que responde 200. Se muestran ambos localizadores.
- El marco maestro original de 189 sesiones ya está publicado y sus 138 IDs S3 coinciden con el orden congelado. Las 51 no S3 tienen registro individual: 29 archivo pendiente, 4 revisión manual pendiente, 17 paper pendiente y 1 S1 al corte original. Después se recuperaron dos papers Virus Bulletin y tres decks Black Hat S3; tres decks adicionales quedaron S2. No se añaden retroactivamente al corpus.
- La revisión v1.7 identifica un antecedente empírico directo (Schatz y Bashroush, 2019), replantea las preguntas de investigación alrededor de auditabilidad y robustez, y separa las estrategias de RSAC, Black Hat y DEF CON.
- La revisión v1.9 documenta tres aciertos asociados a RSAC con distinto valor informativo y un caso direccionalmente correcto pero fuera de plazo; no calcula una tasa por venue.
- La versión 2.0 abre el CFP con un acierto RSAC y congela 13 predicciones oficiales de RSAC 2026–2028 antes de adjudicarlas; esta cohorte queda separada del corpus histórico.

## Contenido del repositorio

- `outputs/paper_auditoria_predicciones_cyber_v1.6.md`: nuevo borrador exploratorio, con RQ metodológica posterior al análisis y divulgación explícita de Codex como codificador inicial.
- `outputs/nota_cambios_paper_v1.6.md`: decisiones editoriales, procedencia y comprobaciones del reencuadre.
- `work/convalidacion_ia_v1.0/CONCILIACION_REVISION_AUTOR_2026-09-23.md`: revisión focal del autor, seis desacuerdos de desenlace y límites de la evidencia.
- `outputs/paper_auditoria_predicciones_cyber_v1.5.md`: manuscrito anterior preservado; corrige la procedencia del marco sin alterar desenlaces.
- `outputs/anexo_metodologico_y_trazabilidad_v1.5.md`: trazabilidad vigente.
- `outputs/recuperacion_marco_y_fuentes_v1.5.md`: 189 IDs originales y revisión focal de las 17 fuentes Virus Bulletin pendientes.
- `outputs/regla_cierre_y_revision_decks_v1.6.md`: regla multiformato de cierre, seis decks oficiales inspeccionados y divergencia entre título anunciado y charla real de VB2006.
- `outputs/estrategia_research_y_venues_2027_v1.7.md`: diagnóstico de madurez, RQ revisadas, diferencia frente al prior art y estrategia para RSAC, Black Hat y DEF CON.
- `outputs/brief_autoria_rsac_2027_v1.7.md`: banco factual, decisiones y checklist para que el autor redacte la propuesta RSAC 2027 con voz propia.
- `outputs/narrativa_y_borrador_rsac_2027_v1.8.md`: motivación del autor, cinco casos extremos y borrador ajustado a los campos oficiales de RSAC.
- `outputs/contraste_rsac_y_venues_v1.9.md`: casos RSAC acertados, control negativo, contraste con otros venues y narrativa revisada para el CFP.
- `outputs/propuesta_rsac_2027_v2.0.md`: título, abstract, detalle privado, takeaways y arco de 50 minutos revisados.
- `outputs/protocolo_registro_rsac_2026_2028_v2.0.md`: reglas pre-adjudicación para la extensión prospectiva de RSAC.
- `work/registro_rsac_2026_2028_v2.0.csv`: 13 afirmaciones atómicas del informe oficial RSAC 2026–2028, sin desenlaces consultados ni puntuados.
- `outputs/paper_auditoria_predicciones_cyber_v1.4.md`: manuscrito anterior preservado, anterior a la recuperación del marco.
- `outputs/anexo_metodologico_y_trazabilidad_v1.4.md`: anexo anterior preservado.
- `outputs/auditoria_muestra_y_evidencia_v1.4.md`: triage de 120 casos y 138 sesiones S3.
- `outputs/revision_disponibilidad_fuentes_2026-09-15.md`: foto de disponibilidad HTTP sin contenido remoto.
- `outputs/auditoria_compromiso_y_operacionalizacion_v1.4.md`: mapa de revisión A/B y pistas modales.
- `outputs/protocolo_ampliacion_estratificada_v1.5.md`: selección futura separada del corpus congelado, con marco original recuperado.
- `outputs/protocolo_ampliacion_estratificada_v1.4.md`: diseño anterior preservado.
- `outputs/protocolo_replica_prospectiva_operativo_v1.4.md`: tarjeta, baseline y puntuación listos, sin pronósticos reales.
- `outputs/plan_deposito_doi_y_preregistro_v1.4.md`: plan de archivo con licencias mixtas; DOI no creado.
- `outputs/nota_revision_focal_caso_p0_v1.4.md`: búsqueda inicial no exhaustiva del único fallo sin URL, sin recodificación.
- `outputs/paper_auditoria_predicciones_cyber_v1.3.md`: manuscrito anterior preservado.
- `outputs/anexo_metodologico_y_trazabilidad_v1.3.md`: anexo anterior preservado.
- `outputs/diagnosticos_adicionales_v1.3.md`: influencia por sesión, indeterminación y evidencia débil.
- `outputs/protocolo_replica_prospectiva_v1.3.md`: diseño de una réplica con probabilidades y baselines preregistrados.
- `outputs/auditoria_preapertura_repo_v1.3.md`: revisión previa de historial y logs, con límites explícitos.
- `outputs/paper_auditoria_predicciones_cyber_v1.2.md`: manuscrito anterior preservado.
- `outputs/anexo_metodologico_y_trazabilidad_v1.2.md`: anexo anterior preservado.
- `outputs/analisis_robustez_y_representatividad_v1.2.md`: incertidumbre, referencias base, concentración, proxies y modelo.
- `outputs/codebook_proxies_v1.2.md`: reglas exactas de especificidad y dificultad exploratorias.
- `outputs/protocolo_preservacion_fuentes_v1.2.md`: niveles de preservación completos y pendientes.
- `outputs/nota_publicacion_v1.2.md`: paquete listo y decisiones editoriales pendientes.
- `outputs/auditoria_critica_integral_v1.1.md`: estado de reproducibilidad y pendientes.
- `outputs/plan_validacion_independiente_v1.1.md`: procedimiento para completar la segunda codificación.
- `outputs/paper_auditoria_predicciones_cyber_v1.0.md`: manuscrito original preservado.
- `outputs/resultados_auditoria_v1.0.md`: resultados consolidados.
- `outputs/preregistracion_consolidada_v0.2.md`: criterios preregistrados.
- `outputs/congelacion_corpus_outcome_blind_v1.0.md`: documentación de la congelación del corpus.
- `outputs/protocolo_evaluacion_desenlaces_v1.0.md`: protocolo de evaluación.
- `outputs/auditoria_cierre_final_v1.0.md`: auditoría final de integridad.
- `work/registro_extraccion_congelado_v1.0.csv`: corpus outcome-blind congelado.
- `work/evaluacion_desenlaces_v1.0.csv`: evaluación de desenlaces.
- `work/orden_seleccion_s3_v0.2.csv`: orden de selección documentado.
- `work/analisis_derivado_v1.2.csv`: variables analíticas derivadas por predicción.
- `work/metricas_robustez_v1.2.csv`: resultados numéricos y estado confirmatorio/exploratorio.
- `work/inventario_fuentes_v1.2.csv`: 218 localizadores, claves y hashes de cápsulas textuales.
- `work/registro_candidatos_excluidos_template_v1.2.csv`: esquema prospectivo; no imputa exclusiones pasadas.
- `work/influencia_sesiones_v1.3.csv`: eliminación de cada sesión, una por vez.
- `work/escenarios_indeterminados_v1.3.csv`: escenarios contrafactuales explícitos.
- `work/triage_evidencia_v1.4.csv`: prioridades de revisión por caso, sin recodificación.
- `work/rendimiento_sesiones_s3_v1.4.csv`: productividad documental de las 138 sesiones S3.
- `work/marco_maestro_189_sesiones_v0.9.csv`: copia byte por byte del marco original recuperado (SHA-256 `A9C608FA24B54FFEE534500EBA46FEA1F9B4FB0C331B80C02EE6359762B68EDB`).
- `work/disponibilidad_blackhat_2005_2013_v0.2.csv`, `work/disponibilidad_blackhat_2014_2018_v0.2.csv` y `work/disponibilidad_vb_30_v0.5.csv`: registros originales de calificación de fuente; copias exactas con hashes en la auditoría v1.5.
- `work/reconstruccion_marco_no_s3_template_v1.4.csv`: plantilla vacía histórica, anterior al rescate; no es el inventario.
- `work/estado_enlaces_fuentes_2026-09-15.csv`: resultado HTTP de 218 localizadores.
- `work/revision_compromiso_y_operacionalizacion_v1.4.csv`: ficha de revisión semántica aún no completada.
- `work/tarjeta_pronostico_prospectivo_template_v1.4.csv`: plantilla vacía de nuevos pronósticos.
- `work/alternativas_enlaces_fuentes_v1.4.csv`: localizador oficial alternativo para una URL de predicción rota.
- `site/`: fuente estática reproducible del sitio público, con explorador fila por fila.
- `scripts/`: construcción del sitio y herramientas de doble codificación.

## Reproducibilidad

Los hashes se calculan sobre los bytes canónicos publicados. El registro de extracción y el orden S3 conservan su BOM/final de línea original; la evaluación, resultados y manuscrito v1.0 se canonicalizan como UTF-8 sin BOM y LF. El archivo `.gitattributes` y el constructor del sitio preservan esas reglas entre sistemas operativos. Para construir el sitio completo:

```text
npm run build:site
```

Para regenerar los análisis deterministas v1.2–v1.4, verificar el marco v1.5 y construir el sitio:

```text
npm run check:research
```

El resultado se genera en `dist/` e incluye el sitio, los documentos, los CSV canónicos y derivados, y versiones HTML legibles del paper y del anexo.

La foto HTTP del 15 de septiembre no se regenera en CI porque depende del estado mutable de sitios externos. Para crear una nueva observación fechada, ejecutar `python scripts/comprobar_enlaces_fuentes_v1_4.py` y revisar manualmente los fallos; una respuesta 200 no verifica el contenido.

### Publicación manual en Cloudflare Pages

El proyecto de Direct Upload es `cyber-predictions-audit`. La entrada es un commit público de `main`. En un checkout limpio de ese SHA, con Node 24.18.0, `npm run build:site` produce `dist/` sin instalar dependencias del sitio. Los PDF y ZIP se consultan en los registros de Zenodo enlazados desde la web.

1. Registrar el SHA completo, la aprobación para el destino elegido y la línea base de los tres hosts. Para dar acceso al workflow, los entornos de GitHub `pages-preview` y `pages-production` deben restringirse a `main` y tener aprobación del responsable. Usar la variable de entorno de GitHub Actions `CLOUDFLARE_ACCOUNT_ID` y el secreto `CLOUDFLARE_API_TOKEN` ya autorizados para Pages. Mantener el secreto limitado a esos entornos.
2. En **Actions → Publicar CPA en Pages → Run workflow**, seleccionar la rama `main`, introducir el SHA aprobado y elegir el destino. Cada envío requiere su propia autorización. El workflow comprueba el SHA de la ejecución y la punta remota de `main`, compila desde Git en Ubuntu 24.04 y envía solo `dist/` con Wrangler 4.165.0.
3. Para una **preview** autorizada, elegir `preview`. Abrir la URL inmutable del recibo y cotejar las rutas y los SHA-256 con `dist.sha256`. Pages consume `_headers` como configuración. Comprobar las seis cabeceras, la redirección de las rutas HTML, la respuesta 404, el selector ES/EN, los assets y los DOI. Contrastar los PDF y el ZIP de la adenda con las huellas del comprobante versionado. Comprobar que producción sigue en el ID anterior del recibo.
4. Para **producción**, obtener el OK explícito para el SHA validado y ejecutar un nuevo despacho con `production`. El resumen y el artefacto de Actions registran el SHA, el ID anterior y el ID y la URL del nuevo deployment. Si la ejecución se interrumpe tras enviar, consultar Pages y el recibo antes de repetir. Conservar esos datos con el enlace al PR y al run.
5. Tras publicar, verificar la URL inmutable y repetir la línea base en `cyberpredictionsaudit.org`, `www.cyberpredictionsaudit.org` y `cpa.federicopacheco.com`. Comparar bytes, selector ES/EN, DOI, cabeceras y cadenas de redirección. Registrar por separado el script de Cloudflare Insights y el bloque administrado de robots cuando aparezcan en los dominios personalizados.
6. Si hace falta **revertir**, obtener autorización para el ID de producción anterior registrado. En el mismo proyecto, abrir **Deployments**, seleccionar ese deployment exitoso y elegir **Rollback to this deployment**. Confirmar el ID canónico en Pages y repetir las comprobaciones de los tres hosts frente a la línea base anterior.

Para preparar la validación independiente:

```text
python scripts/generar_paquete_doble_codificacion.py
```

El comando genera una muestra determinista de 30 desenlaces sin los juicios originales y una hoja conservadora con las 115 operacionalizaciones clase B. No puede reconstruir candidatos excluidos porque ese registro no forma parte del paquete publicado.

El repositorio excluye deliberadamente videos, audios, dependencias descargadas,
archivos temporales y copias locales de fuentes. La capa v1.2 añade un inventario
de localizadores y hashes de las cápsulas textuales conservadas. No presenta esos
hashes como copias de los recursos remotos.

El análisis metodológico v2.0 cuenta con depósito público con DOI; esto no implica aceptación editorial ni validación humana independiente. Abrir GitHub facilita la reproducción,
pero no cambia el alojamiento: el sitio permanece en Cloudflare Pages.
