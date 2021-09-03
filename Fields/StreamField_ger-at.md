## Inhaltsverzeichnis

- [Beschreibung](#beschreibung)
- [Code](#Code)
- [Parameter](#Parameter)
- [Code Sandbox](#Code-Sandbox)

## Beschreibung

Das Jaen StreamField erlaubt es [Blöcke](https://github.com/snek-at/jaen/wiki/Blocks_ger-at) zu nehmen und sie sooft sie wollen auf Ihrer Webseite zu wiederholen. Um dieses Feld zu nutzen müssen Sie zuerst einen [Block](https://github.com/snek-at/jaen/wiki/Blocks_ger-at) bauen.

## Code

```javascript
import {fields} from '@snek-at/jaen-pages'
import {JaenTemplate} from '@snek-at/jaen/src/types'
import {CardBlock} from '...'

const HomePage: JaenTemplate = () => {
  return (
    <div style={{width: '50%'}}>
      <fields.StreamField
        reverseOrder={false}
        fieldName={'timeline'}
        blocks={[CardBlock]}
	initValue={{

	  0: {
	    typeName: 'CardBlock',
	    fields: {
	      cardtitle: {
	        _type: 'TextBlock',
		text: '<p>This is a title</p>'
	      },
	      cardimg: {
	        _type: 'FileBlock',
		src: 'path/to/your/image',
		alt: 'yourAlt',
		title: 'yourTitle'
	      }
	    }
	  },
	  1: {
	    [...]
	  }
	}}
      />
    </div>
  )
}

HomePage.TemplateName = 'HomePage'

export default HomePage
```

## Parameter

|  Parameter   |   Art   | Erforderlich | Beschreibung                                                                                                                                                                                                                                                     |
| :----------: | :-----: | :----------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  fieldName   | string  |      Ja      | Der fieldName wird genutzt um dem Feld einen Namen zu geben. Der Name sollte beschreibend sein, um die Abfrage der Daten für Sie zu erleichtern.                                                                                                                 |
|    blocks    |  array  |      Ja      | Mit dem blocks Parameter können Sie entscheiden welche [Blöcke](https://github.com/snek-at/jaen/wiki/Blocks_ger-at) im StreamField sein sollten. Wenn Sie mehrere Blöcke ins Array schreiben werden Sie beim bearbeiten ein Menü zum Auswählen des Blocks sehen. |
| reverseOrder | boolean |     Nein     | Mit dem reverseOrder Atribut können Sie entscheiden ob Sie die Reihefolge der Blöcke ändern wollen. Die Optionen sind "first in first out" (`false`) und "first in last out" (`true`).                                                                           |
|  initValue   | object  |      Ja      | Mit dem initValue können Sie einen Wert setzen, den das StreamField hat, wenn Sie es nicht bearbeiten.                                                                                                                                                           |

## Code Sandbox

WIP
