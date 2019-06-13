
# Tapestry



## Index
  * [Get tapestry](#get-tapestry)
  * [Create tapestry](#create-tapestry)
  * [Update tapestry settings](#update-tapestry-settings)
  * [Update node permissions](#update-node-permissions)
  * [Add link to tapestry](#add-link-to-tapestry)
  * [Add group to tapestry](#add-group-to-tapestry)
  * [Add node to tapestry](#add-node-to-tapestry)


--------


### Get tapestry



***Endpoint:***

```bash
Method: GET
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>
```



### Create tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "settings": {
        "tapestrySlug": "tapestry-title",
        "saveProgressToCookie": false,
        "zoom": 1,
        "type": "tapestry",
        "status": "publish",
        "title": "Tapestry Title"
    }
}
```



### Update tapestry settings



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>/settings
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "tapestrySlug": "new-tapestry-title",
    "saveProgressToCookie": false,
    "zoom": 1,
    "type": "tapestry",
    "title": "New Tapestry Title",
    "status": "publish"
}
```



### Update node permissions



***Endpoint:***

```bash
Method: PUT
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>/nodes/<nodeId>/permissions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
	"public": ["read"],
	"group-111": ["read", "add"],
	"group-222": ["read", "edit"],
	"user-333": ["read", "add_submit"],
	"user-444": ["read", "edit_submit"]
}
```



### Add link to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>/links
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "source": 1234,
    "target": 5678
}

```



### Add group to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>/groups
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
	"members": ["userId1", "userId2", "userId3"],
	"nodes": [{
		"id": "first local node"
	}, {
		"id": "second local node"
	}],
	"name": "group 1"
}
```



### Add node to tapestry



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost:8888/tapestry-wp/wp-json/tapestry-tool/v1/tapestries/<postId>/nodes
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Content-Type | application/json |  |



***Body:***

```js        
{
    "type": "tapestry_node",
    "status": "publish",
    "title": "Tapestry Node",
    "imageURL": "https://beta.tapestry-tool.com/wp-content/uploads/2018/10/intercultural-understanding-resized.png",
    "mediaType": "video",
    "mediaFormat": "mp4",
    "mediaDuration": 232,
    "typeId": 1,
    "group": 1,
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
    "fx":300,
    "fy":300
}
```
---
[Back to top](#tapestry)