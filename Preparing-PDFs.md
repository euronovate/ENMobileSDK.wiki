# Preparing PDFs

The SDK finds signature fields by looking for a **text tag** in the PDF. You write the tag where the signature
must go, with any tool that produces PDFs (Word, a report generator, a template engine). No PDF editor or form
designer is needed.

## The signature tag

```
{ENSGN#80,30#Customer#001}
```

| Part | Meaning |
|---|---|
| `ENSGN` | marks a signature field |
| `80,30` | width and height of the field, in millimetres |
| `Customer` | who signs: shown on the signature pad |
| `001` | field id, unique within the document |

The field is placed where the tag starts. Each tag becomes one field; a document can have many.

<img src="images/android-2-viewer.png" alt="A signature tag shown as a signature field in a contract" width="300">

<details>
<summary>Optional parts: required fields and order</summary>

Two more parts can follow the id:

```
{ENSGN#80,30#Customer#002#0#1}
```

| Part | Meaning | Default |
|---|---|---|
| 5th | `1` = required, `0` = optional | required |
| 6th | priority: order in which the fields are proposed | 0 |

The user can confirm the document only when every required field is signed.
</details>

## Try it

The sample apps in the zip contain ready-made PDFs (`1-mandatory.pdf`, `1-mandatory-1-optional.pdf`,
`2-mandatory-2-optionals.pdf`). Open one in any PDF reader: the tags are in the page text.

## Tips

- Keep the tag on a single line and do not split it across text boxes, otherwise the SDK cannot read it.
- The tag text stays in the page: use a small font, or the same color as the background, if you do not want it
  visible.
