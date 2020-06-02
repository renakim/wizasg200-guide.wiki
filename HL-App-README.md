
# High-level App: AzureIoT

* App name: HLApp_AzureIoT_WIZASG200

WIZASG(Azure Sphere Guardian) 2 port ethernet module Application

>어플리케이션을 실행하기 전에 Azure Sphere 개발환경 설정이 선행되어야 합니다.
>* [Setup Azure Sphere using CLI](https://github.com/Wiznet-OpenHardware/AzureSphereDev#setup-azure-sphere)


어플리케이션은 다음의 동작들을 수행합니다.
* 네트워크(Ethernet 0,1 and WiFi) 초기화
* Azure DPS를 통해 IoT Hub 또는 IoT Central로 인증 및 연결
* RT Core와 메일박스를 통한 intercore 통신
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