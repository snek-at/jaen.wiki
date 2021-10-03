Sometimes you will encounter a problem that can only be solved by having different behavior when the user is editing the page. For this use case Jaen offers up a solution in the form of useOptions and withRedux.

For this example we will use the Chakra-UI Jaen Lightbox from our [advanced snippets](https://github.com/snek-at/jaen/wiki/Advanced-Snippets).

```javascript
import {
  Box,
  useDisclosure,
  Modal,
  ModalOverlay,
  ModalBody,
  ModalCloseButton,
  ModalContent,
  Center
} from '@chakra-ui/react'
import {useOptions, withRedux} from '@snek-at/jaen-pages'
import * as React from 'react'
import styled from '@emotion/styled'

interface LightBoxProps {
  previewImage: React.ReactNode
}

const DefaultImage = styled(Box)`
  cursor: ${props => (props.isEditing ? 'normal' : 'zoom-in')};
  filter: ${props => (props.isEditing ? '' : 'brightness(80%)')};
`

const LightBox: React.FC<LightBoxProps> = ({previewImage, children}) => {
  const {onToggle, isOpen, onClose} = useDisclosure()
  const {isEditing} = useOptions()
  const togglePreview = () => isEditing === false && onToggle()

  return (
    <>
      <DefaultImage isEditing onClick={togglePreview}>
        {children}
      </DefaultImage>
      <Modal onClose={onClose} isOpen={isOpen} isCentered size="6xl">
        <ModalOverlay />
        <ModalContent>
          <ModalCloseButton color="red" />
          <ModalBody p="0" width="100%" height="100%">
            <Center>{previewImage}</Center>
          </ModalBody>
        </ModalContent>
      </Modal>
    </>
  )
}

export default withRedux(LightBox)
```

Confused? Don't worry we will look through the example in more detail.

To build components with different onEdit behavior you first have to import `useOptions` and `withRedux` from `'@snek-at/jaen-pages'`.

Next we define the props and add some styling using Emotion before we get to the next line that is important to us `const {isEditing} = useOptions()`.
Here we get the current editing status in the form of a boolean. After this we have some stuff not that important to this guide before we come to the export statement. It is important to pass the component to the `withRedux` function before exporting it because otherwise it wont have access to the isEditing boolean we got from useOptions.