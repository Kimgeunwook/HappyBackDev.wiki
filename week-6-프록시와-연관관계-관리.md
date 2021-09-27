## 프록시
### 사전에 알아둘 것
- 프록시에 대한 이해는 지연 로딩, 즉시 로딩을 이해하기 위해 필요한 것.
- 실무에서는 프록시 객체를 당겨오는 경우가 거의 xxx
- JPA 스펙에 프록시 동작에 대한 명세x. 각 구현체마다 다루는 방식이 있음.
- 개발자인 우리 입장에선 넘어오는 객체가 프록시/실제 entity 여부와 상관없이 동작하도록 만들어야 함.

### 설명 및 특징
![image](https://user-images.githubusercontent.com/48347010/134813184-ac6bb55e-46fd-4456-a0cb-58d44257a15f.png)

- entity를 상속받은 객체. 즉, 가짜 엔티티.
  - `Member.java` 와 `하이버네이트에서 만든 Member 프록시 객체`의 타입 비교는 `==`가 아니라 `instance of` 사용해야 함. 
- 실제 클래스와 겉 모양이 같음.
- 실제 객체의 참조(target)을 보관
- 프록시 객체 호출 => 실제 객체의 메소드 호출

(여기는 프록시 부분 설명 끝나고 돌아와서 다같이 확인. 01님의 흥미로운 포인트..)
- 영속성 컨텍스트에 이미 찾는 엔티티가 있다면?? => `em.getReference()` 호출해도 실제 객체가 반환됨!! (NO!! 프록시객체!!!)
  - 이유1) 이미 1차 캐시되어있는 값이 있는데, 굳이 proxy로 가져올 이유가 없음
  - 이유2) JPA에서는 영속성 컨텍스트의 장점이었던 `동일성 보장`을 생각해보자. 하나의 트랜잭션 안에서 같은 동작은 같은 값을 반환시킨다(시켜야 한다). 같은 pk로 조회했으니, `em.find()`, `em.getReference()`의 결과가 같아야만 `==` 비교가 true가 될 수 있음.  
- 반대로, 프록시 객체 먼저 조회하고, 실제 엔티티 조회했으면? => 후자의 실제 entity의 타입이 프록시객체로 나옴(target에 실제 entity연결되어있음). 

그래서!!
- 프록시 객체에서 실제 entity의 멤버변수 정보를 가져올 수 있음.
- 사용하는 입장에서는 진짜 entity인지, 프록시인지 구분하지 않고 사용하면 됨. (이유: 상속관계니까 접근 가능함)

### why 이 개념을 알아야 할까요?
- 우리는 회사의 경제적 리소스를 최대한 줄여주는 방향으로, 즉 효율과 성능을 따져서 개발해야하기 때문에
- member 와 team 관계에서
  - member 조회 시 잘 쓰이지 않는 team 정보까지 조회된다면? => query를 여러번 날리게 되어/ 불필요한 join을 하게 되어 낭비일 수 있음

이런 낭비를 해결해주는 것이 바로 **✨프록시✨**

### 어떻게 쓰나요?
`em.getReference()` : 데이터 베이스 조회를 미루는 가짜 엔티티 객체(프록시) 조회
<p><img src="https://user-images.githubusercontent.com/48347010/134813682-7ef464f1-cfb6-40ec-83e2-8206a80f43d1.png" width="48%" height="27%"  ></p>

#### 초기화란?
- 실제 entity 정보를 select 해와서 -> 프록시 객체 안에 있는 target 참조에 걸어주는 것.
- 처음 사용할 때, 한 번만 초기화됨. (이때, 필드값이 바뀌면 -> 변경감지도 된다함)
   - 처음 사용: `member.getName()` 같이 실제 필드값에 터치 할 때

#### 하이버네이트에서 프록시 관리하는 클래스
- 초기화 여부 확인: `PersistenceUnitUtil.isLoaded(Object entity)`
- 프록시 클래스 확인: `entity.getClass().getName()` 출력( ..javasist.. or HibernateProxy...)
- 프록시 강제 초기화: `org.hibernate.Hibernate.initialize(entity);`
   - 근데 `member.getName()` 같이 실제 필드값 터치해주면 되긴 함 ㅎㅁㅎ 

## 즉시 로딩과 지연 로딩
- 연관관계 어노테이션의 fetch 속성
- 연관된 객체끼리 자주 쓰이는지 고려하여 어떤 로딩을 사용할지 결정. (실무에선 사실 지연 로딩만 거의 쓰지만..)
- @ManyToOne, @OneToOne 은 기본이 즉시 로딩이므로, 지연 로딩할거면 속성값 바꿔줘야 함.
  - @OneToMany, @ManyToMany는 기본이 지연 로딩

### 지연 로딩
- 비즈니스 로직상 member와 team이 동시에 필요할 때가 별로 없을 때
  - 실무에선 가급적 지연로딩으로만 사용
- 사용법: `@ManyToOne(fetch = FetchType.LAZY)`
<p><img src="https://user-images.githubusercontent.com/48347010/134849843-f273c1b1-a717-401e-a7b5-5a4136f5caaf.png" width="48%" height="27%"  ></p>
- member.getTeam()(여기까진 여전히 프록시) .getName() 하면, 이 시점에서 실제 `Team db`에서 조회하여 team 정보 초기화

### 즉시 로딩
- 비즈니스 로직상 member와 team 정보가 대부분 동시에 필요할 때. 
  - **근데 이런 상황과 상관없이 실무에선 안씀..!**
- 사용법: `@ManyToOne(fetch = FetchType.EAGER)`
- jpa 구현체(ex. 하이버네이트) 는 가능하면 join을 이용해 sql 한번에 조회함. 성능👍(member, team 따로 select 하는 경우도 있을 것임)

```
Q. 왜 실무에선 가급적이면 지연로딩만 사용할까?
A. 즉시로딩을 사용했을 때의 치명적 단점들이 많음
(1) 개발자가 예상하지 못한 sql query가 만들어질 수 있음. 실무에서는 정말 많은 테이블들이 연관되어 돌아가고 있는데, 그걸 다 join 때리면...?!🤦‍♀️
(2) JPQL*에서 N+1 문제를 발생시킴. 멤버 테이블을 1번 select 했을 뿐인데, 튜플 갯수(N)만큼 team 테이블을 select 하게 됨.
   - select m from Member m join fetch m.team << 이런식으로 fetch 지시어 통해서 join으로 불러오게 하면 해결되는 문제긴 함..!
   - JPQL: 플랫폼에 독립적인 객체지향 쿼리 언어. 자바 코드에서 db 조회할 때, 특정 sql이나 저장 엔진에 종속되지 않게 함.
```

## 영속성 전이(CASCADE) 와 고아 객체
### 영속성 전이
- 특정 엔티티를 영속 상태로 만들 때, 연관된 엔티티도 함께 영속상태로 만들고 싶으면 사용 ex. 부모 - 자식들이 있는데, 부모가 persist되면 자식들 정보도 persist 되게끔!
- 연관관계를 매핑하는 것과 아무런 관계 없음. just 연관 관계를 동시에 처리하는 편리함을 쓸지/말지 결정하는 것임
- 사용 예시: `게시글 - 첨부파일` 에서 첨부파일은 오직 하나의 게시물에만 종속적임 => 게시물이 관리될 때, 첨부파일이 관리되어도 무방함(이유: 라이프 사이클이 똑같기 때문) => 영속성 전이 설정 okay. 만약 첨부파일을 여러 게시글에서 관리한다면 영속성 전이 설정해두면 안됨!!!
- 타입
  - ALL: 모두 적용
  - PERSIST: 영속(저장 시에만) << (01님은) 단일 entity에 종속적인 연관관계가 있다면 자주씀. 삭제는 같이 처리되면 위험할 수 도 있으니 저장 설정 주로 쓰심.
    <p><img src="https://user-images.githubusercontent.com/48347010/134854996-0ad2ee5e-ab41-4461-82c9-af008cf7003d.png" width="48%" height="27%"  ></p>  
  - REMOVE: 삭제
  - MERGE: 병합 (설명 x)
  - REFRESH: refresh (설명 x)
  - DETACH: detach (설명 x)

### 고아 객체
- 부모 엔티티와 연관관계가 끊어진 자식 엔티티
- 고아객체를 자동으로 삭제하려면?
  - 연관관계 어노테이션에서 `orphanRemoval` 속성 true/false 지정하면 됨.
- `parent.getChildren().remove(0)` 하면, 첫 번째 자식은 부모와의 연관관계가 끊어졌기 때문에 -> child 테이블에서도 delete 됨
  - 만약, 부모가 삭제되면, 자식은 고아가 되므로 자식들도 전부 delete 됨. == `CascadeType.REMOVE`와 동일하게 동작
- 영속성 전이와 마찬가지로 참조하는 곳이 하나일 때만 사용해야 함. => 특정 엔티티가 다른 엔티티를 개운 소유 할 때!
  - @OneToMany, @OneToOne 만 가능. << 참조하는 쪽에서 이 속성값 컨트롤함을 의미함