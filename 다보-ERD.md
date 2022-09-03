# 다보 ERD
---
![dabo](https://user-images.githubusercontent.com/97969957/188261375-1ff13582-352d-49f5-b929-538b5ab90944.png)

## 구성 브레인스토밍

### 💡회원 모델

- 사용자 정보를 저장하는 모델
    - 핵심키(PK, `BIGINT`) : Auto Increment를 사용하여 자동 생성함.
    - 사용자 아이디(username, `VARCHAR`) : 사용자 아이디는 단 한 개만 허용한다(unique key)
    - 비밀번호(password, `VARCHAR`) : 비밀번호는 정규식을 사용하여 8자리 이상의 문자 및 숫자, 특수문자의 조합만을 허용한다, 레코드 저장 시에 해싱한다.
    - 닉네임(nickname, `VARCHAR`) : 사용자 닉네임은 단 한 개만 허용한다(unique key)
    - 활성상태(is_active, `BIGINT`) : Boolean 타입. 사용자가 탈퇴 및 비활성화 한 경우 is_active false로 레코드 삭제를 대체한다
    - 사용자 아이디를 오브젝트 str로 대체하여 표시한다

### 💡게시글 모델

- 게시글 정보를 저장하는 모델
    - 핵심키(PK, `BIGINT`) : Auto Increment를 사용하여 자동 생성함.
    - 게시글 이름(name, `VARCHAR`)
    - 리뷰어(reviewer, `BIGINT`) : 회원 모델 오브젝트를 FK로 참조함
    - 카테고리(category, `BIGINT`) : 카테고리 모델 오브젝트를 FK로 참조함
    - 장르(genre, ?) : 장르 모델을 ManyToMany필드로 참조함, 리스트 형태로 저장
    - 평점(rate, `DECIMAL`) : 소수점 1자리까지 포함해서 표현. 브라우저에서 별 모양으로 표현
    - 코멘트(comment, `VARCHAR`)
    - “리뷰어의 게시글 이름 리뷰”로 오브젝트 str로 대체하여 표시한다

### 💡카테고리 모델

- 게시글이 영화, 게임인지 확인할 식별용 모델
    - 핵심키(PK, `BIGINT`) : Auto Increment를 사용하여 자동 생성함.
    - 카테고리 이름(name, `VARCHAR`)
    - 카테고리 이름을 오브젝트 str로 대체하여 표시한다

### 💡장르 모델

- 게시글의 다양한 장르를 게임, 만화 등 여러 장르를 포함하여 표현할 식별용 모델
- ManyToMany필드로 참조됨
- 핵심키를 게시글의 카테고리에 따라 정한 넘버링으로 직접 저장
    - 핵심키(PK, `BIGINT`) : 프로젝트 자체 넘버링 컨벤션에 따라 직접 생성함
    - 장르 이름(name, `VARCHAR`)
    - 장르 이름, 핵심키로 오브젝트 str로 대체하여 표시한다