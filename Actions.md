An Action is triggered when a user clicks something on your page, like clicking a button component, a table header button, a row button of a table, or the submit button of form. In FlexPage there are some built in actions:

* url - open an url, see url_action.js
* invoke - invoke a method of a component, see invoke_action.js
* http - send a ajax request, see http_action.js
* back - navigate back, see back_action.js

You can extend action.js to provide more actions matching your needs.  

Here is an example of a form submit action:

```
 buttons: [
                    {
                        type: "primary",
                        label: "Submit",
                        action: {
                            id: "submit",
                            delegate: {
                                id: 'http',
                                params: {
                                    http: {
                                        method: 'POST',
                                        url: 'https://api.mybackend.com/api/admin/products',
                                        headers: {
                                            'Content-Type': 'application/json'
                                        }
                                    },
                                    urlParams: {
                                        id: '$scope.id'
                                    },
                                    body: '$scope'                                
                             }
                            }

                        }
                    }
                
                ]
```

In urlParams and body fields, $scope is the state of the component, it accepts a js expression as it uses eval internally. You can use $context as well, the state of the page.