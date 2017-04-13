## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/updateprofile

## Parameters
<table>
<tr>
<td valign="top"><b>user_id*</b></td>
<td><i>Example: 20</i></td>
</tr>
<tr>
<td valign="top"><b>auth_token*</b>
<td><i>Example: f58fb7ee14fad7bd5428b22fc511a9cf</i></td>
</tr>
<tr>
<td valign="top"><b>firstname*</b>
<td><i>Example: demo</i></td>
</tr>
<tr>
<td valign="top"><b>lastname*</b>
<td><i>Example: sharma</i></td>
</tr>
<tr>
<td valign="top"><b>age*</b>
<td><i>Example: 24</i></td>
</tr>
<tr>
<td valign="top"><b>gender*</b>
<td><i>Example: male</i></td>
</tr>
<tr>
<td valign="top"><b>zip_code*</b>
<td><i>Example: 177101</i></td>
</tr>
<tr>
<td valign="top"><b>profile_pic*</b>
<td><i>Example: http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
PUT http://beta.brstdev.com/freedrinkz/api/web/v1/users/updateprofile
{"user_id":"20",
"auth_token":"f58fb7ee14fad7bd5428b22fc511a9cf",
"firstname":"shahrukh",
"lastname":"khan",
"age":"24",
"gender":"male",
"zip_code":"177101",
"profile_pic":"http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg"}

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
  "description": "Profile Update Successfully",
  "data": {
    "Success_code": "201",
    "user_id": 20,
    "auth_token": "f58fb7ee14fad7bd5428b22fc511a9cf",
    "usertype": "1",
    "email": "shyam8753sam@gmail.com",
    "firstname": "shahrukh",
    "lastname": "khan",
    "zip_code": "177101",
    "state": "punjab56",
    "gender": "male",
    "city": "mohali",
    "profile_pic": "http://beta.brstdev.com/freedrinkz/uploads/Penguins.jpg"
  },
  "message": "OK"
}
```
