# SimpleTextField

## Table of Contents
* [Description](#Description)
* [Code](#Code)
* [Parameters](#Parameters)
* [Code Sandbox](#Code-Sandbox)


## Description

A SimpleImageField allows you to embed changeable images hosted on the ipfs.

## Code
```javascript
import {SimpleImageField} from '@snek-at/jaen'

const Section = ():JSX.Element => (
  return(
    <>
      <SimpleImageField name="sectionimage" />
    </>
  )
)
```

## Parameters

### **name: string**

| Property | Type | Required | Description | Code |
|:--------:|:----:|:--------:|-------------|:----:|
| name | string | yes | The name requires you to give the field an identifier that is unique on that page. It is advisable to use descriptive names for fetching purposes. | [:small_red_triangle:](#L22) |

## Code Sandbox

WIP