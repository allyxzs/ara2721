# ARA 2721 — Field Biologist · Amphibians: Detailed Usage Guide

![ARA banner](banner.svg)

## English

### Purpose
ARA 2721 is a local-first, trilingual (EN/PT/ES) wildlife agent for a **Field Biologist** studying amphibians. Where a tracker logs encounters, the field biologist designs comparable surveys: standardised effort, environmental covariates, identification confidence and data quality that can support analysis and publication. Everything works offline first, in the field, on your own device.

### Designing a survey
1. Open `index.html` or the GitHub Pages site and choose EN, PT or ES.
2. Define the protocol before going out: method (visual encounter survey, acoustic point count, dip-netting tadpoles, pitfall only under permit), transect or point locations, duration, season and repeat visits.
3. Record covariates every visit: air and water temperature, relative humidity, rainfall in the previous 24 h, moon phase, water level, canopy cover and disturbance. Amphibian activity is weather-driven; without covariates, counts cannot be compared.
4. Standardise effort: same route, same start time relative to sunset, same observer roles (spotter, recorder, photographer).

### Identification and data quality
- Use diagnostic characters: toe webbing and discs, tympanum size, parotoid glands in toads, dorsal ridges, thigh colour pattern, and especially advertisement calls.
- Grade each record: confirmed (photo/call voucher), probable, or cf./sp. Keep vouchers with file names that include date, site code and record ID.
- Measure snout–vent length only under permit and with wet gloves; otherwise estimate size class. Never collect specimens without licences and ethics approval.
- Disinfect boots and nets between water bodies (chytrid fungus and ranavirus hygiene), and do not move animals, water or plants between sites.

### Analysis-ready records
Export sessions with effort and covariates attached, so detection probability can be modelled instead of treating absences as true zeros. Check species accumulation across visits before claiming a site list is complete. Run `node tests/run.mjs` after editing content to verify trilingual parity. Generalise sensitive localities before sharing.

## Português (pt-BR)

### Objetivo
O ARA 2721 é um agente local-first e trilíngue (EN/PT/ES) para o **Biólogo de Campo** que estuda anfíbios. Ele prioriza levantamentos comparáveis: esforço padronizado, covariáveis ambientais, confiança de identificação e qualidade de dados para análise e publicação, funcionando primeiro offline, no campo.

### Desenho do levantamento
1. Abra `index.html` ou o site no GitHub Pages e escolha EN, PT ou ES.
2. Defina o protocolo antes de sair: método (busca visual, ponto de escuta, puçá para girinos), transectos ou pontos, duração, estação e repetições.
3. Registre covariáveis em cada visita: temperatura do ar e da água, umidade, chuva nas 24 h anteriores, fase da lua, nível da água, cobertura do dossel e perturbações.
4. Padronize o esforço: mesmo percurso, mesmo horário em relação ao pôr do sol e papéis fixos na equipe.

### Identificação e qualidade
Use caracteres diagnósticos (membranas e discos nos dedos, tímpano, glândulas parotoides, cristas dorsais, padrão da coxa e vocalização), classifique cada registro como confirmado, provável ou cf./sp., e mantenha fotos e áudios como testemunhos. Só meça ou colete com licença e aprovação ética. Desinfete botas e redes entre corpos d'água contra o fungo quitrídio. Exporte com esforço e covariáveis para modelar detecção, generalize localidades sensíveis e execute `node tests/run.mjs` após editar conteúdo.

## Español

### Objetivo
ARA 2721 es un agente local-first y trilingüe (EN/PT/ES) para el **Biólogo de Campo** que estudia anfibios. Prioriza muestreos comparables: esfuerzo estandarizado, covariables ambientales, confianza de identificación y calidad de datos para análisis y publicación, funcionando primero sin conexión, en el campo.

### Diseño del muestreo
1. Abre `index.html` o el sitio en GitHub Pages y elige EN, PT o ES.
2. Define el protocolo antes de salir: método (búsqueda visual, punto de escucha, red para renacuajos), transectos o puntos, duración, estación y repeticiones.
3. Registra covariables en cada visita: temperatura del aire y del agua, humedad, lluvia de las 24 h previas, fase lunar, nivel del agua, dosel y perturbaciones.
4. Estandariza el esfuerzo: misma ruta, misma hora respecto al atardecer y roles fijos en el equipo.

### Identificación y calidad
Usa caracteres diagnósticos (membranas y discos en los dedos, tímpano, glándulas parotoides, crestas dorsales, patrón del muslo y canto), clasifica cada registro como confirmado, probable o cf./sp., y guarda fotos y audios como testimonios. Solo mide o recolecta con permisos y aprobación ética. Desinfecta botas y redes entre cuerpos de agua contra el hongo quitridio. Exporta con esfuerzo y covariables para modelar la detección, generaliza localidades sensibles y ejecuta `node tests/run.mjs` tras editar contenido.
