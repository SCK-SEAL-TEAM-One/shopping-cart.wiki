## API: Search
### คำอธิบาย


### URL: /v1/product
### METHOD: GET


#### Response
##### Header
```json
{
    "content-type": "application/json",
}
```

##### Body
```json
// Success (status code: 200)
{
    "total" : 1,
    "products" : [
        {   "id" : 1,
            "product_name" : "43 Piece Dinner Set",
            "product_price" : 10.00,
            "product_image" : "/43-piece-dinner-set.png"
        }
    ]
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| id | int | รหัสสินค้า |
| product_name | string | ชื่อสินค้า |