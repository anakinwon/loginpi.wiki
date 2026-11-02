1. Apache Kafka 사용
   - Schema Registry 필수
   - Avro Format 필수
   - JDBC Source Connector & JDBC Sink Connector 필수
   - Debezium Source Connector & JDBC Sink Connector 필수
   - Debezium Source Connector & Debezium Sink Connector 필수

2. Docker 사용
   - Oracle Cloud Always Free (ARM)	2코어·12GB, 무료 버전 이용

3. 실습모델 제공!
   - 이커머스 : 부서, 회원, 상품, 카테고리, 주문, 주문상세
   - 아나킨이 테이블정의서.xlsx로 모델만 제공
   - 아소카가 샘플데이터 생성 : 부서(100건), 회원(1천만건), 상품(1백만건), 카테고리(50건), 주문(1천만건)
     샘플 데이터 생성 관련 제안=  편중 분포: 주문의 일부 인기 상품 집중(파레토 80:20), 회원 등급·주문 상태의 불균형 비율을 넣어 선택도와 히스토그램 차이를 체감하게 합니다.
                                  기간 분포: 주문일시를 최근 3년에 걸쳐 분산하되 최근일수록 밀도가 높게 만들어 범위 조회 튜닝을 실습할 수 있게 합니다.
                                  카테고리 계층: 50건을 대·중·소 3단계로 구성하면 계층 쿼리(CONNECT BY / WITH RECURSIVE) 실습이 가능합니다.
                                  생성 위치: 샘플 데이터는 Oracle(소스)에서만 DB 내부 함수(CONNECT BY LEVEL 조합, DBMS_RANDOM, INSERT /*+ APPEND */)로 생성하고, PostgreSQL에는 CDC 파이프라인으로 이행되게 하면 데이터 생성 자체가 이행 실습의 입력이 됩니다.
                                  표준 준수: 시스템 컬럼 4개, _YN 컬럼 값(Y·N·0·9), UTC 기준 일시가 테이블 정의서대로 채워지도록 생성 규칙에 포함해야 합니다.
   - 튜닝실습을 위해서,Pk는 필수, 인덱스는 미생성
   - 조회 성능 확인 후 튜닝 제공


