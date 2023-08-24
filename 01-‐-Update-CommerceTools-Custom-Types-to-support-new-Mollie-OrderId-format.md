Mollie orderId format changed from something like:

- ord_12345678ABCD

to something like:

- ord_1.12345678ABCD

CommerceTools field for orderId can't accept '.' because the format is

- ^[A-Za-z0-9_-]+$

We need to replace the '.' with '_' as a local patch, but this would make difficult (if not impossible) for other tools to be smoothly integrated with CommerceTools and Mollie because there would be not a single coherent source of truth for the value (or better format) of the orderId.

To solve this problem a new field called mollieOrderId has been added to the existing ct-mollie-integration-payment-type custom type.

If you have already installed a previous version of the Mollie-CommerceTools integration, the new field must be added without recreating the all structure.
An ad hoc PostMan / cURL script is here provided with the steps needed for the execution.


## Steps

### Defining your environment parameters

#### <COMMERCETOOLS_PROJECT>

You need first to identify the name of your CommerceTools project, which is part of the URL of your CommerceTools home and dashboard of the Merchant Center.

If you access to this URL: 

https://mc.europe-west1.gcp.commercetools.com

and then login, you will get an URL of this kind:

https://mc.europe-west1.gcp.commercetools.com/<COMMERCETOOLS_PROJECT>/welcome

The part here indicated with "<COMMERCETOOLS_PROJECT>" is the name of your project.

Replace this value in all the following cURL calls where you find <COMMERCETOOLS_PROJECT>.



### Obtain access token

Obtain the access token for your environment and replace it in all the following cURL calls where you find <ACCESS_TOKEN>.



### Query types
Obtain a list of all the created types

```
curl --location 'https://api.europe-west1.gcp.commercetools.com/<COMMERCETOOLS_PROJECT>/types' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data ''
```

Response:

```
{
    "limit": 20,
    "offset": 0,
    "count": 3,
    "total": 3,
    "results": [
        {
            "id": "9c082a9e-9f4f-4ffc-93b2-5eb7649f4699",
            .....
            "key": "ct-mollie-integration-interface-interaction-type",
            "name": {
                "en": "Mollie Integration payment interface interaction type"
            },
            "resourceTypeIds": [
                "payment-interface-interaction"
            ],
            "fieldDefinitions": [
            ......
            ]
        },
        {
            "id": "2bdfa01e-bfeb-46b9-a1b9-d716261531bd",
            .....
            "key": "ct-mollie-integration-transaction-type",
            "name": {
                "en": "Mollie Integration transaction type"
            },
            "resourceTypeIds": [
                "transaction"
            ],
            "fieldDefinitions": [
            ....
            ]
        },
        {
            "id": "332d2955-cc2c-4b7a-b0a6-f1e5150ac46e",
            .....
            "key": "ct-mollie-integration-payment-type",
            "name": {
                "en": "Mollie Integration payment type"
            },
            "resourceTypeIds": [
                "payment"
            ],
            "fieldDefinitions": [
                {
                    "name": "paymentMethodsRequest",
                    .....
                },
                {
                    "name": "paymentMethodsResponse",
                    .....
                },
                {
                    "name": "createPayment",
                    .....
                }
            ]
        }
    ]
}
```

From the response of the above call we need to get the id of the type with the key = ct-mollie-integration-payment-type .

In our above example that id is:
```
"id": "332d2955-cc2c-4b7a-b0a6-f1e5150ac46e"
```



#### Get Type by id

```
curl --location 'https://api.europe-west1.gcp.commercetools.com/brunasti-at-and/types/332d2955-cc2c-4b7a-b0a6-f1e5150ac46e' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer QkG8mdrdf8m0SzlhxiMs9yVx1WPY7_Sr' \
--data ''
```


```
{
    "id": "332d2955-cc2c-4b7a-b0a6-f1e5150ac46e",
    "version": 2,
    "versionModifiedAt": "2023-08-23T15:10:12.983Z",
    "createdAt": "2023-08-08T12:25:02.438Z",
    "lastModifiedAt": "2023-08-23T15:10:12.983Z",
    "lastModifiedBy": {
        "clientId": "nmmW9UW27Hx3COKXfyIC6obn",
        "isPlatformClient": false
    },
    "createdBy": {
        "clientId": "nmmW9UW27Hx3COKXfyIC6obn",
        "isPlatformClient": false
    },
    "key": "ct-mollie-integration-payment-type",
    "name": {
        "en": "Mollie Integration payment type"
    },
    "resourceTypeIds": [
        "payment"
    ],
    "fieldDefinitions": [
        {
            "name": "paymentMethodsRequest",
            "label": {
                "en": "Payment methods request"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        },
        {
            "name": "paymentMethodsResponse",
            "label": {
                "en": "Payment methods response"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        },
        {
            "name": "createPayment",
            "label": {
                "en": "Create payment"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        }
    ]
}
```



#### AddFieldDefinition - mollieOrderId


```
curl --location 'https://api.europe-west1.gcp.commercetools.com/brunasti-at-and/types/332d2955-cc2c-4b7a-b0a6-f1e5150ac46e' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer QkG8mdrdf8m0SzlhxiMs9yVx1WPY7_Sr' \
--data '{
    "version": 2,
    "actions": [
        {
            "action" : "addFieldDefinition",
            "fieldDefinition" : {
              "type" : {
                "name" : "String"
              },
              "name" : "mollieOrderId",
              "label" : {
                "en" : "Original Mollie OrderId"
              },
              "required" : false,
              "inputHint" : "SingleLine"
            }
          }
    ]
}'
```


```
{
    "id": "332d2955-cc2c-4b7a-b0a6-f1e5150ac46e",
    "version": 3,
    "versionModifiedAt": "2023-08-24T11:11:29.167Z",
    "createdAt": "2023-08-08T12:25:02.438Z",
    "lastModifiedAt": "2023-08-24T11:11:29.167Z",
    "lastModifiedBy": {
        "clientId": "nmmW9UW27Hx3COKXfyIC6obn",
        "isPlatformClient": false
    },
    "createdBy": {
        "clientId": "nmmW9UW27Hx3COKXfyIC6obn",
        "isPlatformClient": false
    },
    "key": "ct-mollie-integration-payment-type",
    "name": {
        "en": "Mollie Integration payment type"
    },
    "resourceTypeIds": [
        "payment"
    ],
    "fieldDefinitions": [
        {
            "name": "paymentMethodsRequest",
            "label": {
                "en": "Payment methods request"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        },
        {
            "name": "paymentMethodsResponse",
            "label": {
                "en": "Payment methods response"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        },
        {
            "name": "createPayment",
            "label": {
                "en": "Create payment"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "MultiLine"
        },
        {
            "name": "mollieOrderId",
            "label": {
                "de": "Original Mollie OrderId"
            },
            "required": false,
            "type": {
                "name": "String"
            },
            "inputHint": "SingleLine"
        }
    ]
}
```






