1. Get a shapefile for any area in Korea

(1) 국가공간정보포털에서 서울의 행정구역시군구_경계에 대한 shp 파일(LARD_ADM_SECT_SGG_11)을 다운로드한다.
<img width="764" alt="국토교통부_행정구역시군구_경계" src="https://github.com/yunso129/yunso129/assets/143989471/7174311d-40ad-4534-bc20-7ee4bf82339f">

(2) QGIS에 shp 파일(LARD_ADM_SECT_SGG_11)과 OpenStreetMap을 불러온다.

shp 파일의 좌표계는 EPSG:5179 - KGD2002 / Unified CS로 설정되어 있다.

<img width="1184" alt="서울 CRS" src="https://github.com/yunso129/yunso129/assets/143989471/11019c53-bf9d-4919-8e02-beb3b9beb79c">

(3) shp 파일의 속성 테이블은 다음과 같다. 

<img width="564" alt="서울 속성테이블" src="https://github.com/yunso129/yunso129/assets/143989471/72d64836-a71b-49d0-92b2-01b3d2412dac">

2. Get a spreadsheet (csv or xls) for the area

(1) 서울 열린데이터 광장에서 서울시 공공자전거 대여소 정보에 대한 csv 파일(공공자전거 대여소 정보(23.06월 기준).csv)을 다운로드한다.

<img width="932" alt="서울시 공공자전거 대여소 정보 스프레드시트" src="https://github.com/yunso129/yunso129/assets/143989471/b9aef7f6-00fe-408b-ad6b-7c3765598409">

(2) QGIS에 csv 파일(공공자전거 대여소 정보(23.06월 기준).csv)을 불러온다.

(3)

3. Perform georeferencing

(1)
