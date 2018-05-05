# Abstract
OkeyDokey는 블록체인 기술을 적용한 스마트도어록 시스템입니다. OkeyDokey의 스마트도어록을 통해 디지털 결제관리부터 문을 열어주는 일련의 과정이 안전하고 편리하게 이루어집니다. 

OkeyDokey는 기존의 숙박/임대 과정에서 발생하는 불편함을 해소하고, 효율적인 운영을 위한 방법을 제공하여, 임대산업의 생산성을 향상시키고자 하는 목표가 있습니다. OkeyDokey의 스마트도어록이 바로 그 열쇠입니다. 스마트도어록은 숙박/임대 계약과 비용 결제, 게스트 확인은 물론 게스트에게 자동으로 문을 열어주는 전체 과정을 관리하는 블록체인 기반의 IoT 기술입니다. OkeyDokey는 숙박/임대 과정에서 발생하는 디지털 및 물리적 운영 복잡성과 비용을 줄임으로써 고객에게 가치를 제공합니다. 이 백서는 OkeyDokey의 스마트도어록을 통해 자산을 공유하는 보다 생산적인 방법에 대해 자세히 설명하고자 합니다. 

# Contents
* [모티브](#모티브)
* [OkeyDokey 가치 제안](#OkeyDokey-가치-제안)
  * [호스트와 게스트를 위한 제안](#호스트와-게스트를-위한-제안)
  * [온라인 판매 채널을 위한 제안](#온라인-판매-채널을-위한-제안)
  * [건설사 및 개발자를 위한 제안](#건설사-및-개발자를-위한-제안)
* [기술 개요](#기술-개요)
  * [분산형 애플리케이션](#분산형-애플리케이션)
  * [스마트 컨트랙트](#스마트-컨트랙트)
  * [분산형 데이터베이스](#분산형-데이터베이스)
  * [IoT 연계](#IoT-연계)
  * [IoT 기기 보안](#IoT-기기-보안)
* [OkeyDokey 기능](#OkeyDokey-기능)
  * [접근 관리 기능](#접근-관리-기능)
  * [디지털 마켓 플레이스 통합](#디지털-마켓-플레이스-통합)
  * [P2P 마켓 플레이스 DApp](#P2P-마켓-플레이스-DApp)
  * [OkeyDokey 지갑](#OkeyDokey-지갑)
* [로드맵 및 연혁](#로드맵-및-연혁)
* [팀 및 고문](#팀-및-고문)
* [ICO 및 토큰 배포](#ICO-및-토큰-배포)
* [법적고려사항](#법적고려사항)

# 모티브
우리는 지금 유형 자산의 세계에서 살아가고 있습니다. 집, 사무실, 호텔 등의 공간은 물론 자동차, 비행기 등의 교통수단까지 우리가 사용하는 유형 자산은 믿기 어려울 정도로 많습니다. 그러나 이러한 자산이 항상 사용되는 것은 아니기 때문에 유휴 자산은 어디에나 있습니다. 예를 들어 개인 소유 차량은 하루 중 4%만이 사용되며, 택시는 하루 중 50%만이 사용됩니다. 사무실 공간은 하루에 20%만 운영됩니다. 주차 된 자동차에서부터 숙박 시설, 사무실, 창고 등에 이르기까지 미활용되고 있는 유휴 자산을 효율적으로 활용할 수 있다면 그 가치는 무궁무진하다고 할 수 있습니다.

이러한 유휴 자산을 활용할 수 있게 하는 것이 바로 공유경제입니다. 지난 10년간 공유경제의 확산에 따른 많은 변화가 일어났습니다. 대표적인 예는 사람들이 인터넷 및 모바일을 사용하여 다른 사람이 제공하는 제품 및 자원에 접근하는 것입니다. 

현재 임대/숙박 산업에서 공유경제를 이용한 하우스 렌탈 분야(P2P임대)는 전세계 시장 규모 약 1,000억 달러에 달하며, 1700억 달러가 넘게 성장할 것으로 예상되고 있습니다. 이는 현재 시장 규모가 4520억 달러인 호텔 산업 다음으로 큰 비중을 차지하는 수치입니다. P2P 임대 시장의 연평균 성장률(CAGR)은 2025년까지 31%로 예측되고 있습니다. [1].

OkeyDokey는 이러한 공유경제 산업분야에 새로운 기능과 응용 프로그램을 적용하여 가치를 부여합니다. 사물인터넷(IoT)과 블록체인 (blockchain)[2-3]과 같은 기술 개념을 적용한 OkeyDokey의 스마트 도어록이 특별한 이유가 여기에 있습니다. 스마트 도어록은 블록체인 기반의 스마트 컨트랙트를 기존의 디지털 마켓 플레이스와 연결시켜, peer to peer 임대 거래를 안전하고 편리하게 할 수 있게 합니다. 또한 원하는 시간에 원하는 사람의 출입이 가능하도록 자동으로 문을 열어주는 출입 프로세스를 통해 사용자의 입장에서 서비스의 품질을 개선함은 물론, 운영자 입장에서 생산성을 높이고, 운영 시에 발생하는 불필요한 비용을 줄일 수 있습니다. 또한 새로운 응용 프로그램의 적용을 통해 다양한 확장성을 부여합니다.

#### 현재의 숙박산업 형태
현재 임대/숙박산업에서 디지털 마켓플레이스 서비스 제공업체들은 호스트와 게스트 사이에 위치합니다. 업체들은 잘 설계된 인터페이스를 통해 게스트가 공간을 검색하고 예약할 수 있는 환경을 제공합니다. 그러나 실제로 임대/숙박 서비스를 제공하는 것은 호스트 입장에서 더 많은 관리를 필요로 합니다. 단기 렌탈 산업을 예로 들면, 여러 부킹채널을 통해 수집된 예약이 중복되지 않도록 검토하여야 하며, 게스트의 신원확인, 출입 허가를 위한 체크인-체크아웃 관리까지 이루어 져야합니다. 물론 이러한 관리는 현재 수동적으로 이루어지고 있으며, 추가적인 시간과 비용을 필요로 합니다.

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/gotomarket.png)

OkeyDokey는 임대/숙박 관리에 필요한 여러 서비스를 블록체인 및 IoT 구현을 통해 자동화 시켜줍니다. 블록체인과 스마트도어록 기술을 통합하여 사용자의 신분과 보안을 처리하고, 출입문을 제어합니다. 자동화된 결제, 멀티채널 예약관리, 출입관리프로세스를 통해 호스트와 게스트 모두가 안전하고 편리하게 사용할 수 있습니다. OkeyDokey를 통해 임대/숙박산업의 운영 및 이용이 효율적으로 가능하며, 경제적 측면에서도 유리한 최적의 프로세스가 구현됩니다.

#OkeyDokey 가치 제안
OkeyDokey는 스마트도어록을 통해 블록체인 기반의 안전한 디지털 거래가 가능한 시스템을 제공합니다. 게스트가 원하는 임대/숙박에 대해 예약 및 결제를 완료하면, 블록체인에 연결된 스마트 도어록이 확인을 하고, 자동으로 지정된 시간 동안 게스트에게 접근 권한을 부여합니다. 이 프로세스는 크게 1) 스마트 컨트랙트를 활용한 결제 2) 다중 채널로부터의 예약정보 수신 및 관리 3) 스마트 도어록을 이용한 게스트 접근권한 부여로 구분할 수 있습니다. 모든 프로세스는 블록체인의 분산 네트워크를 활용하여 안전하게 이루어지며, 사용자의 편의와 비용 절감을 위해 자동화·간소화 된 솔루션으로 제공됩니다. OkeyDokey 솔루션은 블록체인 네트워크를 통해 모든 거래내용이 보호되기 때문에 해킹은 기본적으로 불가능합니다.

이제 임대/숙박을 원하는 호스트는 OkeyDokey의 스마트 도어록을 통해 예약, 지불 및 출입 제어를 관리하는 복잡함으로부터 벗어날 수 있습니다. 또한 게스트도 안전하고 편리하게 원하는 장소를 이용할 수 있습니다. 모두에게 편리하며, 운영자 입장에서 관리비용을 최소화할 수 있는 OkeyDokey 스마트 잠금 시스템의 전망과 투자 수익 (ROI)이 매우 명확한 이유입니다. OkeyDokey는 안전하고 번거로움이 없는 최적화 된 프로세스와 비용효율적인 솔루션 제공을 통해 고객 가치를 실현합니다.

## 호스트와 게스트를 위한 제안

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/systemoverview2.png)

#### 호스트를 위한 최적의 관리 시스템
OkeyDokey는 편리한 예약 및 관리 시스템을 호스트에게 제공합니다. OkeyDokey의 스마트 도어록은 블록체인 네트워크를 통해 자동으로 예약 정보와 결제 정보를 받게 되고, 확인된 게스트에게 문을 열어줍니다. 이를 통해 기존의 예약-결제-확인-체크인-체크아웃과정을 획기적으로 간소화시킬 수 있습니다.  또한 여러 경로의 판매채널을 통해 호스트들도 OkeyDokey를 이용하여 예약 및 결제 내역을 관리하고 자동으로 동기화 할 수 있습니다. OkeyDokey의 스마트 컨트랙트 정보는 블록체인의 공유 원장을 통해 관리되므로 여러 경로의 판매채널 운영에 따른 이중 예약 문제에 대해 걱정할 필요가 없습니다.

#### 게스트를 위한 간편한 출입 시스템
지금까지 게스트는 렌탈한 장소의 문을 열기 위해서 주인을 만나거나, 매트 아래에 숨겨둔 열쇠를 찾거나, 기존 디지털 도어록의 비밀번호를 외워야만 했습니다. OkeyDokey를 사용하면 이 모든 과정이 불필요해집니다. 게스트가 OkeyDokey에 연결된 디지털 마켓 플랫폼을 통해 비용을 지불함과 동시에 OkeyDokey는 OkeyDokey DApp의 블록체인을 통해 해당 예약 거래를 자동으로 동기화합니다. 게스트는 열쇠 분실이나 비밀번호를 외워야 하는 불편함없이 비용을 지불한 시간동안 OkeyDokey DApp을 사용하여 문을 열 수 있습니다.

## 온라인 판매 채널을 위한 제안
OkeyDokey는 기존의 판매채널에 적용할 수 있는 OkeyDokey의 스마트 컨트랙트가 통합된 API를 제공합니다. OkeyDokey의 스마트 도어록을 사용하는 호스트는 여러 채널에 동시에 숙박/임대 정보를 게시하고, 블록체인 네트워크를 통해 예약 정보를 자동으로 동기화 할 수 있게 됩니다.

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/integrat.png)

#### 고객에게 부가가치를 부여합니다.
온라인 판매채널은 OkeyDokey 기술을 사용하여 브랜드 이미지를 높일 수 있습니다. 대부분의 호스트는 보유한 시설의 임대를 위해 다양한 판매채널에 동시에 게시합니다. OkeyDokey의 블록체인 기반 스마트 도어록을 사용하면, 온라인 판매채널은 기존의 단순 예약·결제 기능을 넘어서서 호스트에게 스마트 컨트랙트를 활용한 자동화된 운영 및 관리 시스템을 제공할 수 있습니다. 호스트는 다양한 판매채널을 통해 유입되는 예약 및 결제 정보를 자동적으로 확인할 수 있으며, 게스트의 출입까지 효율적으로 처리 할 수 ​​있습니다.

#### BPI : 비즈니스 프로세스 상호 운용성
OkeyDokey의 블록체인 기술은 복잡한 인프라가 필요없이도 상호 운용이 가능 합니다. OkeyDokey의 블록체인 공유 원장을 통해 다양한 판매채널 사업자는 예약 인증정보를 서로 공유 할 수 있습니다. 인증정보의 상호 윤용을 통해 운영자는 OkeyDokey를 다양한 사업 분야로 확장하여 활용할 수 있습니다.

## 건설 회사 및 개발자를 위한 제안
OkeyDokey 스마트 연결된 도어록은 모든 유형의 문에 설치가 가능하도록 설계되었습니다. 건설 회사와 개발자는 OkeyDokey의 블록체인 기반 스마트 도어록을 사용함으로서 자신의 브랜드 가치를 높일 수 있으며, 고객에게 편리하고 안전한 출입관리 시스템을 제공 할 수 있습니다.

# 기술 개요

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/systemarch.png)

## 분산형 애플리케이션
OkeyDokey의 애플리케이션은 호스트나 게스트의 사용을 위한 프론트엔드와 스마트 컨트랙트 정보처리 및 관리를 위한 백엔드, 2개의 분산된 구조로 이루어져 있습니다.  

블록체인인 이더리움 네트워크에 연결되는 분산된 구조의 어플리케이션은 이더리움 노드를 사용자 측에서 운영(로컬 노드)하거나 공용 이더리움 노드에 연결해야합니다. 하지만 로컬 노드의 경우, 운영에 있어서 심각한 장애가 발생할 수 있습니다. 예를 들면, 스마트 기기로 간단한 상호 작용 (예:'문 열림'명령 전송)을 시도하더라도 휴대 기기에 몇 기가바이트의 블록 헤더를 다운로드해야 하는 무리가 따르기 때문입니다. 따라서 OkeyDokey의 응용 프로그램은 이더리움 메인 넷과 통신하기 위해 공용 이더리움 노드에 연결됩니다.

OkeyDokey 팀은 이더리움의 공식 미스트 클라이언트 및 기타 라이트 클라이언트의 개발 진행 상황을 면밀히 관찰하고 있습니다. 완벽하게 독립형의 라이트 이더리움 클라이언트를 통합하는 것이 가능해지면 OkeyDokey는 로컬노드에서 DApps를 실행할 수 있는 옵션을 제공할 예정입니다. 

공용 노드의 경우, 사용자의 개인키 값을 중앙 집중식 공개 노드에 전달해야 하기 때문에 보안에 취약해 보일 수 있습니다. 그러나 거래가 이루어지기 위해서는 “서명”이라는 절차가 남아있습니다. Okeydokey 팀은 OkeyDokey DApp과 함께 Javascript 라이브러리 인 OKDKjs를 출시 할 예정입니다.

OKDKjs를 통해 사용자는 공용 노드에 의존하지 않고 이더리움 Web3 라이브러리의 모든 기능에 액세스하여 토큰을 거래하거나 계약에 서명할 수 있습니다. Okeydokey 팀은 Javascript 시스템 스택을 활용하기 위해 Facebook의 React Native Framework을 이용한 모바일 클라이언트를 구현할 예정입니다. 

## 스마트 컨트랙트

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/smartcontracts.png)

블록체인을 활용한 스마트 컨트랙트는 효율성을 향상시킬 수 있을 뿐만 아니라, 해킹 위험으로부터 자유롭게 P2P (peer-to-peer) 거래를 가능하게 합니다. 스마트 컨트랙트는 트리거링 이벤트가 발생하면 기능을 수행하도록 자동 실행됩니다. 블록체인은 분산 네트워크의 형태로 운영되기 때문에 스마트 컨트랙트의 안전한 거래를 보장합니다. 이러한 스마트 컨트랙트의 활용은 자율적인 거래의 대담한 진화를 보여줍니다.

만약 스마트 컨트랙트가 A와 B간에 이루어지고, 블록체인에 계약 정보가 입력되면 비용은 자동적으로 A의 월렛 주소에서 B의 월렛 주소로 지불됩니다. 기존의 방식처럼 예약에 따른 비용 지불 및 확인에 제3자 지불 프로세서 또는 중개자가 필요하지 않습니다. 지불은 게스트의 월렛에서 호스트의 월렛으로 직접 이동합니다.

A의 집에 스마트 컨트랙트이 적용된 스마트 잠금 장치가 장착되어 있고 B가 A의 집을 임대하려고 한다고 가정해 봅니다. B는 스마트 컨트랙트에 서명하여 거래를 완료하고 A의 스마트 잠금 장치로 송금합니다. B가 출입을 요청하면 블록체인을 통해 자동으로 확인되어 거래의 진위 여부를 확인합니다. 인증이 승인되면 문이 열립니다.

스마트 컨트랙트는 이미 컴퓨터 코드에 법적 규정이 포함되어 있으므로, 법적 효력이 있는 계약이 자동으로 성립되게 됩니다. 계약을 통해 추가 예약이 허용되지 않으므로 중복 트랜잭션에 대한 보호 기능도 제공됩니다. 스마트 컨트랙트는 기존의 계약 과정에서 발생할 수 있는 수동 오류와 이중 예약의 위험성이 없기 때문에 보다 효율적인 운영을 가능하게 합니다.

## 분산된 데이터베이스
#### 스마트 컨트랙트 데이터베이스
컨트랙트 기반의 소프트웨어는 기존 객체 지향 소프트웨어에 비해 복잡한 구조를 띄고 있으며, 컨트랙트가 기존 클래스와 유사하지 않기 때문에 초기설정 및 저장은 비쌀 수 밖에 없습니다. 그 이유로 OkeyDokey의 스마트 컨트랙트는 repository pattern이라는 기법을 사용합니다. 이 기법은 한 코드 파일이 블루프린트가 돼서 한 개체에 상응하는 것이 아니라 저장소 역할을 해서 여러 개체를 담고 있는 형식을 의미합니다.  

#### Swarm 데이터베이스
데이터 저장을 위한 또 다른 옵션은 분산 파일 시스템입니다. OkeyDokey는 이더리움의 Swarm을 EVM에 비해 큰 데이터를 저장하고 처리하는 수단으로 사용합니다. 현재 Swarm은 아직 베타 단계에 있으며 파일 암호화 또는 데이터 삭제를 허용하지 않기 때문에, OkeyDokey 네트워크는 Swarm 네트워크에만 이미지를 저장합니다. 해시 이미지(또는 bzz주소)는 제공되는 Web3 라이브러리를 사용하여 클라이언트가 가져 오기 위해 스마트 컨트랙트에 바이트 문자열로 저장됩니다.

## IoT 연계
OkeyDokey 플랫폼은 스마트 장치의 확장성을 고려하여 설계되었습니다. OkeyDokey는 타사 개발자가 OkeyDokey 플랫폼을 활용할 수 있도록 Javascript 라이브러리를 제공합니다. 스마트 장치 생산자는 OkeyDokey의 스마트 컨트랙트에 대해 고려할 필요가 없으며, OKDKjs를 통한 Javascript 인터페이스에 대한 액세스만으로도 플랫폼을 활용할 수 있습니다.

스마트 장치를 연계하여 활성화하는 과정은 두 단계로 이루어집니다. 사용자는 먼저 장치를 사용자의 공용 주소로 등록하여야 합니다. 그 후에 각 장치에 할당 된 여러 기능을 활성화 할 수 있습니다. OkeyDokey 스마트 도어록의 일반적인 등록 과정은 다음과 같습니다.

새로운 스마트 도어록을 사용하기 위해 우선 사용자는 장치를 로컬 무선 네트워크에 연결합니다. 네트워크에 연결이 되면 장치 구성 페이지에서 자신의 공용 주소를 등록합니다. 주소 등록과 동시에 장치의 새로운 소유자로 인식이 되며, 스마트 도어록을 통해 이더리움 블록체인을 활용한 스마트 계약을 수행 할 수 있습니다.

등록 프로세스가 끝나면 소유자는 게스트에게 도어록 접근 권한을 부여 할 수 있습니다. 게스트가 스마트 계약을 통해 예약/결제를 완료하면 OkeyDokey 스마트 도어록으로 정보가 전송됩니다.

계약을 완료한 게스트는 "문 열림" 조작을 수행 할 수 있습니다. DApp을 통해 "open"을 누르면 DApp 클라이언트에서 스마트 도어록의 이더리움 네트워크로 명령이 전송됩니다. 이 명령은 devis2p 이더리움 표준의 메시징 프로토콜 부분 인 Whisper 프로토콜을 따릅니다. 스마트 도어록이 Whisper 명령을 받으면 보낸 사람의 주소를 스마트 계약에 따라 확인하고, 문이 열리게 됩니다. 이 모든 프로세스는 적은 수수료만으로 운영이 가능합니다.

## IoT 장치 보안
IoT 장치를 통해 발생할 수 있는 문제는 다음과 같습니다.

* 장치 연결 보안
* 개별 장비 신원정보에 대한 오류
* 디바이스 로컬 해킹
* 디바이스 해킹 및 출력 데이터 스푸핑
* 기기 물리적 파손 및 악성코드 조작
* 해킹이 된 연결 장치를 통해 허브로 정보가 수집되는 경우

IoT 장비를 이용한 접근 제어를 통해 물리적 자산을 보호할 수 있지만 장비가 연결된 네트워크는 해킹의 위험에 노출되어 있다는 치명적인 단점이 있습니다. OkeyDokey는 해킹이 거의 불가능한 블록체인 분산 원장 시스템 위에 구축 된 스마트 계약을 통해 스마트 잠금 및 접근 제어 장치를 조작합니다. 중앙 집중식 IoT 네트워크와 달리 블록체인은 분산되어 있으며 단일 실패 지점이 없습니다.  따라서 블록체인 네트워크에 대한 해킹은 엄청난 양의 컴퓨팅 능력과 이에 따른 막대한 경제적 손실을 발생 시키므로, 그 누구도 시도할 생각조차 못할 것입니다.

#### 장치 펌웨어 해싱
장치 펌웨어는 지속적으로 블록체인에 해싱 될 수 있습니다. 만약 악성 코드가 펌웨어 코드를 변경하려고 시도한다면 해시 오류가 즉각 장치 소유자에게 보고됩니다. 이것은 우리 몸에서 바이러스에 반응하는 면역 체계와 같은 개념입니다.

#### 거래 확인
각각의 거래는 개인 키로 서명 된 다중 서명 스마트 계약을 통해 이루어지며, 블록체인의 암호화 된 블록의 일부가 됩니다. 예를 들어 사용자가 문을 열기 위해서는 스마트 도어록을 통해 자신의 개인 키로 스마트 계약에 서명해야 합니다. 이때 블록체인은 사용자의 개인 키가 스마트 계약서에 서명 된 개인 키와 일치하는지 거래 내역을 확인한 후에 문을 열어주게 됩니다.

#### 장치 평판 시스템
각 장치에는 공개 주소가 있습니다. 암호화 인증 및 평판 알고리즘은 장치 내부에서 암호화되며, 장치가 검사 된 후에 블록체인에서 고유한 ID가 부여됩니다 

# OkeyDokey 기능
## 접근 관리 기능
OkeyDokey는 게스트에게 이용이 편한 어플리케이션을, 호스트에게는 접근 관리를 편리하게 할 수 있는 솔루션을 제공합니다. OkeyDokey 솔루션은 사용자가 스마트 도어락을 직접 설정하여 사용할 수 있는 유연한 구조이기 때문에 아래와 같은 다양한 활용이 가능합니다. 

* 필요에 따라 문/사용자를 추가 및 삭제하는 기본 관리 시스템
* 단기임대 게스트를 위한 예약 및 지불 관리 시스템
* 사용자의 접근 권한 설정
* 확인 및 보고 ; 
  * 개별 문 목록
  * 사용자의 신원 확인
  * 바닥, 건물, 블록, 구역 등에 설치된 문
  * 사용자가 관리하는 스마트 도어록의 문 열림/닫힘 확인
  * 소프트웨어 운영과 관련된 모든 현황
* 관리자를 위한 다양한 단계 (대형 건물 관리자의 경우)

#### 단기 임대 게스트를 위한 예약 및 지불 관리
OkeyDokey 스마트 도어록을 통해 호스트는 OkeyDokey 시스템을 활용할 수 있습니다. 이 시스템을 통해 호스트는 자신의 임대공간 정보를 OkeyDokey 제휴 파트너 채널에 등록 할 수 있습니다. 게스트가 OkeyDokey 제휴 파트너 채널을 통해 단기 임대를 위한 예약 및 결제를 완료하면 스마트 계약 정보가 블록체인 네트워크에 배포됩니다. OkeyDokey 스마트 도어록은 블록체인에서 제공하는 예약 및 지불 정보를 자동으로 수집하고 동기화합니다. 블록체인에 의한 계약 확인이 이루어지면 게스트에게 문을 열 수 있는 권한을 부여합니다.

#### 접근 설정 관리
OkeyDokey 스마트 도어록은 다양한 숙박/임대 방식과 상황별로 적용할 수 있도록 다양한 설정 매개 변수를 제공합니다.
* 게스트 이용 : 사용자에게 객실 번호, 체류 기간에 대한 액세스 권한을 부여
* 층 이용 : 사용자에게 층 번호, 유효 기간에 대한 액세스 권한을 부여
* 존 이용 : 사용자에게 건물 번호, 유효 기간에 대한 액세스 권한을 부여
* 시간 제어 : 특정 시간에만 사용자 액세스 권한을 부여. 일반적으로 실시간으로 접근권한을 부여하는 것으로로 컴퓨터에서 카드를 가져 와서 문 앞에 놓는 데 걸리는 시간을 고려하여야 함.
* 접근 제한 : 사용자의 개인 키가 분실 또는 해킹 된 것으로 보고 될 때 사용자에 대한 액세스를 차단하는 데 사용
* 이용 정지 : 특정 카드를 제시하면 모든 유효한 카드가 문에 접근하지 못하도록 비활성화. 다시 활성화하려면 특정 카드를 문에 다시 제시하여야 함.
* 단일 사용 : 사전에 게스트에게 발급 가능하지만 한 번만 사용가능함.
* 모든 접근 제한 : 특정 카드가 문에서 사용될 때 모든 유효한 게스트 카드가 문에 액세스하지 못하게 함.

#### 사용 예시
* 주택 : OkeyDokey를 사용하면 가족, 손님은 물론 개를 산책하는 사람까지도 프로파일을 작성하여 누가 언제 어디로 이동 했는지 확인할 수 있습니다. 또한 개인의 주택을 단기임대하기 원할 경우, 별도의 중개자를 거치지 않고서도 체크인 및 체크아웃 관리가 가능합니다.

* 호텔 서비스 : 숙박은 여행자에게 가장 중요한 문제 중 하나입니다. 양질의 숙박 시설은 단순한 방 이상을 의미합니다. OkeyDokey를 통해 호텔 업계는 전 세계 어디라도 규모와 거리에 상관없이 사업을 확장 할 수 있으며, 숙박의 질을 향상시킬 수 있습니다.

* 공동 작업 공간 : 공동 작업 공간을 사용하면서 하나의 열쇠를 이용하는 것은 매우 불편한 일이며, 비용적으로도 불리할 수 있습니다. OkeyDokey의 스마트 도어록 기술을 활용하면 공동 작업 공간의 자동화된 관리를 통해 고급스럽고 편리한 경험을 제공하면서 운영비를 줄일 수 있습니다.

## 디지털 마켓 플레이스 연계
OkeyDokey는 스마트 계약 라이브러리를 판매 채널에 통합할 수 있는 소프트웨어 모듈을 제공하며, 디지털 마켓 플레이스 등록 기능을 통해 동시에 여러 판매 채널에 숙박/임대 정보를 게시 할 수 있습니다. 호스트는 스마트 도어록을 통해 다중 채널을 통한 예약 및 지불을 관리하고, 자동으로 액세스 권한을 부여 할 수 있습니다.

#### 숙박시설 등록
OkeyDokey 스마트 도어록을 설치와 동시에 사용자는 OkeyDokey 시스템을 활용할 수 있습니다. 이를 통해 호스트는 임대 정보를 등록하고 OkeyDokey 제휴 채널에 임대 정보를 게시 할 수 있습니다.

#### 예약 및 결제 관리
게스트가 OkeyDokey 통합 판매 채널을 통해 스마트 컨트랙트를 체결하게 되면, 계약정보는 블록체인에 저장됩니다. 이 때 비용 지불은 OKEY 토큰을 사용하게 됩니다. 블록체인에 통합 된 판매 채널 간 거래 정보는 항상 공유되기 때문에 이중 예약은 원천적으로 불가능합니다. 추가적인 계약은 시스템 상으로 예약이 체결되지 않은 기간에만 이루어질 수 있습니다. 

이 메커니즘에 따라 이루어진 계약 정보는 자동으로 수집·동기화 되어 호스트가 사용자 인터페이스를 통해 확인 할 수 있습니다. 호스트는 OkeyDokey를 통해 이중예약의 걱정없이 다중 판매 채널을 통한 예약과 지불 관리가 가능하며, 별도의 열쇠나 카드키를 전달하지 않아도 게스트에게 적절한 시간에 문에 접근 권한까지 자동적으로 부여할 수 있습니다. 

#### 출입 관리
게스트가 문을 열기 위해서는 인증 과정을 거쳐야합니다. OkeyDokey의 블록체인 통합 스마트 도어록은 인증 된 게스트에게만 개방됩니다. OkeyDokey와 통합된 타사 판매 채널을 통해 예약이 이루어지면 블록체인 네트워크를 통해 게스트의 인증을 확인합니다. 게스트는 인증 및 거래내역이 확인 후에 스마트 도어록을 열 수 있습니다. 

## P2P 마켓 플레이스 DApp
공유경제는 모든 사람이 경제적 가치를 창출 할 수 있는 매우 강력한 아이디어입니다. OkeyDokey는 블록체인과 IoT를 통해 공유경제를 활성화 하는 디지털 명령을 통한 물리적 전환 작업을 제공합니다. OkeyDokey의 스마트 도어록은 예약과 결제, 블록체인을 통한 인증뿐만 아니라 문을 열어주는 물리적 전환 작업까지 수행합니다. 디지털 명령을 통한 물리적 작업을 통해 예약-결제-접근까지 자동화된 프로세스는 호스트와 게스트 모두에게 공유경제를 쉽게 활용 ​​할 수 있게 합니다.

#### 숙박시설 등록 설정
새로운 스마트 도어록을 등록하려면 먼저 도어록을 무선 네트워크에 연결하여 사용자 자신의 공개 주소를 도어록 설정 페이지에서 등록하여야 합니다. 주소가 등록되면 도어록에서 블록체인의 스마트 컨트랙트로 정보가 전송되어 사용자를 도어록의 새 소유자로 등록하게 됩니다.

#### 예약-결제-체크인
게스트는 마켓 플레이스를 통해 주택, 사무실, 창고 등을 찾아보고 예약 할 수 있습니다. 블록체인에는 별도의 결제 프로세서가 필요하지 않으므로 게스트는 OKEY 토큰을 사용하여 비용을 호스트(또는 스마트 도어록)에게 직접 지불합니다.

게스트가 원하는 예약에 대해 OKEY 토큰을 지불하면, 토큰은 임시 월렛으로 이체되고, 게스트와 호스트 간에 스마트 계약이 체결됩니다. 예약과 관련하여 보증금이 있는 경우에는 별도의 보증금 주소로 안전하게 보관됩니다.

체크인 시 게스트는 모바일 어플리케이션을 사용하여 호스트의 스마트 도어록에  액세스하여 문을 엽니다. 시스템에서는 자동적으로 이를 "체크인"으로 인식하고 OKEY 토큰을 임시 월렛에서 호스트의 월렛으로 이체합니다. 이제 게스트는 계약된 기간 동안 해당 장소를 사용할 수 있습니다. 

#### 체크아웃
게스트가 사용을 완료하고 떠날 때는 직접 모바일 어플리케이션을 사용하여 “체크아웃” 버튼을 누르기만 하면 됩니다. 예약 시에 미리 지불된 보증금이 있는 경우에는 이상 없이 사용하였음을 확인 후에 보증금 주소에 있는 OKEY 토큰을 게스트의 월렛 주소로 다시 전송합니다.

만약 이용기간 중에 파손·분실 등의 분쟁이 발생되면 호스트는 중재를 요청할 수 있습니다. 중재 상황에서 OKEY 토큰은 보증금 주소에 그대로 보관됩니다, 게스트와 호스트가 모든 중재 절차를 끝내고, 지불 주체가 결정되면 정산 후에 토큰이 이전됩니다.

#### 중재
재산 및 물품의 파손·분실 등으로 인한 분쟁이 발생하는 경우, 호스트는 청구 양식에 따라 중재를 요청할 수 있습니다. 단, 게스트로부터 미리 보증금이 지불된 경우에만 중재 처리가 가능합니다. 분쟁 사건은 별도의 중재 플랫폼에 전달되며증명 메커니즘을 사용하여 무작위로 선발 된 예비 배심원에 의해 처리됩니다. 이 배심원은 사용자의 개인정보 보호를 위해 해시 암호화 처리되고, 데이터 손실없이 블록체인을 통해 제공된 증거를 확인 할 수 있습니다.

예비 배심원은 분쟁 정보를 확인하고, 증거 조사와 정당정 확인 및 투표, 보증금 정산 문제를 결정할 시간을 갖습니다. 한번 이루어진 표결은 바꿀 수 없으며, 이미 이루어진 투표 결과는 다른 배심원에게 공개되지 않습니다. 배심원은 스마트 계약과 관련하여 발생한 분쟁 투표 후, 보상으로 수수료를 받습니다.

## OkeyDokey 지갑
OkeyDokey 네트워크 내의 모든 노드에는 기본적으로 ERC20 월렛이 장착됩니다. ERC20 월렛을 통해 예금 및 인출과 같은 금융 거래가 이루어집니다. OKEY 토큰의 예금 또는 인출에 대한 모든 거래내역은 수정 불가능한 블록체인 원장에 기록됩니다. OKEY 토큰의 가치는 OkeyDokey 환경에서의 지속적인 순환과 암호화폐에 대한 사용자 측에서의 안정적인 수요를 기반으로 합니다.

#### 토큰 기능과 자금의 흐름
OKEY 토큰은 주로 공유경제에 참여하기 위해 사용되는 토큰으로서 역할을 합니다. OKEY 토큰을 통해 사용자 정보를 확인하고, 잠금 장치를 열어 접근 권한을 부여함은 물론 분쟁 발생 시 보증금까지 처리하는 스마트 계약이 가능합니다.

OkeyDokey 플랫폼 내의 모든 자금 흐름은 OKEY 토큰 사용을 통해 이루어집니다. OKEY 토큰은 플랫폼 내에서 스마트 도어록 사용자와 생산자, 또는 게스트와 호스트 사이에서의 거래를 위해 사용되는 토큰입니다. OKEY 토큰은 실제 화폐와 환율에 따라 환전이 가능하며, 비트코인이나 이더리움과 같이 안정적인 운영이 되고 있는 암호화폐로도 교환할 수 있습니다.

#### 디지털 마켓 플레이스에서의 결제
OKEY Token은 OkeyDokey 예약 어플리케이션이나 Airbnb, HomeAway, Flipkey, Expedia와 같은 타사 디지털 마켓플레이스를 통해 숙박 예약을 하려는 사람들에게 장소 이용 권한을 부여하기 위해 사용되는 토큰으로서의 역할을 합니다. (이 회사들은 실제 계약과 관련이 없으며 잠재적인 파트너를 의미합니다.)

게스트는 호스트의 숙소를 임대하기 위해 OKEY 토큰을 지불합니다. 이 과정에서 OKEY 토큰은 별도의 중개자 없이 블록체인을 통해 게스트의 공용 주소(월렛)에서 호스트의 공용 주소(월렛)으로 직접 전송됩니다. 지불 완료 후, 게스트의 신원 (공개 주소)과 거래 정보가 블록체인을 통해 확인되면 스마트 도어록에 대한 접근 권한이 부여됩니다.

# Roadmap and Milestones
### Q1 2018
백서 출시
프로토타입 개발 완료

### Q2 2018
ICO 크라우드세일 및 토큰 배포
파트너십 발표 

### Q3 2018
토큰 관련 리포트 출시
스마트락 시장 도입
모듈 업데이트 및 API 알파버전 출시

### Q4 2018
서울과 싱가포르에서 OkeyDokey 컨퍼런스
2018년 보고서 발표
API 및 관리 애플리케이션 베타버전 출시

### Q1 2019
OkeyDokey MVP 출시
iOS 및 안드로이드 앱 출시
시장: 한국, 일본, 중국, 싱가포르, 영국, 독일, 스웨덴 

### Q2 2019 +
1st phase : 동아시아 및 동남아시아
2nd phase: 서유럽
3rd phase: 유럽 및 북미

# 팀 및 고문
## 상임 고문
#### 전하진
대한민국 IT벤처 1세대로서 벤처기업협회 부회장을 지냈으며 한글과컴퓨터 대표이사를 역임했습니다. 이후 한미글로벌에서 e집 부문 대표를 맡았으며 대한민국 제 19대 국회의원을 지냈습니다. 부동산학 박사 과정을 마친 후 제 4차 산업혁명의 요소기술을 활용하여 스마트시티 및 블록체인 기반의 부동산 시스템 구현과 미래형 주거환경의 연구 개발에 대해 국내외적으로 확산하고 실천하고 있습니다. 현재 한국 블록체인협회에서 자율규제위원장으로 활동 중 입니다.

#### 홍석주
상업 금융, 증권 금융, 투자 및 기업 M & A 자문 분야에서 38년 이상의 경력을 쌓았습니다. 조흥은행 은행장 (신한은행으로 합병) - 한국증권금융 사장 - 한국투자공사(KIC) - A.T. Kearney 상임 고문. 현재 2011 년에 설립 된 기업 금융 및 M & A 자문 인 Locus Capital Partners를 운영하고 있습니다. 펜실베니아 대학교의 와튼 스쿨에서 MBA와 서울대학교에서 경영학 학사 학위를 취득 했습니다.

## 팀
#### 부창용  |  사업개발
미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 건축학을 전공하고, 서울대학교 MBA 과정을 마쳤습니다. 건축가 및 비즈니스 개발자로서 한국의 Zero Energy Design Group에서 근무하면서 Nowon Energy Zero House Development의 시스템 통합을 위한 비즈니스 컨설팅을 담당했습니다. IoT 스마트 도어록을 적용한 임대 주택 Villim의 공동 설립자이자, OkeyDokey의 공동 설립자입니다.

#### Jan Rothkegel  |  사업개발 마케팅 전략
서울대 MBA와 ESSEC Business School 경영학 석사 학위를 취득했습니다. 아시아에서의 국경 간 M & A와 구조화된 제품 판매 및 B2B 크라우드 소싱을 통해 경험을 쌓았습니다. 시장조사 및 분석 분야에서의 그의 경험은 OkeyDokey의
목표를 위한 장기적이고 미래 지향적인 접근 방식으로 지속 가능한 경쟁 우위를 달성하게 하는 귀중한 자산입니다.  

#### 박경호  |  Blockchain/Web Engineer
미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 전기 공학과 컴퓨터 공학을 전공했습니다. 웹 기술에 대한 포괄적인 지식을 기반으로 Villim의 소프트웨어 엔지니어이자 카네기 멜론 대학교 Center for Machine Learning and Health 연구원으로 근무하면서 소셜 네트워크 및 상업용 어플리케이션과 같은 다양한 웹 어플리케이션을 개발했습니다. 또한 카네기 멜론 대학교의 WiseLab 임베디드 시스템 연구원으로 LoRaWan 프로젝트에 참여했습니다. 현재 그는 OkeyDokey의 블록체인 / 웹 엔지니어입니다.

#### 박성민  |  Blockchain Engineer
스마트 계약 개발자입니다. 스마트 컨트랙트부터 개발자 API, OkeyDokey의 백엔드를 담당합니다. 또한 OkeyDokey의 모바일 클라이언트까지 책임집니다. 미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 전기 공학 컴퓨터 공학을 전공했습니다.

#### 송덕원  |  Blockchain Engineer
미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 컴퓨터 사이언스를 전공했으며, 분산 시스템 관련 프로젝트를 항상 주목하고 있었습니다. 그는 자바스크립트 매니아로 여러 클라이언트에서 파일 관리 동기화를 담당하는 Coffeesync 개발자 입니다. OkeyDokey의 블록체인 최적화 스토리지 솔루션을 다루기 위해서 분산 스토리지에 대한 그의 경험은 팀에게 매우 중요합니다.

#### 황지연  |  Blockchain/Web Engineer
전기 및 컴퓨터 공학을 공부했으며, 미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 컴퓨터 과학을 전공했습니다. Fasoo의 소프트웨어 엔지니어로서 프로그램 분석 팀에서 근무했으며, 정적 코드 분석 도구를 개발했습니다. 자바스크립트 매니아이며, 현재 OkeyDokey의 프론트엔드 웹 개발자입니다. 

#### Ruiqi Wang  |  Public Relations
중국 상해 자오퉁 대학교에서 정보 보안 공학을 전공했으며, 북경 대학교에서 MBA를 과정을 마친 공인재무분석사 (CFA)입니다. 중국의 신화통신에서 5년간 금융 저널리스트로 근무했으며, Yunfeng Financial Group에 수석 분석가로 입사하여 세계 자본 시장을 다루었습니다. 언론과 금융 시장에 대한 이해와 경험을 바탕으로 OkeyDokey의 홍보를 담당합니다.

## 고문 및 투자
#### 유인목  |  고문
한국의 홈 네트워크 시스템 제공업체인 테크노 빌리지의 설립자이자 CEO입니 다. 테크노 빌리지는 2000년 5월 대우건설, 롯데건설, 금호건설 등 국내 15개 건설 회사와 7개 IT 벤처기업의 컨소시엄을 통해 설립되었습니다. 이전에는 대우 그룹의 홍보 관리자로 일했습니다. 건설 분야에서의 경험을 통해 OkeyDokey의 영업 및 마케팅 전략을 담당할 것입니다. 

#### 정석호  |  고문
아시아와 미국에서 25년이 넘는 기간 동안 투자와 금융 분야에서 활동했으며, 사모 펀드, 벤처 캐피탈, 공개 자산 및 부실 채권에 이르기까지 다양한 투자 경험이 있습니다. 현재는 싱가포르에 본사를 둔 사모 투자 회사 인 Asia Growth Capital Advisors (AGCA)의 전무이사입니다. AGCA에 합류하기 전에는 2002년부터 2008년까지 스탠다드 차타드 은행의 전무이사로, 2008년부터 2010년까지는 Credit Suisse Private Equity Asia Fund와 함께 한국 사업 책임자로 일했습니다. 또한 로스앤젤레스의 Pacific Gemini Partners LLC, 뉴욕의 Coopers & Lybrand LLP, 서울의 Bankers Trust에서 근무 경험이 있습니다.

#### Daniel Zhang  |  고문
미국 카네기 멜론 대학교 (Carnegie Mellon University)에서 건축을 전공했으며, 인도와 독일 Freie Universitat Berlin 에서 박사 학위를 받았습니다. 중국 후난 장사시에서 교육 및 문화 인큐베이터인 P8을 설립하였으며, P8의 기업 가치는 현재 30억 위안으로 평가되고 있습니다. 최근에는 중국에서 산업연구 및 교육을 위한 대규모 건축물인 57층 규모의 Sky University J57을 실현했습니다. 그는 도시화로 인한 문제점을 해결할 유일한 해결책이 지속가능성이라는 신념을 가지고, 그의 아버지인 Zhang Yue의 발명인 Broad Sustainable Building(현재 세계에서 가장 빠르게 건설되고, 가장 크고 높은 철재 모듈러 건축물)을 알리고 있습니다.

#### 정연주  |  투자 및 자문
전 삼성 그룹 부회장으로써 삼성 엔지니어링 (Samsung Engineering Co., Ltd.)과 삼성물산 (Samsung Construction & Trading Co., Ltd. 대표이사 자리를 맡았습니다. 

#### 김신섭  |  투자
Kim Kim은 스탠포드 경영 대학원과 서울 대학교에서 공부했습니다. UBAF 은행 - 대우 - KDIM에서 경력을 쌓아왔으며, 현재 벤처캐피탈 회사인 애드밸캐피탈 대표이사 입니다. 주식 및 벤처 투자자로 잘 알려져 있으며, 7년 동안 70,000% 이상의 ROI라는 기록에 남을 만한 실적을 지니고 있습니다.

# ICO 및 토큰 배포
## 토큰 공급 및 분배
| 총 공급량 | 1,000,000,000 OKEY |
| --- | --- |
| 비율 | 1 ETH = 20,000 OKEY |
 
1,000,000,000개의 OKEY 토큰이 생성되며, 모든 토큰은 다음과 같은 방식으로 배분됩니다.

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/tokdistribute.png)

• 사용자 네트워크 개발을 위해 600,000,000개의 토큰 공개 판매
• 필요시 나중에 활용할 수 있도록 200,000,000개의 토큰 비축
• OkeyDokey 팀 및 고문 구성원에게 200,000,000개의 토큰 할당

#### Public Sale
OKEY 토큰은 플랫폼 참여자에게 인센티브를 제공하고, 시스템 사용을 위해 사용됩니다. OkeyDokey는 예약판매, 선판매, 공개판매를 위해 총 600,000,000 개의 토큰을 할당했습니다.

#### 회사 보유분
OkeyDokey와 플랫폼의 향후 개발 및 확장에 따른 자금 지원 필요성에 대비하여 하여 200,000,000개의 토큰을 회사에 비축합니다. 

#### 팀 및 고문
팀 및 고문을 위해 할당 된 토큰은 플랫폼을 구축한 OkeyDokey 디렉터, 직원 및 고문에게 배포됩니다. 이 토큰은 12개월에서 24개월 사이의 락업기간이 적용됩니다. 이 토큰에 락업기간은 토큰 판매 완료 시점부터 시작됩니다.

## 토큰 판매 자금의 사용
토큰 판매기간에 판매되는 OKEY 토큰은 개발 및 글로벌 시장 전개를 위한 플랫폼 확장을 위해 사용됩니다. 토큰 판매 자금은 다음과 같은 방법으로 배분됩니다.

![](https://github.com/team-okeydokey/okeydokey/blob/master/img/allocation.png)

* 자금의 45%는 OkeyDokey 플랫폼 개발 비용으로 사용됩니다.
* 자금의 35%는 강력한 제휴 관계를 형성하고, OkeyDokey 인지도를 높이기 위한 마케팅 및 영업비용으로 사용됩니다.
* 지금의 15%는 일반적인 운영비용으로 사용됩니다
* 자금의 5 %는 법률 및 일반관리 목적으로 사용됩니다.

OkeyDokey는 토큰 판매와는 상관없이 로드맵에 따른 모든 목표를 달성하는 것을 목표로 합니다.

## 토큰 판매
OkeyDokey는 다음 일정에 따라 토큰을 판매합니다. 모든 참가자는 다음과 같은 방식으로 할인 혜택을 받을 수 있습니다. 

| 이벤트 | 날짜 | 총 수량 | 보너스 |
| --- | --- | --- | --- |
| 예약 판매 | May 25, 2018 | 30,000,000 OKEY | 50% |
| 프레세일 | June 11, 2018 | 120,000,000 OKEY | 25% |
| 퍼블릭세일 라운드 1 | TBA | 120,000,000 OKEY | 10% |
| 퍼블릭세일 라운드 2 | TBA | 150,000,000 OKEY | 5% |
| 퍼블릭세일 라운드 3 | TBA | 180,000,000 OKEY | 0% |

Ether로만 OKEY 토큰을 구매할 수 있으며, 판매된 토큰은 환불되지 않습니다. 결제는 https://okeydokey.network 를 통해서만 할 수 있습니다. OkeyDokey는 세금 및 가격 변동에 따라 지불된 암호화폐를 변제하거나 헤지할 수 있습니다.

## Distribution of OKEY Tokens
The Tokens will be allocated according to the rate set on the table above, and the amount of tokens to be distributed will be calculated according to the rate. By no later than 4 weeks after the closing of token sale event, OKEY Tokens will be sent to the Ethereum address provided by the contributor at the time of the
purchase. OkeyDokey will not accept any responsibility for the incorrect delivery of OKEY Tokens due to invalid Ether addresses supplied. See the full Terms and Conditions released at the time of the token sale.

# Disclaimer
This document is a technical white paper setting out the current and future developments of the OkeyDokey Platform and OkeyDokey Ecosystem by OkeyDokey Pte., Ltd. (OkeyDokey).  
 
This paper is for information purposes only and is not a statement of future intent. Unless expressly specified otherwise, the products and innovations set out in this paper are currently under development and are not currently in deployment. OkeyDokey makes no warranties or representations as to the successful development or implementation of such technologies and innovations, or achievement of any other activities noted in the paper, and disclaims any warranties implied by law or otherwise, to the extent permitted by law. 

No person is entitled to rely on the contents of this paper or any inferences drawn from it, including in relation to any interactions with OkeyDokey or the technologies mentioned in this paper. OkeyDokey disclaims all liability for any loss or damage of whatsoever kind (whether foreseeable or not) which may arise from any person acting on any information and opinions relating to OkeyDokey, the OkeyDokey Platform or the OkeyDokey Ecosystem contained in this paper or any information which is made available in connection with any further enquiries, notwithstanding any negligence, default or lack of care.

The information contained in this publication is derived from data obtained from sources believed by OkeyDokey to be reliable and is given in good faith, but no warranties or guarantees, representations are made by OkeyDokey with regard to the accuracy, completeness or suitability of the information presented. It should not be relied upon, and shall not confer rights or remedies upon, you or any of your employees, creditors, holders of securities or other equity holders or any other person. Any opinions expressed reflect the current judgment of the authors of this paper and do not necessarily represent the opinion of OkeyDokey. The opinions reflected herein may change without notice and the opinions do not necessarily correspond to the opinions of OkeyDokey. 

OkeyDokey does not have an obligation to amend, modify or update this paper or to otherwise notify a reader or recipient thereof in the event that any matter stated herein, or any opinion, projection, forecast or estimate set forth herein, changes or subsequently becomes inaccurate. OkeyDokey, its directors, employees, contractors and representatives do not have any responsibility or liability to any person or recipient (whether by reason of negligence, negligent misstatement or otherwise) arising from any statement, opinion or information, expressed or implied, arising out of, contained in or derived from or omission from this paper. 

Neither OkeyDokey nor its advisors has independently verified any of the information, including the forecasts, prospects and projections contained in this paper. Each recipient is to rely solely on its own knowledge, investigation, judgment and assessment of the matters which are the subject of this report and any information which is made available in connection with any further enquiries and to satisfy itself as to the accuracy and completeness of such matters. Whilst every effort is made to ensure that statements of facts made in this paper are accurate, all estimates, projections, forecasts, prospects, expressions of opinion and other subjective judgments contained in this paper are based on assumptions considered to be reasonable as of the date of the document in which they are contained and must not be construed as a representation that the matters referred to therein will occur. Any plans, projections or forecasts mentioned in this paper may not be achieved due to multiple risk factors including without limitation defects in technology developments, legal or regulatory exposure, market volatility, sector volatility, corporate actions, or the unavailability of complete and accurate information. 

OkeyDokey may provide hyperlinks to websites of entities mentioned in this paper, however the inclusion of a link does not imply that OkeyDokey endorses, recommends or approves any material on the linked page or accessible from it. Such linked websites are accessed entirely at your own risk. OkeyDokey does not accept responsibility whatsoever for any such material, nor for consequences of its use. 

This paper is not directed to, or intended for distribution to or use by, any person or entity who is a citizen or resident of or located in any state, country or other jurisdiction where such distribution, publication, availability or use would be contrary to law or regulation. This paper is only available on [okeydokey.network](okeydokey.network) and may not be redistributed, reproduced or passed on to any other person or published, in part or in whole, for any purpose, without the prior, written consent of OkeyDokey. The manner of distributing this paper may be restricted by law or regulation in certain countries. Persons into whose possession this paper may come are required to inform themselves about and to observe such restrictions. By accessing this paper, a recipient hereof agrees to be bound by the foregoing limitations.