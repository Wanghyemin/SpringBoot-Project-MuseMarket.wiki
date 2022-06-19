# 📌 Home


### ✔️ Main
 - BootStrap을 사용하여 일정 시간 후 변환되는 이미지 출력
 - 로그인 했을 시 판매 물품으로 들어갈 수 있음


### 📷 View
<details>
<summary> Image </summary>

</details>

***

### ✔️ 로그인
 - 로그인 시 DB에 저장된 ID와 PW를 가져와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
 - 로그인 정보 불일치 시 팝업창을 통해 정보 확인 alert창 띄움 
 - 로그인 성공 시 Session 생성 및 메인 페이지로 이동


### 💻 code

<details>
<summary> UsersController.java </summary>

``` java
@Controller
public class UsersController {

	@Autowired
	private UsersService service;

	@RequestMapping("/login.action")
	@ResponseBody
	public boolean login(@RequestBody UsersDTO dto,HttpSession session, HttpServletResponse response) throws Exception{

		UsersDTO usersDTO = service.login(dto);
		if (ObjectUtils.isEmpty(usersDTO)) {
			return false;
		}
		session.setAttribute("login", usersDTO);
		session.setMaxInactiveInterval(60*60*24);
		
		return true;
	}
}
```
</details>

<details>
<summary> usersMapper.xml </summary>

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.spring.boot.mapper.UsersMapper">
<!--  로그인 처리  -->
<select id="login" parameterType="com.spring.boot.dto.UsersDTO" resultType="com.spring.boot.dto.UsersDTO"> 
	select userNo, userId, userPwd, userName, userEmail, userAddr, 
	userTel, userGender, userBirth from users where userId = #{userId} and userPwd = #{userPwd} 
</select>
</mapper>
```
</details>

<details>
<summary> loginForm.html </summary>

``` html
// Ajax를 사용한 비밀번호 
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
</head>
<script>
    function login() {
        let loginObj = {};
        loginObj.userId = $('#userId').val();
        loginObj.userPwd = $('#userPwd').val();

        $.ajax({
            url: "/login.action",
            method: "POST",
            data:JSON.stringify(loginObj),
            contentType:"application/json; charset=utf-8",
            success : function(isResult) {
                if (isResult){
                    document.location = "/";
                } else {
                    alert("아이디, 비밀번호를 확인해 주세요.");
                }
            },
            error : function(xhr, status, error) {
                alert("회원가입이 되어있지 않습니다.");
                console.log(xhr);
                console.log(status);
                console.log(error);
            }
        });
    }
</script>
<body>
<hr/>
		<div class="container">
			<div class="row" style="padding-left: 415px">
				<div class="col-sm-4 col-sm-offset-1">
					<div class="login-form"><!--login form-->
						<h2>Login to your account</h2>
						<form action="#">
							<input type="text" name="userId" id="userId" placeholder="ID" style="width: 280px;"/>
							<input type="password" name="userPwd" id="userPwd" placeholder="Password" style="width: 280px;" />
							<!-- <span>
								<input type="checkbox" class="checkbox"> 
								Keep me signed in
							</span> -->
							<div style="width: 80px; height: 1px; padding-top: 1px; margin-left: 40px;">
								<button type="button" value=" Login " class="btn btn-default" style="width: 80px;"
								onclick="login();" >Login</button>
							</div>
							<div align="right" style="padding-right: 25px; ">
								<button type="button" value=" Sign Up " class="btn btn-default" style="width: 100px; margin-left: 130px;"
								onclick="javascript:location.href='/signupForm.action';">Sign Up</button>	
							</div>
							<br/>
							<div style="margin-left: 50px;">
								<a th:href="@{findUserIdForm.action}">아이디 찾기 | </a>
	  							<a th:href="@{findUserPwdForm.action}">비밀번호 찾기</a>
  							</div>
						</form>
					</div><!--/login form-->
				</div>
			</div>
		</div>
	<hr/>
</body>
</html>
```
</details>

### 📷 View
<details>
<summary> Image </summary>

</details>

***


### ✔️ 회원가입
 - ID 중복 값 확인, PWD 재확인 등 기타 개인정보 입력
 - 로그인 했을 시 판매 물품으로 들어갈 수 있음


### 💻 code

<details>
<summary> UsersController.java </summary>

``` java
@Controller
@RequestMapping
public class UsersController {
	
	//자동DI
	@Autowired
	private UsersService service;

	//회원가입처리
	@PostMapping("/signup.action")
	@ResponseBody
	public void write(@RequestBody UsersDTO dto) throws Exception {
		service.write(dto);
	}
}
```
</details>

<details>
<summary> usersMapper.xml </summary>

``` java
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.spring.boot.mapper.UsersMapper">

<!--  회원가입  -->
<insert id="write"> 
	insert into users(userNo, userId, userPwd, userName, userEmail, userAddr, 
	userTel, userGender, userBirth) values (users_seq.nextval,#{userId},#{userPwd},#{userName},
	#{userEmail},#{userAddr},#{userTel},#{userGender},#{userBirth}) 
</insert>
</mapper>
```
</details>

<details>
<summary> signupForm.html </summary>

``` java
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script>

//아이디 중복검사
$('.userIdChk').on("propertychange change keyup paste input", function(){

	console.log("keyup 테스트");	
	
	var userId = $('.userIdChk').val();			// .id_input에 입력되는 값
	var data = {userId : userId}				// '컨트롤에 넘길 데이터 이름' : '데이터(.id_input에 입력되는 값)'
	
	$.ajax({
		type : "post",
		url : "/signup.action",
		data : data
	}); // ajax 종료	

});// function 종료



    function signup() {
        let loginObj = {};
        loginObj.userId = $('#userId').val();
        loginObj.userPwd = $('#userPwd').val();
        loginObj.userPwdChk = $('#userPwdChk').val();
        loginObj.userName = $('#userName').val();
        loginObj.userEmail = $('#userEmail').val();
        loginObj.userAddr = $('#userAddr').val();
        loginObj.userTel = $('#userTel').val();
        loginObj.userGender = $("input[name='userGender']:checked").val();
        loginObj.userBirth = $('#userBirth').val();

        if (loginObj.userPwd !== loginObj.userPwdChk) {
            alert("비밀번호를 확인해주세요.");
            return;
        }
        if (isUserId(loginObj)) {
            alert("이미 존재하는 아이디 입니다.");
            return;
        }

        $.ajax({
            url: "/signup.action",
            method: "POST",
            data:JSON.stringify(loginObj),
            contentType:"application/json; charset=utf-8",
            success : function() {
                alert("회원가입이 되었습니다.");
                document.location = "/loginForm.action";
            },
            error : function(xhr, status, error) {
                alert("회원가입에 실패했습니다.");
                console.log(xhr);
                console.log(status);
                console.log(error);
            }
        });
    }

    function isUserId(loginObj) {
        let isUserId = true;
        $.ajax({
            url: "/isUserId.action",
            method: "POST",
            data:JSON.stringify(loginObj),
            contentType:"application/json; charset=utf-8",
            async: false,
            success : function(data) {
                isUserId = data;
            },
            error : function(xhr, status, error) {
                console.log(xhr);
                console.log(status);
                console.log(error);
            }
        });
        return isUserId;
    }
    </script>   
</head><!--/head-->
<body>
<hr/>
			<div class="container">
				<div class="row">
					<div class="col-sm-9">
					<div class="signup-form" style="margin-left: 250px;"><!--sign up form-->
						<h2>New Muse User Sign Up!</h2>
						<form action="#">
							
							<input class="userIdChk" type="text" name="userId" id="userId" placeholder="아이디"/><br/>
							<span class="point successIdChk">사용 가능한 아이디 입니다.</span>
							<span class="point successIdChk2">이미 존재하는 아이디 입니다.</span>
							
						    <input type="password" name="userPwd" id="userPwd" placeholder="비밀번호"/><br/>
						    <input type="password" name="userPwdChk" id="userPwdChk" placeholder="비밀번호확인"/><br/>
						    <input type="text" name="userName" id="userName" placeholder="이름"/>
						    <span class="point successNameChk">이름은 2자 이상 8자 이하로 설정해주시기 바랍니다.</span>
						    
						    <input type="hidden" id="nameDoubleChk"/>

							<br/>
						    <input type="email" name="userEmail" id="userEmail" placeholder="이메일"/><br/>
						    <input type="text" name="userAddr" id="userAddr" placeholder="주소"/><br/>
						    <input type="text" name="userTel" id="userTel" placeholder="전화번호"/><br/>
						    <p>성별</p>
						    <div>
						    남자 <input type="radio" style="width:20px;" name="userGender" checked value="남자">
						    여자 <input type="radio" style="width:20px;" name="userGender" value="여자">
						    </div>
						    
						    생년월일 <input type="date" name="userBirth" id="userBirth" placeholder="생일"/><br/>
						    <button type="button" class="btn btn-default" onclick="signup()" style="margin-left: 250px;">회원가입</button>
						<br/>
						</form>
					</div><!--/sign up form-->
				</div>
			</div>
		</div>
<hr/>
</body>
</html>

```
</details>


### 📷 View
<details>
<summary> Image </summary>

</details>

***




### ✔️ Sample
 - Sample

### 💻 code

<details>
<summary> MemberController.java </summary>

``` java

```
</details>

#### 📷 View
<details>
<summary> Image </summary>

</details>

***