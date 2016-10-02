# helloMVC
홈페이지에 가입하고 로그인하기위해 JSP와 Servlet을 활용해 만든 웹 애플리케이션이다.

***

# 페이지 별 설명
## 1. Home Page
![](https://github.com/nahui-k/helloMVC/blob/master/image/homepage.PNG)  
맨 처음 홈페이지에 접속하면 뜨는 화면으로 index.jsp로 구현이 되어있다.  
go to login page를 누르면 로그인 화면으로, go to register page를 누르면 가입 화면으로 이동하도록 링크가 걸려있다.  
get 방식을 통한 데이터 전달이 이루어지며, home.java에서 action의 값이 login이면 loginForm.jsp, register이면 registerForm.jsp로 이동하게끔 코딩하였다.
***

## 2. Registration Form
![](https://github.com/nahui-k/helloMVC/blob/master/image/registrationform.PNG)  
아이디, 비밀번호, 이름, 성별, 이메일을 입력해 가입하는 화면이다.  
registerForm.jsp를 통해 구현되어있다.
***

## 3. Register Success
![](https://github.com/nahui-k/helloMVC/blob/master/image/registersuccess.PNG)

***

## 4. Error
![](https://github.com/nahui-k/helloMVC/blob/master/image/error.PNG)

***

## 5. Login Form
![](https://github.com/nahui-k/helloMVC/blob/master/image/loginform.PNG)

***

## 6. Login Success
![](https://github.com/nahui-k/helloMVC/blob/master/image/loginsuccess.PNG)

***

## 7. Login Fail
![](https://github.com/nahui-k/helloMVC/blob/master/image/loginfail.PNG)