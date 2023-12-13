# ERD

`23.12.13` - 최종본

![Untitled](https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/e528278b-6714-483c-bbba-4c3aa8c8f758)

- 변경 이력
    
    `23.11.22` - 포스트 용 테이블 추가. (포스트, 좋아요, 댓글, 이미지)
    
    ![Untitled 1](https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/eab17536-ea13-44b1-af82-b3d307441213)
    
    `23.11.11`
    
    <img width="981" alt="Untitled 2" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/d4c6cc5d-7119-40a4-9506-a08d9c9552ae">

    `23.11.13`
    
    <img width="992" alt="Untitled 3" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/bbb34424-4b96-49ab-8d87-8c06dfd3ebd4">
    
    2안 - 마스터와 캠퍼 테이블 분리
    
    <img width="906" alt="Untitled 4" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/cfdbcecc-fca8-4d32-b49b-56db6a26faf8">

    3안 - 마스터와 캠퍼 합치고, camp 테이블에 마스터 아이디 넣어서 이걸로 user가 마스터인지 판단.
    
    `23.11.16` - 속성 이름 수정.
    
    <img width="1015" alt="Untitled 5" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/b34b32ec-96c5-45ee-bc28-4f9e0f8ebda9">
    
    `23.11.20-1` - uuid를 url에 노출시키지 않기 위해 속성 이름 변경, 채팅방 이름 속성 추가
    
    ![Uploading Untitled 6.png…]()
    
    publicId는 unique, 빈칸 없어야함.
    
    `23.11.20-2` - 구독 테이블에 masterId 추가
    
    <img width="909" alt="Untitled 7" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/62297c12-49b2-4c38-9337-5bfa42ff1bed">

    chat 테이블에 chatName 넣으려고 했다가, 나중에 chatName 바뀌면 바꿀게 너무 많아져서 안 넣기로 함.
    
    `23.11.20-3` - 구독 테이블 이름 변경(동사라서 명사로), 모든 pk의 id 타입을 int로 변경. (나중에 uuid 추가하면 그때 varchar로 바꾸기)
    
    <img width="921" alt="Untitled 8" src="https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/b8454bf6-2de1-4401-9cbc-88d429ae0a10">
    
    `23.11.22` - 포스트 용 테이블 추가. (포스트, 좋아요, 댓글, 이미지)
    
    ![Untitled 9](https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/bb8a18d0-3ba1-4a7f-84f3-0d5ceb7c6df0)
    
    `23.12.13` - 최종본. 포스트와 댓글 번역 추가.
    
    ![Untitled](https://github.com/boostcampwm2023/web02-fancamp/assets/99123542/e528278b-6714-483c-bbba-4c3aa8c8f758)