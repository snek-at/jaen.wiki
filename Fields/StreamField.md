## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Parameters](#Parameters)
* [Code Sandbox](#Code-Sandbox)

## Description

Jaen StreamFields enable you to integrate editable [blocks](https://github.com/snek-at/jaen/wiki/Blocks) and to use as many of them as you like. In order to use this field you are required to build a block. You can find an example of a block [here](https://github.com/snek-at/jaen/wiki/Blocks).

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

## Parameters

| Property | Type | Required | Description |
|:--------:|:----:|:--------:|-------------|
| fieldName | string | yes | The name requires you to give the field an identifier that is unique on that page. It is advisable to use descriptive names for fetching purposes. |
| blocks | array | yes | With the blocks array you can decide which [blocks](https://github.com/snek-at/jaen/wiki/Blocks) will be in the streamfield. If you add multiple blocks you will get a dropdown menu to choose which block you want to add. |
| reverseOrder | boolean | no | With the reverseOrder parameter you can decide whether you want to have the blocks first in first out (`false`) or first in last out (`true`). |
| initValue | object | yes | With the help of the initValue you can set a default value for your StreamField |

## Code Sandbox

WIP