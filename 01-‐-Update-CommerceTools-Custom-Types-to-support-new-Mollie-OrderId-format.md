# Context

Mollie orderId format changed from  *^ord_[A-Za-z0-9_-]+$*
to 
*^ord_1.[A-Za-z0-9_-]+$* 


So from something like:

- ord_12345678ABCD

to something like:

- ord_1.12345678ABCD


CommerceTools field for orderId can't accept '.' because the format of that field is

^[A-Za-z0-9_-]+$

We need to replace the '.' with '_' as a local patch, but this would make difficult (if not impossible) for other tools to be smoothly integrated with CommerceTools and Mollie because there would be not a single coherent source of truth for the value (or better format) of the orderId.

To solve this problem a new field called mollieOrderId has been added to the existing ct-mollie-integration-payment-type custom type.

If you have already installed a previous version of the Mollie-CommerceTools integration, the new field must be added without recreating the all structure.
An ad hoc set of cURL call are here provided with the steps needed for the execution.


# Change data

This patch is to be applied to upgrade installations done before August 2023 based on the most up-to-date release of the Mollie-CommerceTools integration. 


# Defining your environment parameters

## CommerceTools project

You need first to identify the name of your CommerceTools project, which is part of the URL of your CommerceTools home and dashboard of the Merchant Center.

If you access to this URL: 

*https://mc.europe-west1.gcp.commercetools.com*

and then login, you will get an URL of this kind:

https://mc.europe-west1.gcp.commercetools.com/<COMMERCETOOLS_PROJECT>/welcome

The part here indicated with "<COMMERCETOOLS_PROJECT>" is the name of your project.

Replace this value in all the following cURL calls where you find <COMMERCETOOLS_PROJECT>.



## Obtain access token

Obtain the access token for your environment and replace it in all the following cURL calls where you find <ACCESS_TOKEN>.


# Steps

## Query types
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
            .....
            "fieldDefinitions": [
            ......
            ]
        },
        {
            "id": "2bdfa01e-bfeb-46b9-a1b9-d716261531bd",
            .....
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

Replace this value (in our example *332d2955-cc2c-4b7a-b0a6-f1e5150ac46e*)  in all the following cURL calls where you find <CUSTOMER_TYPE_ID>.




## Get Type by id

```
curl --location 'https://api.europe-west1.gcp.commercetools.com/<COMMERCETOOLS_PROJECT>/types/<CUSTOMER_TYPE_ID>' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
--data ''
```


```
{
    "id": "332d2955-cc2c-4b7a-b0a6-f1e5150ac46e",
    ....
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

In this response you will see that there is no field *mollieOrderId*


## AddFieldDefinition - mollieOrderId

Now you can execute the command to create the new custom type field *mollieOrderId*

```
curl --location 'https://api.europe-west1.gcp.commercetools.com/<COMMERCETOOLS_PROJECT>/types/<CUSTOMER_TYPE_ID>' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <ACCESS_TOKEN>' \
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
    ....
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
    ....
        },
        {
            "name": "paymentMethodsResponse",
    ....
        },
        {
            "name": "createPayment",
    ....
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

In this response you see that the new custom type field has been created.




