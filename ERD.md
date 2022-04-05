## ERD
![image](https://user-images.githubusercontent.com/28241676/161678038-a6252e39-90b2-4552-abda-1fef730e1ead.png)

### User Table
![image](https://user-images.githubusercontent.com/28241676/161678444-92ebf98f-f08a-4bd1-852b-a9115f5476b7.png)
![image](https://user-images.githubusercontent.com/28241676/161678479-4e78fcf8-6097-467d-80c3-c103b7528ab8.png)

### Manager Table
![image](https://user-images.githubusercontent.com/28241676/161678502-e448ce17-3594-4ee1-ab57-d8b3cf75960f.png)




## ERD 관련 논의 사항
- 보호자와의 관계는 보호자/기관 2가지로 한정된다고 생각했기 때문에 저장 비용을 최소화 하고자 type을 boolean으로 지정함.
    - Enum 타입으로 2가지를 선언함, 추후에 관계 추가 가능
- 대화 내용이 길어질 수도 있기 때문에 DB에 내용을 그대로 저장하는 것 보다는 파일로 저장하는 것을 선택함.
- 대화 내용을 파일로 저장하게 되면 io 작업이 일어나서 속도 측면에서 손해일 것이라고 생각했는데, io 작업을 최소화 하고자 지워야 하는 로그 파일에 덮어쓰는 방식을 선택함.
- 주소의 경우에는 카카오 api등으로 받게 되면 주소 테이블을 따로 생성하여야 하기 때문에 1차 개발에서는 이를 간소화 하고자 varchar type으로 받음.