# Contents  
-   상속관계 매핑    
-   @MappedSuperclass      
  
  

#  1.상속관계 매핑        
<details markdown="1">   
<summary>1. 기본 구조</summary>  

##  DB의 슈퍼타입 서브타입 개념을 상속 관계로 매핑시킨다.  

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/133950836-61d40d37-b216-420f-88b9-564b73ed15a9.PNG" width="64%" height="36%"  ></p>
</details> 

<details markdown="1">   
<summary>2. 매핑 종류</summary>  

##  1.조인 전략    

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/133950839-40236ccc-7266-412e-b3ba-fedbbbd928c2.PNG" width="64%" height="36%"  ></p>  

- 정규화  
- 저장 공간 효율화  
- 조회쿼리 복잡  
- INSERT 쿼리 2번  

##  2.단일 테이블 전략    

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/133950840-c06c1a7b-2045-4453-ae70-0d07998fcc2d.PNG" width="64%" height="36%"  ></p>  

- 성능 이점  
- 저장 공간 낭비 가능성  
- 모든 자식 엔티티 컬럼 NULL값 허용  

##  3.구현 클래스마다 테이블 전략    

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/133950842-b10e57bc-a764-4ea0-b95d-273aee8f5a4d.PNG" width="64%" height="36%"  ></p>  

- 비추천(만약 ITEM 테이블 조회시 구현 테이블을 모두 UNION시켜야함)  
  

</details> 


#  2. @MappedSuperclass        
<details markdown="1">   
<summary>1. 기본 구조</summary>  

##  공통 매핑 정보가 필요할때 사용.  

<p align="center"><img src="https://user-images.githubusercontent.com/48399897/133952000-39e77636-db2b-4d86-85dd-cca61635c335.PNG" width="64%" height="36%"  ></p>  

- 상속 관계 매핑이 아니다.    
- 엔티티가 아니고 테이블이 아니다.    
- 단지 매핑 정보만 제공하는 것    
</details> 


