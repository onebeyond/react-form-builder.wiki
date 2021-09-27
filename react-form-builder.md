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

const onSubmitForm = (data) => {
    !isLoading &&
      alert(
        `You have submitted your form correctly Data: ${'\n'} ${JSON.stringify(
          data,
          null,
          2
        )}`
      )
    setLoading(true)
    setTimeout(() => {
      setLoading(false)
    }, 1000)
  }

class Example extends Component {
  render() {
   return <FormBuilder form={form} onSubmit={onSubmitForm} />
  }
}
```

# Live Playground

For examples of react-form-builder in action go to:

http://guidesmiths-react-form-builder.s3-website.eu-central-1.amazonaws.com/

# Formbuilder options

| Option  	| Description  	| Type |   Default	|   	
|---	|---	|:---:	|:---:	|	
|   idForm*	|  Id for the form  	|  string 	|  '' 	|   	
|   form*	|  The json with the questions to create 	|  json  	|   -	|   	
|   onSubmit*    |   Action to be realised "onSubmit" form    |    function       |   -    |  
|   language	| Shortcut with the language  to render components in multiple languages (`country`,`date`) <br /> <br /> Available laguages: `es`,`de`,`fr`,`en`  	| string   	|   en	|   
|  isoCode      |   Isocode of the country to show as default in phone input |  string     | GB
|  countryAndRegionsData    |  Array of objects with the acronym(s) and the names of the countries that you want to display in the `countrySelect`    |   Array of objects    | -
|  onLinkOpen       |  function to be executed when there is a custom link  |  function     | - 


##### CountryAndRegionsData example:
```yaml
[
  { "cn": "MyOwnCountry1", "cs": "MC1" },
  { "cn": "MyOwnCountry2", "cs": "MC2" },
  { "cn": "MyOwnCountry3", "cs": "MC3" },
  { "cn": "MyOwnCountry4", "cs": "MC4" }
]
```