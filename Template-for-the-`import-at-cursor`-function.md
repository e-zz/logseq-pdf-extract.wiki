## Template Properties

When using the template feature, you can include any of the following placeholders to insert Zotero metadata in your notes:

> **Note:**
> * Placeholders listed below will only be valid if not excluded by `defaultUnwantedKeys` in the template settings.
> * The placeholders are case-sensitive and should be used exactly as shown.
> * non-available properties will be ignored and treated as empty strings.

### Core Properties

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{title}}` | The title of the item with '@' prefix | `@Journal Article Title` |
| `{{original-title}}` | The original title without the '@' prefix | Journal Article Title |
| `{{ref}}` | Page reference to the Zotero entry | `[[@ Journal Article Title]]` |
| `{{citationKey}}` | Citation key | `smith2023` |
| `{{item-type}}` | The type of Zotero item | `[[journal article]]` |
| `{{authors}}` | List of authors formatted as tags | `[[John Smith]], [[Jane Doe]]` |
| `{{date}}` | Publication date | `2023-10-01` |
| `{{year}}` | Publication year | `2023` |
| `{{tags}}` | Zotero tags as Logseq tags | `[[tag1]], [[tag2]]` |
| `{{pdfButton}}` | Button to open PDF attachment | `{{pdf /path/to/file.pdf filename}}` |
| `{{links}}` | Links to the item in Zotero | `[Local library](zotero://select/library/items/ITEMKEY)` |

For example, `{{citationKey}} {{ref}} {{pdfButton}}` will give you a string inserted at cursor like
```
newton2022 [[@Optik]] {{zotero-linked-file "newton_2022_optik.pdf"}}
```
Also, use comma to add a fallback key in case a key is missing, e.g., `{{citationKey:authors}} {{ref}} {{pdfButton}}`
```
[[Issac Newton]] [[@Optik]] {{zotero-linked-file "newton_2022_optik.pdf"}}
```
At maximum one fallback key is allowed.


### Additional Properties

Any other Zotero metadata appearing in the page properties will be available for insertion in the template. This includes usually:
> **Note:** The availability of these properties depends on the item type and the metadata you have in Zotero.

| Common Properties | Description |
|-------------------|-------------|
| `{{publication}}` | Journal or publication name |
| `{{publisher}}` | Publisher name |
| `{{abstract}}` | Abstract of the publication | Lorem ipsum dolor sit amet... |
| `{{volume}}` | Volume number |
| `{{issue}}` | Issue number |
| `{{pages}}` | Page range |
| `{{doi}}` | Digital Object Identifier |
| `{{url}}` | URL link to the resource |
| `{{isbn}}` | International Standard Book Number |
| `{{journal-abbreviation}}` | Abbreviated journal name |

### Template Examples

Basic citation:
```
{{alias}} {{ref}}
```

Citation with PDF button:
```
{{alias}} {{ref}} {{pdfButton}}
```

Detailed citation:
```
{{ref}} ({{year}}) by {{authors}} in {{journal-abbreviation}} {{pdfButton}}
```

Full entry with abstract:
```
# {{original-title}}
Authors: {{authors}}
Published: {{year}} in {{publication}}
DOI: {{doi}}

**Abstract**
{{abstract}}

{{pdfButton}}
```
---
Default template:
```
# {{title}}

Metadata
**Original Title**: {{original-title}}
**Authors**: {{authors}}
**Year**: {{year}}
**Type**: {{item-type}}
**Publication**: {{publication}}
**DOI**: {{doi}}
**URL**: {{url}}
**Citation Key**: {{alias}}
**Tags**: {{tags}}
**Links**: {{links}}

Reference
{{ref}}

PDF Access
{{pdfButton}}

Abstract
{{abstract}}

Additional Info
Volume: {{volume}}
Issue: {{issue}}
Pages: {{pages}}
Publisher: {{publisher}}
Date: {{date}}
Journal Abbreviation: {{journal-abbreviation}}
```