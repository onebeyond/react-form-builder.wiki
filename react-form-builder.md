Welcome to the react-form-builder!

The react form builder is a library thought to create and customise your forms in an easy way.

# Install 

```bash
npm install --save @guidesmiths/react-form-builder
```

# Usage


```jsx
import React, { Component } from 'react'
import { FormBuilder } from '@guidesmiths/react-form-builder
import form from '../../forms/question/get.json'

class Example extends Component {
  render() {
   return <FormBuilder form={form}  />
  }
}
```