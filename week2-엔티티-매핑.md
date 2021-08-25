## 목차
1. [객체와 테이블 매핑](#객체와-테이블-매핑)
1. [필드와 컬럼 매핑](#필드와-컬럼-매핑)
1. [기본 키 매핑](#기본-키-매핑)
1. [기타](#기타)

## 객체와 테이블 매핑
1. @Entity : jpa가 관리하는 클래스 => 이 어노테이션이 없는 클래스들은 메모리에서만 관리!
1. @Table : 엔티티와 매핑할 테이블 지정
    1. 속성

      ![@table속성](https://user-images.githubusercontent.com/48347010/130826524-c89b1a57-485e-4ec8-8672-34f8ab1f3184.png)

(어렵지 않은 이론성인 내용이니 용어만 짚고 스킵하겠습니당)

### 데이터베이스 스키마 자동 생성
(관련하여 갖가지 속성이 지정되어 이쓴 설정 파일: `resources > persistence.xml`)
1. @Entity를 기반으로 어플리케이션 실행 시점에 적절한 DDL(`CREATE,ALTER, DROP,TRUNCATE`)이 자동 생성됨.
   1. DDL 은 미리 설정해둔 데이터방언 `hibernate.dialect` (ex.`H2Dialect`, `OracleDialect`) 에 따라 적절한 문자열로 표현됨. ex. varchar는 오라클에선 varchar2이고, h2에서는 varchar인데 이런거 알아서 설정해준다는 말임)
   1. DDL 생성기능으로 DDL이 자동 생성되면, 이후 jpa 실행 로직엔 영향 없음.(ex. 어떤 컬럼이 length가 10자까지만 가능한데, 이러한 조건들이 서비스 운영하면서 runtime에 영향이 없다는 것)
1. 자동으로 생성되면 편할 것 같지만..!!(편하기는 함) 실무에서는 주의해야할 것들이 있음
   1. `hibernate.hbm2ddl.auto` 속성(`create, create-drop, update, validate`)에 따라 서버 실행 시 ddl이 어떻게 동작하는지 달라짐.
   1. 이때, 혼자쓰면 상관없는데 다른 개발자들이랑 같이쓰니까 drop되는 속성은 유의해야함. 걍 쓰지 않는게 좋음.
1. 추가적으로 강의에서 쓰이는 말이 실무용어가 많은 것 같아 정리해드림니당(저희 회사 기준이지만 의미가 대략 비슷할 것 같아요!)
   1. 테스트 서버: 개발자들이 기능 개발하고, 테스트 해보는 용도로 배포해서 사내 개발자들끼리만 쓰는 서버
   1. 스테이징 서버: 운영 서버에 올리기 직전에 쓰는 서버 ex. 외부 사용자 대상 베타 서비스를 한다고 하면 스테이징 서버 기준으로 할듯!
   1. 운영 서버: 실제 사용자들이 사용하는 서버

## 필드와 컬럼 매핑
<p><img src="https://user-images.githubusercontent.com/48347010/130827008-74a651d1-71f2-420a-9733-75bb43ae3bb6.png" width="48%" height="27%"  ></p>

### @Enumerated
EnumType.ORDINAL(default), EnumType.STRING 2가지가 있는데, !!!!!!`EnumType.STRING`!!!!! 으로 선택해야 함.
이유: ordinal은 말그대로 enum 클래스에 순서값이 저장되는 것.
```
enum color {
 red, // 0
 green, // 1
 blue // 2
}
```
여기서 만약 pink 가 red 보다 위로 추가 되면???!!!! db에서는 `기존 red`도 0, `새로운 pink` 도 0으로 저장되는 초유의 사태가 발생함... 리얼 큰 장애남. 마이그레이션 머리아픔


### @Temporal
jdk8 버전부터는 안적어줘도 됨. (근데, `java.util.Date`, `java.util.Calendar` 객체 쓰면...명시해줘야 함)
1. LocalDate -> TemporalType.DATE
1. LocalDateTime -> TemporalType.TIMESTAMP 이렇게 자동 매핑됨!

## 기본 키 매핑
<p><img src="https://user-images.githubusercontent.com/48347010/130828584-8468e154-accb-481f-bc21-c0d006cc6bb9.png" width="48%" height="27%"  ></p>

### @ID
1. 이 어노테이션이 붙은 필드는 pk가 됨.
1. 이것만 붙어있으면 필드가 어플리케이션에서 insert전에 셋팅되어야 함.

### @GeneratedValue
1. @ID 와 함께 붙을 수 있는 어노테이션. 자동생성 규칙을 정해줌.
1. 전략에 따라 동작 방식이 조금씩 달라짐
    - INDENTITY
         1. 트랜잭션 commit() 시점이 아니라, 영속성 컨텍스트에 저장하는 persist() 시점에 insert query를 날림. // 이 전략 한정 예외 동작
             1. 이유: 영속성 관리에는 pk가 필요한데, 실제로 db에 insert 된 이후에야 pk를 알 수 있으니까!! (그래서 Insert 후 pk 읽어와서 영속성 관리에 쓰임)  
    - SEQUENCE
         1. 데이터베이스 시퀀스에서 pk만 읽어오고, commit() 시점에 insert query 날림 << 이 부분이 db 2번 타니까 네트웤 이슈로 성능 저하가 오지 않을까? 라는 고민이 있음
             1. 데이터베이스 시퀀스: 유일한 값을 순서대로 생성하는 특별한 데이터베이스 오브젝트(자동 생성 or @SequenceGenerator 가 클래스 상단에 @Entity와 붙음)
         1. `allocationSize` 속성을 통해 최적화 가능 : 미리 n개의 pk를 읽어다놓고 메모리에 적재시켜 사용하는 것임!!
             1. 이렇게 <p><img src="https://user-images.githubusercontent.com/48347010/130830914-799afa12-db39-45ab-9caa-7650c62a66c9.png" width="48%" height="27%"  ></p>

    - TABLE
         1. 잘 안씀. 그래도 정리하자면,
         1. 데이터베이스 시퀀스를 흉내내는 전략. 즉 키 생성 전용 테이블을 하나 만드는 것임 => 시퀀스를 지원하지 않는 db에서 시퀀스처럼 동작시키고 싶을 때 사용

### 그래서 pk 어떻게 만들라고??
(just 권장하는 방식임!!)

Long 타입 + 대체키+ 키 자동 생성 전략 사용

1. Long 타입: 10억이 넘어가도 서비스에 차질 없도록 (10억 넘어갈 때 타입 바꾸는 비용이 더 크므로, 첨부터 큰 숫자 쓰자!)
1. 대체키: 비즈니스와 상관없는 값. 랜덤한 값 (비즈니스는 서비스 스펙에 따라 바뀔 수 있으니..)
1. 키 자동 생성 전략: 어플리케이션에서 pk를 계속 설정하는 것보다 db가 최적화 잘 시켜두었으니 자동생성 전략 쓰자!

## 기타
(개인적으로 이번 강의에서 인상 깊은 포인트 - 영한님의 개발 꿀팁)
```
1. setter 쓰지 마라. => 데이터를 수정할 수 있는 포인트가 많아지면, 이슈 추적이 어려워짐. 값 셋팅은 생성자에서 이루어져야 함.
2. "객체지향적"으로 설계해라. => 마지막 실습 때 member_id가 아니라 member 객체를 참조해야한다는 점에서 정말 많은 공감이 되었음. 비즈니스 로직을 쿼리로 푸는건 최대한 지양하자!
```