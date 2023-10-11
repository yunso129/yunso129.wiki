1. Get a shapefile for any area in Korea

(1) 국가공간정보포털에서 서울의 행정구역시군구_경계에 대한 shp 파일(LARD_ADM_SECT_SGG_11)을 다운로드한다.
<img width="764" alt="국토교통부_행정구역시군구_경계" src="https://github.com/yunso129/yunso129/assets/143989471/7174311d-40ad-4534-bc20-7ee4bf82339f">

(2) QGIS에 shp 파일(LARD_ADM_SECT_SGG_11)과 OpenStreetMap을 불러온다.

shp 파일(LARD_ADM_SECT_SGG_11)의 좌표계는 EPSG:5179 - KGD2002 / Unified CS로 설정되어 있다.

<img width="1055" alt="서울 crs" src="https://github.com/yunso129/yunso129/assets/143989471/e618b809-1602-4a4f-917d-803a3ced4e5e">

(3) shp 파일(LARD_ADM_SECT_SGG_11)의 속성 테이블은 다음과 같다. 

<img width="564" alt="서울 속성테이블" src="https://github.com/yunso129/yunso129/assets/143989471/72d64836-a71b-49d0-92b2-01b3d2412dac">

2. Get a spreadsheet (csv or xls) for the area

(1) 서울 열린데이터 광장에서 서울시 주요 공원현황에 대한 csv 파일(서울시 주요 공원현황)을 다운로드한다.

<img width="805" alt="서울시 주요 공원현황 csv 파일" src="https://github.com/yunso129/yunso129/assets/143989471/cf0e2a47-c312-4d96-beb3-055519d38405">

(2) QGIS에 csv 파일(서울시 주요 공원현황)을 불러온다.

csv 파일(서울시 주요 공원현황)에는 연번, 공원명, 지역, 공원주소 등의 필드 20개와 객체 132개가 있다.

<img width="407" alt="서울시 주요 공원현황 불러온다" src="https://github.com/yunso129/yunso129/assets/143989471/84322c11-e61d-42bf-a56d-d8a0c092ec10">

(3) shp 파일(LARD_ADM_SECT_SGG_11)의 속성 테이블과 csv 파일(서울시 주요 공원현황)의 속성 테이블을 열어 필드를 확인하고 공통인 필드가 존재하는지 확인한다.

<img width="991" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/7e8af217-dc42-4503-937e-73eb955c40ad">

(4) 공통된 필드인 shp 파일(LARD_ADM_SECT_SGG_11)의 SGG_NM과 csv 파일(서울시 주요 공원현황)의 지역을 JOIN한다. 

<img width="718" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/920ea5eb-f5f7-4a5b-a87d-29ad49c3dcb5">

(5) shp 파일(LARD_ADM_SECT_SGG_11)의 속성 테이블을 열어 JOIN이 됐는지 확인한다.

<img width="1280" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/0b72653a-3756-48b2-abcd-e62339f9da7c">

3. Perform georeferencing

(1) 네이버 이미지에서 ~을 다운로드한다.

(2) 
