# API 정보

## 회원 가입
* 회원 생성 `[POST] /user/create`
> FormValue (* 필수파라미터)
> * uEmail : str *
> * uPW : str *
> * uName : str *
> * uGender : str
> * uAddr : str
> * uPost : int
> * uPhone : str
> * uBirth : date
> * uAgree : int *

## 로그인 
* 회원 조회 `[POST] /user/login`
> FormValue (* 필수파라미터)
> * uEmail : str *
> * uPW : str *

## 마이 페이지

## 어드민
### 회원 관리
* 전체 조회
`[GET] /user/list/:page/:maxResult`


* 필터 조회


* 회원 정보 수정

* 회원 삭제
