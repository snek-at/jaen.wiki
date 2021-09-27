## Inhaltsverzeichnis

- [Beschreibung](#beschreibung)
- [Code](#Code)
- [Parameter](#Parameter)
- [Code Sandbox](#Code-Sandbox)

## Beschreibung

Das TextField ist dazu da, um editierbare Texte auf Ihre Webseite zu bringen.
Es benötigt einen fieldName und ein initValue.

## Code

```javascript
import { fields } from "@snek-at/jaen-pages";

const Component = () => {
  return (
    <fields.TextField
      fieldName="sectiontext"
      initValue="<p>Your default text</p>"
      rtf={true}
    />
  )
}

export default Component
```

## Parameter

| Parameter |   Art   | Erforderlich | Beschreibung                                                                                                                                                                 |
| :-------: | :-----: | :----------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fieldName | string  |      Ja      | Der fieldName wird genutzt um dem Feld einen Namen zu geben. Der Name sollte beschreibend sein, um die Abfrage der Daten für Sie zu erleichtern.                             |
| initValue | string  |      Ja      | initValue erlaubt es Ihnen dem Feld einen initialen Wert zu geben, der auf der Seit ist, wenn sie noch nicht editiert worden ist.                                            |
|    rtf    | boolean |     Nein     | Mit dem rtf Bool können Sie entscheiden, ob Sie ein RichTextField benötigen (`rtf={true}`, default) oder ob Sie nur einen kurzen einzeiligen Text benötigen (`rtf={false}`). |

## Code Sandbox

[Sehen Sie sich unser TextField Beispiel an (Replit)](https://replit.com/@kleberbaum/Jaen-TextField-Example?v=1).
