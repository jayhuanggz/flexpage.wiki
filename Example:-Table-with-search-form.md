Suppose you have a search form and a table, the data of table is loaded with a http request. When you submit the search form, the table is reloaded using the input data of the form as search parameters.

This can be achieved by having a form component and a table component, binding the "submittedModel" of form and the "filter" property of table. The "submittedModel" property of form is the changed when the user clicks the form button with submit action, and the "filter" property of table will trigger data refresh on change. 

Here is the json:

```
{

    items: [

        {
            id: "form",
            type: "form",
            config: {
                inline: true,

                items: [
                    {
                        type: "input",
                        config: {
                            property: "name",
                            label: "Name"
                        }
                    },

                    {
                        type: "select",
                        config: {
                            property: "locationId",
                            label: 'Location',
                            datasource: {
                                type: 'api',
                                params: {
                                    url: '/api/admin/locations/select'
                                }
                            },
                            valueProp: 'id',
                            labelProp: 'name'
                        }
                    },
                ],
                buttons: [
                    {
                        type: "primary",
                        label: "Submit",
                        action: {
                            id: "submit"

                        }
                    },
                    {
                        label: "Reset",
                        action: {
                            id: "reset"
                        }
                    }
                ]
            }
        }, {

            type: 'table',
            config: {
                bindings: [{
                    sources: [{
                        id: 'form',
                        watch: 'submittedModel'
                    }],
                    expression: "form.submittedModel",
                    property: 'filter'
                }],
                datasource: {
                    type: 'api',
                    params: {
                        url: '/api/admin/products'
                    }
                },
                cols: [
                    {
                        property: "id",
                        label: "Id",
                        sortable: false,
                        id: true
                    },
                    {
                        property: "name",
                        label: "名称"

                    },
                    {
                        property: "price",
                        label: "价格",
                        dataType: "money"


                    },
                    {
                        property: "image",
                        label: "照片",
                        dataType: "image"

                    },
                    {
                        property: "createdDate",
                        label: "创建时间",
                        dataType: "datetime",
                        sortable: true

                    }
                ],
                pagination: {
                    pageSize: 10,
                    pageSizes: [10, 20, 50],

                    datasource: {
                        type: 'api',
                        params: {
                            url: '/api/admin/products/count'
                        }
                    }
                },

                headerButtons: [
                    {
                        type: "primary",
                        label: "Create",
                        action: {
                            id: "url",
                            params: {
                                blank: true,
                                url: 'https://baidu.com'
                            }
                        }
                    }
                ],
                headerActions: [{
                    id: 'http',
                    label: 'Delete',
                    popConfirm: {
                        title: 'Confirm to delete？'
                    },
                    params: {

                        http: {
                            method: 'DELETE',
                            url: 'https://rapapi.renqilai.com/app/mock/39/api/admin/products/batch'
                        },
                        urlParams: {
                            ids: '$scope.ids.join(",")'
                        },
                        postAction: {
                            id: 'invoke',
                            params: {
                                method: 'reloadAll'
                            }
                        }
                    }
                }],
                rowActions: [
                    {
                        id: 'url',
                        label: 'Edit',
                        type: 'text',
                        params: {
                            blank: true,
                            url: 'https://rapapi.renqilai.com/app/mock/39/api/admin/products',
                            transformers: [{
                                id: 'include',
                                config: {
                                    props: 'id'
                                }
                            }]
                        }
                    },

                    {
                        id: 'http',
                        label: 'Delete',
                        type: 'text',
                        popConfirm: {
                            title: 'Confirm to delete？'
                        },
                        params: {
                            http: {
                                method: 'DELETE',
                                url: 'https://rapapi.renqilai.com/app/mock/39/api/admin/products',
                            },
                            urlParams: {
                                id: '$scope.id'
                            },
                            transformers: [],
                            postAction: {
                                id: 'invoke',
                                params: {
                                    method: 'reloadAll'
                                }
                            }
                        }

                    }
                ]
            }
        }
    ]
}
```

Screenshot:
![](https://zhanhuicdn.renqilai.com/Screenshot%20from%202021-03-01%2015%3A30%3A51.png)


Basically component interactions are done by state bindings by specifying "bindings" in the component config.
