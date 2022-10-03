## APIS

|웰컴메세지|회원가입 및 로그인|유저정보|게시물|아이템|댓글|대댓글|좋아요|알림|무드맵|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|start|auth|users|posts|musinsa|comments|recomments|like|notice|map|

<details>
<summary>start</summary>
<div markdown="1">       
    
## start
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
|[웰컴메세지](https://github.com/moodCatcherProject/Back-End/wiki/%EB%AC%B4%EB%93%9C%EC%BA%90%EC%B2%98-REST-API/_edit#%EC%9B%B0%EC%BB%B4%EB%A9%94%EC%84%B8%EC%A7%80-getapistart)|GET|/api/start |신수정|조권영|

---
### 웰컴메세지 `GET`/api/start
- 초기화면 웰컴메세지 랜덤문구 111개 출력
#### Request parameters
```javascript
-
```

#### Response(success)
```javascript
{
 status : 200,
 msg:”초기 화면 조회 성공”,
 data: {
    startMsg : “무드캐처에 오신 걸 환영합니다!”
 }
}
```

#### Response(error)
```javascript
-
```
---

</div>
</details>

<details>
<summary>auth</summary>
<div markdown="1">            

## auth
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
|회원가입|POST|/api/auth/signup|신수정|이수범|
|이메일 확인|GET|/api/auth/checkEmail?`email`|신수정|이수범|
|인증번호 발송|POST|/api/auth/sendEmail?`type`|신수정|이수범|
|인증번호 확인|GET|/api/auth/check-authnum?`email`&`authNum`|신수정|이수범|
|로컬 로그인|POST|/api/auth/login|신수정|황수민|
|소셜 로그인|GET|/api/auth/kakao|신수정|조권영|
|닉네임 확인|GET|/api/auth/checkNickname?`nickname`|신수정|이수범|
|닉네임/성별/나이 추가|POST|/api/auth/detail|신수정|이수범|
|비밀번호 변경|PUT|/api/auth/updatePw?`email`&`authNum`|신수정|이수범|
|로그아웃|DELETE|/api/auth/logout|박준수|황수민|


</div>
</details>

<details>
<summary>users</summary>
<div markdown="1">            

## users
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
|유저정보 조회|GET|/api/users/:`userId`|박준수|황수민|
|유저정보 수정|PUT|/api/users?`nickname`&`gender`&`age`&`original`|신수정|황수민|
|프로필 아이콘 수정|PATCH|/api/users|신수정|황수민|
|회원탈퇴|DELETE|/api/users/signout|신수정|이수범|



</div>
</details>

<details>
<summary>posts</summary>
<div markdown="1">            

## posts
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
|게시물 작성|POST|/api/posts| -- | -- |
|이미지 업데이트|PUT|/api/posts/:`postId`/image| -- | -- |
|게시물 전체 조회|GET|/api/posts/?`userId`&`keyword`&`sort`&`type`&`gender`&`page`&`count`&`order`| -- | -- |
|게시물 상세 조회|GET|/api/posts/detail/:postId| -- | -- |
|게시물 수정|POST |/users/add-to-cart | -- | -- |
|게시물 삭제|POST |/users/remove-cart-item | -- | -- |
|대표 게시물 지정|POST| /users/payment-success | -- | -- |
|대표 게시물 조회|GET |/users/auth | -- | -- |
|인기 게시물 조회|GET |/users/logout | -- | -- |
|명예의 전당 조회|POST |/users/add-to-cart | -- | -- |



</div>
</details>

<details>
<summary>musinsa</summary>
<div markdown="1">            

## musinsa
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

<details>
<summary>comments</summary>
<div markdown="1">            

## comments
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

<details>
<summary>recomments</summary>
<div markdown="1">            

## recomments
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

<details>
<summary>like</summary>
<div markdown="1">            

## like
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

<details>
<summary>notice</summary>
<div markdown="1">            

## notice
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

<details>
<summary>map</summary>
<div markdown="1">            

## map
| Descriptions | Method | URI | FE | BE
| -- | -- | -- | -- | -- |
| 회원가입|POST |/users/register | -- | -- |
| 회원가입|POST |/users/login | -- | -- |
| 회원가입|GET |/users/auth | -- | -- |
| 회원가입|GET |/users/logout | -- | -- |
| 회원가입|POST |/users/add-to-cart | -- | -- |
| 회원가입|POST |/users/remove-cart-item | -- | -- |
| 회원가입|POST| /users/payment-success | -- | -- |


</div>
</details>

















