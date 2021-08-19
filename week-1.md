# Contents  
-   기존 SQL매퍼 방식의 한계점    
-   JPA 소개    
-   영속성 관리  
  
  

#  1.기존 SQL매퍼 방식의 한계점        
<details markdown="1">   
<summary>1. 객체 필드 변경의 비효율성</summary>  

##  객체에 필드를 추가하려면 SQL쿼리를 다 변경해야 한다  

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033550-a50e8970-9dbc-423a-acc4-b0e3b2cfcede.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>2. 상속 관계 테이블에 INSERT시 비효율성</summary>  

##  상속 관계의 멤버를 테이블에 매핑해서 INSERT하려면 쿼리를 여러번 날려야한다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033580-7b7a6edb-ed52-410b-b764-b4a3649c1146.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>3. Entity 신뢰도 문제</summary>  

##  DB에서 데이터를 가져올때 객체간 그래프 이동을 예측해야한다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033585-be3e8999-4c38-4403-8721-46c2de7ed604.PNG" width="48%" height="27%"  ></p>
</details> 
  
#  2. JPA 소개        
<details markdown="1">   
<summary>1. JPA란?</summary>  


<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033610-71cc7122-ac84-483d-8cdf-5b20553a598d.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>2. 객체와 DB의 매핑</summary>  

##  객체 그대로를 DB에 저장 가능하다.(마치 컬렉션 프레임워크에 객체 저장하듯이)   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033615-ec434cd8-6d69-4548-bfa9-c2c40555264d.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>3. 객체 저장과 조회</summary>  

##  기존의 SQL매퍼처럼 상속관계에서 여러번 쿼리를 날리는 비효율적인 상황이 없어졌다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033620-79df9fed-ffdf-4421-b81b-9c478a18153e.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>4. 지연로딩</summary>  

##  객체를 통해 객체를 호출할때 실제로 호출하는 타이밍에 쿼리를 날린다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033622-f2ccc802-c45e-4472-81b9-4aa3bd3305ac.PNG" width="48%" height="27%"  ></p>
</details> 

