
- [5. Azure Sphere 개발환경 설정](#5-azure-sphere-개발환경-설정)
  - [개발 환경](#개발-환경)
  - [Azure Sphere SDK 설치](#azure-sphere-sdk-설치)
- [6. 디바이스 설정](#6-디바이스-설정)
  - [계정 설정](#계정-설정)
  - [테넌트 설정](#테넌트-설정)
  - [디바이스 클레임](#디바이스-클레임)
  - [디바이스 설정](#디바이스-설정)
  - [이더넷 사용 설정 (Public ethernet)](#이더넷-사용-설정-public-ethernet)
- [7. 어플리케이션 실행](#7-어플리케이션-실행)
  - [Real-time App: W5500 SPI BareMetal](#real-time-app-w5500-spi-baremetal)
  - [High-level App: AzureIoT](#high-level-app-azureiot)

----

# 5. Azure Sphere 개발환경 설정

먼저 Azure Sphere 개발 환경을 설정해야 합니다.

## 개발 환경

* Windows 10 (1주년 업데이트 이상)
  * Visual Studio Enterprise, Professional 또는 Community 2019 버전
  * Visual Studio Code
* Linux 기반 PC
  * Visual Studio Code


## Azure Sphere SDK 설치

Azure Sphere SDK를 다운로드 후 설치합니다.

* [Download Azure Sphere SDK](https://aka.ms/AzureSphereSDKDownload)


SDK를 설치한 후 사용하는 개발 옵션에 따라 확장을 설치합니다.

- [Azure Sphere SDK에 대한 Visual Studio 확장 설치](https://docs.microsoft.com/ko-kr/azure-sphere/install/development-environment-windows#develop-with-visual-studio)
- [Azure Sphere SDK에 대한 Visual Studio Code 확장 설치](https://docs.microsoft.com/ko-kr/azure-sphere/install/development-environment-windows#install-the-visual-studio-code-extension-for-the-azure-sphere-sdk)



# 6. 디바이스 설정

Azure Sphere CLI 기반 유틸리티를 사용하여 디바이스를 설정합니다.

>Azure Sphere SDK를 설치하면 Azure Sphere command line 유틸리티를 사용할 수 있습니다. (azsphere.exe)

azsphere.exe는 Azure Sphere의 컴포넌트들을 관리하는 명령을 지원합니다.

상세 내용은 아래의 링크를 참조합니다.

* [[MS] azsphere command-line 유틸리티](https://docs.microsoft.com/ko-kr/azure-sphere/reference/overview)




커맨드에 대한 추가 옵션을 확인할 때는 **-?** 옵션을 사용합니다. 

```
C:\>azsphere -?
Azure Sphere Utility version 20.4.7.42974
Copyright (C) Microsoft Corporation. All rights reserved.

    Azure Sphere command line tool: azsphere

Required Parameters:
    <Operation>
        dev, device              - Manage devices.
        dg, device-group         - Manage device groups in your Azure Sphere tenant.
        get-support-data         - Gather diagnostic data about your system, cloud and device configurations.
        hwd, hardware-definition - Manage hardware definitions.
        img, image               - Manage images in your Azure Sphere tenant.
        pkg, image-package       - Manage image packaging.
        login                    - Log in to the Azure Sphere Security Service.
        logout                   - Log out from the Azure Sphere Security Service.
        prd, product             - Manage products in your Azure Sphere tenant.
        register-user            - Register a new user to the Azure Sphere Security Service.
        role                     - Manage Azure Sphere roles.
        show-user                - Show information about the logged in Azure Sphere user.
        show-version             - Show the version of the Azure Sphere tools.
        tenant                   - Manage Azure Sphere tenants.

Optional Parameters:
    -?, --help    - Show help information.
    -v, --verbose - Show additional information.
```

## 계정 설정

Azure Sphere Security Service에 계정을 설정합니다. 기존 MS 계정을 사용할 수 있습니다.

- `azsphere login` command를 이용해 로그인합니다.
- 현재 환경에서 처음 로그인하는 계정이라면, `--newuser` 옵션을 사용하여 계정을 추가해야 합니다.
  - `azsphere login --newuser <MS account>`

계정이 없다면 가입하거나 도메인 관리자에게 계정 추가를 요청할 수 있습니다.


## 테넌트 설정

테넌트는 RBAC(Role Based Access Control, 역할 기반 액세스 제어) 기반으로 제어됩니다.

로그인 된 계정에 부여된 Role이 있는 경우 테넌트를 조회할 수 있습니다.


### Role을 부여받은 계정인 경우

로그인 된 계정에 부여된 Role이 있는 경우 테넌트를 조회할 수 있습니다.

- tenant 리스트 확인: `azsphere tenant list`

테넌트가 여러 개일 경우 사용할 테넌트를 선택합니다.

- tenant 선택: `azsphere tenant select -i <tenantid>`

- 선택된 tenant 확인: `azsphere tenant show-selected`


### 테넌트 직접 생성

Role을 부여받지 않았고 기존 **테넌트가 없는 경우**, 생성합니다.

- Azure Sphere Tenant 생성: `azsphere tenant create -n <tenant name>`
- `azsphere tenant select -i <tenant id>` 로 Azure Sphere tenant 선택


- 테넌트를 새로 만들지 않고 기존 테넌트를 사용하고자 할 경우, 테넌트 관리자(Administrator)에게 권한을 요청합니다.


## 디바이스 클레임

><Important> 올바른 Azure Sphere 테넌트가 선택되었는지 확인합니다.디바이스는 한 번만 클레임할 수 있으며 한번 클레임되면 디바이스를 다른 테넌트로 이동할 수 없습니다.

- `azsphere device claim`을 통해 **현재 선택된 tenant에 디바이스를 클레임**합니다.
- 디바이스 클레임은 초기 한번만 진행하며, 클레임 이후에는 다른 tenant로 이동할 수 없습니다.


## 디바이스 설정


### 디바이스 recover (필요한 경우)

- `azsphere device recover`로 최적의 Azure Sphere OS 버전으로 디바이스를 복구합니다.
- `azsphere device show-os-version` 명령으로 현재 연결된 디바이스의 OS 버전을 확인할 수 있습니다.

### WiFi 설정

- WiFi 설정 및 연결

  `azsphere device wifi add --ssid <yourSSID> --psk <yourNetworkKey>`
   
   - 보안설정이 없는 Wi-Fi 네트워크 연결에서는 --psk 옵션 생략
   - SSID 나 패스워드에 스페이스가 있는 경우 " " 로 처리  e.g. --ssid "My AP"

-  Wi-Fi 상태 확인
   
   `azsphere device wifi show-status`


### Development 모드 설정

- Azure Sphere 개발보드를 PC에 연결하고 Azure Sphere utility 에서 디바이스를 디버그 모드로 전환합니다.
- 이 때 OTA 기능은 비활성화 됩니다.
  - `azsphere device enable-development`
- RT App을 디버깅 하려면 `--enablertcoredebugging` (또는 `-r`) 옵션을 추가로 입력합니다.
  - `azsphere device enable-development --enablertcoredebugging`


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



# 7. 어플리케이션 실행

>어플리케이션을 실행하기 전에 Azure Sphere 개발환경 설정이 선행되어야 합니다.

## Real-time App: W5500 SPI BareMetal

* App name: RTApp_W5500_SPI_BareMetal_WIZASG200

RT App은 다음의 동작들을 수행합니다.
* WIZnet W5500 SPI 제어
  * TCP Server
  * DHCP Server
  * SNTP Server
* HL Core와 inter-core 통신 수행
  * W5500 SPI로부터 수신된 데이터를 HL Core로 전송

----

## High-level App: AzureIoT

* App name: HLApp_AzureIoT_WIZASG200

HL App은 다음의 동작들을 수행합니다.
* 네트워크(Ethernet 0,1 and WiFi) 초기화
* Azure DPS를 통해 IoT Hub 또는 IoT Central로 인증 및 연결
* RT Core와 inter-core 통신 수행
  * RT Core로부터 데이터를 수신하여 연결된 Azure hub로 전송


HL App을 빌드하고 실행하기 전에 사용자 환경에 맞는 설정이 선행되어야 합니다.
* 연동 Cloud 설정
* app_manifest.json 설정

----

### IoT Hub 사용

다음 문서를 따라 Azure Sphere에 대한 IoT Hub 설정을 진행합니다.

* [Azure Sphere에 대해 Azure IoT Hub 설정](https://docs.microsoft.com/ko-kr/azure-sphere/app-development/setup-iot-hub)


### app_manifest.json 설정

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


### Run with Visual Studio

#### Open project

* 파일 -> 열기 -> 폴더 -> 프로젝트 폴더(WIZASG200_HLApp_AzureIoT) 선택

또는,
* 파일 -> 열기 -> CMake -> 프로젝트 폴더 내 CMakeLists.txt 파일 선택 

![](https://github.com/renakim/wizasg200-guide/blob/master/images/asg200-hlapp-config.png)


#### Build and run

* 상단 메뉴 아래의 `시작 항목 선택`에서 **GDB Debugger (HLCore)**를 선택합니다.

![](https://github.com/renakim/wizasg200-guide/blob/master/images/asg200-hlapp-select_item.png)

* 메뉴 - 빌드 - 모두 빌드를 클릭하여 프로젝트를 빌드합니다.
  * 또는 단축키 <kbd>**Ctrl**</kbd>+<kbd>**Shift**</kbd>+<kbd>**b**</kbd>를 입력합니다.

![](https://github.com/renakim/wizasg200-guide/blob/master/images/asg200-hlapp-build.png)


* 선택된 **GDB Debugger (HLCore)** 버튼을 클릭하여 디버그를 시작합니다.
  * 또는 단축키 <kbd>**F5**</kbd>를 입력합니다.

![](https://github.com/renakim/wizasg200-guide/blob/master/images/asg200-hlapp-start.png)


  * 어플리케이션 빌드
  * 이미지 패키지 생성
  * 디바이스에 이미지 패키지 배포 및 시작


### Run with VSCode

#### Open project

프로젝트 폴더(WIZASG200_HLApp_AzureIoT)를 오픈합니다.

#### 빌드 및 실행

* <kbd>**F7**</kbd>키를 눌러 빌드
* <kbd>**F5**</kbd>키를 눌러 프로젝트 디버그
  * 어플리케이션 빌드
  * 이미지 패키지 생성
  * 디바이스에 이미지 패키지 배포 및 시작
