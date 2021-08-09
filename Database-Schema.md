https://dbdiagram.io/d/60ee25644ed9be1c05cb7794

```
// Creating tables 
Table users { 
id int [pk, increment] // auto-increment 
email varchar
username varchar
hashedPassword varchar 
session_token varchar [increment] 
createdAt timestamp 
updatedAt timestamp

}

Table boards { 
id int [pk, increment] // auto-increment 
name varchar
user_id int 
createdAt timestamp 
updatedAt timestamp 
  
}

Table lists { 
id int [pk, increment] // auto-increment 
name varchar
board_id int 
createdAt timestamp 
updatedAt timestamp 
  
}

Table cards { 
id int [pk, increment] // auto-increment 
name varchar
list_id int 
createdAt timestamp 
updatedAt timestamp 
  
}


Table checklists { 
id int [pk, increment] // auto-increment 
name varchar
card_id int 
createdAt timestamp 
updatedAt timestamp 
  
}

Table bullets { 
id int [pk, increment] // auto-increment 
name varchar
checklist_id int 
content varchar
completed boolean
createdAt timestamp 
updatedAt timestamp 
  
}

// Users to boards (many to many)
Table users_and_boards {
  user_id int
  board_id int
}

// Creating references 
// You can also define relaionship separately 
// > many-to-one; < one-to-many; - one-to-one 

// Boards to lists
Ref: boards.id < lists.board_id
// Lists to cards
Ref: lists.id < cards.list_id
// Cards to checklists
Ref: cards.id < checklists.card_id
// Checklists to bullets
Ref: checklists.id < bullets.checklist_id
```


`// Creating tables `
`Table users { `
`id int [pk, increment] // auto-increment `
`email varchar`
`username varchar`
`hashedPassword varchar `
`session_token varchar [increment] `
`createdAt timestamp `
`updatedAt timestamp`

`}`

`Table boards { `
`id int [pk, increment] // auto-increment `
`name varchar`
`user_id int `
`createdAt timestamp `
`updatedAt timestamp `
  
`}`

`Table lists { `
`id int [pk, increment] // auto-increment `
`name varchar`
`board_id int `
`createdAt timestamp `
`updatedAt timestamp `
  
`}`

`Table cards { `
`id int [pk, increment] // auto-increment `
`name varchar`
`list_id int `
`createdAt timestamp `
`updatedAt timestamp `
  
`}`


`Table checklists { `
`id int [pk, increment] // auto-increment `
`name varchar`
`card_id int `
`createdAt timestamp `
`updatedAt timestamp `
  
`}`

`Table bullets { `
`id int [pk, increment] // auto-increment `
`name varchar`
`checklist_id int `
`content varchar`
`completed boolean`
`createdAt timestamp `
`updatedAt timestamp `
  
`}`

`// Users to boards (many to many)`
`Table users_and_boards {`
  `user_id int`
  `board_id int`
`}`

`// Creating references `
`// You can also define relaionship separately `
`// > many-to-one; < one-to-many; - one-to-one `

`// Boards to lists`
`Ref: boards.id < lists.board_id`
`// Lists to cards`
`Ref: lists.id < cards.list_id`
`// Cards to checklists`
`Ref: cards.id < checklists.card_id`
`// Checklists to bullets`
`Ref: checklists.id < bullets.checklist_id`
