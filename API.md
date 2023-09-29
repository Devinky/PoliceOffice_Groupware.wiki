## 📦 분실물 조회 API

![분실물조회](https://github.com/Devinky/PoliceOffice_Groupware/assets/59549070/feb020dd-e877-4411-953f-4bc8eb3ddd28)

### ❗ API 설명
 1. 경찰청 산하기관에 분실 신고·접수된 분실물 목록
 2. 분실장소, 분실물, 설명, 분실일, 물품분류를 확인 가능

<br>

<details>
<summary>코드 확인</summary>
<div markdown = "1">

<br>

▪ [Thymeleaf](https://github.com/Devinky/PoliceOffice_Groupware/blob/master/PoliceOfficeGroupware_final/src/main/resources/templates/api/lostGoods.html)

> **CheckPoint** <br>
> 1. 조회 버튼을 클릭하면 JS의 lostDateSearch() 함수가 호출되도록 onclick을 건다
> 2. 불러올 분실물 API의 데이터가 담길 수 있도록 lost-list div를 만들고 빈 공간으로 둔다

▪ [Javascript](https://github.com/Devinky/PoliceOffice_Groupware/blob/master/PoliceOfficeGroupware_final/src/main/resources/static/js/api/lostGoods.js)

> **CheckPoint** <br>
> 1. 받아온 날짜 데이터는 API 호출 파라미터 규격에 맞게 파싱한다
> 2. Ajax를 이용하여 API를 호출한다
> 3. 호출된 데이터는 트리 구조를 가진 XML 데이터로, 원하는 데이터만을 뽑아내기 위해 파싱 과정을 거친다 <br>
👇 태그들을 배열로 만들어 forEach로 순회하면서 실질적인 데이터가 들어있는 item태그까지 접근한다 <br>
   item태그 안의 데이터들을 for문으로 반복해 데이터를 뽑고, html 메서드를 이용해 lost-list div에 데이터를 출력하도록 한다 <br>
![image](https://github.com/Devinky/PoliceOffice_Groupware/assets/59549070/bf3dc96d-070a-49d7-a395-004729ee65be)
> 4. 즉시실행함수와 Date() 메서드를 이용해 처음 분실물 조회 페이지에 접근했을 때 오늘 날짜가 자동으로 입력되도록 한다

</div>
</details>