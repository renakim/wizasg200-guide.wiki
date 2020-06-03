- [High-level App: AzureIoT](#high-level-app-azureiot)
  - [이더넷 사용 설정 (Public ethernet)](#이더넷-사용-설정-public-ethernet)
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


>어플리케이션을 빌드하고 실행하기 위해서 유저 환경에 맞춘 설정이 필요합니다.


어플리케이션은 다음의 동작들을 수행합니다.
* 네트워크(Ethernet 0,1 and WiFi) 초기화
* Azure DPS를 통해 IoT Hub 또는 IoT Central로 인증 및 연결
* RT Core와 메일박스를 통한 inter-core 통신
  * RT Core로부터 데이터를 수신하여 연결된 Azure hub로 전송


## 이더넷 사용 설정 (Public ethernet)

>참조: [Azure Sphere에서 이더넷에 연결](https://docs.microsoft.com/ko-kr/azure-sphere/network/connect-ethernet)

* 이더넷 인터페이스를 사용하려면 애플리케이션 이미지 외에 보드 구성 이미지(board configuration image)가 필요합니다.
* 보드 구성 이미지는 Azure Sphere OS에 대한 이더넷 지원을 추가하기 위해 Azure Sphere Security Service에 필요한 정보를 포함하고 있습니다.

- Preset 설정으로부터 보드 구성 이미지 패키지 생성
  
  `azsphere image-package pack-board-config --preset lan-enc28j60-isu0-int5 --output enc28j60-isu0-int5.imagepackage`

- 이미지 패키지 로드
  
  `azsphere device sideload deploy --imagepackage enc28j60-isu0-int5.imagepackage`

- lan-enc28j60 패키지 로드 확인
  
  `azsphere device image list-installed`
   ```
   Installed images:
   --> lan-enc28j60-is
      --> Image type:   Board configuration
      --> Component ID: 40617f6c-2bcc-4335-bdd8-e24a8fde61a8
      --> Image ID:     ba11ad7d-7315-4f0c-a8bf-1bcc567bf465
   --> gdbserver
      --> Image type:   Application
      --> Component ID: 8548b129-b16f-4f84-8dbe-d2c847862e78
      --> Image ID:     2eac78bb-c68c-4aa3-9849-9c82d65d9406
   ```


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
* <kbd>**F5**</kbd>키를 누르거나, 선택된 **GDB Debugger (HLCore)** 버튼을 클릭하여 디버그 시작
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

### 환경 설정

>아래에서 설정하는 경로는 `Visual Studio용 Azure Sphere SDK`를 사용할 때 기준이다.

`파일 - 기본 설정 - 설정` 또는, 단축키 <kbd>**Ctrl**</kbd>+<kbd>**,**</kbd>를 입력하여 **settings.json** 오픈

>UI 설정 화면으로 열릴 경우, 우측 상단의 `설정 열기(JSON)`을 클릭하여 파일을 오픈한다.

CMake와 Azure Sphere 경로 설정 추가


```
"cmake.cmakePath": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2019\\Community\\Common7\\IDE\\CommonExtensions\\Microsoft\\CMake\\CMake\\bin\\cmake.exe",
"cmake.configureSettings": {
   "CMAKE_MAKE_PROGRAM": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2019\\Community\\Common7\\IDE\\CommonExtensions\\Microsoft\\CMake\\Ninja\\ninja.exe",
},
"AzureSphere.ArmGnuPath": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2019\\Community\\Linux\\gcc_arm\\bin",
"AzureSphere.SdkPath": "C:\\Program Files (x86)\\Microsoft Azure Sphere SDK",
```

### 빌드 및 실행

* <kbd>**F7**</kbd>키를 눌러 빌드
* <kbd>**F5**</kbd>키를 눌러 프로젝트 디버그
  * 어플리케이션 빌드
  * 이미지 패키지 생성
  * 보드에 배포
