
## 📝사건 등록

![사건등록](https://github.com/Devinky/PoliceOffice_Groupware/assets/59549070/4a3d33d4-97fd-4145-aeed-e29f62a80b8e)

### ❗ 받는 데이터
 1. 사건 현장을 담은 사진 파일
 2. 카카오맵 API를 이용하여 사건이 일어난 장소 입력
 3. 발생 일시
 4. 사건 분류
 5. 담당 경관
 6. 관련인(사건을 일으킨 장본인)
 7. 해결 여부 구분
 8. 상세사항

<br>

<details>
<summary>코드 확인</summary>
<div markdown = "1">
<br>

▪ [Controller](https://github.com/Devinky/PoliceOffice_Groupware/blob/master/PoliceOfficeGroupware_final/src/main/java/org/spring/groupware/controller/EventController.java#L51C1-L51C1)

> **CheckPoint** <br>
> 1. @AuthenticationPrincipal로 현재 로그인한 경찰관의 로그인 정보를 가져와 Form에 세팅한다. <br>
> 2. 경찰관의 이름이 담당 경찰로, 소속 부서가 담당 부서로 자동으로 매칭된다. <br>
> 3. 사건을 등록할 때, 현재 시간보다 미래를 선택하면 유효성을 통과할 수 없다. <br><br>
> 👇 Dto 필드에 @PastOrPresent로 유효성 부여 <br>
![image](https://github.com/Devinky/PoliceOffice_Groupware/assets/59549070/c3cf418e-81c6-4559-a1f4-e1d45d47f417)

▪ [Service](https://github.com/Devinky/PoliceOffice_Groupware/blob/master/PoliceOfficeGroupware_final/src/main/java/org/spring/groupware/service/EventService.java#L33)

> **CheckPoint** <br>
> 1. 사건을 등록할 때 필요한, 직접 입력하는 부분이 아닌 자동으로 매칭되어야 하는 데이터들을 가져와 Controller로 보낸다.
> 2. 등록 버튼을 누르면 사건과 연관관계를 맺은 테이블(담당경찰, 담당부서, 관련시민)에 외래키를 저장 -> 포함된 파일이 있으면 파일 등록 처리 -> 최종적으로 저장 순서로 글이 등록된다.

▪ [Thymeleaf](https://github.com/Devinky/PoliceOffice_Groupware/blob/master/PoliceOfficeGroupware_final/src/main/resources/templates/event/eventRegister.html)

</div>
</details>


***

## ✏ 사건 업데이트

![사건수정](https://github.com/Devinky/PoliceOffice_Groupware/assets/59549070/7f8ad876-aed0-4742-a1e7-c5a79e22c78a)

### ❗ 수정 조건
 1. 미해결 상태인 사건만 업데이트 가능
 2. 이미 등록된 데이터는 수정이 불가능하며, 해결 여부와 상세 사항만 변경이 가능

<br>

<details>
<summary>코드 확인</summary>
<div markdown = "1">

▪ 

</div>
</details>