1. Get a shapefile for any area in Korea

(1) 국가공간정보포털에서 서울의 행정구역시군구_경계에 대한 shp 파일(LARD_ADM_SECT_SGG_11)을 다운로드한다.
<img width="764" alt="국토교통부_행정구역시군구_경계" src="https://github.com/yunso129/yunso129/assets/143989471/7174311d-40ad-4534-bc20-7ee4bf82339f">

(2) QGIS에 shp 파일(LARD_ADM_SECT_SGG_11)과 OpenStreetMap을 불러온다.

행정구역시군구_경계_서울.shp의 좌표계(CRS)는 EPSG:5179 - KGD2002 / Unified CS로 설정한다.

<img width="1055" alt="서울 crs" src="https://github.com/yunso129/yunso129/assets/143989471/e618b809-1602-4a4f-917d-803a3ced4e5e">

(3) 행정구역시군구_경계_서울 레이어의 속성 테이블은 다음과 같다. 

행정구역시군구_경계_서울 레이어는 5개의 필드(ADM_SECT_C, SGG_NM, SGG_OID, COL_ADM_SE, GID)와 25개의 객체 정보가 있다.

<img width="564" alt="서울 속성테이블" src="https://github.com/yunso129/yunso129/assets/143989471/72d64836-a71b-49d0-92b2-01b3d2412dac">

2. Get a spreadsheet (csv or xls) for the area

(1) 서울 열린데이터 광장에서 서울시 주요 공원현황에 대한 csv 파일(서울시 주요 공원현황)을 다운로드한다.

<img width="805" alt="서울시 주요 공원현황 csv 파일" src="https://github.com/yunso129/yunso129/assets/143989471/cf0e2a47-c312-4d96-beb3-055519d38405">

(2) QGIS에 서울시 주요 공원현황 테이블을 불러온다.

서울시 주요 공원현황 테이블에는 20개의 필드(연번, 공원명, 지역, 공원주소 등)와 132개의 객체 정보가 있다.

<img width="407" alt="서울시 주요 공원현황 불러온다" src="https://github.com/yunso129/yunso129/assets/143989471/84322c11-e61d-42bf-a56d-d8a0c092ec10">

(3) 행정구역시군구_경계_서울 레이어의 속성 테이블과 서울시 주요 공원현황 테이블을 열어 필드를 확인하고 공통인 필드가 존재하는지 확인한다.

<img width="991" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/7e8af217-dc42-4503-937e-73eb955c40ad">

(4) 행정구역시군구_경계_서울 테이블의 SGG_NM과 서울시 주요 공원현황 테이블의 지역이 공통된 필드이므로 조인한다. 

<img width="718" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/920ea5eb-f5f7-4a5b-a87d-29ad49c3dcb5">

(5) 행정구역시군구_경계_서울 레이어의 속성 테이블을 열어 서울시 주요 공원현황 필드가 추가됐는지 확인한다.

<img width="1280" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/0b72653a-3756-48b2-abcd-e62339f9da7c">

3. Perform georeferencing

(1) 지오레퍼런서(지리참조자)를 실행하고 서울 관광지도(좌표가 없는 이미지)를 불러온다.

<img width="1142" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/47f5ca77-d5f6-4834-b898-97962d82adc9">

(2) 지도에 좌표를 입력하기 위해 지오레퍼런스 창의 이미지에서 쉽게 구분할 수 있는 지점을 GCP로 지정한다.

<img width="749" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/e2185999-34f4-4cfb-993b-f04d8c9f7fc8">

GCP에 대응되는 지점을 QGIS 캔버스에서 선택하고 확인을 누른다. 이 과정을 12회 수행한다.

(3) 변환설정의 각 파라미터 값을 다음과 같이 설정한다.

<img width="934" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/859f1edf-dbec-405d-a286-480635d28650">

(4) 잔여(픽셀) 값이 큰 GCP에 대한 체크박스를 해제하여 평균오차가 작게 나타나도록 조정한다.

<img width="1280" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/57cf1c45-ecd8-4476-bcd1-38ab95c05954">

(5) 지오레퍼런싱을 실행하면 지도 경계에 맞춰 이미지가 변환된 것을 확인할 수 있다.

<img width="1136" alt="image" src="https://github.com/yunso129/yunso129/assets/143989471/1e500731-41b9-403e-875a-051f6655b693">
