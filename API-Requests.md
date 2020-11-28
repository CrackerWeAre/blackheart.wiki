# API 요청 사항

## 회원 가입
* [ ] 회원 생성
> Params
> * uEmail : str
> * uPW : str
> * uName : str
> * uGender : str
> * uAddr : str
> * uPost : int
> * uPhone : str
> * uBirth : date
> * uAgree : int

## 로그인
* [ ] 회원 조회 + 검증
> Params
> * uEmail : str
> * uPW : str

* [ ] 로그아웃

* [ ] 비밀번호 찾기
> Parmas
> * uEmail : str

## 마이 페이지

## 어드민
### 회원 관리
* [x] 전체 조회
> Params
> * maxResult : int
> * pages : int

* [ ] 필터 조회
> Params
> * ...Params (nullable)

* [ ] 회원 정보 수정
> Params
> * uID : str
> * ...Params (nullable)

* [ ] 회원 삭제 
> Params
> * uID : str
