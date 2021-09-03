## Inhaltsverzeichnis

- [Beschreibung](#beschreibung)
- [Code](#Code)
- [Parameter](#Parameter)
  - [onRender](#onrender)
- [Code Sandbox](#Code-Sandbox)

## Beschreibung

Das IndexField ermöglicht es Ihnen die Daten Ihrer Unterseiten für Knöpfe usw. zu bauen. Es ist nicht möglich die Daten auf diesen Komponenten zu editieren. Für diesen Nutzungsfall benutzen Sie bitte unser StreamField

## Code

```javascript
import {fields} from '@snek-at/jaen-pages'
import {JaenTemplate} from '@snek-at/jaen-pages/src/types'

const HomePage: JaenTemplate = () => {
  return (
    <fields.IndexField
      fixedSlug={'pageId'}
      onRender={(page) => (
        return(
	  [...]
	)
    />
  )
}

HomePage.TemplateName = "HomePage"

export default HomePage
```

## Parameter

| Parameter |   Art    | Erforderlich | Beschreibung                                                                                     |
| :-------: | :------: | :----------: | ------------------------------------------------------------------------------------------------ |
| fixedSlug |  string  |     Nein     | Mit dem fixedSlug können Sie entscheiden von welcher Seite Sie die Unterseiten verwenden wollen. |
| onRender  | function |      Ja      | onRender erlaubt es Ihnen React Komponenten zu bauen.                                            |

### onRender

| Parameter |  Art   | Beschreibung                                                                         |
| :-------: | :----: | ------------------------------------------------------------------------------------ |
|   page    | object | Mit page erhalten Sie die Seitendaten mit den Unterseiten in der Form eines Objekts. |

## Code Sandbox

WIP
