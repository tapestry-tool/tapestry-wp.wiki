
# Tapestry



## Indices

  * [Get tapestry](#1-get-tapestry)
  * [Update node coordinates](#2-update-node-coordinates)
  * [Update node type data](#3-update-node-type-data)
  * [Update node image url](#4-update-node-image-url)
  * [Update node title](#5-update-node-title)
  * [Update node permissions](#6-update-node-permissions)
  * [Update tapestry settings](#7-update-tapestry-settings)
  * [Update node](#8-update-node)
  * [Add link to tapestry](#9-add-link-to-tapestry)
  * [Add group to tapestry](#10-add-group-to-tapestry)
  * [Add node to tapestry](#11-add-node-to-tapestry)
  * [Create tapestry](#12-create-tapestry)


--------

### 1. Get tapestry



***Endpoint:***

```bash
Method: GET
Type: 
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}
```



### 2. Update node coordinates



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}/coordinates
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
	"x": 10,
	"y": 10
}
```



### 3. Update node type data



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}/typeData
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/javascript |  |



***Body:***

```js        
{
	"newData": "newData"
}
```



### 4. Update node image url



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}/imageURL
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
"New URL"
```



### 5. Update node title



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}/title
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
"New title"
```



### 6. Update node permissions



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}/permissions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
	"public": ["read"],
	"user-1": ["edit"],
	"group-1965": ["edit-submit"]
}
```



### 7. Update tapestry settings



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/settings
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "tapestrySlug": "new-settings",
    "saveProgressToCookie": false,
    "zoom": 1,
    "type": "tapestry",
    "title": "New Settings",
    "status": "publish"
}
```



### 8. Update node



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes/{{nodeMetaId}}
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "type": "tapestry_node",
    "title": "Tapestry Node",
    "status": "publish",
    "imageURL": "https://beta.tapestry-tool.com/wp-content/uploads/2018/10/intercultural-understanding-resized.png",
    "mediaType": "video",
    "mediaFormat": "mp4",
    "unlocked": false,
    "mediaDuration": 232,
    "typeData": {
        "progress": [
            {
                "group": "viewed",
                "value": 0
            },
            {
                "group": "unviewed",
                "value": 1
            }
        ],
        "mediaURL": "https://tapestry-vid.sfo2.cdn.digitaloceanspaces.com/ICUS/MAIN.mp4",
        "mediaWidth": 360,
        "mediaHeight": 200
    },
    "coordinates": {
    	"x": 10,
    	"y": 10
    },
    "permissions": {
        "public": [
            "read"
        ]
    }
}
```



### 9. Add link to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/links
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "source": 2382,
    "target": 2379
}

```



### 10. Add group to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/groups
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "nodes": [
        {
            "id": "my first local node"
        },
        {
            "id": "my second local node"
        }
    ],
    "members": [
        1
    ],
    "name": "group bla bla",
    "type": "tapestry_group"
}
```



### 11. Add node to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries/{{tapestryPostId}}/nodes
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "type": "tapestry_node",
    "title": "Tapestry Node",
    "status": "publish",
    "imageURL": "https://beta.tapestry-tool.com/wp-content/uploads/2018/10/intercultural-understanding-resized.png",
    "mediaType": "video",
    "mediaFormat": "mp4",
    "unlocked": false,
    "mediaDuration": 232,
    "typeData": {
        "progress": [
            {
                "group": "viewed",
                "value": 0
            },
            {
                "group": "unviewed",
                "value": 1
            }
        ],
        "mediaURL": "https://tapestry-vid.sfo2.cdn.digitaloceanspaces.com/ICUS/MAIN.mp4",
        "mediaWidth": 360,
        "mediaHeight": 200
    },
    "coordinates": {
    	"x": 10,
    	"y": 10
    },
    "permissions": {
        "public": [
            "read"
        ]
    }
}
```



### 12. Create tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: {{baseURL}}/tapestry-tool/v1/tapestries
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |
| X-WP-Nonce | 9ae661ab08 |  |



***Body:***

```js        
{
    "settings": {
        "tapestrySlug": "tapestry-title",
        "status": "publish",
        "title": "Tapestry Title"
    }
}
```



---
[Back to top](#tapestry)