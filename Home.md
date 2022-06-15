# 📌 Home


### ✔️Main Page
 - BootStrap을 사용하여 일정하게 변환되는 이미지 출력할 수 있도록 하였음
 - 로그인 했을 시 판매 물품으로 들어갈 수 있음

### 📷 View
<details>
<summary> Image </summary>

![Login 화면](https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/blob/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%EB%A1%9C%EA%B7%B8%EC%9D%B8.png)
</details>

***

### ✔️ ID 찾기
 - 회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

### 💻 code

<details>
<summary> MemberController.java </summary>

``` java
//로그인 - 회원 가입 컨트롤러
@RestController("memberController")
@RequestMapping("/movie")
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;

	// ID 찾기 화면
	@RequestMapping(value = "/searchId", method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchId(HttpServletRequest request, HttpServletResponse response) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("member/searchId");
		
		return mav;
	}
	
	// ID찾기 화면 처리
	@RequestMapping(value = "/searchId_ok", method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchId_ok(MemberDTO dto, HttpServletRequest request, HttpServletResponse response) throws Exception {
		
		ModelAndView mav = new ModelAndView();
		dto.getEmail1();
		String id = memberService.findId(dto);
		request.setAttribute("id", id);
		
		mav.setViewName("member/searchId_com");
		
		return mav;
	}
	
	//Id 찾기 DB판별 Ajax
	@RequestMapping(value = "/idAjax",method = {RequestMethod.GET,RequestMethod.POST})
        @ResponseBody
        public Map<Object, Object> idAjax(@RequestBody MemberDTO dto ) throws Exception {
        
            String id="";
            Map<Object, Object> map = new HashMap<Object, Object>();
 
            id = memberService.findId(dto);
        
            map.put("cnt", id);
 
            return map;
        }
}
```
</details>

<details>
<summary> MemberServiceImpl.java </summary>

``` java
//MemberService 인터페이스를 구현한 Class
@Service("memberService") //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	// ID 찾기
	@Override
	public String findId(MemberDTO dto) throws Exception {
		
		String id = memberMapper.findId(dto);
		
		return id;
	}
}
```
</details>

<details>
<summary> memberMapper.xml </summary>

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.finalProject.mapper.MemberMapper">

<!-- ID 찾기 -->
<select id="findId" parameterType="com.finalProject.dto.MemberDTO" resultType="String">
     select id from moviemember
     where name = #{name} and email1=#{email1}
</select>
</mapper>
```
</details>

### 📷 View
<details>
<summary> Image </summary>

![ID 찾기 화면](https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/blob/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/ID%EC%B0%BE%EA%B8%B0.png)
![ID 찾기 결과](https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/blob/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/ID%EC%B0%BE%EA%B8%B0%20%EA%B2%B0%EA%B3%BC%ED%99%94%EB%A9%B4.png)
</details>

***

### ✔️ PW 찾기
 - 회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.

### 💻 code

<details>
<summary> MemberController.java </summary>

``` java
//로그인 - 회원 가입 컨트롤러
@RestController("memberController")
@RequestMapping("/movie")
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;

	// PW 찾기 화면
	@RequestMapping(value = "/searchPw", method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchPw(HttpServletRequest request, HttpServletResponse response) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName("member/searchPw");
		
		return mav;
	}
	
	// PW 찾기 화면 처리
	@RequestMapping(value = "/searchPw_ok", method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchPw_ok(MemberDTO dto, HttpServletRequest request, HttpServletResponse response) throws Exception {
		
		ModelAndView mav = new ModelAndView();
		//dto.getEmail1();
		//String id = memberService.findId(dto);
		//request.setAttribute("id", id);
		
		dto.getName();
		String pw = memberService.findPw(dto);
		request.setAttribute("pw", pw);
		
		
		mav.setViewName("member/searchPw_com");
		
		return mav;
	}	
	
	// PW 찾기 DB 판별 Ajax
	@RequestMapping(value = "/pwAjax",method = {RequestMethod.GET,RequestMethod.POST})
        @ResponseBody
        public Map<Object, Object> pwAjax(@RequestBody MemberDTO dto ) throws Exception {
        
		String pw="";
		Map<Object, Object> map = new HashMap<Object, Object>();
		pw = memberService.findPw(dto);
		map.put("cnt", pw);
 
        return map;
    }		

}
```
</details>

<details>
<summary> MemberServiceImpl.java </summary>

``` java
//MemberService 인터페이스를 구현한 Class
@Service("memberService") //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	// PW 찾기
	@Override
	public String findPw(MemberDTO dto) throws Exception {
		
		String pw = memberMapper.findPw(dto);
		
		return pw;
	}
}
```
</details>

<details>
<summary> memberMapper.xml </summary>

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.finalProject.mapper.MemberMapper">

<!-- PW 찾기 -->
<select id="findPw" parameterType="com.finalProject.dto.MemberDTO" resultType="String">
     select pwd from moviemember
     where id = #{id} and name=#{name}
</select>
</mapper>
```
</details>

### 📷 View
<details>
<summary> Image </summary>

![PW 찾기 화면](https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/blob/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%20%EC%B0%BE%EA%B8%B0.png)
![PW 찾기 결과](https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/blob/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/PW%EC%B0%BE%EA%B8%B0%20%EA%B2%B0%EA%B3%BC%ED%99%94%EB%A9%B4.png)
</details>
