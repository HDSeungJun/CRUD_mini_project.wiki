# CRUD mini_project
##  주제: 코로나19 확진자 현황
## 역할분담
 * menu, 조회, 추가, 수정, 삭제 함수 구현 - 박수은
 * 저장, 로딩, 검색(각 요소 별로 검색), 검색 menu 함수 구현 - 백승준 
## 함수
* 조회 : readCorona(Corona c);
* 추가 : addCorona(Corona *c);
* 수정 : updateCorona(Corona *c);
* 삭제 : deleteCorona(Corona *c);
* 저장 : saveData(Corona* c);
* 로딩 : loadData(Corona* c);
* ### 검색 : searchCorona(Corona* c);
* 6-1 검색 메뉴 함수: int selectSearchMenu();
* 6-2 이름으로 검색
* 6-3 성별로 검색
* 6-4 나이로 검색
* 6-5 지역으로 검색
* 6-6 확진날짜로 검색
* 6-7 격리시설로 검색
* 6-8 국내 감염여부로 검색