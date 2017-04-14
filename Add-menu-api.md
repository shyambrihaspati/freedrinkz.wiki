## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/resturantmenu

## Parameters
<table>
<tr>
<td valign="top"><b>user_id*</b></td>
<td><i>Example: 11</i></td>
</tr>
<tr>
<td valign="top"><b>auth_token*</b>
<td><i>Example: c9b7b36f36f5565ef6febc0b6e648f4b</i></td>
</tr>
<tr>
<td valign="top"><b>title*</b>
<td><i>Example: pizza</i></td>
</tr>
<tr>
<td valign="top"><b>productimage*</b>
<td><i>Example: http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg</i></td>
</tr>
<tr>
<td valign="top"><b>category*</b>
<td><i>Example: 1</i></td>
</tr>
<tr>
<td valign="top"><b>price*</b>
<td><i>Example: 24.00</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
POST http://beta.brstdev.com/freedrinkz/api/web/v1/users/resturantmenu
{"user_id":94,
 "auth_token":"c9b7b36f36f5565ef6febc0b6e648f4b",
  "title":"pizza",
  "productimage":"http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg",
   "category":1,
"price":24}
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
  "description": "Product added Successfully",
  "data": {
    "Success_code": "201"
  },
  "message": "OK"
}
```
