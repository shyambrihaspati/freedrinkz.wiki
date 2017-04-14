## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/getproducts

## Parameters
<table>
<tr>
<td valign="top"><b>user_id*</b></td>
<td><i>Example: 24</i></td>
</tr>
<tr>
<td valign="top"><b>auth_token*</b>
<td><i>Example: 375423756347856</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
POST http://beta.brstdev.com/freedrinkz/api/web/v1/users/getproducts

{"user_id":94,"auth_token":"c9b7b36f36f5565ef6febc0b6e648f4b"}
```

### Response
```
HTTP/1.1 200 OK
Date: Fri, 21 Oct 2011 16:36:26 GMT
Server: Apache/2.2.14 (Ubuntu)
Content-Length: 2758
Access-Control-Allow-Origin: http://beta.brstdev.com/
Content-Type: application/json

{
  "status_code": "200",
  "description": "Resturant Product list",
  "data": {
    "Success_code": "201",
    "productlist": [
      {
        "title": "pizza",
        "image": "http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg",
        "price": 24,
        "category_id": 1
      }
    ]
  },
  "message": "OK"
}
```
