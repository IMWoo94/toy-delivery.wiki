# 가맹점 서버 구현 RabbitMQ 관리자 화면 접속 불가 이슈
- RabbitMQ 설정 시 관리자 화면 접속 불가 이슈 <br>
## RabbitMQ Mangement disable
### 1. RabbitMQ Mangement disable
- **이슈 : 메시징 브로커 역할을 하기 위한 RabbitMQ 를 설정 하였으나, 관리자 화면 및 모니터링 화면이 접근이 불가한 이슈 발생**
  - RabbitMQ 에서 제공하는 관리 및 모니터링 기능을 사용하기 위해서 해당 플러그인을 enable 을 별도로 처리 해주어야 사용이 가능합니다. <br> 단, 이러한 점은 사용하는 RabbitMQ 의 버전에 따라서 적용이 되어 있을 수도 있으며, management 가 포함된 버전을 사용하면 별도의 설정 없이 사용이 가능합니다.<br> 현 버전에서 활성화를 위해서는 명령어를 통해 활성화 할 수 있습니다. <br> "rabbitmq-plugins enable rabbitmq_management" RabbitMQ 컨테이너의 터미널에서 입력 하면 활성화 처리가 되며 이후 사용이 가능합니다.
  
---


자세한 내용은 Notion 으로
https://imwoo94.notion.site/RabbitMQ-Enable-Management-6b7feebd435948fba3523ab1cb0831cf?pvs=4