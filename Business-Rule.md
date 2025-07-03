# 검색 조건
## 게시글(board) 생성
url :(GET) http://localhost/locations/address/zip
** 입력 데이터 **
필수 townName(동 이름), buildingNumber(건물 본번), buildingSideNumber(건물 부번)

선택 lastSearchBuildingManagementNumber(마지막으로 검색한 건물관리번호) => 페이징을 위해 사용하는 조건, buildingNameForCity(건물이름)

예 : http://localhost/locations/address/zip?buildingNumber=55&buildingSideNumber=0&lastSearchBuildingManagementNumber=301703166025&townName=판교