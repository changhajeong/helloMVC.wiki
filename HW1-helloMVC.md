### 앞서 회원가입 기능을 넣기위해 View아래 registerForm, registerSuccess라는 이름의 WebContent를 생성하였습니다.

[registerForm](https://github.com/changhajeong/hw1-helloMVC/blob/master/WebContent/view/registerForm.jsp)
위의 링크는 회원가입을 위한 WebContent의 코드입니다.

[registerSuccess](https://github.com/changhajeong/hw1-helloMVC/blob/master/WebContent/view/registerSuccess.jsp)
위의 링크는 회원가입 성공을 알리는 WebContent의 코드입니다.

[DoRegister](https://github.com/changhajeong/hw1-helloMVC/blob/master/src/controller/DoRegister.java)
registerForm에 입력한 정보를 받아 registerSuccess에 전달하는 controller 코드입니다.

registerForm에는 아이디, 비밀번호, 이름, 이메일을 입력 할 수 있으며 성별을 고를 수 있습니다.
그렇게 입력받아진 정보들은 DoRegister내에서 사용되게 됩니다.

DoRegister에서는 사용자가 Form에 입력한 정보들을 request.getParameter로 받아 각각의 String 객체로 저장합니다.
고객정보를 관리하는 CustomerService의 service를 생성한 후 addCustomer을 통하여 From에서 입력받은 객체들을 고객정보에 저장시킵니다.
후에 회원가입의 성공을 알리기위해 입력받은 정보들을 registerSuccess 에 넘기며 registerSuccess 페이지로 이동합니다.
