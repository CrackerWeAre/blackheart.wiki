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
> * uPhone : str *
> * uBirth : date
> * uAgree : int *

* 아이디 중복 체크 `[GET] /user/checkExist`
> Query Parameter
> * uEmail

## 로그인/로그아웃 
* 로그인 `[POST] /auth/login`
> FormValue (* 필수파라미터)
> * uEmail : str *
> * uPW : str *

* 로그아웃 `[GET] /auth/logout`


## 마이 페이지

## 어드민
### 회원 관리
* 전체 조회 `[GET] /user/list`
> Query Parameter
> * page
> * maxResult

* 회원 1명 조회 `[GET] /user/detail`
> Query Parameter
> * uEmail

* 필터 조회


* 회원 정보 수정 `[POST] /user/update`
> FormValue (* 필수파라미터)
> * uID : int *
> * uEmail : str *
> * uName : str
> * uGender : str
> * uAddr : str
> * uPost : int
> * uPhone : str
> * uBirth : date
> * uAgree : int
> * uLevel : int


* 회원 삭제 `[DELETE] /user/delete` // 여러개 삭제 할 경우 ","를 사용해서 uID 전송
> Query Parameter
> * uID


## 주문 내역
* 주문 내역 조회 `[GET] /order/list`
> Query Parameter
> * uID

## 카트 내역
* 카트 내역 조회 `[GET] /cart/list`
> Query Parameter
> * uID

## 상품
* 특정 상품 조회 `[GET] /product/detail`
> Query Parameter
> * pID

* 전체 상품 조회 `[GET] /product/list`
> Query Parameter (* 필수파라미터)
> * page *
> * maxResult *

* 특정 카테고리 조회 `[GET] /product/cate`
> Query Parameter (* 필수파라미터)
> * pCategory1 *
> * pCategory2
> * pCategory3


## 유저 리뷰
* 유저 리뷰 내역 조회 `[GET] /review/board`
> Query Parameter
> * uID

* 유저 리뷰의 리뷰? 내역 조회 `[GET] /review/comment`
> Query Parameter
> * uID
