1. shp파일 가져오기

 국가공간정보포털에 들어가서 행정구역시군구_경계 중 부산의 파일을 다운받는다.
![사진1](https://github.com/dnjswlska/namji/assets/144136930/1682a029-1cb7-4eb9-b7fa-21429df642e4)
2. zip파일의 압축을 풀고 shp파일을 QGIS에 불러온 후 좌표계를 설정한다.
![사진2](https://github.com/dnjswlska/namji/assets/144136930/41d2f7ce-a27a-4d91-9d5f-d847698088e0)

3.spread sheet 파일 가져오기
 부산에 있는 명절 무료 주차장에 대한 csv파일을 다운받는다. 
![사진3](https://github.com/dnjswlska/namji/assets/144136930/a5609896-006e-444b-9390-0acfa1c4efbf)

4.[레이어 추가-구분자로 분리된 텍스트 레이어 추가]에서 다운받은 csv파일을 가져온 후 x필드: 경도 Y필드: 위도로 설정한 후 적용한다. 
![그림8](https://github.com/dnjswlska/namji/assets/144136930/897955a2-2fcd-45b1-8db3-9fff5cd549a6)
![사진4](https://github.com/dnjswlska/namji/assets/144136930/c7b49a22-bce1-4365-a910-8b5dc8ce2e55)


5. [레스터-지오레퍼런서]를 들어간 후 그림과 같이 GCP를 10개이상 만든다. 
![그림8png](https://github.com/dnjswlska/namji/assets/144136930/7f34e38d-1101-4cc2-b82c-c14093426fde)


6. 지오레퍼런싱 시작을 누르면 다음과 같은 결과가 도출된다.
![그림7png](https://github.com/dnjswlska/namji/assets/144136930/f259996e-4b6b-4aa6-be9e-e6f57423c36c)
 
그러나 지오레퍼런싱이 정밀하게 되지는 않았는데 이는 지오레퍼런싱을 위해 가져온 사진이 qgis의 지도와 완벽하게 같지는 않기 떄문에 GCP를 찍는 과정에서 오차가 발생했다.