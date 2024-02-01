# API Endpoints

#### Searching items

<details>
 <summary><code>POST</code> <code><b>/api/item/search</b></code> <code>(Searches items)</code></summary>

##### Authorization Header

> | name      |  type     | value               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization    | bearer  | library pass barcode   | Library pass associated with user. |

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | search    | required  | string   | Search term |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Search results","data":[]}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`                            |

</details>

------------------------------------------------------------------------------------------

#### Storing items

<details>
 <summary><code>POST</code> <code><b>/api/item/store</b></code> <code>(Stores items in DB)</code></summary>

##### Authorization Header

> | name      |  type     | value               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization    | bearer  | library pass barcode   | Library pass associated with user. |

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | title    | required  | string   | Title of item |
> | description    | required  | string   | Description of item |
> | ISBN    | required  | string   | ISBN of book |
> | images    | required  | array   | Array of images to link to item. |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Item created","data":{..book}}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`                                                                                         

</details>

------------------------------------------------------------------------------------------

#### Grant/Return item

<details>
 <summary><code>POST</code> <code><b>/api/item/grant</b></code> <code>(Grants or returns item)</code></summary>

##### Authorization Header

> | name      |  type     | value               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization    | bearer  | library pass barcode   | Library pass associated with user. |

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | identifier    | required  | string   | Libraries unique identifier of the book |


##### Responses when granted

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Item granted successfully","data":{..grant}}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`           

##### Responses when returned

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Item returned successfully","data":{..grant}}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`                                                                                   

#####

##### Notes
Please note that if no grant exists on the current item it will create a new grant. If a grant already exists it will return the grant. If there are multiple same books in the library they all need their own unique Identifier. Identifiers can never be used on multiple books.
</details>

------------------------------------------------------------------------------------------
#### Grant/Return item

<details>
 <summary><code>POST</code> <code><b>/api/item/{identifier}</b></code> <code>(Grants or returns item)</code></summary>

##### Authorization Header

> | name      |  type     | value               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization    | bearer  | library pass barcode   | Library pass associated with user. |

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | identifier    | required  | string   | Libraries unique identifier of the book |


##### Responses when granted

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Item granted successfully","data":{..grant}}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`           

##### Responses when returned

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `application/json`                 | `{"status":"Success","message":"Item found","data":{..item}}`                             |
> | `401`         | `application/json`                | `{"status":"Error","message":"Unauthorized","data":[]}`                                                                                   

#####

##### Notes
Please note that if no grant exists on the current item it will create a new grant. If a grant already exists it will return the grant. If there are multiple same books in the library they all need their own unique Identifier. Identifiers can never be used on multiple books.
</details>

------------------------------------------------------------------------------------------

#### Object examples

<details>
<summary><code>Book Object</code></summary>

```json
{
            "id": 1,
            "identifier": "ITM9272651163273234",
            "type": "book",
            "name": "Test book",
            "author_id": 1,
            "publisher": null,
            "description": "This is a test book",
            "category_id": "action",
            "ISBN": "3532534543534",
            "rating_id": null,
            "borrowing_time": null,
            "modified_kind": "I",
            "modified_user": 1,
            "created_at": "2024-02-01T10:17:01.000000Z",
            "updated_at": "2024-02-01T10:17:01.000000Z",
            "grants": [],
            "author": {
                "id": 1,
                "name": "Unknown",
                "modified_kind": "I",
                "modified_user": 1,
                "created_at": "2024-02-01T10:14:44.000000Z",
                "updated_at": "2024-02-01T10:14:44.000000Z"
            },
            "category": null,
            "age_rating": "0-4 years",
            "images": []
        }
```

To note: If Grants array is empty it currently is free to grant. 

</details

------------------------------------------------------------------------------------------

<details>
<summary><code>Grant Object</code></summary>

```json
{
        "user_id": 2,
        "item_id": 8,
        "borrowed_date": "2024-02-01T12:27:47.450949Z",
        "return_date": null,
        "modified_kind": "I",
        "modified_user": 2,
        "updated_at": "2024-02-01T12:27:47.000000Z",
        "created_at": "2024-02-01T12:27:47.000000Z",
        "id": 7
    }
```
</details