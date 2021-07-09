# Introduction

This Api is made to search "book" objects. It is also possible to create, update or delete those objects in the Elastic search database directly from endpoints.

## The book object

The book object has the following properties: 

`Id:     string "id"`
	`Name:   string "name"`
	`Author: string "author"`
	`Resume: string "resume"`

The Api has a make command to load its database with mockup books. It is also possible to create, update or delete them manually. A search functionnality is available, powered by elastic search.

## Search call

### Endpoint

`POST /books/search`

### Call parameters

Parameter name| type | Description
---- | ---- | ----
Query | string | String to search
Type | string | Book attribute to search for the query (resume, name or author)


### Call answer

Call answer example: 
`{`
    `"_message": "Here is your search results",`
    `"data": [`
        `{`
            `"id": "5VmAi3oBvBCORirf5slt",`
            `"name": "Elastic search pour les nuls",`
            `"author": "Patrick Tacos",`
            `"resume": "Michelle Rodriguez a abandonné son livre"`
        `}`
    `]`
`}`

Call answer elements:

Parameter name| type | Description
---- | ---- | ----
message| string | Status of request
id| string | Id of found books
Name | string | name of found books
Author | string | name of the found authors
Resume | string | summary of the found books


## Create call

### Endpoint

`POST /books`

### Call parameters

Parameter name| type | Description
---- | ---- | ----
Name | string | Name of the book
Author | string | Name of the author 
Resume | string | Summary of the book

### Call answer

Call answer example: 
`{`
    `"_message": "Book created [5Flai3oBvBCORirfqslN]",`
    `"data": {`
        `"id": "5Flai3oBvBCORirfqslN",`
        `"name": "Elastic Search pour les nuls",`
        `"author": "Michelle Rodriguez",`
        `"resume": "Un immanquable!"`
    `}`
`}`

Call answer elements:

Parameter name| type | Description
---- | ---- | ----
message| string | Status of request
id| string | Id of created book
Name | string | Name of the created book
Author | string | Name of the created author 
Resume | string | Summary of the created book

## Read call

### Endpoint

`GET /books/:id`

### Call parameters

Parameter name| type | Description
---- | ---- | ----
id| string | id of the book


### Call answer

Call answer example: 
`{`
    `"_message": "Book []",`
    `"data": {`
        `"id": "",`
        `"name": "Elastic Search pour les nuls",`
        `"author": "Michelle Rodriguez",`
        `"resume": "Un immanquable!"`
    `}`
`}`

Call answer elements:

Parameter name| type | Description
---- | ---- | ----
Name | string | Name of the book
Author | string | Name of the author 
Resume | string | Summary of the book


## Update call

### Endpoint

`PUT /books/:id`

### Call parameters

Parameter name| type | Description
---- | ---- | ----
id | string | id of the book
Name | string | Name to update
Author | string | Author to update
resume | string | resume to update


### Call answer

Call answer example: 
`{`
    `"_message": "Book updated [5VmAi3oBvBCORirf5slt]",`
    `"data": {`
        `"id": "5VmAi3oBvBCORirf5slt",`
        `"name": "Elastic search pour les nuls",`
        `"author": "Patrick Tacos",`
        `"resume": "Michelle Rodriguez a abandonné son livre"`
    `}`
`}`

Call answer elements:

Parameter name| type | Description
---- | ---- | ----
message| string | Status of request
id| string | Id of targeted book
Name | string | New name of book
Author | string | New name of the author 
Resume | string | New summary of the book

## Delete call

### Endpoint

`DELETE /books/:id`

### Call parameters

Parameter name| type | Description
---- | ---- | ----
id| string | id of the book


### Call answer

Call answer example: 
`{`
    `"_message": "Book [5Flai3oBvBCORirfqslN] deleted successfully."`
`}`

Call answer elements:

Parameter name| type | Description
---- | ---- | ----
Message | string | request status
