A Data Source is something that gives you the data that your page needs, it can be from a static json file, ajax request, url parameters, etc.  

Data Sources can be defined in page scope or in component scope.

In page scope:

```
{
    datasource: {
        // hard coded data
        type: "direct",
        params: {
            name: '',
            mobile : ''
        }
    },

    ..... rest of json
}

```

in component scope:

```
{
   ........
　　
                    {
                        
                        type: "select",
                        config: {
                            multiple: false,
                            property: "locationId",
                            label: 'Choose location',
                            // options for the select component come from api datasource
                            datasource: {
                                type: 'api',
                                params: {
                                    url: '/api/admin/locations/select'
                                }
                            },
                            valueProp: 'id',
                            labelProp: 'name'
                        }
                    }
 }

```

When defined in page scope, data is loaded and assigned to the "model" property of page context, which can be accessed by "$context.model" in json.

When defined in component scope, data is assigned to "model" property of the component.

There are 2 built in datasource:

direct - hard coded data, see direct_datasource.js
http - load data from http requests, see http_datasource.js

You can easily write your own datasource implementation by extending datasource.js.

