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

--게시판 테이블 생성
CREATE TABLE NOTICE(
    NOTICE_NUM NUMBER PRIMARY KEY,
    NOTICE_TITLE VARCHAR2(100) NOT NULL,
    NOTICE_CONTENT VARCHAR2(3000) NOT NULL,
    NOTICE_WRITER VARCHAR2(20) NOT NULL,
    NOTICE_DATE DATE DEFAULT SYSDATE NOT NULL,
    FOREIGN KEY(NOTICE_WRITER) REFERENCES MEMBER(USER_NICKNAME)
);

--게시판 시퀀스 생성
CREATE SEQUENCE NOTICE_SEQ
START WITH 1
INCREMENT BY 1
MAXVALUE 99999999
NOCYCLE
NOCACHE;



INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',SYSDATE);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 계정 약관, 통합서비스 약관 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드립니다. 쿡쿡레시피 인증서비스에 대해 안내 드리기 위하여, 쿡쿡레시피 계정 약관, 쿡쿡레시피 통합서비스약관, 카카오 서비스 약관, 쿡쿡레시피 통합 약관의 내용이 2021년 3월 15일 자로 변경될 예정임을 안내 드립니다. 1. 변경 사항 <쿡쿡레시피 계정 약관> <쿡쿡레시피 통합서비스 약관> 2. 변경 사항 시행 날짜 2021년 3월 1일부터 효력이 발생합니다.','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'2021년 쿡쿡레시피 고객 만족 설문조사를 실시합니다','	안녕하세요. 쿡쿡레시피는 고객님들의 이용 만족도 향상을 위해 고객님들의 의견을 받고 있습니다. 2021년 2월 16일 ~ 2021년 5월 12일 까지 설문조사를 실시합니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내] 쿡쿡레시피 계정을 안전하게 지키는 TIP!','	쿡쿡레시피는 회원님의 소중한 정보보호를 항상 안전하게 관리하고 있습니다. 아래 계정보호 TIP을 활용하여 쿡쿡레시피 계정을 더욱 안전하게 지켜주세요. TIP 1. 비밀번호 점검 가이드 : 회원님의 비밀번호는 안전하게 관리되고 있나요?','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 점검 안내(2월 22일 02:00~06:00)','안녕하세요. 쿡쿡레시피입니다. 항상 카카오 서비스를 이용해 주시는 고객님께 깊은 감사를 드립니다. 더욱 안정적인 서비스를 제공해 드리기 위해 쿡쿡레시피 시스템 점검이 진행될 예정입니다. 점검 시간 동안 쿡쿡레시피 일부 서비스가 중단되오니 양해 부탁드립니다. 1. 점검 일시 : 2020년 2월 22일 새벽 2시 ~ 6시 (GMT+09:00) (예상치 못한 문제로 작업이 지연될 경우 시간이 연장될 수 있습니다.) 2. 점검 영향 : 점검 시간 동안 아래 서비스 이용 불가 - 쿡쿡레시피 가입','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내]쿡쿡레시피 사칭 피싱 사이트 피해 주의 안내','안녕하세요 쿡쿡레시피에서 알려드립니다. 최근 당사를 사칭해 코인 투자자를 모집하고 있는 ‘쿡쿡레시피 네트워크 KON(www.cookcookRecipe.network)’이라는 피싱 사이트가 발견 되었습니다. 쿡쿡레시피는 코인세일 등 해당사이트(www.kakao.network)에 언급되어 있는 그 어떠한 내용도 당사와 무관함을 알려드립니다. 이점 참고하시어 피해가 발생하지 않도록 각별히 주의를 부탁드립니다.','관리자2',sysdate);


INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',SYSDATE);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 계정 약관, 통합서비스 약관 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드립니다. 쿡쿡레시피 인증서비스에 대해 안내 드리기 위하여, 쿡쿡레시피 계정 약관, 쿡쿡레시피 통합서비스약관, 카카오 서비스 약관, 쿡쿡레시피 통합 약관의 내용이 2021년 3월 15일 자로 변경될 예정임을 안내 드립니다. 1. 변경 사항 <쿡쿡레시피 계정 약관> <쿡쿡레시피 통합서비스 약관> 2. 변경 사항 시행 날짜 2021년 3월 1일부터 효력이 발생합니다.','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'2021년 쿡쿡레시피 고객 만족 설문조사를 실시합니다','	안녕하세요. 쿡쿡레시피는 고객님들의 이용 만족도 향상을 위해 고객님들의 의견을 받고 있습니다. 2021년 2월 16일 ~ 2021년 5월 12일 까지 설문조사를 실시합니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내] 쿡쿡레시피 계정을 안전하게 지키는 TIP!','	쿡쿡레시피는 회원님의 소중한 정보보호를 항상 안전하게 관리하고 있습니다. 아래 계정보호 TIP을 활용하여 쿡쿡레시피 계정을 더욱 안전하게 지켜주세요. TIP 1. 비밀번호 점검 가이드 : 회원님의 비밀번호는 안전하게 관리되고 있나요?','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 점검 안내(2월 22일 02:00~06:00)','안녕하세요. 쿡쿡레시피입니다. 항상 카카오 서비스를 이용해 주시는 고객님께 깊은 감사를 드립니다. 더욱 안정적인 서비스를 제공해 드리기 위해 쿡쿡레시피 시스템 점검이 진행될 예정입니다. 점검 시간 동안 쿡쿡레시피 일부 서비스가 중단되오니 양해 부탁드립니다. 1. 점검 일시 : 2020년 2월 22일 새벽 2시 ~ 6시 (GMT+09:00) (예상치 못한 문제로 작업이 지연될 경우 시간이 연장될 수 있습니다.) 2. 점검 영향 : 점검 시간 동안 아래 서비스 이용 불가 - 쿡쿡레시피 가입','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내]쿡쿡레시피 사칭 피싱 사이트 피해 주의 안내','안녕하세요 쿡쿡레시피에서 알려드립니다. 최근 당사를 사칭해 코인 투자자를 모집하고 있는 ‘쿡쿡레시피 네트워크 KON(www.cookcookRecipe.network)’이라는 피싱 사이트가 발견 되었습니다. 쿡쿡레시피는 코인세일 등 해당사이트(www.kakao.network)에 언급되어 있는 그 어떠한 내용도 당사와 무관함을 알려드립니다. 이점 참고하시어 피해가 발생하지 않도록 각별히 주의를 부탁드립니다.','관리자2',sysdate);


INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',SYSDATE);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 계정 약관, 통합서비스 약관 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드립니다. 쿡쿡레시피 인증서비스에 대해 안내 드리기 위하여, 쿡쿡레시피 계정 약관, 쿡쿡레시피 통합서비스약관, 카카오 서비스 약관, 쿡쿡레시피 통합 약관의 내용이 2021년 3월 15일 자로 변경될 예정임을 안내 드립니다. 1. 변경 사항 <쿡쿡레시피 계정 약관> <쿡쿡레시피 통합서비스 약관> 2. 변경 사항 시행 날짜 2021년 3월 1일부터 효력이 발생합니다.','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'2021년 쿡쿡레시피 고객 만족 설문조사를 실시합니다','	안녕하세요. 쿡쿡레시피는 고객님들의 이용 만족도 향상을 위해 고객님들의 의견을 받고 있습니다. 2021년 2월 16일 ~ 2021년 5월 12일 까지 설문조사를 실시합니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내] 쿡쿡레시피 계정을 안전하게 지키는 TIP!','	쿡쿡레시피는 회원님의 소중한 정보보호를 항상 안전하게 관리하고 있습니다. 아래 계정보호 TIP을 활용하여 쿡쿡레시피 계정을 더욱 안전하게 지켜주세요. TIP 1. 비밀번호 점검 가이드 : 회원님의 비밀번호는 안전하게 관리되고 있나요?','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 점검 안내(2월 22일 02:00~06:00)','안녕하세요. 쿡쿡레시피입니다. 항상 카카오 서비스를 이용해 주시는 고객님께 깊은 감사를 드립니다. 더욱 안정적인 서비스를 제공해 드리기 위해 쿡쿡레시피 시스템 점검이 진행될 예정입니다. 점검 시간 동안 쿡쿡레시피 일부 서비스가 중단되오니 양해 부탁드립니다. 1. 점검 일시 : 2020년 2월 22일 새벽 2시 ~ 6시 (GMT+09:00) (예상치 못한 문제로 작업이 지연될 경우 시간이 연장될 수 있습니다.) 2. 점검 영향 : 점검 시간 동안 아래 서비스 이용 불가 - 쿡쿡레시피 가입','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내]쿡쿡레시피 사칭 피싱 사이트 피해 주의 안내','안녕하세요 쿡쿡레시피에서 알려드립니다. 최근 당사를 사칭해 코인 투자자를 모집하고 있는 ‘쿡쿡레시피 네트워크 KON(www.cookcookRecipe.network)’이라는 피싱 사이트가 발견 되었습니다. 쿡쿡레시피는 코인세일 등 해당사이트(www.kakao.network)에 언급되어 있는 그 어떠한 내용도 당사와 무관함을 알려드립니다. 이점 참고하시어 피해가 발생하지 않도록 각별히 주의를 부탁드립니다.','관리자2',sysdate);


INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',SYSDATE);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 계정 약관, 통합서비스 약관 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드립니다. 쿡쿡레시피 인증서비스에 대해 안내 드리기 위하여, 쿡쿡레시피 계정 약관, 쿡쿡레시피 통합서비스약관, 카카오 서비스 약관, 쿡쿡레시피 통합 약관의 내용이 2021년 3월 15일 자로 변경될 예정임을 안내 드립니다. 1. 변경 사항 <쿡쿡레시피 계정 약관> <쿡쿡레시피 통합서비스 약관> 2. 변경 사항 시행 날짜 2021년 3월 1일부터 효력이 발생합니다.','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'2021년 쿡쿡레시피 고객 만족 설문조사를 실시합니다','	안녕하세요. 쿡쿡레시피는 고객님들의 이용 만족도 향상을 위해 고객님들의 의견을 받고 있습니다. 2021년 2월 16일 ~ 2021년 5월 12일 까지 설문조사를 실시합니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내] 쿡쿡레시피 계정을 안전하게 지키는 TIP!','	쿡쿡레시피는 회원님의 소중한 정보보호를 항상 안전하게 관리하고 있습니다. 아래 계정보호 TIP을 활용하여 쿡쿡레시피 계정을 더욱 안전하게 지켜주세요. TIP 1. 비밀번호 점검 가이드 : 회원님의 비밀번호는 안전하게 관리되고 있나요?','관리자2',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'서비스 운영정책 변경 안내','안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드리며, 운영정책 변경에 관해 안내 말씀 드립니다. 변경될 운영정책 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 - 쿡쿡레시피 서비스 휴면 정책(장기 미접속 회원의 서비스 이용 안내) 문구 수정','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자1',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 서비스 점검 안내(2월 22일 02:00~06:00)','안녕하세요. 쿡쿡레시피입니다. 항상 카카오 서비스를 이용해 주시는 고객님께 깊은 감사를 드립니다. 더욱 안정적인 서비스를 제공해 드리기 위해 쿡쿡레시피 시스템 점검이 진행될 예정입니다. 점검 시간 동안 쿡쿡레시피 일부 서비스가 중단되오니 양해 부탁드립니다. 1. 점검 일시 : 2020년 2월 22일 새벽 2시 ~ 6시 (GMT+09:00) (예상치 못한 문제로 작업이 지연될 경우 시간이 연장될 수 있습니다.) 2. 점검 영향 : 점검 시간 동안 아래 서비스 이용 불가 - 쿡쿡레시피 가입','관리자3',sysdate);
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'[안내]쿡쿡레시피 사칭 피싱 사이트 피해 주의 안내','안녕하세요 쿡쿡레시피에서 알려드립니다. 최근 당사를 사칭해 코인 투자자를 모집하고 있는 ‘쿡쿡레시피 네트워크 KON(www.cookcookRecipe.network)’이라는 피싱 사이트가 발견 되었습니다. 쿡쿡레시피는 코인세일 등 해당사이트(www.kakao.network)에 언급되어 있는 그 어떠한 내용도 당사와 무관함을 알려드립니다. 이점 참고하시어 피해가 발생하지 않도록 각별히 주의를 부탁드립니다.','관리자2',sysdate);

INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'쿡쿡레시피 통합 약관 및 서비스 약관 변경 안내','	안녕하세요. 쿡쿡레시피입니다. 쿡쿡레시피 서비스를 이용해 주시는 회원 여러분께 감사드립니다. 콘텐츠의 삭제와 게시의 거부, 유료서비스의 환불, 서비스의 변경이나 종료, 이용계약 해지, 손해배상 등에 대해 보다 자세히 안내 드리기 위하여, 카카오 통합 약관과 카카오 서비스 약관의 내용이 2021년 4월 15일 자로 변경될 예정임을 안내 드립니다. 1. 변경 사항 <쿡쿡레시피 통합약관>','관리자1',sysdate); 
INSERT INTO NOTICE VALUES(NOTICE_SEQ.NEXTVAL,'개인정보 처리방침 개정안내','안녕하세요. 쿡쿡레시피(이하 ‘회사’)입니다. 서비스를 이용해 주시는 이용자 여러분께 감사드리며, 새로운 개인정보 처리방침 적용에 관한 안내 말씀 드립니다 회사는 이용자 여러분의 개인정보를 무엇보다 소중하게 취급하고 있으며, 어떤 사안보다도 우선하여 안전하게 관리하고 있습니다. 새롭게 변경될 개인정보 처리방침 내용을 확인하시고 서비스 이용에 참고하시기 바랍니다. 1. 변경 사항 1) 쿡쿡박사 서비스가 종료됨에 따라 서비스에서 추가 수집하는 개인정보 항목 및 개인정보 제3자 제공 내용에서 삭제됩니다.','관리자2',sysdate);
COMMIT;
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


INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '목살간장볶음' ,'1. 시간이 어느정도 있어서 고기를 재워놓고 볶으려고 양념재료를 넣고 양념장 부터 만들어 주었어요.

2. 목살은 깍둑썰기로 잘라주고 양념장에 버무려서 냉장숙성 30분정도 했답니다.

3. 팬에 기름없이 양념된 고기를 바글바글 볶아주다가 양파와 브로콜리를 넣고 볶아주세요. 
저는 집에 있는 야채를 이용해서 넣었어요.
당근이라던지 다른 야채가 있으시면 추가로 넣으시면 더 맛있을거 같네요.

4. 고기가 어정도 익어가면 대파와 깨를 넣고 마무리로 볶아주시면 끝',  
'유자에이드', null  ,'21/02/07' , '목살간장볶음.png', '목살간장볶음.png' , '/upload');


INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '건강 가지를 스테이크로 즐겨요.' ,'1. 가지는 단단하고 보라색이 진한것 좋아요.
깨끗하게 씻어 주어요.

2.가지를 반으로 잘라서 칼집을 내어요.
너무 깊게 내면 찢어 질수가 있으니 조심 ! (벌집 모양처럼)

3.가지스테이크 소스를 만들어 줄거예요.
고추장2, 마늘1, 설탕1,올리고당1, 참기름2, 참깨 넣고
* 맛을 보아 조절 하세요.

4. 팬에 참기름을 조금 두르고 살짝 구었어요.
* 약불에서 구어 주어요.

5. 가지살이 살짝이 이렇게 익으면 된답니다.
* 너무 물러도 좋지 않아요.

6. 만들어둔 양념을 가지살에 살살 발라 주어요.

7. 양념이 다 발라졌다면 뒤집어서 아주 살짝이 양념이 배이면서 익도록 해요.(1~2분정도)
* 불조절 약약불로 ! 그렇지 않으면 탈수가 있어요.

8. 접시에 한꺼번에 담아서 먹었지만
접시에 가지 스테이크 담고, 밥을 담아서 드셔도 좋을듯 합니다.',  
'사과짱', null  ,'21/02/07' , '가지스테이크.png', '가지스테이크.png' , '/upload');


INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '쉽고간단한 시금치양파계란볶음!' ,'1. 시금치 한줌을 작은크기로 잘라주세요.

2. 야파 반개를 작게 썰어주세요.

3. 계란 3개를 깨서 잘 섞어두세요.

4. 팬에 올리브유 2큰술을 넣어주세요.

5. 시금치 자른것과 양파 자른것을 볶아주세요.
* 가스불은 중불입니다.

6. 양파가 투명해지면 풀어둔 계란물을 가운데쪽으로 부어주시고
소금 1작은술을 고루 뿌려주시고 살살 섞어가면서 복아주세요.

7. 계란물이 익을정도로만 휘리릭 볶아주시고 통깨를 뿌려주시면 완성입니다!

8. 쉽고 간단하게 만들 수 있지만 영양만점인 시금치 양파계란복음이 완성이 되었어요.
바쁜 아침 식사대용이나 다이어트식에도 좋고 아이들 반찬으로도 좋습니다.',  
'사과짱', null  ,'21/02/07' ,'시금치양파계란볶음.png', '시금치양파계란볶음.png' , '/upload');

INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '5분 반찬 상추겉절이' ,'1. 상추를 썰거나 손으로 뜯어주세요.

2. 큰 볼에 고춧가루2, 다진마늘 1, 간장 1, 설탕 1, 식초 2, 참기름 1, 통깨 1을 넣고 섞어주세요.

3. 상추를 한쪽에 몰아준 다음 상추를 조금씩 잡아서 양념장을 조금씩 무침 반복!
그래야만 간 조절에 실패 없음 !
* 한꺼번에 무쳐주면 편하지만 상추 양에 따라 양념장이 많거나 부족할 상황 예방 !

4. 통깨를 뿌린 다음 손목에 힘을 빼고 아주 살살살 버무려 주면 완성 !

5. 샐러드처럼 드셔도 좋고, 밥 넣고 상추 넣고 참기름 쪼르륵 해서 비빔밥해서 드시면 이 또한 별미 중의 별미 !' ,  
'길동이', null  ,'21/02/07' , '상추겉절이.png', '상추겉절이.png' , '/upload');


INSERT INTO R_BOARD VALUES(1,R_BOARD_SEQ.NEXTVAL, '매콤하게 사랑받는 삼겹살 강정' ,'1. 재료 중간에 양념을 만들면 급해서 가슴이 너무 뛰니까
먼저 양념 레시피를 다 섞어서 잠시 놓아 둡니다.

2. 두툼한 삼겹살입니다. 신혼부부 2명 먹을거면 600g정도.
요새는 핏기 흡수제 같은게 있어서 안닦아도 되지만, 동네 정육점에서 사셨으면 키친타올로 조금 닦아주세요.

3. 그래도 강정인데, 1-2cm 정도로 썰어주시면 좋습니다.

4. 도마에 부침가루, 튀김가루를 적절히 뿌려주세요.

5. 주변에 튀지 않게 손으로 조물 조물 해주시면 이 요리의 2/3이 끝납니다.

6. 식용유는 아껴야 하니까 조금만 써주세요.
돼지고기에서 기름이 많이 나오겠지만, 처음에 늘러붙지 않게 하기 위함입니다. 잘 둘러주세요.

7. 후라이팬 위 허공에 손을 가져갔을 때, 살짝 따뜻한 기운이 돌면 살살 내려놓습니다.

8. 고기의 4면을 돌려가면서 갈색빛으로 익혀줍니다.
이때 기름이 많이 튈 수 있으므로, 고기를 한쪽으로 몰아서 키친 타올로 닦아주세요.

9. 기름을 닦아내시고 최대한 약불에서 소스 부으시고 섞어주세요.
접시에 담으면 완성 !',  
'길동이', null  ,'21/02/07' , '삼겹살강정.png', '삼겹살강정.png' , '/upload');




INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '양배추 참치덮밥' ,'1. 참치캔은 기름을 제거한다.

2. 양배추와 양파는 사각으로 잘라준다.

3. 대파는 송송 썰어 준다.

4. 프라이팬에 식용유, 대파를 넣고 향이 날 때까지 볶는다.

5. 대파의 향이 나면 양배추를 넣고 볶는다.
양파를 넣고 볶는다.

6. 고춧가루, 고추장, 참치, 올리고당, 굴 소스를 넣고 볶는다.

7. 그릇에 밥을 담아 준비한다.

8. 밥위에 덮밥소스를 올려준다.',  
'길동이', null  ,'21/02/07' , '양배추참치덮밥.png', '양배추참치덮밥.png' , '/upload');

INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '부타동, 일본식 돼지고기 덮밥 간단한 점심 메뉴로 굿!' ,'1. 먼저 양파는 1/2개만 썰어주세요.
부타동은 별다른 야채들이 필요없어요.
간단하게 양파만 가지고 만들 수 있어서
자취생들도간단하게 만들수 있습니다.

2. 그 다음 양념장을 만들어줍니다.
간장 1.5큰술, 맛술 1큰술, 설탕 1큰술,
다진마늘 1작은술을 넣고 잘 섞어주세요.
원래 다진마늘 대신 생강을 넣어주는데요.
생강이 없어서 저는 다진마늘로 대체 했습니다.	

3. 그 다음 후라이팬에 대패삼겹살 200g을 넣고,
설탕 1큰술 넣고 볶아줍니다.
* 고기를 볶을 때 설탕을 넣으면, 소스도 더 잘베이고 고기의 감칠맛이 살아납니다.

4. 설탕이 다 녹으면 양파와 소스를 같이 넣어줍니다.

5. 저는 소스가 있는 것 보다는 바싹 굽는게 좋더라구요.
소스가 자작하게 남아있는게 좋으신 분은 취향에 따라 맛있게 구워주세요.

6. 고기가 다 익으면 밥 위에 먹음직스럽게 고기를 올려주세요.

7. 그리고 마지막으로 가운데에 달걀 노른자 1개를 올려줍니다.
달걀의 비린맛 때문에 날달걀을 못드시는 분이라면 후라이를 1개 해서 올려주세요.

8. 마지막으로 파슬리 가루 뿌려주시면 맛있는 부타동 완성입니다.
생각보다 만들기 너무 간단하구요.
확실히 일본식이라 그런지 많이 자극적이지 않구요.
고기의 달콤 짭잘함과 노른자의 담백함이 어울려져서 맛있는 한끼로 손색 없었습니다.',  
'길동이', null  ,'21/02/07' , '부타동.png', '부타동.png' , '/upload');



INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '딱 10분이면 완성! 초간단 애호박덮밥' ,'1. 양파와 애호박은 채 썰어 준비해 주세요.
* 양파 1/3개, 애호박 1/2개 

2. 분량의 양념 재료를 섞어 양념장을 만들어 주세요.

3. 팬에 기름 1T, 고추기름 1T를 넣고 다진파 한 줌 넣어 
약불에서 파기름을 만들어 주세요.

4. 파향이 올라오면 센불로 올리고 양파와 애호박을 넣어 약 2-3분간 볶아주세요.

5. 그 다음 양념장을 넣어 약 2-3분간 볶아주세요.

6. 채소가 다 익으면 불을 끄고 마무리로 참기름 1T를 넣으면 완성입니다.

7. 그릇에 밥과 애호박볶음을 올리고 취향에 따라 달걀 후라이를 하나 함께 곁들이시면 완성입니다 !',  
'사과짱', null  ,'21/02/07' , '애호박덮밥.png', '애호박덮밥.png' , '/upload');



INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '팽이버섯 덮밥' ,'1. 팽이버섯은 3등분으로 자르고 양파와 대파는 채썰어주세요.

2. 간장 2, 맛술 2, 물 3, 굴소스 0.5, 설탕 0.5 숟가락을 넣고 소스를 만들어주세요.

3. 달군팬에 기름을 두르고 대파, 양파, 팽이버섯을 넣고 숨이 죽을 만큼 살짝 볶아주세요.

4. 소스를 부어주시고 국물이 자작자작 해질 때 까지 조려주면 완성 !

5. 국물이 자작해질 동안 달걀프라이 하나 준비해주세요.

6. 밥을 담고 달걀프라이를 올린 다음 흰자 위로 팽이버섯을 올려주시고 참기름과 통깨를 뿌려주면
초간단 초저렴 든든한 한끼 완성 !',  
'사과짱', null  ,'21/02/07' , '팽이버섯덮밥.png', '팽이버섯덮밥.png' , '/upload');



INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '단짠단짠의 대패덮밥' ,'1. 궁중팬에 대패삼겹살을 넣어줍니다.

2. 대파는 큼직하게 썰어서 준비합니다.

3. 대패 삼겹살이 골고루 익도록 볶아줍니다.

4. 고기가 적당히 익으면 주비한 대파를 넣고 좀 더 볶아줍니다.

5. 대패삼겹살이 노릇해질 정도로 충분히 익혀준 뒤 
설탕 2스푼을 넣고 한번 더 볶아줍니다.

6. 설탕을 넣고 볶아주면 고기에 윤기가 돌아요.

7. 맛간장 또는 진간장을 4큰술 넣고 한번 더 볶아줍니다.

8. 삼겹살에 간장 양념이 골고루 베이도록 볶아주면 완성입니다.

9. 오목한 그릇에 따뜻한 밥을 담고, 그 위에 볶은 고기를 올려주면 대패덮밥 완성 !',  
'유자에이드', null  ,'21/02/07' ,  '대패덮밥.png', '대패덮밥.png' , '/upload');

INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '참치 비빔밥' ,'1. 팬에 양념재료(고추장 1.5큰술, 고춧가루 1큰술, 간장 1큰술, 설탕 1큰술, 올리고당 1큰술)을 넣고 섞어준다.

2. 약불에 데우면서 참치를 넣는다.
참기름 1큰술을 두른 후 섞어준다.

3. 그릇에 밥 - 상추 잘게 찢은 것 - 김 순으로 얹는다.

4. 김 위에 만들어 놓았던 양념을 얹은 후 계란후라이를 얹는다.

5. 완성 ! ',  
'유자에이드', null  ,'21/02/07' , '참치비빔밥.png', '참치비빔밥.png' , '/upload');



INSERT INTO R_BOARD VALUES(4,R_BOARD_SEQ.NEXTVAL, '일본풍 가지덮밥' ,'1. 가지는 껍질을 벗기고 반으로 자릅니다.
오목한 그릇에 담아 랩을 씌운 뒤 전자레인지에 1분 30초 정도 돌려주세요.

2. 가지를 살짝 식힌 뒤 칼집을 내서 펼쳐줍니다.

3. 간장, 설탕, 청주, 미림, 물을 모두 1:1:1:1 비율로 섞어 소스를 만들어주세요.
가지 크기에 따라 1T~1.5T가 적당하고 설탕양은 기호에 따라 조절하세요.

4. 팬에 오일을 두르고 가지를 앞 뒤로 노릇노릇하게 구워냅니다.

5. 만들어둔 소스를 붓고, 살짝 졸이면 완성입니다.

6. 밥위에 남은 소스를 뿌리고 가지 조림을 얹으면 완성 !',  
'사과짱', null  ,'21/02/07' , '가지덮밥.png', '가지덮밥.png', '/upload');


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
BOARD_HIT NUMBER,
FOREIGN KEY(BOARD_WRITER) REFERENCES MEMBER(USER_NICKNAME)
);
시퀀스 
CREATE SEQUENCE M_BOARD_SEQ
START WITH 1
INCREMENT BY 1
MAXVALUE 99999999
NOCYCLE
NOCACHE;

틀린 게 있다면 알려주세요..ㅎ

INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '길동이', SYSDATE,0);  
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '사과짱', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '유자에이드', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '제주한라봉', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '말똥이', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '철수세미', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '영희', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '짱구', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '해리포터', SYSDATE,0);
INSERT INTO M_BOARD VALUES(M_BOARD_SEQ.NEXTVAL, '요리', '요리', '자바', SYSDATE,0);

</pre></code>

## 채원 : 자유게시판2 (회원, 비회원 모두작성 가능) A_BOARD
<pre><code>
-- Q&A 게시판 테이블
CREATE TABLE A_BOARD(
    BOARD_NUM NUMBER PRIMARY KEY,
    BOARD_TITLE VARCHAR2(100) NOT NULL,
    PASSWORD VARCHAR2(200) NOT NULL,
    BOARD_CONTENT VARCHAR2(3000) NOT NULL,
    BOARD_DATE DATE DEFAULT SYSDATE NOT NULL,
    REF NUMBER,
    RE_STEP NUMBER,
    RE_LEVEL NUMBER,
    READCOUNT NUMBER
);

CREATE SEQUENCE A_BOARD_SEQ
    START WITH 1
    INCREMENT BY 1
    MAXVALUE 999999
    MINVALUE 1
    NOORDER
    NOCYCLE ;

INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'굴 진짜 싫어요','123','굴은 생긴 것도 이상하고 맛도 구웨웩인데 왜 먹는 거예요?? 진심 궁금',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'맛술 넣으면 왜 잡내가 없어져요??','123','잡내가 왜 사라지는거예요? 너무 신기해요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'뿌링클 만드는 법 알려주세요','123','뿌링클 너무 비싸서 만들어 먹을려고 하는데 어떻게 만들어요??? 필요한 재료나 조리기구도 알려주세요~',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'치킨 먹고 싶어요','123','치킨 추천좀..',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'비룡 볶음밥 어떻게 만들어요?','123','그 요리왕 비룡에서 나온거 있잖아여! 어캐 만듬??',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'남은 음식으로 요리하기','123','명절에 남은 음식으로 만들어 먹을 수 있는 요리 좀 알려주세요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리를 망쳤어요...','123','힝..너무 슬퍼요...',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'계란후라이 노른자 안 터트리는 방법','123','아니 진짜 노른자가 계속 터져요ㅡㅡ 반숙 먹고 싶은데 노른자가 자꾸 터져서 맨날 완숙 먹어요..노른자 안 터트리고 계란후라이 하는 법 알려주세요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'야채곱창 만드는 법','123','서울에 야채곱창 잘하는 곳이 없어서 제가 만들어 먹을려구요..만드는 방법 알려주세요!',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'서울 항정살 맛집 알려주세요','123','이왕이면 합정역 근처로 추천 부탁드립니다.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기가 탔어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'질문입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'안녕하세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'라면 먹고 싶은데','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'뭔데 이거 이럼??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리가 하고 싶니??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'힘들어요...','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리를 해봤는데여','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'갓김치 어떻게 만들어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'백종원 골목식당 촬영지 어디임?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'맛집 추천점','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'삼겹살 맛집 아시는분??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'히히 소고기 샀어영','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'오늘 저녁 추천좀','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'물 안 넘치는 방법 좀 가르쳐 주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기 잘 굽는법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아침에 뭐 먹어용','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'생크림빵 만드는 법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'힝 입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'망했어요...','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아이스크림 어떻게 만들어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'점심 추천좀','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'굴 극혐','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'치킨 브랜드 추천해주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'음식이 괴물이 되었어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'하늘에서 음식이 내린다면','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 어떻게 할까요ㅎㅎ..','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아이 깜짝이야','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'비빔밥 재료','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'제목 짓기 힘드네여','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'미분당 먹고싶다','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이게 뭐예유','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'조보아씨 내려와봐유','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'소고기 맛집 추천','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'밥솥으로 케이크 만드는 법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'안녕하세요 질문입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 이렇게 됐는데 어떡하죠??ㅠㅠ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'제주도 맛집 추천','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'영등포에 맛집 뭐 있어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기가 탔어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'초콜릿 김치 만들기','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'쌀국수 맛집 추천 해주세용','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'저녁밥 만들기~','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리고수님 도와주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 좀 봐주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'굴 진짜 싫어요','123','굴은 생긴 것도 이상하고 맛도 구웨웩인데 왜 먹는 거예요?? 진심 궁금',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'맛술 넣으면 왜 잡내가 없어져요??','123','잡내가 왜 사라지는거예요? 너무 신기해요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'뿌링클 만드는 법 알려주세요','123','뿌링클 너무 비싸서 만들어 먹을려고 하는데 어떻게 만들어요??? 필요한 재료나 조리기구도 알려주세요~',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'치킨 먹고 싶어요','123','치킨 추천좀..',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'비룡 볶음밥 어떻게 만들어요?','123','그 요리왕 비룡에서 나온거 있잖아여! 어캐 만듬??',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'남은 음식으로 요리하기','123','명절에 남은 음식으로 만들어 먹을 수 있는 요리 좀 알려주세요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리를 망쳤어요...','123','힝..너무 슬퍼요...',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'계란후라이 노른자 안 터트리는 방법','123','아니 진짜 노른자가 계속 터져요ㅡㅡ 반숙 먹고 싶은데 노른자가 자꾸 터져서 맨날 완숙 먹어요..노른자 안 터트리고 계란후라이 하는 법 알려주세요.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'야채곱창 만드는 법','123','서울에 야채곱창 잘하는 곳이 없어서 제가 만들어 먹을려구요..만드는 방법 알려주세요!',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'서울 항정살 맛집 알려주세요','123','이왕이면 합정역 근처로 추천 부탁드립니다.',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기가 탔어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'질문입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'안녕하세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'라면 먹고 싶은데','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'뭔데 이거 이럼??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리가 하고 싶니??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'힘들어요...','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리를 해봤는데여','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'갓김치 어떻게 만들어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'백종원 골목식당 촬영지 어디임?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'맛집 추천점','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'삼겹살 맛집 아시는분??','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'히히 소고기 샀어영','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'오늘 저녁 추천좀','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'물 안 넘치는 방법 좀 가르쳐 주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기 잘 굽는법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아침에 뭐 먹어용','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'생크림빵 만드는 법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'힝 입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'망했어요...','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아이스크림 어떻게 만들어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'점심 추천좀','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'굴 극혐','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'치킨 브랜드 추천해주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'음식이 괴물이 되었어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'하늘에서 음식이 내린다면','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 어떻게 할까요ㅎㅎ..','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'아이 깜짝이야','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'비빔밥 재료','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'제목 짓기 힘드네여','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'미분당 먹고싶다','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이게 뭐예유','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'조보아씨 내려와봐유','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'소고기 맛집 추천','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'밥솥으로 케이크 만드는 법','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'안녕하세요 질문입니다.','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 이렇게 됐는데 어떡하죠??ㅠㅠ','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'제주도 맛집 추천','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'영등포에 맛집 뭐 있어요?','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'고기가 탔어요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'초콜릿 김치 만들기','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'쌀국수 맛집 추천 해주세용','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'저녁밥 만들기~','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'요리고수님 도와주세요','123','ㅎㅇ',sysdate,1,1,1,0);
INSERT INTO A_BOARD VALUES(A_BOARD_SEQ.NEXTVAL,'이거 좀 봐주세요','123','ㅎㅇ',sysdate,1,1,1,0);
</pre></code>



## 트리거
--rBoard 트리거
<pre><code>CREATE OR REPLACE TRIGGER MEMBER_NICKNAME_UPDATE
AFTER UPDATE OF USER_NICKNAME ON MEMBER FOR EACH ROW
BEGIN
    UPDATE R_BOARD
    SET BOARD_WRITER = :NEW.USER_NICKNAME
    WHERE BOARD_WRITER = :OLD.USER_NICKNAME;
END;
/

--mBoard 트리거
CREATE OR REPLACE TRIGGER MEMBER_NICKNAME_UPDATE2
AFTER UPDATE OF USER_NICKNAME ON MEMBER FOR EACH ROW
BEGIN
    UPDATE M_BOARD
    SET BOARD_WRITER = :NEW.USER_NICKNAME
    WHERE BOARD_WRITER = :OLD.USER_NICKNAME;
END;
/
COMMIT;

</pre></code>