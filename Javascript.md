# ajax
javascript 의 ajax관련 내용이 가끔 잘 기억이 안나서 여기에 기록.

[도서] Do it! 자바스크립트 + 제이쿼리 입문, 정인용 저, 이지스퍼블리싱.

Ajax 부분 정리.

- Ajax(Asynchronous JavaScript and XML)란 비동기 방식의 Javascript와 XML을 가리킨다.

- 동기 방식과 비동기 방식의 차이점은, 동기 방식의 경우는 서버에 신호를 보냈을 때 응답이 돌아와야 다음 동작을 수행할 수 있지만, 비동기 방식은 그와 반대로 신호를 보냈을 때 응답 상태와 상관없이 다음 동작을 수행할 수 있다는 것.

- Ajax 관련 메소드의 종류.(필요 중요도 높은 것만 설명 적음. 없거나 더 궁금하면 검색.)

load()
       : 외부 컨텐츠를 가져올 때 사용.
`$.ajax()`
       : 데이터를 서버에 HTTP POST, GET 방식으로 전송이 가능하며, (X)HTML, XML, JSON, 텍스트 유형에 데이터를 요청할 수 있는 통합적인 메소드.  `$.post()`, `$.get()`, `$.getJSON()` 메소드의 기능을 하나로 합쳐 놓은 것이라고 보면 됨.
`$.post()`
`$.get()`
`$.getJSON()`
     : 데이터를 서버에 HTTP GET 방식으로 전송한 후 서버 측 응답을 JSON 형식으로 받을 때 사용.
`$.getScript()`
.ajaxStop(function(){...})
.ajaxSuccess(function(){...})
     : ajax 요청이 성공적으로 완료되면 함수의 실행문을 수행.
serialize()
     : 방문자가 입력 요소에 값을 입력하고 전송하였을 때, 데이터 전송 방식인 'name1=value1 & name2=value2...'쿼리 스트링 형식의 데이터로 변환하여 액션 페이지에 전송.
serializeArray()
     : 방문자가 입력 요소에 값을 입력하고 전송하였을 때, 전송 방식인 key1:value1, key2:value2... JSON 데이터로 변환하여 액션 페이지에 전송.
ajaxComplete(function(){...})
     : Ajax 통신이 완료되면 함수의 실행문을 실행.


## [ 도서 예제 1. ]

<script type="text/javascript">
$(function(){
   $("#member").on("submit",function(){//"확인"버튼을 눌렀을 때.

      var d=$(this).serialize(); //폼 요소에 전송할 데이터를 재가공합니다

      $.ajax({
          url:"member.php", //데이터 전송 및 요청할 URL 주소
          type:"post",  //데이터 전송 방식
          data:d,   //전송할 데이터
          success:function(result){ //전송 및 요청이 정상적으로 되었을 때

            $("#txt1").text(result);
          }
      });

      return false;//action 페이지로 전환되는 것을 차단합니다.
   });
});
</script>

<body>
<form action="member.php" method="post" name="member"  id="member">
   <fieldset>
    <legend>회원가입</legend>
    <p>
    <label for="user_name">이름</label>
    <input type="text" name="user_name" id="user_name" />
    </p>
    <p><input type="submit" value="확인" /></p>
   </fieldset>
</form>
<h1 id="txt1"></h1>
</body>
...


$.ajax() 메소드 옵션 종류.
async
     : 통신을 동기 또는 비동기 방식으로 설정하는 옵션. 기본값으로는 비동기 통신 방식인 true로 설정. 만일 비동기 방식으로 설정되어 있다면, 방문객 컴퓨터에서 서버로 데이터를 전송하고, 요청하는 동안에도 다른 작업을 할 수 있음.
beforeSend
cache
complete
     : Ajax가 완료되었을 때 함수를 실행하는 이벤트 핸들러.
contentType
     : 서버로 전송시킬 데이터의 content-type을 설정. 기본값은 application/x-www-form-urlencoded.
data
     : 서버로 전송할 데이터를 지정.
dataType
     : 서버에서 요청 받아올 데이터의 형식을 지정. 생략하면 요청한 자료에 맞게 자동으로 형식이 설정.
error
     : 통신에 문제가 발생했을 때 함수를 실행.
success
     : Ajax로 통신이 정상적으로 이뤄지면 함수를 발생.
timeout
     : 통신 시간을 제한. 시간 단위는 밀리 초.
type
     : 데이터를 전송할 때 방식(get/post)을 설정.
url
     : 데이터를 전송할 페이지를 설정. 기본값을 현재 페이지.
username
     : HTTP 엑세스를 할 때 인증이 필요할 경우 사용자 이름을 지정.


[ 도서 예제 2. ]

{"rank":[
  {"k":"김연아"},
  {"k":"이상화"},
  {"k":"모태범"}]
}

<script type="text/javascript">
$(function(){
   $.ajax({
      url:"rank.json", //데이터를 요청할 URL 주소
      dataType:"json", //데이터 타입 설정
      success:function(result){ //데이터 성공적으로 요청되었을 때...
         $.each(result.rank,function(i,d){
           $("#wrap ol").append("<li>"+d["k"]+"</li>");
         });
      }
   });
});
</script>

<body>
   <h1>인기 검색어</h1>
   <div id="wrap">
      <ol></ol>
   </div>
</body>


[ 참고 예제 ]

function fn_something() {
  $.ajax({
  url : "/test/something.do",    
  type : "POST",   
  data : $("#somethingForm").serialize(),
  success : function(data, status) {
    // ajax 통신이 성공하면, 안의 함수 내용 실행.
  },
  complete: function(response) {
    // success 함수가 끝나면 실행.
  },
  error:function(request,status,error){
    alert("something wrong");
  }
});


# javascript 상에서의 날짜 계산

