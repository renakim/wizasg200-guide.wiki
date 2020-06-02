
- [Azure Sphere 개발환경 설정](#azure-sphere-개발환경-설정)
  - [개발 환경](#개발-환경)
  - [Azure Sphere SDK 설치](#azure-sphere-sdk-설치)
- [Azure Sphere CLI 기반 설정](#azure-sphere-cli-기반-설정)
  - [계정 설정](#계정-설정)
  - [테넌트 설정](#테넌트-설정)
  - [디바이스 클레임](#디바이스-클레임)
  - [디바이스 설정](#디바이스-설정)

----

# Azure Sphere 개발환경 설정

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



# Azure Sphere CLI 기반 설정

Azure Sphere SDK를 설치하면 Azure Sphere command line 유틸리티를 사용할 수 있습니다. (azsphere.exe)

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

- Azure Sphere 개발보드를 PC에 연결하고 Azure Sphere utility 에서 디바이스를 디버그 모드로 전환 (OTA는 비활성화됨)    
  - `azsphere device enable-development`


