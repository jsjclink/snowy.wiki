# 8/9

chunk_size : 1

![image](https://user-images.githubusercontent.com/60886172/183677697-6b3a110e-beae-4c06-bb9b-7ff04cb7cd76.png)

chunk_size : 10

![image](https://user-images.githubusercontent.com/60886172/183678039-d7c964a2-4980-42c3-8588-07d9d58890dd.png)
![image](https://user-images.githubusercontent.com/60886172/183678108-a1a080d8-9767-4291-a579-f4b4c7d61751.png)

맵 사이즈 커지면 렉걸려서 주변 청크만 로드해야함

# 8/10

Idea of Ending Credit

 엔딩 크레딧에 기존과 다르게 위에서 내려오는 크래딧을 고양이가 쳐서 날려버리는 아이디어 >> 지루할 수 있는 엔딩 크레딧에 상호작용이 가능한 요소를 넣음.

해안선 청크 자연스럽게 구현함

chunk_size : 5

![image](https://user-images.githubusercontent.com/60886172/183842009-ba3449e1-93e7-4b34-95c0-39d1aa51543c.png)

chunk_size : 10

![image](https://user-images.githubusercontent.com/60886172/183842636-f5b55aaa-498e-4e90-8198-4c019cacdb04.png)

청크 커지면 안쪽까지 깎아서 해안선 청크 어색함

가상 조이스틱 구현

<img width="818" alt="image" src="https://user-images.githubusercontent.com/61150078/183900637-dac43e55-29cc-4463-9354-ba098bad7239.png">

해상도 문제로 가로가 더 짧으면 조이스틱 왼편이 잘려보이는 현상이 있을 수 있음. 해상도 설정할 때 신경쓸 것

# 8/11

플레이어 이미지 및 조이스틱의 방향에 따라 플레이어가 같은 방향을 바라보도록 변경.

하지만 카메라가 플레이어에 고정되어 있어 같이 화면이 이동하는 문제있음 >> 카메라 스크립트를 따로 만들어야함

0811_Cam 브랜치 : 카메라 컨트롤러를 추가하여 카메라가 플레이어의 회전에 상관없이 이동하게 함

<img width="824" alt="image" src="https://user-images.githubusercontent.com/61150078/184136519-244f20ca-71f0-4f48-b7b7-a85da5543480.png">

하지만 현재 위 사진처럼 카메라 밖 레터박스 영역에 조이스틱의 잔상이 생기는 오류 발생. 

래터박스를 매 프레임마다 검은색으로 칠하는 방법을 적용해 보았으나 제대로 해결도 안되고 건강하지 않은 방법...
