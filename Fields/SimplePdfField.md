# SimplePdfField

## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Parameters](#Parameters)
* [Code Sandbox](#Code-Sandbox)

## Description

The SimplePdfField allows you to embed PDFFiles hosted on the ipfs.

## Code
```javascript
import {SimplePdfField} from '@snek-at/jaen'

const Component = (): JSX.Element => (
  return(
    <>
      <SimplePdfField
        name="sectionpdf"
        pdfStyle={{width: 1000, height: 1000}}
      />
    </>
  )
)
```

## Parameters

| Property | Type | Required | Description |
|:--------:|:----:|:--------:|-------------|
| name | string | yes | The name requires you to give the field an identifier that is unique on that page. It is advisable to use descriptive names for fetching purposes. |
| pdfStyle | object | no | The pdfStyle Parameter allows you to style your PDFfile. |

## Code Sandbox

WIP