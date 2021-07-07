<table>
  <tr>
    <td>기능</td>
    <td>Method</td>
    <td>URL</td>
    <td>요청</td>
    <td>응답</td>
  </tr>
  
  <tr>
    <td>회원가입</td>
    <td>POST</td>
    <td>/user/signup</td>
    <td> { <br>&nbsp;&nbsp; "username" : "user1", <br>&nbsp;&nbsp; "password" : "password1",<br>&nbsp;&nbsp; "passwordConfirm" : "password1" <br>} <br>
    <td>  </td>
                 
  </tr>
  <tr>
    <td>댓글 목록 조회</td>
    <td>GET</td>
    <td>/api/reply</td>
    <td>  </td>
    <td> { <br> [{<br>&nbsp;&nbsp; "id" : 2, <br>&nbsp;&nbsp; "content" : "댓글 내용2",<br>&nbsp;&nbsp; "writer" : "작성자" <br>}, <br>
                 {<br>&nbsp;&nbsp; "id" : 1, <br>&nbsp;&nbsp; "content" : "댓글 내용1",<br>&nbsp;&nbsp; "writer" : "작성자" <br>}]<br>} </td>
  </tr>

  <tr>
    <td>댓글 등록</td>
    <td>POST</td>
    <td>/api/reply</td>
    <td>{ <br> "content" : "댓글 내용" <br>, "writer" : "작성자"<br> }</td>
    <td> 등록 성공힌 게시글의 id </td>
  </tr>

  <tr>
    <td>특정 댓글 조회</td>
    <td>GET</td>
    <td>/api/reply/{id}</td>
    <td>{ <br> 'id' : 1 <br> }</td>
    <td>{ <br>&nbsp;&nbsp; "id" : 1, <br>&nbsp;&nbsp; "content" : "댓글 내용1",<br>&nbsp;&nbsp; "writer" : "작성자", <br>} </td>
  </tr>

  <tr>
    <td>특정 댓글 삭제</td>
    <td>DELETE</td>
    <td>/api/reply/{id}</td>
    <td>{ <br> "id" : 1 <br> }</td>
    <td> 삭제 성공한 게시글의 id </td>
  </tr>

  <tr>
    <td>특정 댓글 수정</td>
    <td>PUT</td>
    <td>/api/reply/{id}</td>
    <td>{ <br> "content" : "수정한 게시글 내용" <br> }</td>
    <td> 수정 성공한 게시글의 id </td>
  </tr>
</table>