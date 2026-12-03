[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# schema-org-templates-br

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![JSON-LD](https://img.shields.io/badge/format-JSON--LD-blue.svg)

`schema-org-templates-br` es un conjunto gratuito y de código abierto de
plantillas JSON-LD para empresas de servicios brasileñas: clínicas médicas y
odontológicas, clínicas de estética, despachos de abogados, estudios
contables, inmobiliarias, constructoras, agencias de marketing, arquitectos y
profesionales independientes. Cada plantilla es un `@graph` completo y
coherente internamente, con valores `@id` totalmente calificados, dirección
postal brasileña, número de teléfono en E.164, horario de atención, área de
servicio, fundador y un `FAQPage` mínimo. Todos los datos son ficticios y
fueron escritos desde cero.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

Las plantillas, la guía de campos y la guía de errores están escritas en
portugués de Brasil, porque el público son las empresas brasileñas y las
personas que construyen sus sitios. Este README existe en inglés, portugués y español.

## De un vistazo

| | |
|---|---|
| Qué es | Plantillas JSON-LD de schema.org para empresas de servicios brasileñas |
| Para quién es | Empresas brasileñas y las personas que construyen sus sitios (desarrolladores, profesionales de SEO, agencias) |
| Problema que resuelve | Los ejemplos genéricos de JSON-LD traen dirección y teléfono en formato de EE. UU. y nodos sueltos que no describen una entidad coherente |
| Qué incluye | 12 plantillas por segmento, `@graph` enlazado con `@id` totalmente calificado, dirección brasileña y teléfono E.164, guía de campos, guía de errores, guía de validación |
| Idioma del contenido | Portugués de Brasil (plantillas y guías), README en inglés, portugués y español |
| Superficies relacionadas | Resultados enriquecidos de Google, Schema Markup Validator, Prueba de resultados enriquecidos, búsqueda con IA |
| Limitaciones | Cubre la página de inicio de una empresa con una sola sede y una página de perfil de profesional, sin calificaciones ni reseñas |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué incluye](#qué-incluye)
- [Plantillas](#plantillas)
- [Elección de tipos](#elección-de-tipos)
- [Editores: portales de noticias y blogs de contenido](#editores-portales-de-noticias-y-blogs-de-contenido)
- [Cómo usar](#cómo-usar)
- [Cómo validar](#cómo-validar)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

La mayoría de los ejemplos de JSON-LD publicados en internet están escritos
para una empresa genérica de Estados Unidos: nombres de estado escritos
completos, teléfonos sin código de país, nodos sueltos sin vínculo entre sí.
Una clínica o un despacho de abogados brasileño que copia uno de esos
ejemplos termina con `addressRegion` escrito como "Minas Gerais" en lugar de
"MG", un teléfono sin `+55`, `sameAs` apuntando a perfiles que no existen y un
`FAQPage` que repite preguntas que nadie ve en la página. Estas plantillas
parten del caso brasileño y mantienen cada nodo unido a los demás por `@id`,
de modo que los datos estructurados describen una sola entidad coherente.

## Qué incluye

```
templates/   12 JSON-LD templates, one per segment (.jsonld)
docs/        guides in Brazilian Portuguese
  campos-por-segmento.md   required and recommended fields per segment
  erros-comuns.md          common mistakes and how to fix them
  como-validar.md          how to validate before publishing
```

Todas las plantillas de empresa tienen la misma columna vertebral:

1. La entidad principal de la página primero en el `@graph` (la empresa, o la
   persona en la página de perfil).
2. `WebPage` (o `ProfilePage`) con `isPartOf` apuntando al `WebSite` y
   `hasPart` apuntando al `FAQPage`.
3. `WebSite` con `publisher` apuntando a la empresa.
4. `Person` para el fundador, con su propio `@id` y `worksFor` apuntando de
   vuelta a la empresa.
5. `FAQPage` con `isPartOf` apuntando a la página y `mainEntity` apuntando a
   nodos `Question` que existen en el mismo grafo.
6. `OfferCatalog` con los servicios, cada uno con `provider` apuntando a la
   empresa.

## Plantillas

| Segmento | Tipo schema.org | Archivo |
|---|---|---|
| Clínica médica | `MedicalClinic` | [templates/clinica-medica.jsonld](templates/clinica-medica.jsonld) |
| Clínica odontológica | `Dentist` | [templates/clinica-odontologica.jsonld](templates/clinica-odontologica.jsonld) |
| Clínica de estética | `HealthAndBeautyBusiness` | [templates/clinica-estetica.jsonld](templates/clinica-estetica.jsonld) |
| Despacho de abogados | `LegalService` | [templates/advocacia.jsonld](templates/advocacia.jsonld) |
| Estudio contable | `AccountingService` | [templates/contabilidade.jsonld](templates/contabilidade.jsonld) |
| Inmobiliaria | `RealEstateAgent` | [templates/imobiliaria.jsonld](templates/imobiliaria.jsonld) |
| Constructora | `GeneralContractor` | [templates/construtora.jsonld](templates/construtora.jsonld) |
| Agencia o consultoría de marketing | `LocalBusiness` + `knowsAbout` | [templates/agencia-marketing.jsonld](templates/agencia-marketing.jsonld) |
| Arquitecto | `LocalBusiness` + `knowsAbout` | [templates/arquiteto.jsonld](templates/arquiteto.jsonld) |
| Profesional independiente (autor, especialista) | `Person` + `ProfilePage` | [templates/profissional-liberal.jsonld](templates/profissional-liberal.jsonld) |
| Portal de noticias (editor con redacción) | `NewsMediaOrganization` + `NewsArticle` | [templates/portal-de-noticias.jsonld](templates/portal-de-noticias.jsonld) |
| Blog de contenido (editor sin redacción) | `Organization` + `BlogPosting` | [templates/blog-de-conteudo.jsonld](templates/blog-de-conteudo.jsonld) |

## Elección de tipos

Cada tipo se verificó en schema.org (versión de desarrollo, septiembre de
2026). La [documentación de negocios locales](https://developers.google.com/search/docs/appearance/structured-data/local-business) de Google
pide el subtipo de `LocalBusiness` más específico disponible, así que la regla aquí es: el tipo más
específico que exista y no esté obsoleto.

- **Despacho de abogados: `LegalService`, no `Attorney`.** [`Attorney`](https://schema.org/Attorney)
  todavía existe en schema.org, pero su página indica que está obsoleto porque `LegalService` es
  más inclusivo y menos ambiguo.
- **Agencia de marketing y arquitecto: `LocalBusiness`, no
  `ProfessionalService`.** [`ProfessionalService`](https://schema.org/ProfessionalService)
  también sigue existiendo, pero
  schema.org lo marca como obsoleto por la confusión con `Service`. No existe
  un tipo específico para una agencia de marketing ni para un estudio de
  arquitectura, así que las plantillas usan el tipo padre `LocalBusiness` y
  describen la especialidad con `knowsAbout` (aceptado en `Organization` y
  `Person`) y con los servicios en `hasOfferCatalog`.
- **Clínica de estética: `HealthAndBeautyBusiness`, no `BeautySalon`.**
  `BeautySalon` es un subtipo de `HealthAndBeautyBusiness` y corresponde a un
  salón de belleza. Una "clínica de estética" brasileña suele ofrecer
  procedimientos faciales y corporales que van más allá de un salón, así que el
  tipo padre la describe con menos riesgo de inducir a error. Si los
  procedimientos los realiza un médico, `MedicalClinic` puede ser la opción
  más precisa.
- **Las clínicas médicas y odontológicas** usan `medicalSpecialty` con valores
  de la enumeración `MedicalSpecialty` de schema.org (`PrimaryCare` y
  `Dentistry` en las plantillas).

## Editores: portales de noticias y blogs de contenido

Dos plantillas cubren sitios que publican contenido y obtienen ingresos con
él, mediante anuncios de display (AdSense, Ad Manager o AdX), tráfico de
búsqueda, tráfico de búsqueda con IA o arbitraje de tráfico pago. Describen
una página de artículo, no una página de empresa, así que el grafo es
distinto:

1. El artículo (`NewsArticle` o `BlogPosting`) primero, con `author`
   apuntando a un `Person` y `publisher` apuntando a la organización.
2. `WebPage` con `mainEntity` apuntando al artículo y `breadcrumb`
   apuntando a un `BreadcrumbList`.
3. `Person` para el autor, con una página de autor en `url`, `knowsAbout`
   y `sameAs`.
4. El editor: `NewsMediaOrganization` para un portal con redacción,
   `Organization` para un blog de contenido. Ambos con `logo` y
   `publishingPrinciples`.
5. `WebSite` con `publisher` apuntando a la organización.

**Qué tipo elegir.** Usa [`NewsMediaOrganization`](https://schema.org/NewsMediaOrganization)
solo cuando el sitio tenga una redacción y publique sus políticas editoriales.
El tipo tiene propiedades propias para eso: `ethicsPolicy`,
`correctionsPolicy`, `verificationFactCheckingPolicy`, `masthead`,
`ownershipFundingInfo`, `actionableFeedbackPolicy` y
`unnamedSourcesPolicy`, entre otras. Cada una apunta a una página que
existe en el sitio. Un blog sin redacción usa `Organization` con
[`publishingPrinciples`](https://schema.org/publishingPrinciples) apuntando
a su política editorial.

**Qué recomienda Google para artículos.** La [documentación de Article](https://developers.google.com/search/docs/appearance/structured-data/article) de Google
(actualizada en septiembre de 2026) no enumera propiedades obligatorias. Las
recomendadas son `headline`, `image` (las plantillas usan tres relaciones de
aspecto, 1x1, 4x3 y 16x9), `datePublished`, `dateModified` en ISO 8601 con
zona horaria, y `author` como `Person` u `Organization` con `name` y
`url`. Cada autor va en su propia entrada `author`.

**Lo que el schema no hace por la monetización.** Ninguna propiedad de
schema.org declara AdSense, Ad Manager o AdX, y los datos estructurados no
influyen en la aprobación de anuncios ni en los ingresos publicitarios. Para
contenido patrocinado, el artículo puede llevar
[`sponsor`](https://schema.org/sponsor) apuntando a la organización
patrocinadora, y los enlaces pagados en el texto usan `rel="sponsored"`, como
pide la [documentación de atributos de enlace](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) de Google.
Para sitios que compran tráfico (arbitraje), el marcado es el mismo: lo que
importa es que `dateModified` cambie solo cuando el contenido realmente
cambia, y que las páginas no se produzcan en masa solo para posicionar. Las
[políticas de spam](https://developers.google.com/search/docs/essentials/spam-policies) de Google
llaman a eso abuso de contenido a escala.

**Para la búsqueda con IA.** Un autor con una página de autor real, `sameAs`
a perfiles existentes y una política editorial publicada facilitan que un
sistema de búsqueda identifique quién escribió el texto y quién lo publica.
Eso ayuda a la desambiguación. No garantiza una cita.

## Cómo usar

1. Copia la plantilla de tu segmento.
2. Reemplaza `https://example.com.br/` por tu dominio en todas partes,
   manteniendo los fragmentos (`#organization`, `#website`, `#webpage`,
   `#fundador`, `#faq`).
3. Reemplaza cada valor ficticio por datos reales: nombre, dirección, código
   postal, coordenadas, teléfono, horario, servicios y fundador.
4. En `sameAs`, deja solo perfiles que existan y pertenezcan a la empresa.
   Elimina todo marcador de posición que no reemplaces. Un `sameAs` que apunta
   a un perfil inexistente debilita la identificación de la entidad.
5. Reescribe el `FAQPage` con las preguntas y respuestas visibles en la
   página, palabra por palabra. Si la página no tiene preguntas frecuentes
   visibles, elimina el `FAQPage`, los nodos `Question` y el `hasPart` de la
   página.
6. Publica dentro de `<script type="application/ld+json">` en el HTML de la página.

## Cómo validar

Detalles en [docs/como-validar.md](docs/como-validar.md). En resumen:

1. Sintaxis JSON: `python -m json.tool template.jsonld`.
2. Integridad del grafo con [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check)
   (del autor). La herramienta lee `.html` y `.json`, así que cambia el nombre
   de una copia de la plantilla a `.json` o prueba la página HTML publicada.
3. Vocabulario con el [Schema Markup Validator](https://validator.schema.org/).
4. Elegibilidad en Google con la [Rich Results Test](https://search.google.com/test/rich-results).

Las doce plantillas pasan `json.tool` y `jsonld-graph-check` con cero
errores y cero advertencias.

## Preguntas frecuentes

**¿Las plantillas son gratuitas para uso comercial?**
Sí. Se publican con licencia MIT, así que puedes usarlas en sitios de
clientes, sin registro y sin límite de uso.

**¿Estas plantillas le darán a mi sitio resultados enriquecidos o citas en IA?**
No, y ningún marcado puede garantizarlo. Google afirma que no garantiza que
los datos estructurados aparezcan en los resultados de búsqueda, aunque sean
correctos. Las plantillas describen la empresa con precisión. Lo que cada
buscador o sistema de IA hace con esa descripción está fuera del control de
cualquiera.

**¿Por qué mantener un `FAQPage` si Google ya no muestra resultados enriquecidos de preguntas frecuentes?**
El [registro de cambios de Google Search Central](https://developers.google.com/search/updates)
documenta la retirada del resultado enriquecido de FAQ en mayo de 2026 y, en
junio de 2026, la eliminación de su documentación porque la función ya no se
muestra en los resultados de la Búsqueda. El `FAQPage` permanece en las
plantillas como descripción de contenido visible en la página, vinculada al
resto del grafo. Si la página no tiene preguntas frecuentes visibles,
elimínalo.

**¿Puedo agregar CNPJ o números de registro profesional?**
Las plantillas no incluyen CNPJ, CPF ni números de registro, porque los datos
son ficticios. Los nodos `hasCredential` nombran el consejo profesional
(CRM, CRO, OAB, CRC, CRECI, CREA, CAU) sin número. Agrega datos reales solo si
se muestran en la página.

## Limitaciones

Las plantillas cubren la página de inicio de una empresa con una sola sede y
la página de perfil de un profesional. Las empresas con varias sucursales
necesitan un nodo `LocalBusiness` por sucursal, cada uno con su propio `@id` y
dirección. Las plantillas no incluyen `aggregateRating` ni `review`, porque
las calificaciones deben provenir de reseñas reales mostradas en la página.
La elección de tipos refleja schema.org tal como se verificó en septiembre de
2026, y el vocabulario cambia con el tiempo.

## Metodología

La estructura del grafo sigue el patrón interno usado en los datos
estructurados de [lucasferrazseo.com](https://lucasferrazseo.com): `@id`
totalmente calificado, entidad principal primero, todos los nodos vinculados
por referencia y un `FAQPage` solo cuando hay contenido visible que lo
respalde. Los tipos y propiedades se verificaron uno por uno en schema.org, y
cada plantilla se validó con `json.tool` y `jsonld-graph-check` antes de su
publicación.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é schema markup (dados estruturados)?](https://lucasferrazseo.com/glossario/schema-markup/) (entrada del glosario de Lucas Ferraz SEO): qué son los datos estructurados y qué cambió en 2026.
- [O que se sabe sobre schema markup e IA em 2026](https://lucasferraz.com/blog/schema-markup-e-citacao-por-ia/) (artículo en lucasferraz.com): lo que se sabe en 2026 sobre los datos estructurados y la búsqueda con IA.
- [@id no JSON-LD para ligar entidades entre domínios](https://lucasferraz.com/blog/id-no-json-ld-entre-dominios/) (artículo en lucasferraz.com): cómo el @id enlaza entidades entre dominios, el patrón que siguen estas plantillas.
- [Gerador de Schema.org JSON-LD para SEO e GEO](https://lucasferrazseo.com/ferramentas/gerador-de-schema-para-seo-e-geo/) (herramienta en línea gratuita de Lucas Ferraz SEO): arma el JSON-LD a partir de un formulario, en el navegador.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [structured-data-json-ld](https://github.com/LucasFerrazSEO/structured-data-json-ld): Plantillas de JSON-LD para tipos de schema.org, con el estado de resultado enriquecido en Google de cada uno.
- [jsonld-graph-check](https://github.com/LucasFerrazSEO/jsonld-graph-check): CLI que valida un @graph JSON-LD: @id duplicado, referencias sueltas, nodos aislados.
- [faq-schema-parity-check](https://github.com/LucasFerrazSEO/faq-schema-parity-check): CLI que compara las preguntas frecuentes visibles en el HTML con el FAQPage del JSON-LD.
- [entity-sameas-check](https://github.com/LucasFerrazSEO/entity-sameas-check): Auditoría del sameAs de Organization y Person en JSON-LD: perfiles caídos, duplicados, verificación en Wikidata.
- [Google-Taxonomies-EN-PT-ES](https://github.com/LucasFerrazSEO/Google-Taxonomies-EN-PT-ES): Taxonomías de producto, de contenido y de categorías del Perfil de Empresa de Google en inglés, portugués y español.

## Cómo contribuir

Los reportes de errores, las correcciones y las solicitudes de nuevos segmentos son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/schema-org-templates-br/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
