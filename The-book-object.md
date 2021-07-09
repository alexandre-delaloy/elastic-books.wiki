# Introduction

This Api is made to search "book" objects. It is also possible to create, update or delete those objects in the Elastic search database directly from endpoints.

## The book object

The book object has the following properties: 

`Id:     string "id"`
	`Name:   string "name"`
	`Author: string "author"`
	`Resume: string "resume"`

The Api has a make command to load its database with mockup books. It is also possible to create, update or delete them manually.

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

Call answer attributes:

Parameter name| type | Description
---- | ---- | ----
message| string | Status of request
id| string | Id of created book
Name | string | Name of the created book
Author | string | Name of the created author 
Resume | string | Summary of the created book