# ImageField

## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Parameters](#Parameters)
* [Code Sandbox](#Code-Sandbox)



## Description

The ImageField is your Jaen-option for images that need to be styled or positioned. As with the SimpleImageField you will embed an image hosted on the ipfs.

## Code
```javascript

import {ImageField} from '@snek-at/jaen'

const Component = (): JSX.Element => {
  return (
    <>
      <ImageField
        fieldOptions={{fieldName: "fieldname"}}
        imageClassName="classname"
        imageStyle={{your: 'css', more: 'css'}}
      />
    </>
  )
}

```

## Parameters

| Property | Type | Required | Description |
|:--------:|:----:|:--------:|-------------|
| fieldOptions | object | yes | In the fieldOptions you can name your field with the fieldName key. |
| imageClassName | string | no | Choose your images className to style it with css. |
| imageStyle | object | no | Style your image directly. This option is preferable to the imageClassName if you only want to style a single image. |

## Code Sandbox

WIP