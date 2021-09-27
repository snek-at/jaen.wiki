## Inhaltsverzeichnis

- [Beschreibung](#beschreibung)
- [Code](#Code)
- [Parameter](#Parameter)
- [Code Sandbox](#Code-Sandbox)

## Beschreibung

Das ImageField ist die Jaen Option zum Einbetten von Bildern, die auf der IPFS gehostet werden.

## Code

```javascript
import { fields } from "@snek-at/jaen-pages";

const Component = () => {
  return (
    <fields.ImageField
      fieldName="componentimg"
      initValue={{
        src: "https://your.source",
        alt: "imagealt"
      }}
    />
  )
}

export default Component
```

## Parameter

| Parameter |  Art   | Erforderlich | Beschreibung                                                                                                                                                                  |
| :-------: | :----: | :----------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fieldName | string |      Ja      | Der fieldName wird genutzt um dem Feld einen Namen zu geben. Der Name sollte beschreibend sein, um die Abfrage der Daten für Sie zu erleichtern.                              |
| initValue | object |      Ja      | initValue erlaubt es Ihnen dem Feld einen initialen Wert zu geben, der auf der Seit ist, wenn sie noch nicht editiert worden ist. Der Title ist optional. `{src: string, title: string, alt: string}` |

## Code Sandbox

[Sehen Sie sich unser TextField Beispiel an (Replit)](https://replit.com/@kleberbaum/Jaen-ImageField-Example?v=1)
