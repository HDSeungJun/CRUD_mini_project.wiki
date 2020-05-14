# CRUD mini_project
## 주제 : 코로나19 확진자 명단 관리

## 동기
#### 작년 겨울까지만 해도 대수롭지 않게 여겼던 코로나19는 전 세계적으로 확산됨에 따라 사회적 거리두기와 같이 일상생활에도 변화를 가져왔다.
#### 이런 상황에서 코로나19 확진자들의 명단을 파악할 수 있는 CRUD 프로그램을 만들어 관리하면 도움이 될 것이라 생각하여 주제를 이와 같이 정하였다.

## 설계
* 코로나19 확진자 명단을 관리하는 CRUD 함수를 구현한다.
* 여러 검색 기능을 통해 확진자의 정보를 찾을 수 있도록 구현한다.

## 개발 정보
### 개발자
* 박수은 : 21900280@handong.edu
* 백승준 : 21900346@handong.edu
### 일정
* CRUD, 파일, 저장, 로딩 함수 구현 : (2020.05.01 ~ 2020.05.08)
* 검색 함수 구현 : (2020.05.09 ~ 2020.05.14)
### 소유자
#### (2020.05.01 ~ 2020.05.08)
* [Repo owner : 백승준](https://github.com/HDSeungJun/CRUD_mini_project)
* [Repo contributor : 박수은](https://github.com/SUEUN-PARK/CRUD_mini_project)
#### (2020.05.09 ~ 2020.05.14)
* [Repo owner : 박수은](https://github.com/SUEUN-PARK/mini_project)
* [Repo contributor : 백승준](https://github.com/HDSeungJun/mini_project)

## 역할분담
* 박수은 : 메뉴, 조회, 삭제, 저장, 검색(이름, 성별, 지역, main) 함수 구현
* 백승준 : header file 관리, 추가, 수정, 로딩, 검색(메뉴, 나이, 확진일, 격리시설, 국내감염여부) 구현

## 파일
### corona.h
* 프로젝트에 사용되는 모든 함수가 선언된 라이브러리 파일
### corona19.c 
* corona의 main 파일
### confirmer.c
* CRUD, 저장, 로딩 함수가 구현된 파일
* 조회 : readCorona(Corona c);
* 추가 : addCorona(Corona* c);
* 수정 : updateCorona(Corona* c);
* 삭제 : deleteCorona(Corona* c);
* 저장 : saveData(Corona* c);
* 로딩 : loadData(Corona* c);

### manager.c
* 다중 데이터로 구현되었을 때 사용할 함수, menu 함수 등의 관리자 함수가 구현된 파일
* 메뉴 : int selectMenu();
* 리스트 : void listCorona(Corona* c[], int count);
* 명단 선택 : int selectIndex(Corona* c[], int count);
* 수정 메뉴 : int selectUpdate();

### search.c
* 검색 관련 함수들이 구현된 파일
* 검색 메뉴 : int selectSearchMenu();
* 이름으로 검색 : void searchByName(Corona* c[], int count);
* 성별로 검색 : void searchByGender(Corona* c[], int count);
* 나이로 검색 : void searchByAge(Corona* c[], int count);
* 지역으로 검색 : void searchByResidence(Corona* c[], int count);
* 확진일로 검색 : void searchByDate(Corona* c[], int count);
* 격리시설로 검색 : void searchByHospital(Corona* c[], int count);
* 국내감염여부로 검색 : void searchByDomestic(Corona* c[], int count);