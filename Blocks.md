## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Code Sandbox](#Code-Sandbox)

## Description

The Block is the keystone of the [StreamField](https://github.com/snek-at/jaen/wiki/StreamField). With the help of blocks you can build complex React-Components with editable content.

## Code
```typescript
import {
  BC,
  prepareBlocks,
  ImageField,
  EditableField,
  RichTextField
} from '@snek-at/jaen'

type BlockType = {
  title: string
  extra: string
  text: string
  image: string
}

const Block: BC<BlockType> = ({fieldOptions}) => {
  const blocks = prepareBlocks<BlockType>(Block, fieldOptions)

  return (
    <>
      <div className="card">
        <h1>{blocks['title']}</h1>
        {blocks['text']}
        {blocks['image']}
        {blocks['extra']}
      </div>
    </>
  )
}

Block.BlockType = 'Block'
Block.BlockFields = {
  image: ImageField,
  title: EditableField,
  extra: EditableField,
  text: RichTextField
}

export default Block
```

## Code Sandbox

WIP