Introduction
================

NyBatis는 Java에서 DB를 다루기 위한 DMF(**D**ata **M**apper **F**ramework)입니다.


# 기능

1. MyBatis(iBatis)에 상응하는 SQL 처리기능
 
   - 사용성 측면에서 MyBatis의 단점을 대폭 개선

2. 단순 CRUD 작업에 적합한 간단한 ORM 기능 제공

   - 현재는 단일 Table 처리만 지원


# 개발 배경

## ORM === Truth ?

세계적으로 널리 사용되는 ORM 기술이 유독 대한민국 IT 개발환경에는 잘 확산되지 않고 있습니다.
 
이에 대한 원인으로 개발자의 나태함까지 거론되는 상황은 개인적으로 매우 안타깝습니다.

신규 서비스를 구축하는 경우, ORM 기술은 정말 유용하게 와닿습니다.
비단 개발의 편리함 뿐만 아니라, DBA의 도움을 필요로 하지 않는다는 장점 때문에 조직운영 및 예산 측면에서도
매우 매력적이기 때문입니다.

다만 자바 계층에 맞춰 DB 스키마를 설계할 수 없는 프로젝트에서는 이런 ORM 기술의 장점을 제대로 활용하기가 쉽지 않습니다.

객체가 데이터를 대변하는 것이 아닌, 데이터를 대변하는 객체를 통해 자료를 처리하려다 보니,
기존 시나리오를 처리하기 위해 불필요한 부하를 야기시키거나, 불가피하게 SQL을 직접 사용해야 할 경우가 빈번하기 때문입니다.

또한 SQL을 직접 사용하지 않기 위해, QueryDSM 등의 Query-By-Language 개발방식을 사용하다보면
문법이 다른 SQL을 사용하는 것처럼 느껴지지 전혀 objectish 해보이지 않습니다.

ORM은 이미 2000년도부터 널리 사용되었기 때문에
이에 대한 회의론 역시 오래 전부터 논의되어 왔는데요.
**"ORM은 컴퓨터 사이언스의 베트남전쟁이다"**<sup>[1]</sup> 라는 글은 읽어볼 만한 가치가 있습니다.

## 지향점

은 총알은 없다<sup>[2]</sup>는 유명한 격언이 있습니다.

ORM과 SQL Mapper는 각기 장단점이 있는 만큼, 현장에 적합한 기술을 사용하는 것이 최선의 방안이라 생각합니다.

SQL Mapper를 고집하는 것을 개발조직의 잘못된 관습으로 치부하는 것이 아니라
상황을 고려한 불가피한 선택으로 인정하되 MyBatis보다 더 나은 대안을 제시하려는 것이 본 솔루션의 지향점입니다.

단 MyBatis는 더 이상 널리 사용되지 않아 기능개선이 요원한 실정이기에
사용성을 최신 트렌드에 맞게 대폭 개선하고
단일 테이블 기반의 단순 CRUD SQL은 만들지 않아도 되게끔 간단한 ORM 기술을 수용함으로써

ORM이 중심이고 SQL이 보조인 Hibernate 등과는 달리,
SQL이 중심이고 ORM이 보조인 개발환경을 제공하고자 합니다.


<sup>[1]: [Object-Relational mapping is the Vietnam of our industry, 2004, Ted Neward](http://blogs.tedneward.com/post/the-vietnam-of-computer-science)</sup>

<sup>[2]: No siver bullet - Fred Brooks, 1986, Essence and Accidents of Software Engineering</sup>