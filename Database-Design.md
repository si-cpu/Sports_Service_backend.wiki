# 데이터베이스 설계(Database Design)
## ERD
![ERD 이미지](https://github.com/si-cpu/Sports_Service_backend/blob/06a2ec95a5bd21bad167fe8b6f41daa1975f757d/docs/erd.png)

## 테이블 명세

### User Table

| Key    | Logical       | Physical     | Domain | Type         | Allow Null | Default Value  | Comment                          |
|--------|---------------|--------------|--------|--------------|------------|----------------|----------------------------------|
| PK     | user_key      | user_key     |        | INT          | N          | auto increment |                                  |
|        | nick_name     | nick_name    |        | VARCHAR(150) | N          |                | 닉네임(별칭)                    |
|        | pw            | pw           |        | VARCHAR(150) | N          |                | 사용자가 입력한 값 변조해서 저장 |
|        | email         | email        |        | VARCHAR(150) | N          |                | 이메일 주소                     |
|        | reg_date      | reg_date     |        | DATETIME     | N          |                | 생성시각                         |
|        | auth          | auth         |        | VARCHAR(150) | N          | COMMON         | 회원 유형, 관리자인지 회원인지   |
|        | login_method  | login_method |        | VARCHAR(150) | N          |                | 로그인 방법                     |
|        | profile       | profile      |        | VARCHAR(150) | Y          |                | 사진주소                         |
|        | mlb_team      | mlb_team     |        | VARCHAR(150) | Y          |                | 메이저 리그 베이스볼 팀명       |
|        | kbo_team      | kbo_team     |        | VARCHAR(150) | Y          |                | 한국야구 팀명                   |
|        | kl_team       | kl_team      |        | VARCHAR(150) | Y          |                | 한국축구 팀명                   |
|        | pl_team       | pl_team      |        | VARCHAR(150) | Y          |                | 프리미어리그 팀명               |
|        | kbl_team      | kbl_team     |        | VARCHAR(150) | Y          |                | 한국농구 팀명                   |
|        | nba_team      | nba_team     |        | VARCHAR(150) | Y          |                | 전미 농구 팀명                  |
|        | vman_team     | vman_team    |        | VARCHAR(150) | Y          |                | 남자 배구 팀명                  |
|        | vwo_team      | vwo_team     |        | VARCHAR(150) | Y          |                | 여자 배구 팀명                  |

### Board Table

| Key    | Logical      | Physical    | Domain | Type         | Allow Null | Default Value  | Comment                            |
|--------|--------------|-------------|--------|--------------|------------|----------------|------------------------------------|
| PK, FK | user_key     | user_key    |        | INT          | N          | auto increment |                                    |
| PK     | board_num    | board_num   |        | INT          | N          |                | 보드 생성시 부여, auto increment   |
|        | title        | title       |        | VARCHAR(150) | N          |                | 제목                               |
|        | content      | content     |        | VARCHAR(1000)| N          |                | 게시글 내용                         |
|        | reg_date     | reg_date    |        | DATETIME     | N          |                | 생성 날짜, 생성 시의 데이트 타임    |
|        | mod_date     | mod_date    |        | DATETIME     | Y          |                | 수정 시의 데이트 타임              |
|        | view_count   | view_count  |        | INT          | N          | 0              | 조회수                             |
|        | good_board   | good_board  |        | INT          | N          | 0              | 추천수                             |

### Community Reply Table

| Key    | Logical      | Physical      | Domain | Type         | Allow Null | Default Value  | Comment                            |
|--------|--------------|---------------|--------|--------------|------------|----------------|------------------------------------|
| PK, FK | board_num    | board_num     |        | INT          | N          |                | 보드 생성시 부여, auto increment   |
| PK, FK | user_key     | user_key      |        | INT          | N          | auto increment |                                    |
| PK     | reply_num    | reply_num     |        | INT          | N          |                | 댓글 생성 시 부여, auto increment  |
|        | content      | content       |        | VARCHAR(1000)| N          |                | 댓글 내용                          |
|        | reg_time     | reg_time      |        | DATETIME     | N          |                | 댓글 생성 시의 데이트 타임          |
|        | modify_time  | modify_time   |        | DATETIME     | Y          |                | 댓글 수정 시의 데이트 타임          |
|        | good_reply   | good_reply    |        | INT          | N          | 0              | 추천수                             |

### Like Board Table

| Key    | Logical      | Physical    | Domain | Type | Allow Null | Default Value  | Comment                        |
|--------|--------------|-------------|--------|------|------------|----------------|--------------------------------|
| PK, FK | user_key     | user_key    |        | INT  | N          | auto increment |                                |
| PK, FK | board_num    | board_num   |        | INT  | N          |                | 보드 생성시 부여, auto increment|
| PK     | id           | id          |        |      | N          |                | 보드 생성시 부여               |

### Like Reply Table

| Key    | Logical      | Physical    | Domain | Type | Allow Null | Default Value  | Comment                        |
|--------|--------------|-------------|--------|------|------------|----------------|--------------------------------|
| PK, FK | user_key     | user_key    |        | INT  | N          | auto increment |                                |
| PK, FK | reply_num    | reply_num   |        | INT  | N          |                | 댓글 생성 시 부여               |
| PK     | id           | id          |        |      | N          |                | 보드 생성시 부여               |
