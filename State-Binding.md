State Binding is used for interactions between components, by creating watches on another component's state, and change its own state based on the new state. Here is an example:

```  

                    {
                        id: "creditCard",

                        type: "input",
                        config: {
                            property: "creditCard",
                            label: "Credit Card"
                        }
                    },
                    {
                        id: "billingAddress",
                        type: "input",
                        config: {
                            property: "billingAddress",
                            label: "Billing Address",
                            bindings: [{
                                sources: ['creditCard'],
                                expression: "!(creditCard.model.length > 0)",
                                property: 'hidden'
                            }]
                        }
                    },

```

It specifies 2 input fields, **creditCard** and **billingAddress**, **billingAddress** is shown only if the user inputs credit card number. The "bindings" part means: watch properties of sources **creditCard** for changes, when it changes, set the "hidden" property 
to be **!(creditCard.model.length > 0)**. You can watch multiple components by specifying component ids in the **sources** array, in string, or object like: 

```
sources: [{
 id : 'creditCard',
 watch : ['model']
}] 

```