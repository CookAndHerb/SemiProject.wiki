## 멤버 MEMBER 
<pre><code>CREATE TABLE MEMBER(
    USER_NUM NUMBER PRIMARY KEY,
    USER_ID VARCHAR2(10) NOT NULL UNIQUE,
    USER_PW VARCHAR2(200) NOT NULL,
    USER_NAME VARCHAR2(10) NOT NULL,
    USER_EMAIL VARCHAR2(40) NOT NULL,
    USER_GENDER VARCHAR2(3) NOT NULL CONSTRAINT CK_GENDER CHECK(USER_GENDER IN ('남', '여')),
    USER_NICKNAME VARCHAR2(20) NOT NULL UNIQUE,
    USER_BIRTH VARCHAR2(10) NOT NULL,
    USER_PHONE VARCHAR2(20) NOT NULL,
    USER_DEL VARCHAR2(3) DEFAULT 'N' CONSTRAINT CK_DEL CHECK(USER_DEL IN ('Y', 'N')),
    USER_DATE DATE DEFAULT SYSDATE
);


--회원테이블 시퀀스 생성
    --1~999번은 관리자 계정 / 1000번부터 사용자 계정

--관리자 시퀀스 생성
CREATE SEQUENCE ADMIN_SEQ
START WITH 1
INCREMENT BY 1
MAXVALUE 999
NOCYCLE
NOCACHE;
--회원 시퀀스 생성
CREATE SEQUENCE MEMBER_SEQ
START WITH 1000
INCREMENT BY 1
MAXVALUE 99999999
NOCYCLE
NOCACHE;

--회원 데이터 저장 (회원번호, 아이디, 비밀번호, 이름, 이메일, 성별, 닉네임, 생년월일, 핸드폰 번호, 탈퇴여부, 가입일)
--관리자
INSERT INTO MEMBER VALUES(ADMIN_SEQ.NEXTVAL, 'admin1', 'qwer1234', '최관리', 'admin1@cook.com', '여', '관리자1', '19940411','01011112222', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(ADMIN_SEQ.NEXTVAL, 'admin2', 'qwer1234', '이관리', 'admin2@cook.com', '여', '관리자2', '19950708','01011113333', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(ADMIN_SEQ.NEXTVAL, 'admin3', 'qwer1234', '김관리', 'admin3@cook.com', '여', '관리자3', '19930101','01022223333', DEFAULT, DEFAULT);
--사용자
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'user1', 'user1234', '홍길동', 'user1@cook.com', '남', '길동이', '19980208','01012345678', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'apple12', 'apple1234', '박사과', 'apple@cook.com', '여', '사과짱', '19950115','01012347894', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'user2', 'user1234', '김유자', 'user2@cook.com', '여', '유자에이드', '19960806','01012341111', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'han00', 'han1234', '한라봉', 'han00@cook.com', '남', '제주한라봉', '19900718','01012342222', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'user3', 'user1234', '김말똥', 'user3@cook.com', '남', '말똥이', '19990620','01012343333', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'lee99', 'lee99', '이철수', 'lee99@cook.com', '남', '철수세미', '19981008','01012344444', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'kimkim', 'kim000', '김영희', 'kimkim@cook.com', '여', '영희', '19850218','01012345555', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'zzang9', 'zzang9', '신짱구', 'zzang9@cook.com', '남', '짱구', '20010505','01012346666', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'potter', 'harry1', '김해리', 'potter@cook.com', '남', '해리포터', '19941225','01012347777', DEFAULT, DEFAULT);
INSERT INTO MEMBER VALUES(MEMBER_SEQ.NEXTVAL, 'study123', 'study123', '김공부', 'study123@cook.com', '여', '자바', '19920921','01012348888', DEFAULT, DEFAULT);


</pre></code>



## 주희 : 공지사항 게시판 NOTICE
<pre><code>
-- 공지사항 게시판 테이블 생성
CREATE TABLE NOTICE(
    NOTICE_NUM NUMBER PRIMARY KEY,
    NOTICE_TITLE VARCHAR2(100) NOT NULL,
    NOTICE_CONTENT VARCHAR2(3000) NOT NULL,
    NOTICE_WRITER VARCHAR2(20) NOT NULL,
    NOTICE_HIT NUMBER,
    NOTICE_DATE DATE DEFAULT SYSDATE NOT NULL
);

-- 공지사항 게시판 시퀀스 생성
CREATE SEQUENCE NOTICE_SEQ
    START WITH 1
    INCREMENT BY 1
    MAXVALUE 99999999
    NOCYCLE
    NOCACHE;
</pre></code>


## 주연, 수정 : 레시피 공유 게시판 R_BOARD
<pre><code>--카테고리 테이블 생성
CREATE TABLE CATEGORY(
CATEGORY_NUM NUMBER  PRIMARY KEY , 
CATEGORY_NAME VARCHAR2(10)
);


--카테고리 데이터 저장
INSERT INTO CATEGORY VALUES(1, '반찬');
INSERT INTO CATEGORY VALUES(2, '국/탕');
INSERT INTO CATEGORY VALUES(3, '찌개');
INSERT INTO CATEGORY VALUES(4, '밥/죽');
INSERT INTO CATEGORY VALUES(5, '면');
INSERT INTO CATEGORY VALUES(6, '디저트');
INSERT INTO CATEGORY VALUES(7, '비건');
INSERT INTO CATEGORY VALUES(8, '음료');
INSERT INTO CATEGORY VALUES(9, '기타');


--게시판 테이블 생성
CREATE TABLE R_BOARD(
    BOARD_CATEGORY NUMBER,
    BOARD_NUM NUMBER PRIMARY KEY,
    BOARD_TITLE VARCHAR2(300) NOT NULL,
    BOARD_CONTENT VARCHAR2(3000) NOT NULL,
    BOARD_WRITER VARCHAR2(20) NOT NULL,
    BOARD_HIT NUMBER,
    BOARD_DATE DATE DEFAULT SYSDATE NOT NULL,
    ORIGIN_NAME VARCHAR2(255) NOT NULL,
    CHANGE_NAME VARCHAR2(255) NOT NULL UNIQUE,
    FILE_PATH VARCHAR2(1000) NOT NULL,
    FOREIGN KEY(BOARD_CATEGORY) REFERENCES CATEGORY(CATEGORY_NUM),
    FOREIGN KEY(BOARD_WRITER) REFERENCES MEMBER(USER_NICKNAME)
);


--게시판 시퀀스 생성
CREATE SEQUENCE R_BOARD_SEQ
START WITH 1
INCREMENT BY 1
MAXVALUE 99999999
NOCYCLE
NOCACHE;

INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '쫄깃 매콤한 백종원 느타리 두루치기' ,
'1.느타리버섯은 손질 후 먹기 좋은 크기로 가닥을 떼어주세요.
양파는 채 썰고 애호박은 반달로 썰어주세요.
대파와 고추도 썰어 준비해 주었어요.

2.고추장 1T, 고춧가루 1T, 간장 3T, 설탕 1.5T, 다진 마늘 1스푼, 참기름 1스푼을 넣고 섞어주세요.

3.느타리버섯과 채소들을 한곳에 넣고 양념장이 골고루 묻도록 조물조물 버무려주세요.
버무리다 보면 채소에서 물이 나와 잘 버무려진답니다.

4.식용유를 살짝 두른 팬에 모든 재료를 넣어주세요.

5.양념한 채소들이 잘 익을 때까지 볶아주시면 돼요.
여기에 불린 당면을 넣고 볶아주셔도 좋답니다.

6.마지막으로 통깨를 뿌려주면 매콤한 느타리 두루치기가 최종 완성이 돼요.',
'길동이', null, '21/02/07' , '느타리두루치기.png', '느타리두루치기.png' , '/upload');

INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '새우요리 갈릭마요새우' ,'1. 냉동 새우 한줌을 해동 시켜주세요.
그냥 실온에 두셔서 해동시키셔도 되고, 전자렌지 해동기능을 사용하셔도 되요.
전 좀 느지막히 꺼내놓아서 전자렌지에 해동했어요.


2. 전자렌지에 냉동새우를 잠깐 돌리는 동안 분량의 양념을 섞어서 만들어주세요.
마요네즈 4큰술, 다진마늘 1큰술, 설탕 1큰술

3. 해동이 끝난 냉동새우는 후추와 소금을 뿌려서 잠깐 재워두었어요.

4. 20분 정도 지나고 물기를 어느정도 제거해주고
기름을 두른 팬에 밑간한 새우를 넣고 앞뒤로 살짝 뒤집어 가며 익혀주세요.

5. 어느정도 노릇노릇해지면 섞어놓은 양념을 넣고 같이 섞어주시면 돼요.

6.양념이 어느정도 노릇해 지면 불꺼서 마무리 ! 갈릭마요새우 완성 !',  
'사과짱', null  ,'21/02/07' , '갈릭마요새우.png', '갈릭마요새우.png' , '/upload');


INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '차돌박이찜' ,'1. 팽이버섯은 밑둥을 잘라내고 씻어주시고 깻잎도 흐르는물에 씻어주세요.
차돌박이 위에 깻잎을 올리고 그 위에 팽이버섯을 올려준 뒤
돌돌 말아주기만하면 완성이에요.

2. 냄비에 숙주나물을 한주먹 깔고 차돌박이를 올려 10분간 쪄주면 끝

3. 차돌박이찜이 완성되는 사이 소스를 만들어볼게요!
처음엔 된장이랑 마요네즈? 하실텐데 드셔보시면 고기랑 정말 잘어울리는 소스!

4. 분량의 재료들을 잘 섞어주시면 되구요,
미소된장이 없으시다면 집된장 말고 시판된장 싱거운걸 사용하셔도 됩니다.

5. 차돌박이 찜기에 넣고 소스만들면 그사이 차돌박이찜 완성입니다.
금새 익기 때문에 정말 초스피드로 완성할 수 있는 요리예요.

6. 된장마요 소스에 콕 찍어먹으면 정말 맛있답니다. 강력 추천 !',  
'길동이', null  ,'21/02/07' , '차돌박이찜.png', '차돌박이찜.png' , '/upload');
</pre></code>



## 서윤 : 자유게시판 (회원만 작성 가능) M_BOARD 
<pre><code>
회원 테이블 
(위 멤버 테이블과 동일)

게시판 테이블
CREATE TABLE M_BOARD(
BOARD_NUM NUMBER PRIMARY KEY,
BOARD_TITLE VARCHAR2(150) NOT NULL,
BOARD_CONTENT VARCHAR2(4000) NOT NULL,
BOARD_WRITER VARCHAR2(20) NOT NULL,
BOARD_DATE DATE DEFAULT SYSDATE NOT NULL,
BOARD_HIT NUMBER 
);
시퀀스 
CREATE SEQUENCE M_BOARD_SEQ
START WITH 1
INCREMENT BY 1
MAXVALUE 99999999
NOCYCLE
NOCACHE;

틀린 게 있다면 알려주세요..ㅎ
</pre></code>

## 채원 : 자유게시판2 (회원, 비회원 모두작성 가능) A_BOARD
<pre><code>
CREATE TABLE A_BOARD (
board_num	number	primary key,
board_title	varchar2(100) not null,
password	varchar2(200) not null,
board_content	varchar2(3000) not null,
board_date	date default sysdate not null,
ref NUMBER,
re_step NUMBER,
re_level NUMBER,
readcount NUMBER
);

CREATE SEQUENCE A_BOARD_SEQ
    START WITH 1
    INCREMENT BY 1
    MAXVALUE 999999
    MINVALUE 1
    NOORDER
    NOCYCLE ;

INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'ㅎㅇ','123','ㅎㅇ',sysdate,1,1,1,0);
</pre></code>


