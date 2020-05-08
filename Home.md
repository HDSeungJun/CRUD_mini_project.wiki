# CRUD mini_project
##  주제: 코로나19 확진자 명단 관리

## 역할분담
 * 메뉴, 조회, 삭제, 저장 함수 구현 - 박수은
 * header file 관리, 추가, 수정, 로딩 구현 - 백승준 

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