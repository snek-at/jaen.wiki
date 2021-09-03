## Table of Contents

- [Description](#Description)
- [Code](#Code)
- [Parameters](#Parameters)
- [Code Sandbox](#Code-Sandbox)

## Description

The ImageField is your Jaen-option for embedding images hosted on the ipfs.

## Code

```javascript
import { fields } from "@snek-at/jaen-pages";

const Component = (): JSX.Element => {
  return (
    <fields.ImageField
      fieldName="componentimg"
      initValue={{
        src: "./path/to/image",
        title: "imagetitle",
        alt: "imagealt",
      }}
    />
  );
};
```

## Parameters

| Property  |  Type  | Required | Description                                                                                                                                                          |
| :-------: | :----: | :------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fieldName | string |   yes    | The fieldName requires you to name your field. The name has to be unique on the page. It is advisable to use descriptive names.                                      |
| initValue | object |   yes    | The initValue requires you to set a default image. For this purpose you have an object with the keys src, alt and title. `{src: string, title: string, alt: string}` |

## Code Sandbox

[Check the ImageField out (Replit)](https://replit.com/@kleberbaum/Jaen-ImageField-Example?v=1)
