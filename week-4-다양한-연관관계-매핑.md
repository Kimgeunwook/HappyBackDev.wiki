## 목차
1. [연관 관계 매핑 시 고려해야 할 사항](#연관-관계-매핑-시-고려해야-할-사항)
1. [다대일 (N:1)](#다대일-(N:1))
1. [일대다 (1:N)](#일대다-(1:N))
1. [일대일 (1:1)](#일대일-(1:1))
1. [다대다 (N:M)](#다대다-(N:M))
1. [정리](#정리)
1. [의문점](#의문점)

## 연관 관계 매핑 시 고려해야 할 사항
- 다중성  
    객체가 몇 개의 객체와 관계를 맺을 수 있는지(일대일, 일대다, 다대다 등)

- 단방향, 양방향  
    테이블 : 외래 키 하나로 양쪽 조인 가능 → 사실 방향이라는 개념이 없음  
    객체 : 참조용 필드가 있는 쪽으로만 참조 가능 → 한 쪽만 참조하면 단방향, 양쪽이 서로 참조하면 양방향

- 연관관계의 주인  
    객체 양방향 관계는 참조 포인트가 2군데이기 때문에, 둘 중 **실제 테이블의 외래 키를 관리할 곳**을 지정해야 함  
    → 이 때, 실제 테이블의 외래 키를 관리하는 참조가 연관관계의 주인이 됨
        연관관계의 주인 반대쪽 참조에서는 외래 키에 영향을 주지 않고, 단순 조회만 가능

## 다대일 (N:1)
### 다대일 단방향
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121104-a55e0ab8-10bf-4157-b11f-45bede972ce7.png" width="48%"></p>
관계형 DB에서는 항상 '다'쪽에 외래 키가 존재해야 함.
테이블의 연관관계와 같이, 다 쪽 객체에 참조 객체가 존재하면 됨

```java
// --- Member class ---
@ManyToOne
@JoinColumn(name = "TEAM_ID")
private Team team;
```
### 다대일 양방향
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121111-b1e42137-1bed-4797-b38a-8177b610dbe1.png" width="48%"></p>
특정 Team에 속한 members의 리스트를 불러오는 로직이 빈번하게 등장하는 경우, 일에서도 다 쪽을 참조함. 일에 해당하는 객체에 아래와 같이 추가

```java
// --- Team class ---
@OneToMany(mappedBy = "team") // 연관관계의 주인은 Member 객체의 team이라는 변수(참조)
private List<Member> members = new ArrayList<>();
```

## 일대다 (1:N)
### 일대다 단방향
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121132-987ecf65-78b4-4593-9020-fb11cb7b66c4.png" width="48%"></p>
일 쪽이 연관관계의 주인

```java
// --- Team class ---
@OneToMany
@JoinColumn(name="TEAM_ID") //이걸 명시하지 않으면 JoinTable 방식을 사용(관계 테이블을 생성)
private List<Member> members = new ArrayList<>();
```
표준스펙에서 지원은 하나, **실무에서 권장하지 않음**  
- update쿼리가 한번 더 실행되어 성능상 손해(딱히 큰 손해는 아니긴 함)  
- 엔티티가 관리하는 외래 키가 다른 테이블에 있음  
   : 일쪽 객체에 접근하고 수정했을 때, 실제로 값이 수정되는 쪽은 반대쪽 테이블의 데이터이기 때문에 운영상 혼동이 생기기 쉬움  
따라서, 필요하면 **다대일 양방향 매핑**을 사용하는 쪽을 권장

### 일대다 양방향
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121137-3be0c41a-c2e5-4cde-bbf0-0d6d2473e0e8.png" width="48%"></p>

공식적으로 존재 X, 좀 억지스러운 방법으로 구현은 가능

```java
// --- Member class ---
@ManyToOne
@JoinColumn(name = "TEAM_ID", insertable = false, updatable = false)
private Team team;
```

다쪽 필드를 읽기 전용으로 만들어서 일 쪽을 주인으로 설정  
쓰지말자

## 일대일 (1:1)

외래 키에 데이터베이스 유니크 제약조건 추가
주 테이블 / 대상 테이블 → 외래 키가 어디에 위치할 지 선택 가능 (DBA와 원만한 합의 하세요)

### 주 테이블에 외래 키
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121142-e8a6c8cd-1ff6-4c80-9df2-376a5cd7298b.png" width="48%"></p>

- 장점 : 주 테이블만 조회해도 대상 테이블에 데이터가 있는지 확인 가능  

- 단점 : 값이 없으면 외래 키에 null 허용해야 함

```java
// --- Member class ---
@OneToOne
@JoinColumn(name = "LOCKER_ID")
private Locker locker;

// --- Locker class --- (양방향 매핑시)
@OneToOne(mappedBy = "locker")
private Member member;
```

### 대상 테이블에 외래 키
대상 테이블에 외래키가 존재하는 단방향 관계는 JPA에서 공식적으로 지원 X
양방향 관계는 위의 주 테이블에 외래 키 양방향 매핑과 같음(그냥 주 테이블 / 대상 테이블이 반대)

<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121157-9ea88555-09f8-472b-a02a-82df5d1f6809.png" width="48%"></p>
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121166-9ca1c615-80a7-43a5-a977-8f644415bd27.png" width="48%"></p>

- 장점 : 주 테이블과 대상 테이블을 일대일 → 일대다 관계로 변경할 때 테이블 구조 유지 가능  

- 단점 : 프록시 기능(나중에 배울 것)의 한계로, 지연 로딩으로 설정해도 항상 즉시 로딩됨  
  - 프록시 : 지금 필요없는 정보를 굳이 가져오지 않고, 호출 시에 필요한 정보를 가져오기(지연 로딩) 위해 사용하는 가짜 객체  
    프록시 객체를 만들려면 외래키 값이 있는지 없는지를 우선 알아야 함. 주 테이블에 외래 키가 있는 경우 이미 가져와서 null인지 아닌지 쉽게 알 수 있음.  
    하지만 대상 테이블에 외래 키가 있는 경우, 대상 테이블을 조회해야 외래 키 값이 null인지 아닌지 알 수 있음. 하지만 이 과정에서 이미 해당 데이터를 조회했으므로 프록시를 가질 필요가 없음  

## 다대다 (N:M)

관계형 DB는 정규화된 테이블 2개로 다대다 관계 **표현 불가**

`연결 테이블`을 추가해서 일대다, 다대일 관계로 풀어내야 함
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121170-515e92f4-53da-4555-9067-29cbfd6e129c.png" width="48%"></p>

```java
@ManyToMany
@JoinTable(name = "MEMBER_PRODUCT") // MEMBER_PRODUCT라는 테이블이 생성되어 member_id, product_id 값 저장 
private List<Product> products = new ArrayList<>();
```

### 실무에서 쓰지 마세요!
→ 연결 테이블이 단순히 연결만 하지 않음. 대개 주문시간, 수량 같은 데이터를 추가적으로 저장
but JPA의 @ManyToMany 는 연결 테이블에 **데이터를 추가할 수 없음**

---

### 다대다 한계 극복
연결 테이블용 엔티티 추가(연결 테이블을 엔티티로 승격)
@ManyToMany → @OneToMany + @ManyToOne

```java
@Entity
public class MemberProduct{
	// ... id(pk), 시간, 수량 등 필드 추가
	
	@ManyToOne
	@JoinColumn(name = "MEMBER_ID")
	private Member member;

	@ManyToOne
	@JoinColumn(name = "PRODUCT_ID")
	private Product product;
}

// --- Member class ---
@OneToMany(mappedBy = "member")
private List<MemberProduct> memberProducts = new ArrayList<>();

// --- Product class ---
@OneToMany(mappedBy = "product")
private List<MemberProduct> memberProducts = new ArrayList<>();

```

## 정리

- 일대다 매핑은 권장하지 않음. 성능상 손해도 있고 운영상 혼동이 오기 쉬움

    → **다대일 단방향**을 사용하고 필요하면 다대일 양방향 매핑

- 일대일 매핑은 외래 키를 어디에 두느냐에 따라 장단점이 있음. 비즈니스 요구사항에 따라 취사선택
- 다대다 매핑은 권장하지 않음. 연결 테이블에 다른 데이터를 추가할 수 없기 때문

    → **연결 테이블용 엔티티를 추가**해 일대다 + 다대일 관계로 풀어서 사용하기

### 01님의 권장사항

지지난 시간에도 나온 얘기지만, PK는 되도록 비즈니스적으로 전혀 의미없는 값을 사용하기
<p align="center"><img src="https://user-images.githubusercontent.com/46068444/132121558-8a8e7f41-13f7-4688-8635-7d4cc891937a.png" width="48%"></p>

위와 같은 방식으로 다대다 매핑을 하면, 명확한 제약 조건을 줌으로써 설계상 이점이 있음

하지만 설계 변경이 유연하지 않아서 운영상 단점도 존재

01님의 경험상 모든 테이블에는 generated value를 pk로 가져가는 것을 추천함. 추후 생길 수 있는 변경사항에 유연하고, 필요하면 제약 조건 따로 지정해줄 수도 있음

## 의문점

### 일대일 관계는 왜 사용할까?

일대일 관계는 사실상 같은 테이블에 필드가 쭉 있는거랑 다를 바 없지 않나요? 일대일 관계를 사용하면 어떤 점이 좋을까요

→ Member - Locker를 예시로 들면,
먼저 locker는 locker 안에 들어있는 item들과 일대다 관계를 맺을 수 있음.
이 때, locker의 주인이 바뀔 수 있다고 하자

- member - locker가 일대일 관계를 맺고 있다면 locker의 member_id 필드만 변경해주면 됨(혹은 member의 locker_id를 변경하거나)
- 하지만 member 안에 locker정보가 포함된 구조라면 locker 안에 들어있는 모든 item들에 대해서 fk를 업데이트해 줘야함

→ 그러면, 위와 같은 시나리오 말고 member - locker가 귀속되어 주인이 절대 변하지 않는 구조이면 또 어떤 이점이 있을까?