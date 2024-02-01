# API Endpoints

#### Searching items

<details>
 <summary><code>POST</code> <code><b>/</b></code> <code>(Searches items)</code></summary>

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
 <summary><code>POST</code> <code><b>/</b></code> <code>(Stores items in DB)</code></summary>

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
 <summary><code>POST</code> <code><b>/</b></code> <code>(Grants or returns item)</code></summary>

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