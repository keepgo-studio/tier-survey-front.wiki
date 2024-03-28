# 유저 입장에서 보이는 플로우

1. QR 코드 입력 (만약 시간이 다 되면 바로 stat 이동)

2. 권한 승인 modal

3. 거절하면 아무것도 하지 않음 (다시 승인 버튼만 존재)

4. 승인하면 RSO 같은 OAUTH 진행
 
5. 로그인 성공 후 데이터 요청 ui 보여짐

5. 모든 처리가 끝나고 네이버 로그인으로 저장할지 modal이 뜸 (만약 이미 global store에 있다면 안 뜸)

6. 시갼이 다 되면 stat 이동


***


# 개발자 입장에서 보이는 플로우

1. QR의 parameter 가져옴 (gameName, naver hasedId)

2. survey 유효성 검증 (opened - 열려 있음, closed - 이미 닫힘, undefined - 알 수 없는 설문)

3. 권한 승인 modal

4. Oauth callback 처리

5. gameName을 기준으로 적절한 functions 호출, 모든 가져온 데이터를 클라이언트 측에 저장

6. 모두 게임 데이터 가져온 후 네이버 로그인 modal 띄움

7. 승인 or 거절 후 firebase store에 이를 저장하는 로직을 보냄

8. 저장 후 stat page를 구성하는데 chart가 isReady아니라면 "아직 설문이 진행중입니다" 화면, 새로고침 할 때마다 확인