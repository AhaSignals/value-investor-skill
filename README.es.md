# value-investor-skill

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

[Prueba el DCF inverso de Microsoft en el navegador](https://ahasignals.com/company-valuation/microsoft-msft-reverse-dcf-valuation/?utm_source=github&utm_medium=readme#experiment)

[¿Qué rentabilidad sobre el patrimonio implica el precio de JPM?](https://ahasignals.com/company-valuation/jpmorgan-jpm-bank-stock-valuation/?utm_source=github&utm_medium=readme#experiment) · [¿Cuánto debe crecer el AFFO por acción de Realty Income?](https://ahasignals.com/company-valuation/realty-income-o-reit-valuation/?utm_source=github&utm_medium=readme#experiment)

## v0.6 · Research desk

Nuevo: un panel local gratuito de investigación. Ejecute `python3 scripts/investor.py desk` y examine datos financieros reales de Microsoft, Coca-Cola y Caterpillar. Tres métodos de valoración, análisis de sensibilidad y notas exportables. Los supuestos ilustrativos no son un valor razonable verificado ni recomendaciones de inversión. [Guide (English)](docs/research-desk.md). Python 3.9+.

## Basta con el nombre o símbolo de una acción de EE. UU.

Con el skill completo, Python y conexión a Internet, se obtienen automáticamente datos financieros públicos de la SEC y precios históricos. Sin preparar JSON ni solicitar una clave API. En un chat normal, el acceso a fuentes depende de la aplicación.

```bash
python3 scripts/investor.py research Microsoft --out output/msft
```

`output/msft/research.html` · [Microsoft](docs/msft-research.md) · [Sources / replay](references/us-research.md)

Primero se admiten empresas estadounidenses no financieras. Los datos ausentes siguen siendo desconocidos. El caso real de Microsoft incluye un extracto financiero congelado para reproducir los cálculos sin conexión.


## ¿Vale esta acción lo que cuesta hoy?

Investiga el negocio, comprueba las hipótesis de valoración y descubre qué tendría que ocurrir para justificar el precio. Un skill de investigación para tu asistente de IA, publicado por **[AhaSignals](https://ahasignals.com/methodology/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=es_methodology)**.

[Probar la demo en el navegador](https://ahasignals.com/value-investor-skill/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=es_demo) · [Ejemplo antes y después](docs/demo.md) · [Licencia MIT](LICENSE)

**1 skill con 8 flujos de investigación, 3 casos ficticios, 4 ilustraciones, 6 accesos a asistentes y guías en 7 idiomas. Informes HTML, Markdown y JSON.**

### Revisa las cuentas, el PER histórico y los precios

| Análisis | Qué muestra |
| --- | --- |
| Estados financieros anuales | Crecimiento de ingresos, margen, conversión del beneficio en caja, flujo tras inversiones, deuda neta y dilución |
| PER histórico | Media, mediana y percentil de observaciones mensuales anteriores; se omite la comparación con pérdidas o condiciones no comparables |
| Contexto del precio | OHLC diario, medias de 50/200 observaciones y caídas desde máximos; no predice rebotes |

Junto con el análisis del negocio, escenarios de valoración, supuestos del precio, contraargumentos y seguimiento de evidencias, son ocho flujos. El fabricante ficticio cotiza a un PER de 10 frente a una mediana histórica de 20. Sin embargo, tiene 15 millones de beneficio, 5 millones de flujo operativo y 8 millones de inversión: quedan menos 3 millones. También aumentan la deuda neta y el número de acciones.

> Investiga los informes anuales de [empresa]. ¿Se convierte el beneficio en caja? ¿El PER bajo refleja un cambio en el negocio? Usa los precios diarios como contexto y presenta los contraargumentos y el próximo documento que revisar. Cita fuentes y fechas; deja desconocidos los datos que falten.

```bash
python3 scripts/investor.py scan-demo --out output/value-trap
```

Abre `output/value-trap/scan.html` para ver tres gráficos y las preguntas de investigación. El asistente puede preparar los datos de informes y fuentes de precios autorizadas para `scan` o `scan-batch`. No descarga automáticamente todo el mercado ni interpreta cualquier PDF. [Formato de entrada](references/scan-input.md) · [Método y reversión a la media](references/scanning.md). El PER medio histórico no es el valor razonable. La reversión exige una causa económica y pruebas que puedan refutarla. Bancos, aseguradoras y sociedades inmobiliarias requieren otros indicadores.

![Una acción ficticia a 40 dólares: el mismo precio, distintas hipótesis](assets/demo.svg)

### Empieza con Claude, GPT, DeepSeek, Grok, Gemini o Kimi

Pega las [instrucciones de investigación listas para usar](prompts/START_HERE.md) en Claude, ChatGPT, DeepSeek, Grok, Gemini o Kimi y pide una respuesta en español. No necesitas terminal. También hay un plugin para Claude Code y una instalación local para Codex. [Guía por aplicación](docs/hosts.md). Las herramientas que puedes ejecutar dependen de tu aplicación.

### Pruébalo en un minuto

Necesitas Python 3.9 o posterior. Esta **demo ficticia sin conexión** no requiere paquetes pip, claves API, datos de mercado de pago ni llamadas a modelos de IA.

```bash
git clone https://github.com/AhaSignals/value-investor-skill.git
cd value-investor-skill
python3 scripts/investor.py demo --out output/demo
```

Abre `output/demo/before/research.html` y `output/demo/after/research.html`. En Windows puedes usar `py -3` en lugar de `python3`. Para repetir la demo, elige otra carpeta de salida: no se sobrescriben investigaciones existentes.

### Instala el skill

```bash
python3 scripts/install.py --host codex
# Claude Code:
python3 scripts/install.py --host claude
```

Vuelve a cargar los skills de tu asistente y pídele:

> Usa value-investor-skill para investigar esta empresa a partir de fuentes primarias. Explica en español qué hipótesis justifican su precio, qué pruebas las respaldan y qué evidencia en contra cambiaría la conclusión. No inventes los datos que falten.

El asistente necesita acceso a las fuentes o documentos que tú proporciones. Siguen vigentes los costes y las condiciones de tu servicio de IA y de los proveedores de datos. El instalador no sobrescribe instalaciones existentes.

### ¿Qué supone un precio de 40 dólares?

Estos valores por acción son hipótesis ficticias de valor presente.

| Escenario favorable | Escenario desfavorable | Peso favorable que da un precio de 40 dólares |
| ---: | ---: | ---: |
| 80 dólares | 20 dólares | 33,3 % |
| 60 dólares | 20 dólares | 50,0 % |

Cada fila es un cálculo independiente con dos estados. **Estos pesos no son probabilidades de un acontecimiento ni un intervalo de confianza.** La siguiente pregunta es qué evidencia respalda 80 dólares en lugar de 60.

Cuando se retira la fuente que respalda el calendario de lanzamiento en la demo, las valoraciones dependientes pasan a `NEEDS_REVIEW` y se deja de mostrar un nuevo resultado numérico. Se conservan la investigación original y los escenarios no afectados.

### Qué aporta AhaSignals

- Separa el precio de mercado de la economía de los escenarios. Cambiar el precio no cambia las valoraciones aportadas.
- Distingue la fecha de publicación de la de observación y registra qué cálculos dependen de cada fuente.
- Incluye efectivo, deuda, costes futuros, nuevo capital y dilución en un mismo cálculo por acción.
- Añade versiones sin borrar las conclusiones anteriores.
- Mantiene `NOT_ESTIMATED` cuando no hay una probabilidad validada y `NO_QUOTE` cuando no se emite una recomendación de inversión.

Esta versión ofrece cálculos de escenarios e historial de investigación. No analiza automáticamente todo el mercado, no estima probabilidades calibradas ni ofrece asesoramiento personalizado o ejecución de operaciones. Los metadatos declarados de las fuentes no autentican por sí solos su contenido.

### Sigue investigando

[Formato de entrada](references/input-contract.md) · [Protocolo de investigación](references/research-protocol.md) · [Fuentes y revisiones de AhaSignals](https://ahasignals.com/methodology/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=es_methodology) · [Comunicar una corrección de traducción](https://github.com/AhaSignals/value-investor-skill/issues)

Esta es una guía de inicio en español. La CLI, los informes generados y la especificación detallada siguen en inglés. El idioma de las respuestas de IA depende del servicio utilizado. Agradecemos las revisiones de traducción.

AhaSignals es un editor de investigación independiente. Uso exclusivo para investigación y educación; no constituye asesoramiento de inversión ni de negociación. Los nombres de terceros indican fuentes o compatibilidad, sin afiliación ni respaldo. El código y los datos ficticios originales usan la licencia MIT; no se conceden derechos de redistribución de documentos de terceros.
