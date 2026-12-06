# Claude skills for Product Design

[English](#english) · [Español](#español)

---

## English

Two free skills that help Claude work the way a thoughtful design team would: documenting design system components and building senior-level case studies.

A skill is a folder of instructions that Claude uses when your task matches what the skill describes. You install it once and it's available in your conversations.

### The skills

#### Document a design system component
`document-design-system-component`

Turns the usage criteria of a component, which today live in the team's heads, into a markdown guideline that people understand and AI can apply.

- Reads the component's code before asking anything: props, states, variants and tokens.
- Interviews the team block by block and proposes rules backed by evidence. It never invents a rule: anything undecided is marked as pending.
- Reviews accessibility against WCAG 2.2 AA and splits the fixes between Design and Development.
- Includes an approval flow with versioning and, if your design system lives in Claude, an optional step to publish the guide there.
- Writes the guides in your team's language (English, Spanish or any other).

Before using it, fill in the **Organization setup** table in `SKILL.md` (brand, library, products, guide language…), or let Claude ask you for it when you start.

**[Download (.zip)](../../releases/latest/download/document-design-system-component.zip)** · [Browse the files](document-design-system-component/)

#### Senior-level case study
`senior-case-study-framework-en`

Interviews you about a real project and turns it into a case study that shows how you think, decide and influence, not just the process you followed.

- Five modes: build a case from scratch, rewrite an existing one, audit it, work only on the hero, or prepare the interview presentation.
- Rates every claim by evidence level, so no result is presented as an achievement without a source.
- Writes a first draft and then elevates it the way a design director would.
- Ends with a score, the single fix that would improve it most, and the evidence you still need to gather.

**[Download (.zip)](../../releases/latest/download/senior-case-study-framework-en.zip)** · [Browse the files](senior-case-study-framework-en/)

Both skills reply in the language you write to them in.

### How to install them in Claude

1. Download the skill's `.zip`. Don't unzip it.
2. In Claude, make sure code execution and file creation is turned on (in **Settings > Capabilities**).
3. Go to **Customize > Skills**, click **+**, then **Create skill**, and choose **Upload a skill**.
4. Upload the `.zip`. The skill shows up in your list, where you can turn it on or off.

If your account belongs to an organization (Team or Enterprise), an admin may need to enable skills first.

After that you don't need to call them: Claude uses them when your request matches what they do. You can also name them directly, for example: "Use the document component skill for the Button".

### License

[CC BY 4.0](LICENSE): you can use, adapt and share them, including commercially, as long as you credit the author.

### Author

Made by **Bruno Bergesio**, Product Designer.
[Portfolio](https://brunobergesio.com/) · [LinkedIn](https://www.linkedin.com/in/brunobergesio/)

Found a bug or have an idea to improve them? Open an *issue* in this repository.

---

## Español

Dos skills gratuitas para que Claude trabaje como lo haría un equipo de diseño con criterio: documentar componentes de un design system y armar casos de estudio de nivel senior.

Una skill es una carpeta con instrucciones que Claude usa cuando la tarea coincide con lo que la skill describe. La instalás una vez y queda disponible en tus conversaciones.

### Las skills

#### Documentar un componente del design system
`document-design-system-component`

Convierte el criterio de uso de un componente, que hoy vive en la cabeza del equipo, en una guideline en markdown que las personas entienden y la IA puede aplicar.

- Lee el código del componente antes de preguntar: props, estados, variantes y tokens.
- Entrevista al equipo por bloques y propone reglas con evidencia. Nunca inventa una regla: lo que no se decide queda marcado como pendiente.
- Revisa accesibilidad contra WCAG 2.2 AA y separa las mejoras para Diseño y para Desarrollo.
- Incluye un flujo de aprobación con versiones y, si tu design system vive en Claude, un paso opcional para publicar la guía ahí.
- Escribe las guías en el idioma de tu equipo (español, inglés o el que uses).

Antes de usarla, completá la tabla **Organization setup** del `SKILL.md` (marca, librería, productos, idioma de las guías…) o dejá que Claude te la pida al empezar.

**[Descargar (.zip)](../../releases/latest/download/document-design-system-component.zip)** · [Ver los archivos](document-design-system-component/)

#### Caso de estudio de nivel senior
`senior-case-study-framework-en`

Te entrevista sobre un proyecto real y lo convierte en un caso de estudio que muestra cómo pensás, decidís e influís, no solo el proceso que seguiste.

- Cinco modos: armar un caso desde cero, reescribir uno existente, auditarlo, trabajar solo el hero o preparar la presentación para la entrevista.
- Clasifica cada dato por nivel de evidencia, para que ningún resultado se presente como logro sin fuente.
- Escribe un primer borrador y después lo eleva como lo haría un director de diseño.
- Cierra con un puntaje, el cambio que más lo mejoraría y la evidencia que todavía te falta conseguir.

**[Descargar (.zip)](../../releases/latest/download/senior-case-study-framework-en.zip)** · [Ver los archivos](senior-case-study-framework-en/)

Las dos skills están escritas en inglés, pero te responden en el idioma en que les escribas.

### Cómo instalarlas en Claude

1. Descargá el `.zip` de la skill. No lo descomprimas.
2. En Claude, revisá que esté activada la ejecución de código y creación de archivos (en **Settings > Capabilities**).
3. Andá a **Customize > Skills**, tocá **+**, después **Create skill** y elegí **Upload a skill**.
4. Subí el `.zip`. La skill aparece en tu lista y la podés activar o desactivar.

Si tu cuenta es de una organización (Team o Enterprise), puede que un administrador tenga que habilitar las skills primero.

Después no hace falta llamarlas: Claude las usa cuando lo que le pedís coincide con lo que hacen. También podés nombrarlas directamente, por ejemplo: "Usá la skill de documentar componentes para el Button".

### Licencia

[CC BY 4.0](LICENSE): podés usarlas, adaptarlas y compartirlas, también con fines comerciales, siempre que menciones la autoría.

### Autor

Creadas por **Bruno Bergesio**, Product Designer.
[Portfolio](https://brunobergesio.com/) · [LinkedIn](https://www.linkedin.com/in/brunobergesio/)

Si encontrás un error o tenés una idea para mejorarlas, abrí un *issue* en este repositorio.
