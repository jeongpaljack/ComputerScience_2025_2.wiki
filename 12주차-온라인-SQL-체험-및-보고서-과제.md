# 실습 환경
### 1-1. 실습 사이트
https://sqltest.net/
### 1-2. 데이터베이스
- 사용한 데이터베이스 : MySQL 5.6
<img width="296" height="42" alt="image" src="https://github.com/user-attachments/assets/09767a5e-46d9-4045-affa-54d366b98981" />

# SQL 실행 결과
## 구조 확인 및 전체 조회
### 2-a-1. 구조 확인
<img width="2527" height="1174" alt="image" src="https://github.com/user-attachments/assets/9e35970e-17e2-4704-9200-d79b3d498c89" />
### 2-a-2. 전체 조회
<img width="2544" height="980" alt="image" src="https://github.com/user-attachments/assets/b7fa6f19-e64b-40ef-bc2d-43eff7aa523c" />

## 데이터 조작 언어

### 2-b-1. 데이터 입력 (INSERT)
<img width="2539" height="1021" alt="image" src="https://github.com/user-attachments/assets/d730656d-4bb4-4e2b-8aa9-c7daf71d2ee7" />

### 2-b-2. 데이터 수정 (UPDATE)
<img width="2539" height="1011" alt="image" src="https://github.com/user-attachments/assets/1ca2bd1b-a275-4706-8ba1-0f5162cfd398" />

### 2-b-3. 데이터 조회 (SELECT 조건)
<img width="2538" height="985" alt="image" src="https://github.com/user-attachments/assets/aa4fd02d-b9ed-4884-8fc3-f8dd151e494e" />

### 2-b-4. 데이터 삭제 (DELETE)
<img width="2548" height="977" alt="image" src="https://github.com/user-attachments/assets/d8654841-769a-43cd-871f-028803499345" />


# 개념 정리

### 관계 스키마 vs 속성
- 관계 스키마 : 테이블 전의 구조와 제약 조건(속성 이름, 데이터 타입, 도메인 등)을 정의하는 틀
- 속성 : 스키마를 구성하는 개별 데이터 필드(컬럼)

### Drop vs Delete
- Drop : 테이블 자체를 데이터베이스에서 완전히 제거
- Delete : 테이블 구조는 남겨둔 채 행(row) 단위로 데이터를 삭제