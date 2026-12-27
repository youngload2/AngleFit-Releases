# AngleFit

두상을 드래그해 드로잉에 참고할 사진을 찾는 앱입니다. [변경 사항과 이전 버전](https://github.com/youngload2/AngleFit-Releases/releases)

## 2.0.14

[**Mac용 다운로드 · Apple Silicon · 254.5MB**](https://github.com/youngload2/AngleFit-Releases/releases/download/v2.0.14/AngleFit-Mac.zip)　[**Windows 경량판 · x64 · 24.6MB**](https://github.com/youngload2/AngleFit-Releases/releases/download/v2.0.14/AngleFit-Windows.exe)

### 처음 시작할 때

두 설치 파일에는 참고 사진이 들어 있지 않습니다. 먼저 3D 두상을 돌려 보고, 사진으로 구도를 찾고 싶을 때 **사진 팩 받기**에서 원하는 묶음을 선택하세요. 첫 안내창은 바깥을 눌러도 닫히지 않습니다. 건너뛴 뒤에는 화면 상단이나 빈 검색 결과에서 다시 열 수 있습니다.

| 사진 팩 | 들어 있는 사진 | 수량 | 크기 |
| --- | --- | ---: | ---: |
| 인물·두상 각도 | 일상 인물과 같은 사람의 고개 회전 비교. Flickr 747장, Wikimedia Commons 276장, Head Pose Image Database 87장 | 1,110장 | 127.2MB |
| Open Images 인물 사진 | Open Images V7에 수록된 Flickr 사진을 두상 중심으로 자른 자료. 표정과 시선 비교 | 18,132장 | 359.6MB |
| FFHQ 얼굴 + 특수 구도 **(비상업용)** | FFHQ 8,812장, P-DESTRE 531장, CEPDOF 224장, HABBOF 36장, Flickr 113장, Open Images 35장 | 9,751장 | 456.5MB |

세 묶음은 출처와 촬영 방식에 따라 나눴습니다. 선명도와 밝기를 살피고 비슷한 구도를 줄였습니다. 총 28,993장 중 방향이 불확실한 56장은 참고용입니다. 앱에서 내려받은 팩은 검증 후 기기에 저장되며 오프라인으로 사용할 수 있습니다. 이전에 받은 팩은 재사용합니다.

### 출처와 이용 조건

[**사진 28,993장의 출처 목록 받기 · ZIP**](https://github.com/youngload2/AngleFit-Releases/releases/download/v2.0.14/AngleFit-Photo-Credits.zip)에는 사진별 ID, 제목, 작가, 원문과 이용 조건이 있습니다. 압축을 풀고 README.txt와 각 팩의 HTML 파일을 열어 보세요. 가공 내역, 인용 자료와 JSON 목록도 들어 있습니다. 앱에서는 팩의 **출처와 이용 조건**과 사진 상세를 확인하세요.

- 개인 드로잉 연습용입니다. 사진별 조건과 자료 모음의 조건이 다를 수 있습니다. 앱에서 볼 수 있다는 사실만으로 사진 재배포, 상업적 이용이나 인물의 초상 이용까지 허용되는 것은 아닙니다.
- [Open Images](https://storage.googleapis.com/openimages/web/factsfigures_v7.html#licenses)의 주석은 Google LLC의 CC BY 4.0입니다. 사진은 CC BY 2.0으로 기재돼 있지만 제공처도 각 사진의 권리를 보증하지 않습니다. 재사용 전 원문에서 확인하세요.
- [FFHQ](https://github.com/NVlabs/ffhq-dataset#licenses)와 [P-DESTRE](https://p-destre.di.ubi.pt/download.html)의 가공 자료는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)에 따라 출처 표시, 비상업적 이용, 동일 조건 공유가 필요합니다. 개별 사진은 원작자의 조건도 따릅니다.
- 보스턴대 [CEPDOF](https://vip.bu.edu/projects/vsns/cossy/datasets/cepdof/download/)와 [HABBOF](https://vip.bu.edu/projects/vsns/cossy/datasets/habbof/download/)의 가공 데이터베이스는 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), 개별 자료는 [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/)을 따릅니다. 내려받은 AngleFit-Study-v1.afpack을 ZIP으로 열면 JPEG와 index.json을 확인할 수 있습니다.

**[출처 수정·사진 제외 요청 / Corrections and removals](https://github.com/youngload2/AngleFit-Releases/issues/new)**  
공개 게시판입니다. 사진 상세의 ID 또는 원문 링크와 요청 사항만 적어 주세요. 사진 파일, 연락처, 신분증 등 개인정보를 올리지 마세요.  
This is a public forum. Please provide the photo ID or source URL and your request. Do not post photos, personal contact details or identity documents.

### Mac에서 업데이트하기

- 기존 내장 사진을 유지하려면 **변경분 업데이트**를 사용하세요. 2.0.10~2.0.13용 변경분은 약 140~633KB입니다. 2.0.11부터는 **? → 업데이트 확인**, 2.0.10은 **업데이트**를 누르세요.
- **exFAT SSD**에서 2.0.10·2.0.11 또는 1,110장만 내장된 2.0.13을 쓰는 경우, 이번에는 [SSD 업데이트 도구](https://github.com/youngload2/AngleFit-Releases/releases/download/v2.0.14/AngleFit-SSD-Update.zip)를 Mac에 받아 압축을 풀고 SSD의 기존 AngleFit.app을 선택하세요. 2.0.12 또는 이전 버전에서 변경분으로 올린 2.0.13은 앱 안에서 업데이트할 수 있습니다.
- 처음 설치하거나 2.0.9 이하에서 업데이트할 때는 Mac ZIP을 사용하세요. 전체 ZIP으로 교체할 때는 앱을 종료하고 AngleFit.app만 교체하세요. 보관함 폴더는 그대로 두세요. 예전 앱에 내장된 사진은 **사진 팩 받기**에서 다시 선택할 수 있습니다.
- 개인 파일 분석, 공식 일러스트와 팬아트 관리, 휴대폰 연결은 Mac에서 지원합니다. Mac 앱과 SSD 도구는 Apple 공증을 받지 않았습니다.

### Windows에서 실행하기

Windows 10·11 x64에서 **AngleFit-Windows.exe**를 실행하세요. Edge 또는 Chrome을 권장합니다. 이 PC에서 열리는 브라우저 창으로 3D 두상 조절, 구도 검색, 북마크와 모음을 이용할 수 있습니다. Windows 경량판에는 Mac용 내 자료 관리와 휴대폰 연결이 포함되지 않습니다.

업데이트할 때는 프로그램을 닫고 EXE를 교체하세요. 같은 사용자 계정에서 %LOCALAPPDATA%\AngleFit\Packs에 받은 팩은 유지됩니다. 2.0.13 EXE 안에 들어 있던 사진 1,110장이 필요하면 **인물·두상 각도**를 한 번 받으세요. 북마크와 모음은 브라우저 프로필에 저장되므로 사이트 데이터를 지우면 사라질 수 있습니다. Windows 실행 파일은 코드 서명이 없어 실행 시 경고가 표시될 수 있습니다.

<details><summary>설치 파일 SHA-256</summary>

- AngleFit-Mac.zip  `41c94996d08c334b93995270903c2f489ee68ff59dbed3aa116fc0fc109c5158`
- AngleFit-Windows.exe  `768f29b79a8f03b595af98e475d9098eb4d597e85a51478db883cf94f657fd2a`
- AngleFit-SSD-Update.zip  `00ccd8704f0ba5b34faba324605408e973c9401c2d64ea307aa7b54be0e1ab69`
- AngleFit-Photo-Credits.zip  `496e25dd8210989c8e51615f8c7698380fc29bbeb700d1e881eaf34d0d10dc6e`

</details>
