# 2. MVC    
<details markdown="1">    
<summary>2.1 MVC 기본구조</summary>  
  
### MVC1 모델  
  
<div><img src="https://user-images.githubusercontent.com/48399897/90334031-8fc91600-e005-11ea-84df-1ef7434f866e.png" width="50%" height="50%"  alt="MVC 1"> <p>MVC 1 구조</p></div>  
  
#### 특징    
- 모든 클라이언트 요청과 응답을 JSP가 담당    

- 장점 : 구조간단 / 개발이 쉽다 -> 개발기간이 짧다.  

- 단점 :  유지보수 어렵다 / 개발자와 디자이너가 말이 잘 통해야하는 수고스러움 존재  
#  
#  

    
### MVC2 모델  
<div><img src="https://user-images.githubusercontent.com/48399897/90334032-9192d980-e005-11ea-8a08-eede58600560.png" width="50%" height="50%"  alt="MVC 2"> <img src="https://user-images.githubusercontent.com/48399897/90334352-0b2bc700-e008-11ea-9728-2ab296d23ec8.jpg" width="50%" height="50%"  alt="MVC 2"><p>MVC 2 구조</p></div>  

#### 특징  
    
- 클라이언트의 요청을 Servlet이 받아 Controller 역할을 수행하고 JSP가 View 역할을 수행하고 Response를 처리한다.   
 
- 장점 : 어플리케이션이 복잡하여도 controller와 view의 분리로 개발과 유지보수, 확장이 용이하다.    

- 단점 :  개발이 어렵다.    

</details>
