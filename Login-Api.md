## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/login

## Parameters
<table>
<tr>
<td valign="top"><b>title</b><br><i>optional</i></td>
<td>Title of the model<br><br><i>Example: Car</i></td>
</tr>
<tr>
<td valign="top"><b>description</b><br><i>optional</i></td>
<td>Description of the model<br><br><i>Example: This is a car</i></td>
</tr>
<tr>
<td valign="top"><b>tags</b><br><i>optional</i></td>
<td>A comma-separated list of tags to assign to the model<br><br><i>Example: car, vehicle</i></td>
</tr>
<tr>
<td valign="top"><b>author</b><br><i>optional</i></td>
<td>The author of the model<br><br><i>Example: Joe Smith</i></td>
</tr>
<tr>
<td valign="top"><b>license</b><br><i>optional</i></td>
<td>What license the model is available under. See the list of [[licenses]] for details. This should be the text string, not the code. If not specified, this will default to CC Attribution.<br><br><i>Example: All Rights Reserved</i></td>
</tr>
<tr>
<td valign="top"><b>price</b><br><i>optional</i></td>
<td>If the license given is "For Sale", this should be set to a value in USD to set the price. Otherwise ignored.<br><br><i>Example: 20.49</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
GET /api/search?q=hill HTTP/1.1
Host: ourbricks.com
```

### Response
```
HTTP/1.1 200 OK
Date: Fri, 21 Oct 2011 16:36:26 GMT
Server: Apache/2.2.14 (Ubuntu)
Content-Length: 2758
Access-Control-Allow-Origin: http://vu.ourbricks.com
Content-Type: application/json

{
    "prev_start": null, 
    "items": [
        {
            "username": "henrik", 
            "description": "Yellow Crane Tower (Chinese: \u9ec4\u9e64\u697c; pinyin: Hu\u00e1ng H\u00e8 L\u00f3u) is a famous and historic tower, first built in the year 223 AD, the current structure however, was rebuilt in 1981. The tower stands on Sheshan (Snake Hill), at the bank of Yangtze River in the Wuchang District, of the city of Wuhan, in Hubei province of central China.", 
            "price": null, 
            "thumbnail_link": "http://vu.ourbricks.com/05e16f4a4f5d9d024c0b2043e7fec72e/processed/ourbricksThumb.jpg?131921388595", 
            "viewer_link": "http://ourbricks.com/viewer/05e16f4a4f5d9d024c0b2043e7fec72e", 
            "id": "05e16f4a4f5d9d024c0b2043e7fec72e", 
            "license_code": "ccby", 
            "technical_details": {
                "num_normals": 149562, 
                "num_triangles": 49862, 
                "num_effects": 39, 
                "num_texcoords": 149574, 
                "texture_ram": 25944064, 
                "draw_calls_raw": 2193, 
                "num_textures": 35, 
                "draw_calls_with_material_batching": 39, 
                "num_vertices": 150964, 
                "draw_calls_with_instance_batching": 219
            }, 
            "title": " Yellow Crane Tower", 
            "author": "\u0410\u043b\u0435\u043a\u0441\u0430\u043d\u0434\u0440 \u0427\u0438\u0433\u0438\u0440\u0438\u043d\u0441\u043a\u0438\u0439", 
            "download_link": "http://vu.ourbricks.com/05e16f4a4f5d9d024c0b2043e7fec72e/processed/ourbricks.zip"
        }, 
        {
            "username": "trevorfsmith", 
            "description": "A modern chair", 
            "price": null, 
            "thumbnail_link": "http://vu.ourbricks.com/d513033b120386b7c61e01e08be6b308/processed/ourbricksThumb.jpg?131921388595", 
            "viewer_link": "http://ourbricks.com/viewer/d513033b120386b7c61e01e08be6b308", 
            "id": "d513033b120386b7c61e01e08be6b308", 
            "license_code": "ccby", 
            "technical_details": {
                "num_normals": 0, 
                "num_triangles": 1096, 
                "num_effects": 2, 
                "num_texcoords": 0, 
                "texture_ram": 0, 
                "draw_calls_raw": 1, 
                "num_textures": 0, 
                "draw_calls_with_material_batching": 1, 
                "num_vertices": 3288, 
                "draw_calls_with_instance_batching": 1
            }, 
            "title": "Hill House Chair", 
            "author": "Alamgis Nasir", 
            "download_link": "http://vu.ourbricks.com/d513033b120386b7c61e01e08be6b308/processed/ourbricks.zip"
        }
    ], 
    "next_start": null
}
```
