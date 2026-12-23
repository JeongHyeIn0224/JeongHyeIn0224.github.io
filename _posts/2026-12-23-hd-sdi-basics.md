
---
title: "[영상처리] HD-SDI란? 규격 및 영상 데이터 전송 원리"
date: 2026-12-23 10:00:00 +0900
categories: [Embedded, Video Interface]
tags: [HD-SDI, SDI, FPGA, SMPTE, YCbCr, 영상처리, 직렬통신]
math: true
mermaid: true
toc: true
---

[영상처리] HD-SDI란? 규격 및 영상 데이터 전송 원리
1. HD-SDI란?
HD-SDI(High Definition Serial Digital Interface)는 고해상도 디지털 영상 데이터를 직렬 방식으로 전송하기 위한 인터페이스 표준이다.

SMPTE(Society of Motion Picture and Television Engineers, 미국영화텔레비전기술자협회)에서 제정한 규격으로, 하나의 동축케이블을 통해 비압축 디지털 영상과 오디오 및 부가 데이터를 전송할 수 있다.

방송 장비, 산업용 카메라, 의료 영상장비 등 실시간 영상 전송이 필요한 분야에서 사용된다.
1.1 주요 특징
- 비압축 디지털 영상 전송
- 고속 직렬 데이터 통신
- 단일 동축케이블 사용
- 별도의 클럭 신호선 불필요
- 영상, 오디오 및 부가 데이터 동시 전송 가능
- 기본적으로 단방향 통신
- CRC를 통한 데이터 오류 검출
1.2 HD-SDI 주요 사양
항목	규격
표준 규격	SMPTE ST 292-1 (구 SMPTE 292M)
전송 방식	Serial Digital
전송속도	1.485Gbps 또는 1.485/1.001Gbps
대표 해상도	1280×720, 1920×1080
주사 방식	Progressive, Interlaced, PsF
영상 압축	일반적으로 비압축
대표 색상 형식	YCbCr 4:2:2
데이터 단위	10bit Word
대표 병렬 데이터 폭	20bit
대표 Pixel Clock	74.25MHz
신호 인코딩	Scrambling + NRZI
신호 진폭	800mV p-p ±10%
특성 임피던스	75Ω
전송 매체	동축케이블(Coaxial Cable)
커넥터	75Ω BNC
오류 검출	CRC
2. SDI 규격의 종류
SDI는 전송 대역폭과 지원하는 영상 포맷에 따라 여러 규격으로 구분된다.
구분	표준 규격	전송속도	대표 지원 영상
SD-SDI	SMPTE 259M	270Mbps	480i, 576i
HD-SDI	SMPTE 292M	1.485Gbps	720p60, 1080i60, 1080p30
Dual Link HD-SDI	SMPTE 372M	2×1.485Gbps	1080p60
3G-SDI	SMPTE 424M	2.97Gbps	1080p60
6G-SDI	SMPTE ST 2081	5.94Gbps	2160p30
12G-SDI	SMPTE ST 2082	11.88Gbps	2160p60
일반적인 YCbCr 4:2:2 10bit 영상 기준으로 해상도와 프레임률이 증가할수록 더 높은 전송 대역폭이 필요하다.
3. HD-SDI 지원 영상 포맷
HD-SDI는 대표적으로 720p, 1080i, 1080p 영상 포맷을 지원한다.
영상 포맷	해상도	프레임률 또는 필드율
720p	1280×720	23.98, 24, 25, 29.97, 30, 50, 59.94, 60
1080i	1920×1080	50, 59.94, 60
1080p	1920×1080	23.98, 24, 25, 29.97, 30
단일 링크 HD-SDI에서는 1080p60을 지원하지 않으며, 해당 포맷을 전송하려면 3G-SDI 등의 상위 대역폭 규격이 필요하다.
3.1 영상 포맷 표기 방법
예를 들어 1080p30이라는 영상 포맷은 다음과 같이 해석할 수 있다.
1080	p	30
세로 유효 라인 수	주사 방식	초당 프레임 수
1080 Lines	Progressive	30fps
1080i60의 경우 다음과 같다.
1080	i	60
세로 유효 라인 수	주사 방식	초당 필드 수
1080 Lines	Interlaced	60fields/s
HD-SDI는 영상 전송 인터페이스 규격이며, 720p60, 1080i60, 1080p30은 영상 포맷을 의미한다. 따라서 HD-SDI를 지원하는 장비라도 실제 지원하는 영상 포맷은 장비별로 다를 수 있다.

4. Progressive와 Interlaced의 차이
4.1 Progressive Scan (순차주사)
Progressive는 화면의 첫 번째 라인부터 마지막 라인까지 순서대로 전송하는 방식이다.

한 번의 주사 과정에서 하나의 완전한 프레임이 구성된다.
4.2 Interlaced Scan (비월주사)
Interlaced는 하나의 화면을 홀수 라인과 짝수 라인으로 나누어 번갈아 전송하는 방식이다.

이때 홀수 또는 짝수 라인으로 구성된 각각의 영상 단위를 필드(Field)라고 한다.
영상 라인	Progressive	Interlaced Field 1	Interlaced Field 2
Line 1	🟩	🟩	
Line 2	🟩		🟦
Line 3	🟩	🟩	
Line 4	🟩		🟦
Line 5	🟩	🟩	
Line 6	🟩		🟦
Line 7	🟩	🟩	
Line 8	🟩		🟦
1080i60의 경우 540개의 유효 라인으로 구성된 필드를 초당 60회 전송한다.

두 필드의 촬영 시점이 다를 수 있으므로 움직이는 물체를 표현할 때 빗살 모양의 영상 왜곡이 발생할 수 있다. 이를 개선하기 위해 디인터레이싱(Deinterlacing) 처리를 수행한다.
4.3 Progressive와 Interlaced 비교
항목	1080p30	1080i60	1080p60
해상도	1920×1080	1920×1080	1920×1080
주사 방식	순차주사	비월주사	순차주사
전송 단위당 유효 라인	1080	540	1080
초당 전송 단위	30 Frame	60 Field	60 Frame
전송 단위 주기	33.33ms	16.67ms	16.67ms
전송속도	1.485Gbps	1.485Gbps	2.97Gbps
4.4 PsF (Progressive Segmented Frame)
PsF는 순차주사 방식으로 획득한 하나의 프레임을 두 개의 세그먼트로 분할하여 전송하는 방식이다.

전송 구조는 Interlaced와 유사하지만 두 세그먼트가 동일한 촬영 시점의 영상으로 구성된다는 차이가 있다.
5. HD-SDI 영상 데이터 구조
HD-SDI에서 일반적으로 사용하는 영상 데이터 형식은 YCbCr 4:2:2 10bit이다.
5.1 YCbCr 색상 형식
YCbCr은 영상 데이터를 밝기 정보와 색차 정보로 구분하여 표현하는 방식이다.
성분	의미
Y	밝기 정보(Luma)
Cb	청색 색차 정보
Cr	적색 색차 정보
사람의 눈은 일반적으로 색상 변화보다 밝기 변화에 더 민감하다. 이러한 특성을 이용하여 색차 정보의 샘플링 수를 줄이는 기술을 크로마 서브샘플링(Chroma Subsampling)이라고 한다.
5.2 Chroma Subsampling
구분	특징	10bit 기준 평균 데이터량
4:4:4	모든 픽셀에 밝기 및 색차 정보 존재	30bit/pixel
4:2:2	가로 2개 픽셀이 색차 정보 공유	20bit/pixel
4:2:0	가로 2개, 세로 2개 픽셀이 색차 정보 공유	15bit/pixel
5.3 YCbCr 4:2:2 데이터 배열
4:2:2는 가로로 인접한 두 개의 픽셀이 Cb와 Cr 정보를 공유한다.

두 픽셀에 대한 데이터 구성은 다음과 같다.
Cb0	Y0	Cr0	Y1
10bit	10bit	10bit	10bit
공유 색차	픽셀 0 밝기	공유 색차	픽셀 1 밝기
두 픽셀의 전체 데이터 크기는 40bit이다.
\[
10+10+10+10=40bit
\]
따라서 픽셀 하나당 평균 데이터 크기는 다음과 같다.
\[
40bit \div 2 = 20bit/pixel
\]
FPGA 내부에서는 대표적으로 Y 채널과 C 채널을 각각 10bit씩 구성하여 한 클럭에 총 20bit의 데이터를 처리할 수 있다.
Clock	Y Channel [9:0]	C Channel [9:0]
CLK 1	Y0	Cb0
CLK 2	Y1	Cr0
CLK 3	Y2	Cb2
CLK 4	Y3	Cr2
CLK 5	Y4	Cb4
CLK 6	Y5	Cr4
6. HD-SDI 전송속도가 1.485Gbps인 이유
1080p30, YCbCr 4:2:2 10bit 영상 포맷을 기준으로 전송속도를 계산해보자.
6.1 유효 영상 데이터 전송량
- 해상도 1920×1080
- 프레임률 30fps
- 픽셀당 평균 데이터 크기 20bit
\[
1920 \times 1080 \times 30 \times 20
\]
\[
=1,244,160,000bps
\]
순수 영상 데이터 전송에 필요한 대역폭은 약 1.244Gbps이다.

그러나 HD-SDI의 실제 전송속도는 1.485Gbps이다.

이러한 차이는 영상 데이터 외에 Blanking 구간이 존재하기 때문이다.
6.2 Active Video와 Blanking
영상 한 프레임에는 실제 영상이 표시되는 영역과 동기화 및 부가 데이터 전송 등에 사용되는 영역이 존재한다.
- Active Video — 실제 영상 데이터가 존재하는 영역
- Horizontal Blanking — 한 라인에서 유효 영상 이외의 구간
- Vertical Blanking — 한 프레임에서 유효 영상 라인 이외의 구간
1080p30의 전체 영상 타이밍은 다음과 같다.
구분	Active Video	Blanking	Total
Horizontal	1920	280	2200
Vertical	1080	45	1125
6.3 Pixel Clock 계산
전체 영상 타이밍을 기준으로 Pixel Clock을 계산하면 다음과 같다.
\[
Pixel\ Clock = H_{total} \times V_{total} \times FPS
\]
\[
=2200 \times 1125 \times 30
\]
\[
=74.25MHz
\]
6.4 Serial Data Rate 계산
한 클럭당 20bit의 데이터를 처리하므로 최종 전송속도는 다음과 같다.
\[
Data\ Rate = Pixel\ Clock \times 20bit
\]
\[
=74.25MHz \times 20bit
\]
\[
\boxed{1.485Gbps}
\]
6.5 영상 포맷별 전송속도 비교
항목	720p60	1080i60	1080p30	1080p60
유효 가로	1280	1920	1920	1920
유효 세로	720	1080	1080	1080
전체 가로	1650	2200	2200	2200
전체 세로	750	1125	1125	1125
프레임률	60	30	30	60
Pixel Clock	74.25MHz	74.25MHz	74.25MHz	148.5MHz
전송속도	1.485Gbps	1.485Gbps	1.485Gbps	2.97Gbps
위 계산을 통해 720p60, 1080i60, 1080p30이 동일한 HD-SDI 인터페이스를 사용할 수 있는 이유를 확인할 수 있다.
7. HD-SDI 데이터 전송 포맷
HD-SDI는 영상 데이터를 라인 단위로 연속해서 전송한다.

한 라인의 대표적인 데이터 구조는 다음과 같다.
EAV	LN	CRC	HANC/Blanking	SAV	Active Video
영상 종료	라인 번호	오류 검출	부가 데이터	영상 시작	픽셀 데이터
7.1 SAV 및 EAV
SAV와 EAV는 유효 영상 데이터의 시작과 끝을 구분하기 위한 동기 신호이다.
명칭	전체 명칭	역할
SAV	Start of Active Video	유효 영상 시작
EAV	End of Active Video	유효 영상 종료
SAV와 EAV는 TRS(Timing Reference Signal)라고 불리는 특정 데이터 패턴으로 구성된다.
Word 0	Word 1	Word 2	Word 3
0x3FF	0x000	0x000	XYZ
각 Word는 10bit로 구성되며, 마지막 XYZ Word에 동기화 정보가 포함된다.
Bit	9	8	7	6	5	4	3	2	1	0
Data	1	F	V	H	P3	P2	P1	P0	0	0
- F(Field) — 필드 구분
- V(Vertical) — 수직 블랭킹 여부
- H(Horizontal) — SAV 및 EAV 구분
- P(Protection) — 보호 비트
H 비트가 0이면 SAV, 1이면 EAV를 나타낸다.

수신부는 해당 패턴을 검출하여 유효 영상 데이터의 위치를 판단한다.
7.2 LN (Line Number)
현재 전송되고 있는 영상 라인의 번호를 나타낸다.

수신부에서는 이를 이용하여 영상 데이터의 위치와 라인 연속성을 확인할 수 있다.
7.3 CRC (Cyclic Redundancy Check)
영상 데이터의 전송 과정에서 발생하는 오류를 검출하기 위한 데이터이다.

HD-SDI에서는 Y와 C 데이터 스트림에 각각 18bit CRC를 적용한다.

기본 SDI 링크는 오류 검출 기능을 제공하며 자동 재전송 기능은 제공하지 않는다.
7.4 ANC (Ancillary Data)
ANC는 영상 데이터 이외의 부가 정보를 전송하기 위한 데이터이다.
구분	의미
HANC	Horizontal Ancillary Data
VANC	Vertical Ancillary Data
ANC를 통해 다음과 같은 정보를 전달할 수 있다.
- 디지털 오디오
- 타임코드(Timecode)
- 자막
- 영상 포맷 식별 정보
- 사용자 정의 메타데이터
8. HD-SDI 직렬 전송 원리
HD-SDI는 내부 병렬 영상 데이터를 고속 직렬 데이터로 변환하여 전송한다.
#chatgpt-mermaid-_r_tv_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_tv_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_tv_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_tv_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_tv_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_tv_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_tv_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_tv_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_tv_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_tv_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_tv_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_tv_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_tv_ p{margin:0;}#chatgpt-mermaid-_r_tv_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_tv_ .label text,#chatgpt-mermaid-_r_tv_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .node rect,#chatgpt-mermaid-_r_tv_ .node circle,#chatgpt-mermaid-_r_tv_ .node ellipse,#chatgpt-mermaid-_r_tv_ .node polygon,#chatgpt-mermaid-_r_tv_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .rough-node .label text,#chatgpt-mermaid-_r_tv_ .node .label text,#chatgpt-mermaid-_r_tv_ .image-shape .label,#chatgpt-mermaid-_r_tv_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_tv_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .rough-node .label,#chatgpt-mermaid-_r_tv_ .node .label,#chatgpt-mermaid-_r_tv_ .image-shape .label,#chatgpt-mermaid-_r_tv_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_tv_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_tv_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_tv_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_tv_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_tv_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_tv_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_tv_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_tv_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_tv_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_tv_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_tv_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_tv_ .icon-shape,#chatgpt-mermaid-_r_tv_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_tv_ .icon-shape p,#chatgpt-mermaid-_r_tv_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_tv_ .icon-shape .label rect,#chatgpt-mermaid-_r_tv_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_tv_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_tv_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_tv_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_tv_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_tv_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_tv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_tv_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_tv_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_tv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_tv_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_tv_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_tv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_tv_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_tv_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_tv_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_tv_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_tv_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_tv_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_tv_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .node rect,#chatgpt-mermaid-_r_tv_ .node circle,#chatgpt-mermaid-_r_tv_ .node ellipse,#chatgpt-mermaid-_r_tv_ .node polygon,#chatgpt-mermaid-_r_tv_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_tv_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_tv_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_tv_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_tv_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_tv_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Y Channel 10bit20bit Parallel DataC Channel 10bitData InterleavingSerializationScramblingNRZI Encoding1.485Gbps Serial Data




8.1 Serialization (직렬화)
병렬로 구성된 데이터를 하나의 직렬 비트 스트림으로 변환하는 과정이다.
구분	병렬 데이터	직렬 데이터
데이터 폭	20bit	1bit
클럭 또는 비트율	74.25MHz	1.485Gbps
데이터 단위 시간	약 13.47ns	약 0.673ns
병렬 데이터가 한 클럭 동안 처리되는 시간에 직렬 데이터는 20개의 비트를 전송하게 된다.
8.2 Scrambling
데이터 패턴을 변환하여 동일한 비트가 반복되는 현상을 줄이고 신호의 전이 특성을 개선하는 과정이다.
8.3 NRZI Encoding
NRZI(Non-Return-to-Zero Inverted)는 입력 데이터에 따라 신호의 상태를 유지하거나 반전시키는 인코딩 방식이다.

HD-SDI에서 사용하는 NRZI의 동작은 다음과 같다.
- 입력 데이터가 0이면 이전 신호 상태 유지
- 입력 데이터가 1이면 이전 신호 상태 반전
초기 출력 상태가 0인 경우의 예시는 다음과 같다.
순서	1	2	3	4	5	6	7	8
입력 데이터	1	0	1	1	0	0	1	0
NRZI 출력	1	1	0	1	1	1	0	0
8.4 CDR (Clock and Data Recovery)
HD-SDI는 별도의 클럭 신호선을 사용하지 않는다.

수신부에서는 직렬 신호의 전이 정보를 이용하여 클럭을 복원하고 데이터의 샘플링 시점을 결정한다.

이러한 클럭 및 데이터 복원 과정을 CDR이라고 한다.
9. HD-SDI 물리적 인터페이스
9.1 동축케이블(Coaxial Cable)
HD-SDI는 일반적으로 특성 임피던스가 75Ω인 동축케이블을 사용한다.
구성 요소	역할
중심 도체(Inner Conductor)	전기 신호 전달
절연체(Dielectric)	중심 도체와 외부 도체 절연
외부 도체(Shield)	신호 귀환 경로 및 외부 노이즈 차폐
외피(Jacket)	케이블의 물리적 보호
9.2 BNC 커넥터
BNC는 동축케이블과 장비를 연결하기 위한 커넥터이다.

삽입 후 회전하여 고정하는 구조를 가지며, HD-SDI에서는 75Ω BNC 커넥터를 사용한다.
9.3 전기적 특성
항목	규격
출력 임피던스	75Ω
신호 진폭	800mV p-p ±10%
허용 진폭 범위	720~880mV p-p
DC Offset	0V ±0.5V
Rise/Fall Time	270ps 이하
고속 신호를 전송할 때는 송신부, 전송선로, 수신부의 임피던스 정합이 중요하다.

임피던스가 일치하지 않으면 신호 반사(Reflection)가 발생하여 파형 왜곡, 지터 증가 및 데이터 오류 등의 문제가 발생할 수 있다.

최대 전송 가능 거리는 케이블의 감쇠 특성, 커넥터 품질 및 수신기의 Equalizer 성능 등에 따라 달라진다.
10. HD-SDI 송수신 하드웨어 구성
HD-SDI 송수신 시스템의 대표적인 하드웨어 구성은 다음과 같다.
#chatgpt-mermaid-_r_u6_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_u6_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_u6_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_u6_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_u6_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_u6_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_u6_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_u6_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_u6_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_u6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_u6_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_u6_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_u6_ p{margin:0;}#chatgpt-mermaid-_r_u6_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_u6_ .label text,#chatgpt-mermaid-_r_u6_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .node rect,#chatgpt-mermaid-_r_u6_ .node circle,#chatgpt-mermaid-_r_u6_ .node ellipse,#chatgpt-mermaid-_r_u6_ .node polygon,#chatgpt-mermaid-_r_u6_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .rough-node .label text,#chatgpt-mermaid-_r_u6_ .node .label text,#chatgpt-mermaid-_r_u6_ .image-shape .label,#chatgpt-mermaid-_r_u6_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_u6_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .rough-node .label,#chatgpt-mermaid-_r_u6_ .node .label,#chatgpt-mermaid-_r_u6_ .image-shape .label,#chatgpt-mermaid-_r_u6_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_u6_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_u6_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_u6_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_u6_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_u6_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_u6_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_u6_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_u6_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_u6_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_u6_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_u6_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_u6_ .icon-shape,#chatgpt-mermaid-_r_u6_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_u6_ .icon-shape p,#chatgpt-mermaid-_r_u6_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_u6_ .icon-shape .label rect,#chatgpt-mermaid-_r_u6_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_u6_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_u6_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_u6_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_u6_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_u6_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_u6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u6_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_u6_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_u6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u6_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_u6_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_u6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u6_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_u6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_u6_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_u6_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_u6_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_u6_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_u6_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .node rect,#chatgpt-mermaid-_r_u6_ .node circle,#chatgpt-mermaid-_r_u6_ .node ellipse,#chatgpt-mermaid-_r_u6_ .node polygon,#chatgpt-mermaid-_r_u6_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_u6_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_u6_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_u6_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_u6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_u6_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ReceiverTransmitterCable EqualizerCDRDeserializer / DecoderSDI Data ExtractionParallel Video DataParallel Video DataSDI FormatterSerializer / EncoderCable Driver75Ω Coaxial Cable




구성 요소	역할
SDI Formatter	SAV, EAV, LN, CRC 등 데이터 포맷 생성
Serializer	병렬 데이터를 직렬 데이터로 변환
Encoder	Scrambling 및 NRZI 인코딩 수행
Cable Driver	동축케이블에 적합한 전기 신호 출력
Cable Equalizer	케이블에서 발생한 주파수별 신호 감쇠 보상
CDR	수신 신호에서 클럭 및 데이터 복원
Deserializer	직렬 데이터를 병렬 데이터로 변환
SDI Decoder	영상 및 동기화 정보 복원
해당 기능은 FPGA의 고속 트랜시버와 SDI IP를 활용하거나 전용 SDI 송수신 IC를 사용하여 구현할 수 있다.
11. 관련 표준 규격
HD-SDI를 이해하기 위해서는 영상 전송 인터페이스와 영상 포맷을 정의하는 표준 규격을 함께 살펴볼 필요가 있다.
표준 문서	주요 내용
SMPTE ST 292-1	HD-SDI 직렬 인터페이스 및 전기적 특성
SMPTE ST 274	1920×1080 영상 포맷 및 타이밍
SMPTE ST 296	1280×720 순차주사 영상 포맷
SMPTE ST 291-1	ANC 부가 데이터 구조
SMPTE ST 299-1	HD-SDI 내장 디지털 오디오
SMPTE ST 352	Video Payload Identifier
SMPTE ST 424	3G-SDI 직렬 인터페이스
ITU-R BT.709	HDTV 색상 및 영상 특성
12. 마무리
HD-SDI는 비압축 디지털 영상을 고속 직렬 데이터로 변환하여 75Ω 동축케이블을 통해 전송하는 인터페이스 규격이다.

대표적으로 720p60, 1080i60, 1080p30 영상 포맷을 지원하며, YCbCr 4:2:2 10bit 영상의 경우 74.25MHz 클럭에서 20bit 병렬 데이터를 처리하여 1.485Gbps의 직렬 전송속도를 구성한다.

또한 SAV, EAV를 통해 유효 영상 영역을 구분하고 CRC를 통해 전송 오류를 검출하며, ANC 영역을 활용하여 영상 이외의 부가 데이터를 전달할 수 있다.
참고자료
- SMPTE ST 292-1:2018 — 1.5 Gb/s Signal/Data Serial Interface
- AMD — SMPTE UHD-SDI LogiCORE IP Product Guide, HD-SDI Mode
- AJA — FS3 Installation & Operation Guide
