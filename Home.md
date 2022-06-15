# 📌 Home


### ✔️ Main
 - BootStrap을 사용하여 일정 시간 후 변환되는 이미지 출력
 - 로그인 했을 시 판매 물품으로 들어갈 수 있음


### 💻 code

<details>
<summary> MemberController.java </summary>

``` java

```
</details>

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
<summary> UsersMapper.xml </summary>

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
 - ID 중복값 확인, PWD 재확인 등 기타 개인정보 입력
 - 로그인 했을 시 판매 물품으로 들어갈 수 있음


### 💻 code

<details>
<summary> MemberController.java </summary>

``` java

```
</details>

### 📷 View
<details>
<summary> Image </summary>

</details>

***