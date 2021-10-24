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

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033580-7b7a6edb-ed52-410b-b764-b4a3649c1146.PNG" width="100%" height="100%"  ></p>
</details> 

<details markdown="1">   
<summary>3. Entity 신뢰도 문제</summary>  

##  DB에서 데이터를 가져올때 객체간 그래프 이동을 예측해야한다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033585-be3e8999-4c38-4403-8721-46c2de7ed604.PNG" width="64%" height="36%"  ></p>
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

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033620-79df9fed-ffdf-4421-b81b-9c478a18153e.PNG" width="64%" height="36%"  ></p>
</details> 

<details markdown="1">   
<summary>4. 지연로딩</summary>  

##  객체를 통해 객체를 호출할때 실제로 호출하는 타이밍에 쿼리를 날린다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033622-f2ccc802-c45e-4472-81b9-4aa3bd3305ac.PNG" width="48%" height="27%"  ></p>
</details> 

#  3.영속성 관리        
<details markdown="1">   
<summary>1. 영속성 컨텍스트란?</summary>  


<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033624-095f0bef-82d8-44de-be49-0edb0470caa9.PNG" width="48%" height="27%"  ></p>
</details> 

<details markdown="1">   
<summary>2. 영속성 컨텍스트에서 생명주기</summary>  


<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033660-dd8056fd-c447-4e25-9ecd-c3fa2e8e34f1.PNG" width="80%" height="50%"  ></p>
</details> 

<details markdown="1">   
<summary>3. 저장 및 조회(Persist and find)</summary>  

###  - persist시 영속성 컨텍스트의 1차 캐시에 저장한다.  
###  - find시 영속성 컨텍스트에 존재하면 1차 캐시에서 데이터를 가져오고 없으면 DB의 데이터를 1차 캐시로 가져온다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033663-c97f9fd9-31c3-40af-827b-d7fdba33c7f9.PNG" width="80%" height="45%"  ></p>
</details> 

<details markdown="1">   
<summary>4. 실제 데이터베이스에 쿼리를 날리는 시점</summary>  


<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033666-02392c6c-55b5-4783-a527-3e9711e8f943.PNG" width="64%" height="36%"  ></p>
</details> 


<details markdown="1">   
<summary>5. 더티 체크</summary>  

##  1차 캐시의 스냅샷과 변경된 데이터를 비교하여 쓰기 지연 저장소에 로딩시키고 COMMIT발생시 실질적으로 디비에 FLUSH한다.   

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/130033650-327f43bd-184d-4ce9-a44a-d71b48be6efc.PNG" width="80%" height="45%"  ></p>
</details>  
