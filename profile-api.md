## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/getprofile

## Parameters
<table>
<tr>
<td valign="top"><b>user_id*</b></td>
<td><i>Example: 1</i></td>
</tr>
<tr>
<td valign="top"><b>auth_token*</b>
<td><i>Example: f58fb7ee14fad7bd5428b22fc511a9cf</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
POST http://beta.brstdev.com/freedrinkz/api/web/v1/users/getprofile
{"user_id":"20","auth_token":"f58fb7ee14fad7bd5428b22fc511a9cf"}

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
  "description": "User Profile",
  "data": {
    "Success_code": "201",
    "user_id": 20,
    "auth_token": "f58fb7ee14fad7bd5428b22fc511a9cf",
    "usertype": "1",
    "email": "shyam8753sam@gmail.com",
    "firstname": "shyam",
    "lastname": "sharma",
    "zip_code": "160071",
    "state": "punjab56",
    "gender": "male",
    "city": "mohali",
    "profile_pic": "http://localhost/uploads/1491995295Penguins.jpg"
  },
  "message": "OK"
}
```
