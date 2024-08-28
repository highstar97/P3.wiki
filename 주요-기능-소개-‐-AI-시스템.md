# AI 시스템

#### ✔️ AI의 사용자 추격 및 공격 ( with. AI Perception - 시각 센서 )
![image](https://github.com/user-attachments/assets/2a72c391-ecaf-4c77-8465-bfb3da65e0db)
* AI Perception - 시각 센서
    * 사용자 캐릭터 발견 여부 ( Has Line Of Sight 변수 )
        * AI가 사용자 캐릭터를 시각 정보 내에서 발견 시, Has Line Of Sight를 true로 전환
        * 일정 시간 동안 시각 정보에 들어오지 않으면 false로 변경
        ![image](https://github.com/user-attachments/assets/d4694307-aacf-4385-940d-beabf0ff279f)
        * 여부에 따라 Behavior Tree 동작
            * 발견 시) 사용자 캐릭터를 향해 회전 -> 추격 -> 공격
            * 미 발견 시) 랜덤 위치로 이동 -> 대기