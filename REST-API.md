
<h2>Technical Details</h2>
<h3>/balance</h3>

<h2>Vertical Headings:</h2>
<table style="width:100%">
  <tr>
    <th>Title:</th>
    <td>Show balance</td>
  </tr>
  <tr>
    <th>Url</th>
    <td>/balance?id=:id&username=:username</td>
  </tr>
  <tr>
    <th>Method:</th>
    <td>GET</td>
  </tr>
 <tr>
    <th>URL Params:</th>
    <td><u>Required</u>: <b>id=[long]</b> <br> 
                         example: id=10   <br> 
                         <b>username=[String]</b> <br> 
                         example: username=Paf
   </td> 
  </tr>
<tr>
    <th>Success Response:</th>
    <td>Example: <br> 
Code: 200 <br>
Content: {"balance":100,"currency":"P"}</td>
  </tr>
  <tr>
    <th>Error Response:</th>
    <td>Example: 
Code:  412 (Precondition Failed)  
Content: Please, provide an 'id' and 'username' in the url as 'localhost:8080/balance?id=10&username=Paf</td>
  </tr>


</table>