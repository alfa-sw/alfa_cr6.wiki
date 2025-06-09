# Endpoint API: `/upload_json_formula`

This endpoint allows to upload a formula in JSON format.
The HTTP method is *POST*.

## Request body

A JSON formula using the following schema:
```json
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "type": "object",
    "properties": {
        "header": {
            "const": "SW CRx formula file"
        },
        "version": {
            "type": "string"
        },
        "system": {
            "type": "string"
        },
        "operatorId": {
            "type": "string"
        },
        "jobId": {
            "type": "string"
        },
        "batchId": {
            "type": "integer"
        },
        "formulaNumber": {
            "type": "string"
        },
        "meta": {
            "type": "object",
            "properties": {
                "brand": {
                    "type": "string"
                },
                "region": {
                    "type": "string"
                },
                "colorCode": {
                    "type": "string"
                },
                "variantCode": {
                    "type": "string"
                },
                "colorName": {
                    "type": "string"
                },
                "secondName": {
                    "type": "string"
                },
                "year": {
                    "type": "string"
                },
                "remark": {
                    "type": "string"
                },
                "quality": {
                    "type": "string"
                },
                "undercoat": {
                    "type": "string"
                },
                "pictograms": {
                    "type": "string"
                },
                "dateModified": {
                    "type": "string"
                },
                "quantity": {
                    "type": "number"
                },
                "quantityUom": {
                    "enum": [
                        "gal",
                        "l",
                        "ml",
                        "oz",
                        "oz/128",
                        "oz/96",
                        "pt",
                        "qt",
                        "5gal",
                        "oz/384"
                    ],
                    "description": "The requested quantity's unit of measurement"
                },
                "cumulative": {
                    "type": "number"
                },
                "extraInfo": {
                    "type": "array",
                    "items": {
                        "items": {}
                    }
                }
            },
            "required": [
                "brand",
                "region",
                "colorCode",
                "variantCode",
                "colorName",
                "secondName",
                "year",
                "remark",
                "quality",
                "undercoat",
                "pictograms",
                "dateModified",
                "quantity",
                "quantityUom",
                "cumulative",
                "extraInfo"
            ]
        },
        "ingredients": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "code": {
                        "type": "string"
                    },
                    "weight(g)": {
                        "type": "number",
                        "description": "The ingredient's weight in grams"
                    },
                    "description": {
                        "type": "string"
                    }
                },
                "required": [
                    "code",
                    "weight(g)",
                    "description"
                ]
            }
        },
        "extra_lines_to_print": {
            "type": "array",
            "items": {
                "type": "string"
            }
        }
    },
    "required": [
        "header",
        "version",
        "system",
        "operatorId",
        "jobId",
        "batchId",
        "formulaNumber",
        "meta",
        "ingredients"
    ]
}
```

## Response Structure:

The following JSON object:

```json
{
    "data": {
        "result": "json formula saved.", 
        "file_name": "<BRAND>_<COLORCODE>.json", 
        "batchid": <BATCHID>
    }
}
```

## Examples:

### Successful upload

```json
{
    "header": "SW CRx formula file",
    "version": "1.0.0",
    "system": "TEST",
    "operatorId": "",
    "jobId": "",
    "batchId": 1234567890,
    "action": null,
    "meta": {
        "brand": "FORD",
        "region": "",
        "colorCode": "724",
        "variantCode": "",
        "colorName": " MIDNIGHT SKY PEARL",
        "secondName": "GRIS METEORE PEARL",
        "year": "2011/",
        "remark": "",
        "quality": "TEST",
        "undercoat": "",
        "pictograms": "",
        "dateModified": "",
        "quantity": 0.0,
        "cumulative": 0.0,
        "extraInfo": [
            ""
        ]
    },
    "ingredients": [
        {
            "code": "01",
            "weight(g)": 1.0,
            "tolerance": 0,
            "description": ""
        },
        {
            "code": "00",
            "weight(g)": 2.0001,
            "tolerance": 0,
            "description": ""
        },
        {
            "code": "85",
            "weight(g)": 3.0,
            "tolerance": 0,
            "description": ""
        },
        {
            "code": "44",
            "weight(g)": 4.0001,
            "tolerance": 0,
            "description": ""
        }
    ]
}
```

Answer (HTTPStatus 200):
```json
{
    "data": {
        "result": "json formula saved.", 
        "file_name": "FORD_724.json", 
        "batchid": 1234567890
    }
}
```

### BAD REQUEST upload

**malformed body json**
```json
{
    "header": "goofy",
    "version": "mickey",
    "system": "TEST",
    "operatorId": "",
    "jobId": "",
    "batchId": 1234567890,
    "action": null,
    "meta": {},
}
```

**empty body json**
```json
{}
```

Answer (HTTPStatus 400):
```json
{
    "data": {}
}
```

# Endpoint API: `/api/v1/filtered_orders`

The `/api/v1/filtered_orders` endpoint allows access to a series of orders filtered based on various parameters.

## HTTP Method: GET

This method returns a series of orders that match the specified filter criteria.

### Query Parameters:

- `last_hours_interval`: An interval in hours, relative to the current UTC time. Orders modified within this time frame will be returned.
- `[other order attributes]`: Possibility to filter orders based on any attribute of the Order class.
     - `inner_status`: the current status of the order,
     - `file_name`: the name of the order file
     - `description`: the description of the order

### Response Structure:

The endpoint returns a JSON object that has two main attributes, data and meta.

- `data`: An array of Order objects, each of which includes:
  - `type`: The type of the object, in this case "order".
  - `reserved`, `description`, `is_deleted`, `inner_status`, `date_modified`, `file_name`, `date_created`, `order_nr`, `id`: Various attributes representing order details.
  - `json_properties`: An object containing additional order details.
- `meta`: An object containing the total number of orders returned by the request (total).

### Error Responses:

- `400 Bad Request`: If no filter parameter is provided, or if the value of last_hours_interval is not an integer.

Example error response.

```json
{
    "error": "Bad Request, filter parameters are required"
}
```

### Example Request:

#### Search for all orders with inner_status=DONE

`GET /api/v1/filtered_orders?last_hours_interval=12&inner_status=DONE`

If there are no orders matching the filter criteria, the endpoint will return:

```json
{
    "data": [],
    "meta": {
        "total": 0
    }
}
```

If the request is successful, the response will be similar to:

```json
{
    "data": [
        {
            "type": "order",
            "reserved": null,
            "description": "",
            "is_deleted": null,
            "json_properties": {
                "unknown_pigments": {},
                "ingredients": [
                    {
                        "pigment_name": "M20",
                        "weight(g)": 4.0,
                        "description": "-"
                    }
                ]
            },
            "inner_status": "DONE",
            "date_modified": "2023-07-20T09:32:37.163844",
            "file_name": null,
            "date_created": "2023-07-20T07:07:21.698657",
            "order_nr": 230720002000,
            "id": "b4cc4c80-5e3d-4d8a-9749-fe0c7c5374fb"
        }
    ],
    "meta": {
        "total": 1
    }
}
```

#### Search for order created from json file named "FRD_42x_step1 (1).json"

`GET  api/v1/filtered_orders?last_hours_interval=2&file_name=FRD_42x_step1 (1).json`

If the request is successful, the response will be similar to:

```json
{
    "data": [
        {
            "type": "order",
            "date_created": "2024-02-28T16:56:26.968315",
            "description": "",
            "is_deleted": null,
            "inner_status": "NEW",
            "order_nr": 240228008000,
            "id": "9f84dcd9-a6c6-4c93-9983-dba38a69d092",
            "reserved": null,
            "file_name": "FRD_42x_step1 (1).json",
            "json_properties": {
                "header": "SW CRx formula file",
                "version": "1.0.0",
                "system": "",
                "operatorId": "",
                "jobId": "",
                "batchId": "",
                "action": null,
                "meta": {
                    "brand": "FRD",
                    "region": "",
                    "colorCode": "42x",
                    "variantCode": "",
                    "colorName": " MIDNIGHT",
                    "secondName": "GRIS",
                    "year": "2011/",
                    "remark": "",
                    "quality": "Octoplus",
                    "undercoat": "",
                    "pictograms": "",
                    "dateModified": "",
                    "quantity(l)": 0.1,
                    "cumulative": 0.0,
                    "step": 1,
                    "extraInfo": [
                        "GREEDINGS"
                    ],
                    "batchId": "",
                    "header": "SW CRx formula file",
                    "file name": "FRD_42x_step1 (1).json"
                },
                "ingredients": [
                    {
                        "weight(g)": 1.0,
                        "tolerance": 0,
                        "description": "",
                        "pigment_name": "W89"
                    },
                    {
                        "weight(g)": 2.0001,
                        "tolerance": 0,
                        "description": "",
                        "pigment_name": "W23"
                    },
                    {
                        "weight(g)": 3.0,
                        "tolerance": 0,
                        "description": "",
                        "pigment_name": "W97"
                    },
                    {
                        "weight(g)": 4.0001,
                        "tolerance": 0,
                        "description": "",
                        "pigment_name": "W00"
                    }
                ],
                "extra_lines_to_print": [
                    "FRD - Octoplus",
                    "42x - ",
                    "0.1   MIDNIGHT",
                    "",
                    "Wed Feb 28 17:56:26 2024"
                ],
                "unknown_pigments": {
                    "W89": 1.0,
                    "W23": 2.0001,
                    "W97": 3.0,
                    "W00": 4.0001
                }
            },
            "date_modified": "2024-02-28T16:56:27.024373"
        }
    ],
    "meta": {
        "total": 1
    }
}
```

## NOTE
If the external software, when producing a JSON order compliant with the previously provided ALFA JSONSCHEMA, is able to generate a unique ID for each order, this should be set in the "batchId" field (duplicate if it is already set in the "jobId" field). This way, using the filtered_orders API, it will be possible to search for the unique order by filtering for orders where the description is an empty string. This approach enables more accurate order tracking, thereby facilitating better integration and monitoring between the external system and Software Alfa.

### Example
Sample JSON Order: Unique id "232425" produced by third-party software
```json
{
  "header": "SW CRx formula file",
  "version": "1.0.0",
  "system": "TEST",
  "operatorId": "",
  "description": "",
  "jobId": "",
  "batchId": "232425",
  "meta": {
    "brand": "FORD",
    "region": "",
    "colorCode": "724",
    "variantCode": "",
    "colorName": " MIDNIGHT SKY PEARL",
    "secondName": "GRIS METEORE PEARL",
    "year": "2011/",
    "remark": "",
    "quality": "TEST",
    "undercoat": "",
    "pictograms": "",
    "dateModified": "",
    "quantity": 0.0,
    "cumulative": 0.0,
    "extraInfo": [""]
  },
  "ingredients": [
    {
      "code": "01",
      "weight(g)": 1.0,
      "tolerance": 0,
      "description": ""
    }
  ]
}
```

This command checks the orders generated in the last 2 hours and looks for the one with ID 232425.

```json
curl -X GET "http://MACHINEIP:8090/api/v1/filtered_orders?last_hours_interval=2&description=232425
```