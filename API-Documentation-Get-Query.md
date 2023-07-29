# API Documentation for http://localhost:8080/get_query

## Introduction

This document provides detailed information about the API endpoint `http://localhost:8080/get_query`, which is a POST API. The purpose of this API is to generate SQL-like queries based on the provided input parameters in the request body. The API expects a JSON payload with specific structure and returns a sample SQL query as the output. This query can be used for performing data analytics operations on the specified metrics, dimensions, and filters.

## Request

### URL

```
POST http://localhost:8080/get_query
```

### Request Body

The request body should be a JSON object with the following structure:

```json
{
    "metrics": [
        {
            "field": "orders.total",
            "aggregate_operator": "sum"
        }
    ],
    "dimensions": [
        {
            "field": "products.category"
        },
        {
            "field": "orders.created_at",
            "transformations": "month"
        }
    ],
    "filters": [
        {
            "dimension": {
                "field": "users.state"
            },
            "filter_operator": "=",
            "filter_value": "MN"
        },
        {
            "dimension": {
                "field": "orders.created_at",
                "transformations": "year"
            },
            "filter_operator": ">",
            "filter_value": "2002"
        }
    ]
}
```

#### Request Body Parameters

- `metrics` (array of objects, required): Contains information about the metrics to be aggregated in the SQL query.

  - `field` (string, required): Specifies the field or column on which the aggregation will be performed.

  - `aggregate_operator` (string, required): Specifies the aggregation function to be applied to the specified field. Possible values include "sum," "avg," "count," etc.

- `dimensions` (array of objects, required): Contains information about the dimensions to be included in the SQL query.

  - `field` (string, required): Specifies the field or column to be used as a dimension.

  - `transformations` (string, optional): Specifies any transformations to be applied to the dimension, such as "month," "year," etc.

- `filters` (array of objects, optional): Contains information about the filters to be applied to the SQL query.

  - `dimension` (object, required): Contains information about the field or column on which the filter will be applied.

    - `field` (string, required): Specifies the field or column on which the filter will be applied.

    - `transformations` (string, optional): Specifies any transformations to be applied to the filter dimension, such as "month," "year," etc.

  - `filter_operator` (string, required): Specifies the filter operator to be used, such as "=", ">", "<", etc.

  - `filter_value` (string, required): Specifies the value to be used for filtering.

## Response

### Sample Output

Upon successful execution of the API, it will return a sample SQL query based on the provided request body. The output format of the query will be as follows:

```
SELECT SUM(orders.total), (products.category), MONTH(orders.created_at)
FROM orders
JOIN products ON orders.product_id = products.id
JOIN users ON orders.user_id = users.id
WHERE (users.state) = "MN" AND YEAR(orders.created_at) > "2002"
GROUP BY (products.category), MONTH(orders.created_at);
```

## Error Handling

In case of any errors during the processing of the API request, appropriate error responses will be provided, indicating the cause of the issue.