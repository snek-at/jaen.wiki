## Table of Contents

- [Description](#Description)
- [Code](#Code)
- [Parameters](#Parameters)
  - [onRender](#renderItem)
- [Code Sandbox](#Code-Sandbox)

## Description

The IndexField provides an easy way to link to childpages of a slug or to fetch data of childpages and build cards on any page in your project. It is not possible to edit the text on these components for that job please look at our StreamField.

## Code

```javascript
import {fields} from '@snek-at/jaen-pages'

const Component = () => {
  return (
    <fields.IndexField
      fieldName="component-indexfield"
      fixedSlug={'pageId'}
      onRender={(page) => {
        return(
	  [...]
	}}
    />
  )
}


export default Component
```

## Parameters

| Property  |   Type   | Required | Description                                                                                                                                     |
| :-------: | :------: | :------: | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| fieldName | string | yes | The fieldName requires you to give the field an identifier that is unique on that page. It is advisable to use descriptive names for fetching purposes. |
| fixedSlug |  string  |    no    | If fixedSlug is not specified the IndexField will take the children of the current page. It allows you to decide which pages children are used. |
| onRender  | function |   yes    | onRender allows you to build React-Components of any kind.                                                                                      |

### onRender

| Property |  Type  | Description                                                                             |
| :------: | :----: | --------------------------------------------------------------------------------------- |
|   page   | object | The page property gives you the page data including childpages in the form of an object |

The page property looks like this: <br>
──**page** <br>
  ├── **children** <br>
  ├── **fields** <br>
  │   ├── **your** <br>
  │   ├── **fields** <br>
  │   └── **here** <br>
  ├── **images** <br>
  ├── **pageMetaData** <br>
  │   ├── canonical <br>
  │   ├── datePublished <br>
  │   ├── description <br>
  │   ├── image <br>
  │   ├── isBlogPost <br>
  │   └── title <br>
  ├── **parent** <br>
  ├── path <br>
  ├── slug <br>
  └── template <br>



## Code Sandbox

WIP
