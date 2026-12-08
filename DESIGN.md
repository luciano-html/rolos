---
name: Rolo's
description: Estudio mostaza, metal satinado terracota y tinta espresso para comida casera al paso en Santa Fe.
colors:
  espresso: "#2B140C"
  cacao: "#7B4B34"
  quemado: "#A83F0C"
  terracota: "#B57A5B"
  arena: "#D49A79"
  oro: "#E7A84E"
  mostaza: "#DF9E23"
  amarillo: "#F0BE25"
  luz: "#F3C230"
  manteca: "#FCE37D"
  hueso: "#FFF6E5"
  ocre-trama: "#9E690B"
  quemado-hondo: "#8A3208"
  papel: "#FFFDF8"
  papel-error: "#FBEADF"
  metal-alto: "#9D5737"
  metal-medio: "#974B28"
  metal-bajo: "#9C4318"
  piso: "#ECB427"
  sombra-estudio: "#7A4605"
  estudio-foco: "#2A2A2A"
  estudio-medio: "#1A1A1A"
  estudio-fondo: "#101010"
  estudio-negro: "#0B0B0B"
  negro-vineta: "#000000"
typography:
  display:
    fontFamily: "Anton, Bowlby One SC, Impact, sans-serif"
    fontSize: "clamp(2rem, 4.27vw, 5.4rem)"
    fontWeight: 400
    lineHeight: 1.04
    letterSpacing: "0.012em"
  retro:
    fontFamily: "Bowlby One SC, Righteous, cursive, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "0.04em"
  script:
    fontFamily: "Pacifico, Georgia, serif"
    fontSize: "1.55rem"
    fontWeight: 400
    lineHeight: 1.25
  body:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.5
  label:
    fontFamily: "Plus Jakarta Sans, system-ui, -apple-system, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 800
    lineHeight: 1.25
    letterSpacing: "0.04em"
  step-0-75:
    fontSize: "0.75rem"
  step-0-76:
    fontSize: "0.76rem"
  step-0-78:
    fontSize: "0.78rem"
  step-0-85:
    fontSize: "0.85rem"
  step-0-94:
    fontSize: "0.94rem"
  step-1:
    fontSize: "1rem"
  step-1-1:
    fontSize: "1.1rem"
  step-1-25:
    fontSize: "1.25rem"
  step-1-45:
    fontSize: "1.45rem"
  step-1-65:
    fontSize: "1.65rem"
  step-1-8:
    fontSize: "1.8rem"
  step-2:
    fontSize: "2rem"
  step-2-4:
    fontSize: "2.4rem"
  step-3-4:
    fontSize: "3.4rem"
  step-4:
    fontSize: "4rem"
  step-5-4:
    fontSize: "5.4rem"
  step-6-2:
    fontSize: "6.2rem"
rounded:
  sm: "10px"
  md: "14px"
  lg: "20px"
  frame: "28px"
  pill: "999px"
spacing:
  xs: "0.4rem"
  sm: "0.75rem"
  md: "1.25rem"
  lg: "2rem"
  xl: "3.75rem"
components:
  button-hero:
    backgroundColor: "{colors.hueso}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.lg}"
    padding: "1.05rem 1.4rem"
  button-header:
    backgroundColor: "{colors.hueso}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.pill}"
    padding: "0.5rem 1.05rem"
  button-submit:
    backgroundColor: "{colors.quemado}"
    textColor: "{colors.hueso}"
    rounded: "{rounded.md}"
    padding: "0.8rem 1.5rem"
  button-submit-hover:
    backgroundColor: "{colors.quemado-hondo}"
    textColor: "{colors.hueso}"
  button-secondary:
    backgroundColor: "{colors.arena}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.sm}"
    padding: "0.5rem 0.65rem"
  chip-status:
    backgroundColor: "{colors.manteca}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.pill}"
    padding: "0.15rem 0.55rem"
  state-active:
    backgroundColor: "{colors.amarillo}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.sm}"
  card-sheet:
    backgroundColor: "{colors.hueso}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.lg}"
    padding: "1.35rem"
  input-field:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.sm}"
    padding: "0.6rem 0.8rem"
---

# Design System: Rolo's

## Overview

**Creative North Star: "El estudio mostaza de la R coronada"**

La web se ve como la fotografía de la marca: un ciclorama mostaza con luz suave, el logotipo facetado en metal terracota, la corona en oro viejo y Rolo en primer plano. El header y la franja inferior son metal satinado cálido. Todo el texto y los contornos usan tinta espresso en lugar de negro.

Sobre esa base se mantiene la mecánica neo-brutalista de la compra: contornos marcados, sombras sin desenfoque y botones que se hunden al tocarlos.

**Key Characteristics:**
- Una sola familia cálida: espresso, naranja quemado, terracota, oro, mostaza y crema hueso. Sin verdes, cianes, limas ni rojos tomate.
- Trama de marca (corona de 5 puntas y «R» facetada, solo contorno) sobre las superficies mostaza.
- Luz de estudio desde arriba a la derecha en el header y el hero.
- Piezas 3D reales (logotipo, emblema, personaje) como imágenes transparentes, nunca imitadas con CSS.
- Footer en negro de estudio, la única superficie fuera de la familia cálida.

## Colors

Los doce colores de los documentos de marca, más los derivados mínimos que exige una interfaz.

### Primary
- **Mostaza Rolo's** (`mostaza`): fondo dominante: base del hero y de las secciones de pedido.
- **Naranja Quemado** (`quemado`): acción y precio: botón de envío a WhatsApp, nombres de sabores, titulares sobre fondo claro, badge "Desde".
- **Terracota Tostado** (`terracota`): tono medio del metal del logotipo; referencia material, no apto para texto.

### Secondary
- **Marrón Espresso** (`espresso`): texto principal, contornos, sombras duras y anillos de foco.
- **Cacao Profundo** (`cacao`): texto secundario sobre fondos claros, filetes que separan el metal.
- **Oro Viejo** (`oro`): subrayado de navegación activa, ✦ de la franja, acentos del footer.

### Tertiary
- **Amarillo Cálido** (`amarillo`): estado activo: pack alcanzado, botón `+`, caja de total, wordmark del footer.
- **Luz de Estudio** (`luz`): centro superior del degradado de ciclorama.
- **Manteca** (`manteca`): chips informativos, aviso de ahorro, pestaña activa del dock.
- **Arena Cálida** (`arena`): brillo difuso del metal y botones secundarios (*Ver Rolo*).
- **Ocre de Trama** (`ocre-trama`): trazo de la trama de marca, al 15% de opacidad.

### Neutral
- **Crema Hueso** (`hueso`): fondo base, tarjetas, texto sobre metal y sobre naranja.
- **Papel** (`papel`, derivado): campos, hoja de menú y superficies que necesitan despegarse del hueso.
- **Papel Error** (`papel-error`, derivado): fondo de campo inválido.

### Material: metal satinado
`metal-alto` → `metal-medio` → `metal-bajo` en degradado vertical, con cepillado horizontal (`--cepillado`) y un reflejo difuso de arena. Son versiones oscurecidas de terracota y naranja quemado para que el texto crema cumpla AA.

### Estudio
`piso` y `sombra-estudio` modelan el ciclorama mostaza y sus sombras. `estudio-foco` → `estudio-negro`, con viñeta en `negro-vineta`, son exclusivos del footer.

### Named Rules
**The Espresso Ink Rule.** No se usa negro puro para texto, contornos ni sombras de interfaz; la tinta es `espresso`.
**The Mustard Text Rule.** Sobre `mostaza` o `amarillo` el texto va en `espresso`. `quemado` (2,7:1) y `hueso` no alcanzan contraste ahí.
**The Dark Metal Rule.** Texto `hueso` solo sobre los tonos `metal-*` o `quemado`; nunca sobre `terracota` pleno (3,3:1).

## Typography

**Display Font:** `Anton` (fallback `Bowlby One SC, Impact, sans-serif`)
**Retro Font:** `Bowlby One SC`, para el cierre del footer y la cortina
**Script Accent Font:** `Pacifico`
**Body / UI Font:** `Plus Jakarta Sans`

**Character:** titulares condensados de cartel y una sans geométrica de pesos altos para escanear precios e ingredientes de un vistazo. El nombre de marca en grande no se compone con fuentes: es la imagen del logotipo 3D.

### Hierarchy
- **Display** (400, `4.27vw` en el hero desktop, `1.8rem`–`3.4rem` en mobile (fluido)): titular de portada en `espresso`; títulos de sección en `quemado`, mayúsculas, `text-wrap: balance`.
- **Title** (Anton o Jakarta 800–900, `1.1rem`–`1.85rem`): sabores, precios, tarjetas, sub-barra de vista.
- **Body** (600–700, `0.85rem`–`1rem`): ingredientes, pasos de cocción, footer.
- **Label** (800–900, `0.75rem`–`0.82rem`, mayúsculas): etiquetas, pills, pestañas.

### Scale
Pasos en rem: `0.75`, `0.76`, `0.78`, `0.85`, `0.94`, `1`, `1.1`, `1.25`, `1.45`, `1.65`, `1.8`, `2`, `2.4`, `3.4`, `4`, `5.4`, `6.2`. Los extremos de cualquier `clamp()` salen de esta lista.

### Named Rules
**The 12px Functional Floor Rule.** Ningún texto interactivo, precio tachado o badge baja de `0.75rem`.
**The Tabular Numerals Rule.** Precios, cantidades y countdown usan `font-variant-numeric: tabular-nums`.

## Layout

- SPA de tres vistas por hash entre un header sticky y el footer.
- **`>= 860px`:** navegación a los costados y emblema centrado sobresaliendo del header. Con la sub-barra visible (Menú, Afiches) el emblema se achica para no taparla.
- **`< 860px`:** emblema, CTA y fila de enlaces.
- **Hero desktop:** dos zonas (logotipo + titular + CTA a la izquierda, Rolo a la derecha apoyado en la franja). Se dimensiona por `--u` (1% del ancho, tope 2000px): hero `32.75`, logotipo `31.7`, titular `4.27`, personaje desde el `53%`.
- **Hero mobile:** una columna centrada: logotipo, titular, ubicación, CTA, personaje.
- **Pedido:** `>= 768px` carta y mostrador en dos columnas; `< 768px` app táctil con dock inferior.
- Márgenes fluidos `clamp(1rem, 3vw, 2.5rem)`.

## Elevation & Depth

Dos lenguajes con roles distintos: **sombra dura sin desenfoque** en espresso para lo que se puede tocar, y **sombra suave cálida** para los objetos fotográficos y el metal.

### Shadow Vocabulary
- **Dura SM / MD / LG** (`3px 3px 0` / `5px 5px 0` / `8px 8px 0` en `espresso`): controles, tarjetas, hoja de menú y modal.
- **Objeto de estudio** (`drop-shadow(-14px 10px 16px rgba(122,70,5,.38))`): personaje y logotipo; la sombra cae hacia abajo y a la izquierda.
- **Metal** (`0 2px 8px rgba(43,20,12,.2)`): header.

### Named Rules
**The Physical Press Rule.** En `:hover` y `:active` el botón se desplaza hacia su sombra dura y la reduce en la misma proporción.

## Shapes

- Escala cerrada: `10px` controles y campos, `14px` botones y tarjetas, `20px` contenedores, `28px` marcos, `999px` píldoras.
- Bordes `2px` en controles, `2.5px`–`4px` en marcos.
- La faceta octogonal vive en el logotipo, el emblema y la trama; no se replica recortando cajas de la interfaz.

## Components

### Buttons
- **Hero y header:** `hueso` con contorno y sombra `espresso`; son el elemento de mayor contraste sobre mostaza y metal.
- **Envío / siguiente paso:** `quemado` con texto `hueso`, hover `quemado-hondo`.
- **Secundario:** `arena` con texto `espresso`.
- **Foco:** anillo `3px` en `espresso`; sobre metal, en `hueso`.

### Chips & Pack Indicators
Chips `manteca`; el tramo de pack alcanzado pasa a `amarillo`. No son clickeables. Los tramos, el total y los avisos dentro de un panel son bloques de color sin contorno ni sombra.

### Cards / Containers
`hueso` o `papel` con contorno `espresso` y sombra dura según jerarquía. Dentro de un panel no se anida otra tarjeta: se separa con un filete de `2px` en `espresso`.

### Inputs / Fields
`papel`, borde `2px espresso`, alto mínimo `48px`. Error: borde `quemado`, fondo `papel-error` y mensaje asociado por `aria-describedby`.

### Navigation
Header de metal satinado, texto `hueso`, activo con subrayado `oro` (desktop) o pastilla `espresso` (mobile). Dock inferior `hueso` en la app de pedido.

### Signature Components
- **Emblema «R» coronada** (`assets/img/rolos-icono.png`): enlace a inicio.
- **Logotipo 3D** (`assets/img/rolos-wordmark.webp`): solo en el hero.
- **Rolo hiperrealista** (`assets/img/rolo-3d.webp`): recortado por la franja a la altura del aluminio.
- **Trama de marca** (`assets/img/trama-rolos.svg`): `150px` en mobile, `190px` en desktop.
- **Cortina de transición:** `quemado` a pantalla completa.

## Do's and Don'ts

### Do:
- **Do** usar los tokens de `:root` en `styles.css`; no escribir hex sueltos.
- **Do** mantener WCAG AA: `4.5:1` en texto normal, `3:1` en titulares grandes.
- **Do** mantener objetivos táctiles de al menos `44px` en acciones.
- **Do** usar los assets transparentes oficiales para logotipo, emblema y personaje.
- **Do** respetar `prefers-reduced-motion`.

### Don't:
- **Don't** reintroducir verde diner, cian, lima, rojo tomate ni negro puro como tinta.
- **Don't** poner fondos o placas detrás del logotipo 3D.
- **Don't** convertir el metal en cromo o espejo: brillo satinado y difuso.
- **Don't** dejar que la trama compita con el titular, el CTA o el personaje.
- **Don't** agregar curvas bounce ni ocultar secciones en `opacity: 0` al cargar.
