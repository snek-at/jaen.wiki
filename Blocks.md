## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Code Sandbox](#Code-Sandbox)

## Description

The Block is the keystone of the [StreamField](https://github.com/snek-at/jaen/wiki/StreamField). With the help of blocks you can build complex React-Components with editable content.

## Code
```javascript
import {blocks, fields} from '@snek-at/jaen-pages'
import {ImageType} from '@snek-at/jaen-pages/src/containers/JaenImage'

type BlockType = {
  cardtitle: string,
  cardimg: ImageType
}

const CardBlock: blocks.BC<BlockType> = ({values}) => {
  return (
    <div className="card">
      <h1>{values.cardtitle}</h1>
      {values.cardimg}
    </div>
  )
}

CardBlock.BlockType = 'CardBlock'
CardBlock.BlockFields = {
  image: fields.ImageField,
  title: fields.TextField
}
CardBlock.defaultValues = {
  cardtitle: 'This is your title.',
  cardimg: {src: 'path/to/img', alt: 'yourAlt', title: 'yourTitle'}
}

export default CardBlock
```

## Code Sandbox

WIP