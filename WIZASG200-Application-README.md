- [WIZASG200 Application](#wizasg200-application)
  - [Partner application](#partner-application)


# WIZASG200 Application

* WIZASG200의 어플리케이션은 HL App과 RT App으로 구성되어 있습니다.
* 두 어플리케이션은 서로를 파트너 어플리케이션으로 지정합니다.


## Partner application

코어 간 통신을 위한 파트너 어플리케이션 설정을 확인합니다.

### app_manifest.json

AllowedApplicationConnections 옵션에서 파트너 어플리케이션의 component ID를 지정합니다.

RTApp에서 상위 수준 애플리케이션과 통신하는 경우 상위 수준 애플리케이션의 component ID를 AllowedApplicationConnections 기능에 추가합니다.


### launch.vs.json

파일 내 configurations 섹션의 partnerComponents 필드에 파트너 어플리케이션의 component ID를 설정합니다.

개발환경 별 파일 경로는 다음과 같습니다.
* Visual Studio: launch.vs.json
* Visual Studio Code: .vscode/launch.json

"partnerComponents": [ "25025d2c-66da-4448-bae1-ac26fcdd3627" ]

