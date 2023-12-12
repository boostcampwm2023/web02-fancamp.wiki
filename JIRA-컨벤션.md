## 지라를 사용 규칙

1. 모든 커밋은 맨 앞에 이슈번호를 반드시 붙인다. (스토리인지, 하위작업일지는 회의 후 결정)
2. 개발이 완료된, 해결된 이슈는 상태를 `완료됨` 이라고 바꿔줘야 한다. (최소한 하루가 지나기 전에)
3. 개발하면서 이슈를 추가한 경우는, 백로그에서 해당 이슈를 스프린트로 옮겨줘야 한다.

## 개발할때 지라 작업 순서

1. 기획할때 `에픽` - `스토리` - `하위이슈` 의 상하관계를 이용해서 기능 작성.
    1. 타임라인에서 에픽, 스토리, 하위이슈를 만드는 방법은 밑 그림에서 각각 1,2,3 클릭하면 만들어진다.
       ![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/d34b06e9-4bfa-47fa-9180-0be988d07fea)
![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/0cd47c79-36e6-4861-be91-499b61da81c9)

2. 작업하다가 추가하고 싶으면 추가해도 됨!
3. `스토리`를 추가하면 백로그 탭에서 아래에 추가된다.
        ![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/00205268-a71e-4de8-b1ba-94c69215a7d3)
4. 백로그에서 위에 보드로 옮기면 보드 탭에서 이슈가 보임.
    1. 옮기기 전 보드
    ![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/fd66da42-f44c-45bd-a630-9a7a87294ac5)
    2. BGP-6을 보드로 옮김
    ![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/31abce91-71ab-4d38-886e-c92a05feb5f5)
    3. 보드 탭에서 옮겨진 BGP-6만 보이는 것 확인.
    ![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/131de333-4bdf-4f18-8cd8-f261e6440958)
5. 보드 탭에서 개발할 이슈를 진행중으로 옮기고, 완료되면 완료로 옮기면 됨. 
6. 깃허브 리포지토리를 연동해두면, 커밋할때 이슈 번호를 시작으로 커밋하면 이슈에서 확인할 수 있음.
    
    형식 : `[Jira 이슈번호] [태그]: 제목`
    
    ex) `BGP-3, BGP-4 feat: 로그인 시 이름 띄우기`
    
    이슈 번호는 `스토리` 또는 `하위작업` 의 번호를 붙이기. (둘중 하나 선택해야 나중에 보기 좋을것같음!)

이것을 클릭하면 커밋을 볼 수 있다.
![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/301c8d01-7aa6-4810-89dc-fd6673c52186)

여기서 커밋 해시값을 클릭하면 깃허브 커밋 화면으로 이동
![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/5b4109db-8c6a-4455-bf5e-92e928814c9c)
![image](https://github.com/boostcampwm2023/web02-fancamp/assets/58136348/1227752a-7f90-4a10-b5c5-cbcdcc7dbc5d)







