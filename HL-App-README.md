- [High-level App: AzureIoT](#high-level-app-azureiot)
- [IoT Hub 사용](#iot-hub-사용)
  - [app_manifest.json 설정](#app_manifestjson-설정)
  - [Run with Visual Studio](#run-with-visual-studio)
  - [Run with VSCode](#run-with-vscode)

----

# High-level App: AzureIoT

* App name: HLApp_AzureIoT_WIZASG200

WIZASG(Azure Sphere Guardian) 2 port ethernet module Application

>어플리케이션을 실행하기 전에 Azure Sphere 개발환경 설정이 선행되어야 합니다.
>* [Setup Azure Sphere using CLI](https://github.com/Wiznet-OpenHardware/AzureSphereDev#setup-azure-sphere)

HL App은 다음의 동작들을 수행합니다.
* 네트워크(Ethernet 0,1 and WiFi) 초기화
* Azure DPS를 통해 IoT Hub 또는 IoT Central로 인증 및 연결
* RT Core와 메일박스를 통한 inter-core 통신
  * RT Core로부터 데이터를 수신하여 연결된 Azure hub로 전송


어플리케이션을 빌드하고 실행하기 전에 사용자 환경에 맞춘 설정이 선행되어야 합니다.

----

# IoT Hub 사용

다음 문서를 따라 Azure Sphere에 대한 IoT Hub 설정을 진행합니다.

* [Azure Sphere에 대해 Azure IoT Hub 설정](https://docs.microsoft.com/ko-kr/azure-sphere/app-development/setup-iot-hub)


## app_manifest.json 설정

Application manifest에 app 실행에 필요한 리소스 정보를 입력해야 합니다.

자세한 설명은 다음 링크를 참조합니다.
- [Application manifest](https://docs.microsoft.com/ko-kr/azure-sphere/app-development/app-manifest)


```json
{
  "SchemaVersion": 1,
  "Name": "HLApp_AzureIoT_WIZASG200",
  "ComponentId": "819255ff-8640-41fd-aea7-f85d34c491d5",
  "EntryPoint": "/bin/app",
  "CmdArgs": ["<Azure DPS Scope ID>"],
  "Capabilities": {
    "AllowedConnections": [
      "global.azure-devices-provisioning.net",
      "<Azure IoT Hub endpoint URL>"
    ],
    "DeviceAuthentication": "<Azure Sphere Tenant ID>",
    "AllowedApplicationConnections": ["005180bc-402f-4cb3-a662-72937dbcde47"],
    "Gpio": [
      "$WIZNET_ASG200_CONNECTION_STATUS_LED",
      "$WIZNET_ASG200_WLAN_STATUS_LED",
      "$WIZNET_ASG200_ETH0_STATUS_LED",
      "$WIZNET_ASG200_ETH1_STATUS_LED"
    ],
    "NetworkConfig": true,
    "WifiConfig": true
  },
  "ApplicationType": "Default"
}
```

* DeviceAuthentication: Azure Sphere Tenant ID를 입력합니다.
  * `azsphere tenant show-selected` 명령으로 확인
  * 현재 사용하는 디바이스가 클레임 된 테넌트여야 합니다.
  * 테넌트 설정에 대한 내용은 다음 링크를 참조합니다.
    * [Azure Sphere CLI 기반 설정: 테넌트 설정](https://github.com/renakim/wizasg200-guide/wiki/Azure-Sphere-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95#%ED%85%8C%EB%84%8C%ED%8A%B8-%EC%84%A4%EC%A0%95)
* CmdArgs: Azure device provisioning service(DPS)의 Scope ID를 입력합니다.
* AllowedConnections: Azure IoT Hub의 endpoint URL을 추가 입력합니다.
  * Global access link 값은 유지합니다. (global.azure-devices.provisioning.net)


## Run with Visual Studio

### Open project

* 파일 -> 열기 -> 폴더 -> 프로젝트 폴더(WIZASG200_HLApp_AzureIoT) 선택

또는,
* 파일 -> 열기 -> CMake -> 프로젝트 폴더 내 CMakeLists.txt 파일 선택 

![](https://github.com/renakim/wizasg200-guide/blob/master/images/asg200-hlapp-config.png)


### Build and run

* 상단 메뉴 아래의 `시작 항목 선택`에서 **GDB Debugger (HLCore)** 선택
* 메뉴 - 빌드 - 모두 빌드
* <kbd>**F5**</kbd>키를 누르거나, 선택된 **GDB Debugger (HLCore)** 버튼을 클릭하여 디버그를 시작합니다.
  * 어플리케이션 빌드
  * 이미지 패키지 생성
  * 보드에 배포


## Run with VSCode

### Open project

프로젝트 폴더 오픈

### Build and run

* <kbd>**F7**</kbd>을 눌러 빌드
* <kbd>**F5**</kbd>를 눌러 디버그 시작
  * 어플리케이션 빌드
  * 이미지 패키지 생성
  * 보드에 배포
