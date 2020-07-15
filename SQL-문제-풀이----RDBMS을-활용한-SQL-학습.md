### SQL: DB 와 소통하는 DB전담 언어
# 📓 select 문제 연습
>  💻 환경설정(test 사용자 계정과 table 구축)
> 1.  오라클 설치
> 2.  admin 계정으로 접속하여 scott.sql 파일 반영
>  - @ or start 명령어로 모든 내용을 db에 한번에 반영
> 3. 사용자 계정으로 DB에 접속
>  - sqlplus SCOTT/TIGER
# 1. select 문장 - 질의, query
* select절
* from절
* where절
* order by절
* 실행 순서 : from절-> where절-> select절-> order by절
## 1-1. 단일행 함수 : 입력 데이터 수만큼 데이터 출력 

### ORACLE 지원 함수


💡 **1-1-1. 숫자 함수**
1. 절대값 구하는 함수 : abs()
2. 반올림 구하는 함수 : round(데이터 [, 반올림자릿수])
3. 지정한 자리수 이하 버리는 함수 : trunc()
4. 나누고 난 나머지 값 연산 함수 : mod()
5. 제곱수 구하는 함수 : power()

💡 **1-1-2. 문자함수**
1. 대문자로 변화시키는 함수
2. upper() : 대문자[uppercase]
3. lower() : 소문자[lowercase]
4. 문자열 길이 체크함수 : length()
5. byte 수 체크 함수 : lengthb()
5. 문자열 일부 추출 함수 : substr()
7. 문자열 앞뒤의 잉여 여백 제거 함수 : trim()

💡 **1-1-3. 날짜함수**
1. 현재 시스템 날짜에 대한 정보 제공 속성 : sysdate
2. 특정 개월수 더하는 함수 : add_months()
3. 두 날짜 사이의 개월수 검색 : months_between()
4. 날짜의 round() : 정오를 기준으로 이 시간 초과시 무조건 다음 날짜
5. 날짜의 trunc() : 24시간 내의 모든 내용 당일 처리

💡 **1-1-4. 형변환 함수**
1. to_char() : 날짜 -> 문자, 숫자 -> 문자
	-- to_char(날자데이타, '희망포멧문자열')
2. to_date() : 날짜로 변경 시키는 함수
3. to_number() : 문자열을 숫자로 변환


💡 **1-1-5.조건식 함수**
1. decode(조건칼럼, 조건값1,  출력데이터1,
			   조건값2,  출력데이터2,
				...,
			   default값) from table명;

## 1-2. 그룹함수: 다수의 행 데이터를 한번에 처리

* select절 : 검색하고자 하는 속성
* from절	: 검색 table
* group by 절 : 특정 조건별 그룹화하고자 하는 속성
* having 절 : 그룹함수 사용시 조건절
* order by절 : 검색된 데이터를 정렬
* 실행 순서 : from -> group by -> having -> select -> order by
