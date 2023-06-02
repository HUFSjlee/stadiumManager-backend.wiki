
![ERD drawio _modification](https://github.com/stadiumManager/stadium-backend/assets/67497759/98650986-a739-446d-972d-0d04f1817577)




## 테이블 설명
### region 테이블
* 행정 구역별로 필터링이 가능하게끔 여러 행정 구역명을 담고 있는 테이블.
### stadium_info 테이블
* 스타디움(풋살장)의 정보들을 가지고 있는 테이블.
### stadium_management 테이블
* 스타디움(풋살장) 관리에 관한 테이블 (이용 가격, 한 게임 당 경기 시간, 경기 규칙, 최초 작성자의 이름, 최초 작성 날짜, 수정한 자 이름, 수정 날짜)
### stadium_owner 테이블
* 스타디움(풋살장)의 실제 소유주의 정보를 가지고 있는 테이블 
### match_info 테이블
* 이용 가능한 매치의 정보들을 가지고 있는 테이블 (매치 시작 시간, 매치 종료 시간, 참가자 수, 참가자 평균 레벨, 이용 가능한 성별) 
### account_info 테이블
* 계좌 정보를 가지고 있는 있는 테이블
### manager 테이블
* 매치를 진행을 담당하는 매니저의 정보를 가지고 있는 테이블
### member 테이블
* 서비스에 가입한 사용자의 정보를 가지고있는 테이블
### level 테이블
* 사용자 개인의 레벨 정보를 가지고 있는 테이블
### reserved_info 테이블
* 사용자가 어떤 매치를 예약했을 때, 예약한 구장의 시간, 주소, 예약을 신청한 날짜, 신청한 매치의 현재 평균 레벨을 가지고 있는 테이블 
### cancel_info 테이블
* 사용자가 신청한 매치를 취소했을 때, 취소한 매치의 정보를 가지고 있는 테이블

***
**ERD 설계 수정 내역**
* region 테이블과 level 테이블은 공통 코드 테이블로 두고 enum 타입으로 변경_
* stadium_info 테이블 명을 stadium으로 변경_
* stadium_management 테이블 명을 reservable로 변경_
* stadium_owner 테이블 삭제_
* match_info 테이블을 삭제하고 테이블에 있던 속성들 중 일부 컬럼(사용할 컬럼)은 reservable 테이블에서 관리하도록 변경_
* reserved_info 테이블을 명을 reservation으로 변경하고 컬럼 일부 수정 (average_level 컬럼 삭제)
* cancel_info 테이블 명을 cancel_history로 변경