Welcome to the atwoz_server wiki!

- [atwoz-Java-style-guide](https://github.com/atwoz-dev/atwoz_server/wiki/atwoz-Java-style-guide)
- [코드 품질 관리를 위한 IntelliJ 세팅]()
<br>

## 코드 품질 관리를 위한 IntelliJ 세팅

1. [Settings > Code Style > Scheme] Project로 설정 후 적용됐는지 확인
    
    <image src="https://github.com/user-attachments/assets/4d44add1-ef87-438a-a895-6772c7c21aab" width=700>


2. [Settings > Tools > Actions on Save] 아래와 같이 설정해 저장 시 reformat code, optimize import, rearrange code 자동 수행하도록 설정

    <image src="https://github.com/user-attachments/assets/439b6226-a544-41d6-9612-4366c52095b4" width=700>

1. SonarQube 플러그인 설치
2. [Commit > Show Commit Options] 아래와 같이 설정해 커밋 시 SonarQube analysis 및 check malicious dependencies 자동 수행하도록 설정

    <image src="https://github.com/user-attachments/assets/9d9b5fe2-80ee-4fab-8e9d-0151f8d1b1c4" height=700>

3. Commit message prompt 아래와 같이 설정

    ```
    - Avoid overly verbose descriptions or unnecessary details
    - Keep message as short as possible
    - Answer in Korean
    - Use Conventional Commit format
    - Use bullet points for multiple changes
    - Add blank line between subject and body
    ```

