## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Code Sandbox](#Code-Sandbox)

## Description

The Block is the keystone of the [StreamField](https://github.com/snek-at/jaen/wiki/StreamField). With the help of blocks you can build complex React-Components with editable content.

## Code
```javascript
import {JaenBlock, fields} from '@snek-at/jaen-pages'

const CardBlock: JaenBlock = () => {
  return (
    <div className="card">
      <h1>
      	<fields.TextField 
      	  fieldName="blocktext"
	  initValue="<p>this is your heading</p>"
	  rtf={false}
	/>
      </h1>
      <fields.ImageField 
        fieldName="blockimage"
	initValue={{src: 'https://your.source', alt: 'yourAlt'}}
	style={{width: '300px', heigth: '180px'}}
      />
    </div>
  )
}

CardBlock.BlockName = 'CardBlock'
CardBlock.BlockDisplayName = 'Card'

export default CardBlock
```

## Code Sandbox

WIP