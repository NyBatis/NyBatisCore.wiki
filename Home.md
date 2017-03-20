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

ORM은 이미 2000년도부터 널리 사용되었기 때문에
이에 대한 회의론 역시 오래 전부터 논의되어 왔는데요.
**"ORM은 컴퓨터 사이언스의 베트남전쟁이다"**<sup>[1]</sup> 라는 글은 읽어볼 만한 가치가 있습니다.



자바 계층에 맞춰 DB 스키마를 설계할 수 없는 프로젝트가 현실적으로는 상당히 많습니다.

ORM을 통해 DB 스키마가 관리되어도 규모가 커질수록 Object와 RDB간 자료구조 mismatch를 점점 해결하기 어려워지는데
기존 legacy 스키마를 그대로 두고 ORM을 적용하는 것은 MyBatis에 비해 조금 더 자동화된 SQL Mapper를 사용하는 것에 지나지 않습니다.

객체가 데이터를 대변해야 하는데, 오히려 데이터를 대변하는 객체를 만들려고 하니 ORM의 장점을 대부분 누릴 수 없게 되는 셈이죠.


RDB의 virtual view는 버리기 아까운 개념이라 ORM에서도 이를 적극 수용하고 있는데요.
ORM 진영의 QueryDSM 이라는 Query-By-Language 개발방식을 사용하다보면
문법이 다른 SQL을 사용하는 것처럼 느껴지지 전혀 objectish 해보이지 않습니다.

문제는 이런 QBL이 생각보다 자주 사용된다는 점입니다.

도메인을 수정하는 것보다 비용이 저렴하거든요.


## 지향점

은 총알은 없다<sup>[2]</sup>는 유명한 격언이 있습니다.

ORM과 SQL Mapper는 서로간 장단점이 있는 만큼, 현장에 적합한 기술을 사용하는 것이 최선의 방안이라 생각합니다.

SQL Mapper를 고집하는 것을 개발조직의 잘못된 관습으로 치부하는 것이 아니라
상황을 고려한 불가피한 선택으로 인정하되 MyBatis보다 더 나은 대안을 제시하려는 것이 본 솔루션의 지향점입니다.

단 MyBatis는 더 이상 널리 사용되지 않아 기능개선이 요원한 실정이기에
사용성을 최신 트렌드에 맞게 대폭 개선하고
단일 테이블 기반의 단순 CRUD SQL은 만들지 않아도 되게끔 간단한 ORM 기술을 수용함으로써

ORM이 중심이고 SQL이 보조인 Hibernate와는 달리
SQL이 중심이고 ORM이 보조인 개발환경을 제공하고자 합니다.


<sup>[1]: [Object-Relational mapping is the Vietnam of our industry, 2004, Ted Neward](http://blogs.tedneward.com/post/the-vietnam-of-computer-science)</sup>

<sup>[2]: No siver bullet - Fred Brooks, 1986, Essence and Accidents of Software Engineering</sup>