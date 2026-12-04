# 미국 대학원 캠퍼스 생활 지도

가족과 함께 보려고 만든 개인 페이지입니다. 미국 14개 대학 주변의 날씨, 집세와 생활비, 교통, 동네 분위기를 지도와 사진으로 정리했습니다.

- 페이지: `index.html`
- 사진: `story_photos/`
- 캠퍼스 지도 자료: `campus_osm/`
- 자료 기준일: 생활 정보 2026-11-30, 생활비·환경·치안·학과·주변 기관 2026-12-02~03, 기후 평년값 1991–2020

숫자와 설명은 참고용입니다. 값마다 페이지 안의 [1] [2] 링크로 원래 출처를 달아 두었습니다.

## 자료 출처

### 미국 정부 공공 자료 (퍼블릭 도메인)

- NOAA NCEI, U.S. Climate Normals 1991–2020: 기온·강수·강설 평년값
- U.S. Census Bureau
  - American Community Survey 2020–24: 인구 구성
  - 2024 Gazetteer, Census Geocoder: 동네 대표점, 학과 좌표 일부
  - TIGERweb Areal Hydrography(2026-12-01 조회): 동네 스케치의 물 윤곽
- U.S. Department of Housing and Urban Development(HUD), FY2027 Fair Market Rents: 시세 월세
- U.S. Bureau of Economic Analysis(BEA), Regional Price Parities: 지역 물가
- IRS와 각 주 세무 당국 안내: 세금 계산 규칙
- U.S. Bureau of Labor Statistics(BLS), Average Price Data·소비자물가지수(2026-12-02 조회): 식료품 평균가격(인구조사국 권역 단위)과 식료품 물가 상승률
- U.S. Energy Information Administration(EIA): 휘발유·가정용 전기·도시가스 가격. Source: U.S. Energy Information Administration (Gasoline and Diesel Fuel Update, 2026-12-01; Electric Power Monthly, 2026-11-24; Natural Gas Prices, 2026-11-30)
- U.S. EPA AirData, Annual Summary Data — AQI by CBSA(2023–2025): 공기 나쁜 날 수
- NOAA Global Monitoring Laboratory 태양 계산식: 해 뜨고 지는 시각(학과 좌표에서 계산)
- U.S. DOT Bureau of Transportation Statistics(BTS), T-100 International Segment(2025-09~2026-08): 인천 직항 항공사·운항 실적 평균 비행시간·공항 간 거리
- FEMA National Risk Index v1.20(2025-12), 카운티 자료, OpenFEMA에서 2026-12-02 받음: 자연재해 위험 등급. This product uses FEMA National Risk Index data but is not endorsed by FEMA. The Federal Government or FEMA cannot vouch for the data or analyses derived from these data after the data have been retrieved from the Agency's website(s).
- U.S. Department of Education, Campus Safety and Security 자료(2023·2024년): 캠퍼스 범죄 신고 건수
- CMS NPI Registry: 병원 주소 일부
- 15 U.S.C. 260a: 미국 일광절약시간(시차 계산)
- Federal Reserve Board, Foreign Exchange Rates G.5 (Monthly), 2026-12-01 발표(https://www.federalreserve.gov/releases/g5/current/default.htm): 원화 어림값의 환율. 2026년 11월 평균 1달러 = 1,341.7673원(뉴욕 정오 매입률의 월평균). 연준 이사회 자료는 퍼블릭 도메인이며 출처로 이사회를 밝힙니다.

### 그 밖의 자료

- IPEDS Fall 2024(미국 교육부), via [Education Data Portal](https://educationdata.urban.org/documentation/), Urban Institute, under ODC Attribution License(2026-11-29 조회): 대학원 유학생 비율
- © OpenStreetMap contributors, ODbL 1.0(https://www.openstreetmap.org/copyright): 학과 좌표 일부, 동네 스케치의 점 일부, 근처 마트, 차 이동 시간(OSRM 경로 계산), 캠퍼스 탭의 건물·길·물·공원 지도(2026-12-01 자료)
  - `campus_osm/*.json`(캠퍼스 탭 지도 자료)은 [OpenStreetMap](https://www.openstreetmap.org/copyright) 자료에서 만든 파생 데이터베이스입니다. © OpenStreetMap contributors이며, [Open Database License(ODbL 1.0)](https://opendatacommons.org/licenses/odbl/1-0/)로 제공합니다. 다른 라이선스는 붙이지 않았고, 다시 배포할 때도 같은 라이선스와 출처 표시를 지켜야 합니다.
- 기상청 기후평년값 1991–2020(서울, 지점 108): 위키백과 'Template:Seoul weatherbox'에 실린 값
- Tax Foundation 2026 주 소득세 표, 각 대학·학과·대학원생회 공식 페이지, 위키백과
- 각 대학의 2026년 연례 안전 보고서(Annual Security and Fire Safety Report, 2025년 범죄 신고 건수)와 밤길 안전 서비스 안내, 학과 공식 페이지(교수·학생 수, 자격시험, TA 의무), 주변 기업·연구기관의 공식 페이지: 숫자와 사실만 옮겼습니다.
- 자동차 등록비: 캘리포니아 DMV, 노스캐롤라이나 교통국, 뉴욕주 DMV, 펜실베이니아 교통국(PennDOT), 조지아 세무국 수수료 안내(금액만 옮김). 자동차 보험료는 이용 조건상 옮겨 쓸 수 있는 자료가 없어 넣지 않았습니다.
- Dulles 공항 공식 소식(에어프레미아 시간표), 항공사 보도자료와 언론 보도(운항 실적 집계 뒤의 노선 변동): 사실만 옮겼습니다.
- 학교 소개(요약 탭)
  - ShanghaiRanking, Academic Ranking of World Universities 2026(https://www.shanghairanking.com/rankings/arwu/2026)과 Global Ranking of Academic Subjects 2026, Statistics(https://www.shanghairanking.com/rankings/gras/2026/AS0502): 순위 숫자만 옮겼습니다.
  - 미국 국립과학재단(NSF) NCSES 고등교육 연구개발비 조사(HERD) FY2025 표 14(https://ncses.nsf.gov/pubs/nsf27308): 대학별 연구개발비와 순위. 미국 연방정부 자료(공공 영역)
  - 위키백과(CC BY-SA 4.0, 2026-12-03 판): 사실만 가져와 직접 썼습니다. 쓴 문서는 페이지의 '조사 방법과 확인 상태'에 링크로 적었습니다.
  - 카네기 분류 2025(R1)와 각 대학·학과 공식 페이지: 사실만 옮겼습니다.
- 한인 커뮤니티·블로그 후기: 내용을 요약하고 짧게 인용했으며, 글마다 원문 링크를 달았습니다. 글쓴이의 이름과 아이디는 적지 않았습니다. 2026-12에 더한 글(공개 게시판·학생신문·학교 안내 책자)은 인용 없이 직접 요약했습니다.

### 지도 경계선

- 미국 주 경계: [us-atlas](https://github.com/topojson/us-atlas) 3.0.1 `states-10m.json`. 미국 인구조사국 2017 cartographic boundary에서 만든 자료이고, 본토 48개 주와 워싱턴 D.C.만 남겨 점을 줄였습니다.
- 캐나다·멕시코 윤곽: [world-atlas](https://github.com/topojson/world-atlas) 2.0.2 `countries-110m.json`. Natural Earth 1:110m(퍼블릭 도메인)에서 만든 자료입니다.
- 두 패키지의 라이선스 고지:

```
Copyright 2013-2019 Michael Bostock

Permission to use, copy, modify, and/or distribute this software for any purpose
with or without fee is hereby granted, provided that the above copyright notice
and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS
OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF
THIS SOFTWARE.
```

### 링크 미리보기 이미지

- `og.jpg`(카카오톡 등에서 링크를 보낼 때 보이는 그림)는 이 페이지의 지도를 그대로 그린 것입니다. 자료 출처는 위와 같습니다: 학과 좌표 일부 © OpenStreetMap contributors(ODbL 1.0), 주 경계 us-atlas(위 ISC 고지, 미국 인구조사국 자료), 점 색은 NOAA 1991–2020 평년값입니다. 그림 안에도 이 출처를 적었습니다.

### 글꼴

- IBM Plex Sans KR, IBM Plex Mono(SIL Open Font License 1.1). Google Fonts에서 불러옵니다.

## 사진 출처

- 사진 88장은 모두 위키미디어 공용(Wikimedia Commons)에서 받았습니다.
- 화면용으로 크기를 줄이고(긴 변 1,200~1,400px) JPEG로 다시 압축했습니다. 표에 적은 5장은 가운데를 16:9로 잘라 냈습니다.
- 사진마다 같은 사진을 긴 변 800px로 더 줄인 작은 판(파일 이름 끝 `-800.jpg`)을 함께 두고, 작은 화면과 패널의 띠 사진에 씁니다. 작은 판의 작가와 라이선스는 아래 표의 원본 줄과 같습니다.
- 각 파일은 원래 라이선스를 따릅니다. CC BY-SA 사진을 고친 파일도 같은 CC BY-SA 라이선스로 배포합니다.

| 학교 | 파일 | 작가 | 라이선스 | 원본 | 변경 |
|---|---|---|---|---|---|
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/hero.jpg` | Aos.1905 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [View of the Berkeley and San Francisco Bay from Sather Tower (The Campanile) in UC Berkeley.jpg](https://commons.wikimedia.org/wiki/File:View_of_the_Berkeley_and_San_Francisco_Bay_from_Sather_Tower_%28The_Campanile%29_in_UC_Berkeley.jpg) | 크기 조정 |
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/dept.jpg` | Mizzlbrd | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Uc berkeley campus.jpg](https://commons.wikimedia.org/wiki/File:Uc_berkeley_campus.jpg) | 크기 조정 |
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/city.jpg` | Evan0512 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Exit B1 of Downtown Berkeley station 20260723.jpg](https://commons.wikimedia.org/wiki/File:Exit_B1_of_Downtown_Berkeley_station_20260723.jpg) | 크기 조정 |
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/nature.jpg` | Joe Parks from Berkeley, CA | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Dusk in the Berkeley Hills - Flickr - Joe Parks.jpg](https://commons.wikimedia.org/wiki/File:Dusk_in_the_Berkeley_Hills_-_Flickr_-_Joe_Parks.jpg) | 크기 조정 |
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/neighborhood.jpg` | Mx. Granger | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [College Avenue, Rockridge 2.jpg](https://commons.wikimedia.org/wiki/File:College_Avenue,_Rockridge_2.jpg) | 크기 조정 |
| 캘리포니아 대학교 버클리 | `story_photos/berkeley/weekend.jpg` | Ijon | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [View across Lake Anza, Tilden Park, Berkeley, California 2.JPG](https://commons.wikimedia.org/wiki/File:View_across_Lake_Anza,_Tilden_Park,_Berkeley,_California_2.JPG) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/hero.jpg` | Baltimore Heritage from Baltimore, MD, USA | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Rowhouses, E. Baltimore Street and N. Patterson Park Avenue (northwest corner), Baltimore, MD 21231 (46879151844).jpg](https://commons.wikimedia.org/wiki/File:Rowhouses,_E._Baltimore_Street_and_N._Patterson_Park_Avenue_%28northwest_corner%29,_Baltimore,_MD_21231_%2846879151844%29.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/dept.jpg` | Baltimore Heritage from Baltimore, MD, USA | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Johns-hopkins-hospital.jpg](https://commons.wikimedia.org/wiki/File:Johns-hopkins-hospital.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/city.jpg` | APK | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Thames Street Fell's Point.jpg](https://commons.wikimedia.org/wiki/File:Thames_Street_Fell%27s_Point.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/nature.jpg` | Matthew Binebrink | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Inner Harbor Aerial 2022.jpg](https://commons.wikimedia.org/wiki/File:Inner_Harbor_Aerial_2022.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/neighborhood.jpg` | Paul Sableman from St. Louis, MO | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Canton (49025781503).jpg](https://commons.wikimedia.org/wiki/File:Canton_%2849025781503%29.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/weekend.jpg` | Patrick Gillespie | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Patternson Park Pagoda.jpg](https://commons.wikimedia.org/wiki/File:Patternson_Park_Pagoda.jpg) | 크기 조정 |
| 존스홉킨스 대학교 | `story_photos/jhu/season.jpg` | Laura Swiecicki | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Baltimore Snowpocalypse.jpg](https://commons.wikimedia.org/wiki/File:Baltimore_Snowpocalypse.jpg) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/hero.jpg` | Mefman00 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [The Philadelphia skyline (cropped).jpg](https://commons.wikimedia.org/wiki/File:The_Philadelphia_skyline_%28cropped%29.jpg) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/dept.jpg` | Austinmurphy | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [Perelman Center Advanced Medicine, 2016-Feb.jpg](https://commons.wikimedia.org/wiki/File:Perelman_Center_Advanced_Medicine,_2016-Feb.jpg) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/city.jpg` | ajay\_suresh | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Rittenhouse Square (53586897744).jpg](https://commons.wikimedia.org/wiki/File:Rittenhouse_Square_%2853586897744%29.jpg) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/nature.jpg` | SidewalkMD | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Schuylkill River Trail from the South St. bridge.jpg](https://commons.wikimedia.org/wiki/File:Schuylkill_River_Trail_from_the_South_St._bridge.jpg) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/neighborhood.jpg` | Smallbones | Public domain | [Hamilton Family Estate W Philly.JPG](https://commons.wikimedia.org/wiki/File:Hamilton_Family_Estate_W_Philly.JPG) | 크기 조정 |
| 펜실베이니아 대학교 | `story_photos/penn/weekend.jpg` | Zhicheng Zhao | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Philadelphia Museum of Art & Fairmount Water Works.jpg](https://commons.wikimedia.org/wiki/File:Philadelphia_Museum_of_Art_%26_Fairmount_Water_Works.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/hero.jpg` | NevinThompson | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Sunset over Washington Heights with the George Washington Bridge, New York City, October 2024 (2).jpg](https://commons.wikimedia.org/wiki/File:Sunset_over_Washington_Heights_with_the_George_Washington_Bridge,_New_York_City,_October_2024_%282%29.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/dept.jpg` | ajay\_suresh | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Columbia Mailman School of Public Health (51241931979).jpg](https://commons.wikimedia.org/wiki/File:Columbia_Mailman_School_of_Public_Health_%2851241931979%29.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/city.jpg` | NevinThompson | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Broadway crossing, Washington Heights, New York City, October 2024.jpg](https://commons.wikimedia.org/wiki/File:Broadway_crossing,_Washington_Heights,_New_York_City,_October_2024.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/nature.jpg` | Jay Dobkin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [George Washington Bridge from Ft Tryon Park 02.jpg](https://commons.wikimedia.org/wiki/File:George_Washington_Bridge_from_Ft_Tryon_Park_02.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/neighborhood.jpg` | Beyond My Ken | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [2021 George Washington Bridge, Fort Lee, and the Palisades in winter 1.jpg](https://commons.wikimedia.org/wiki/File:2021_George_Washington_Bridge,_Fort_Lee,_and_the_Palisades_in_winter_1.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/weekend.jpg` | Cornflower123 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [The Met Cloisters side view.jpg](https://commons.wikimedia.org/wiki/File:The_Met_Cloisters_side_view.jpg) | 크기 조정 |
| 컬럼비아 대학교 | `story_photos/columbia/season.jpg` | Lionel Martinez | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [Fort Tryon Park Winter Walks 2013.jpg](https://commons.wikimedia.org/wiki/File:Fort_Tryon_Park_Winter_Walks_2013.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/hero.jpg` | Paul Hermans | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Empire State Building op Madison Square 2-03-2016 14-36-17.JPG](https://commons.wikimedia.org/wiki/File:Empire_State_Building_op_Madison_Square_2-03-2016_14-36-17.JPG) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/dept.jpg` | Joe Mabel | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [New York University Medical Center from the East River 01.jpg](https://commons.wikimedia.org/wiki/File:New_York_University_Medical_Center_from_the_East_River_01.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/city.jpg` | Bohemian Baltimore | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Korea Way 01.jpg](https://commons.wikimedia.org/wiki/File:Korea_Way_01.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/nature.jpg` | Christian David | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Bow Bridge with the Central Park South skyline, Central Park, Manhattan, New York.jpg](https://commons.wikimedia.org/wiki/File:Bow_Bridge_with_the_Central_Park_South_skyline,_Central_Park,_Manhattan,_New_York.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/neighborhood.jpg` | 1103 NYC | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Lexington and E 36th.jpg](https://commons.wikimedia.org/wiki/File:Lexington_and_E_36th.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/weekend.jpg` | Hugo Schneider | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [Metropolitan Museum of Art (The Met) - Central Park, NYC.jpg](https://commons.wikimedia.org/wiki/File:Metropolitan_Museum_of_Art_%28The_Met%29_-_Central_Park,_NYC.jpg) | 크기 조정 |
| 뉴욕 대학교 | `story_photos/nyu/season.jpg` | Beyond My Ken | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Madison Square 2010 blizzard.jpg](https://commons.wikimedia.org/wiki/File:Madison_Square_2010_blizzard.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/hero.jpg` | w\_lemay | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [Law Quadrangle, University of Michigan, University Avenue and State Street, Ann Arbor, MI - 54381402138.jpg](https://commons.wikimedia.org/wiki/File:Law_Quadrangle,_University_of_Michigan,_University_Avenue_and_State_Street,_Ann_Arbor,_MI_-_54381402138.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/dept_michigan-statistics.jpg` | w\_lemay | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [West Hall, University of Michigan, University Avenue, Ann Arbor, MI - 54381166606.jpg](https://commons.wikimedia.org/wiki/File:West_Hall,_University_of_Michigan,_University_Avenue,_Ann_Arbor,_MI_-_54381166606.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/dept_michigan-biostatistics.jpg` | w\_lemay | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [School of Public Health Building, University of Michigan, Observatory Street and Medical Center Drive, Ann Arbor, MI.jpg](https://commons.wikimedia.org/wiki/File:School_of_Public_Health_Building,_University_of_Michigan,_Observatory_Street_and_Medical_Center_Drive,_Ann_Arbor,_MI.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/city.jpg` | w\_lemay | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [Michigan Theater, Liberty Street, Ann Arbor, MI - 54381411838.jpg](https://commons.wikimedia.org/wiki/File:Michigan_Theater,_Liberty_Street,_Ann_Arbor,_MI_-_54381411838.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/nature.jpg` | Michael Barera | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Ann Arbor July 2024 10 (Huron River).jpg](https://commons.wikimedia.org/wiki/File:Ann_Arbor_July_2024_10_%28Huron_River%29.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/neighborhood.jpg` | Michael Barera | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [University of Michigan August 2013 046 (Northwood Community Apartments).jpg](https://commons.wikimedia.org/wiki/File:University_of_Michigan_August_2013_046_%28Northwood_Community_Apartments%29.jpg) | 크기 조정 |
| 미시간 대학교 앤아버 | `story_photos/michigan/weekend.jpg` | Lectrician2 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Michigan Stadium Aerial.jpg](https://commons.wikimedia.org/wiki/File:Michigan_Stadium_Aerial.jpg) | 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/hero.jpg` | Wikideas1 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Madison, Wisconsin skyline.jpg](https://commons.wikimedia.org/wiki/File:Madison,_Wisconsin_skyline.jpg) | 가운데를 16:9로 잘라 내고 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/dept_wisconsin-madison-biomedical-data-science.jpg` | Chris Rycroft from Madison, Wisconsin, United States | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Looking west along Observatory Drive toward the Wisconsin Alumni Research Foundation building (53326123923).jpg](https://commons.wikimedia.org/wiki/File:Looking_west_along_Observatory_Drive_toward_the_Wisconsin_Alumni_Research_Foundation_building_%2853326123923%29.jpg) | 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/city.jpg` | Warren LeMay from Covington, KY, United States | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [Wisconsin State Capitol, Capitol Square, Madison, WI (52734142484).jpg](https://commons.wikimedia.org/wiki/File:Wisconsin_State_Capitol,_Capitol_Square,_Madison,_WI_%2852734142484%29.jpg) | 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/nature.jpg` | TravelingOtter from Houston, Texas, USA | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0) | [Lake Monona - Madison, Wisconsin (9087882777).jpg](https://commons.wikimedia.org/wiki/File:Lake_Monona_-_Madison,_Wisconsin_%289087882777%29.jpg) | 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/neighborhood.jpg` | Paul R. Burley | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Machinery Row Madison Wisconsin 2021-3707.jpg](https://commons.wikimedia.org/wiki/File:Machinery_Row_Madison_Wisconsin_2021-3707.jpg) | 크기 조정 |
| 위스콘신 대학교 매디슨 | `story_photos/wisc/weekend.jpg` | Brainandforce | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0) | [Sunset over Lake Mendota by Memorial Union Terrace.jpg](https://commons.wikimedia.org/wiki/File:Sunset_over_Lake_Mendota_by_Memorial_Union_Terrace.jpg) | 크기 조정 |
| 일리노이 대학교 어바나-섐페인 | `story_photos/uiuc/hero.jpg` | Daniel Schwen | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [UIUC Illini Union and Main Quad.jpg](https://commons.wikimedia.org/wiki/File:UIUC_Illini_Union_and_Main_Quad.jpg) | 가운데를 16:9로 잘라 내고 크기 조정 |
| 일리노이 대학교 어바나-섐페인 | `story_photos/uiuc/city.jpg` | Pwojdacz | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [GreenStreetCampustownChampaignIllinois.JPG](https://commons.wikimedia.org/wiki/File:GreenStreetCampustownChampaignIllinois.JPG) | 크기 조정 |
| 일리노이 대학교 어바나-섐페인 | `story_photos/uiuc/nature.jpg` | Daniel Schwen | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Corn fields near Royal, Illinois (cropped).jpg](https://commons.wikimedia.org/wiki/File:Corn_fields_near_Royal,_Illinois_%28cropped%29.jpg) | 가운데를 16:9로 잘라 내고 크기 조정 |
| 일리노이 대학교 어바나-섐페인 | `story_photos/uiuc/neighborhood.jpg` | Jim Roberts | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Downtown Urbana Historic District (Champaign County Courthouse).jpg](https://commons.wikimedia.org/wiki/File:Downtown_Urbana_Historic_District_%28Champaign_County_Courthouse%29.jpg) | 크기 조정 |
| 일리노이 대학교 어바나-섐페인 | `story_photos/uiuc/weekend.jpg` | Ronald Douglas Frazier | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Allerton Park and Retreat Center - 48765550531.jpg](https://commons.wikimedia.org/wiki/File:Allerton_Park_and_Retreat_Center_-_48765550531.jpg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/hero.jpg` | William Yeung | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) | [Old Well (42522262).jpeg](https://commons.wikimedia.org/wiki/File:Old_Well_%2842522262%29.jpeg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/dept.jpg` | Shadle | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [UNC School of Public Health.jpg](https://commons.wikimedia.org/wiki/File:UNC_School_of_Public_Health.jpg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/city.jpg` | Mx. Granger | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Franklin Street, Chapel Hill in August 2015.jpg](https://commons.wikimedia.org/wiki/File:Franklin_Street,_Chapel_Hill_in_August_2015.jpg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/nature.jpg` | Hameltion | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Coker Arboretum stream 2023-06-27.jpg](https://commons.wikimedia.org/wiki/File:Coker_Arboretum_stream_2023-06-27.jpg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/neighborhood.jpg` | Mx. Granger | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [The Station, Carrboro.jpg](https://commons.wikimedia.org/wiki/File:The_Station,_Carrboro.jpg) | 크기 조정 |
| 노스캐롤라이나 대학교 채플힐 | `story_photos/unc/weekend.jpg` | Sdkb | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Sarah P. Duke Gardens lawn.jpg](https://commons.wikimedia.org/wiki/File:Sarah_P._Duke_Gardens_lawn.jpg) | 크기 조정 |
| 에모리 대학교 | `story_photos/emory/hero.jpg` | Revesq | Public domain | [CandlerLibrary.jpg](https://commons.wikimedia.org/wiki/File:CandlerLibrary.jpg) | 가운데를 16:9로 잘라 내고 크기 조정 |
| 에모리 대학교 | `story_photos/emory/dept.jpg` | Countzander | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [School of Medicine Emory.jpg](https://commons.wikimedia.org/wiki/File:School_of_Medicine_Emory.jpg) | 크기 조정 |
| 에모리 대학교 | `story_photos/emory/city.jpg` | Ɱ | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Decatur courthouse north side.jpg](https://commons.wikimedia.org/wiki/File:Decatur_courthouse_north_side.jpg) | 크기 조정 |
| 에모리 대학교 | `story_photos/emory/nature.jpg` | Haha169 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Lullwater Candler Lake.jpg](https://commons.wikimedia.org/wiki/File:Lullwater_Candler_Lake.jpg) | 크기 조정 |
| 에모리 대학교 | `story_photos/emory/neighborhood.jpg` | Marc Merlin | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Mature ginkgo tree in Virginia-Highland neighborhood of Atlanta in late November.jpg](https://commons.wikimedia.org/wiki/File:Mature_ginkgo_tree_in_Virginia-Highland_neighborhood_of_Atlanta_in_late_November.jpg) | 크기 조정 |
| 에모리 대학교 | `story_photos/emory/weekend.jpg` | John Phelan | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0) | [Atlanta Beltline Eastside Trail, Inman Park GA.jpg](https://commons.wikimedia.org/wiki/File:Atlanta_Beltline_Eastside_Trail,_Inman_Park_GA.jpg) | 가운데를 16:9로 잘라 내고 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/hero.jpg` | Gunnar Klack | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Baker-Library-Dartmouth-College-Hanover-New-Hampshire-05-2018a.jpg](https://commons.wikimedia.org/wiki/File:Baker-Library-Dartmouth-College-Hanover-New-Hampshire-05-2018a.jpg) | 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/dept.jpg` | Jared C. Benedict | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Aerial view of Dartmouth Hitchcock Medical Center in Lebanon New Hampshire on 2015-07-06.jpg](https://commons.wikimedia.org/wiki/File:Aerial_view_of_Dartmouth_Hitchcock_Medical_Center_in_Lebanon_New_Hampshire_on_2015-07-06.jpg) | 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/city.jpg` | Artaxerxes | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Ramunto's Brick & Brew Pizzeria downtown Hanover NH October 2017.jpg](https://commons.wikimedia.org/wiki/File:Ramunto%27s_Brick_%26_Brew_Pizzeria_downtown_Hanover_NH_October_2017.jpg) | 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/nature.jpg` | Betsyin NE | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Summer Dream.JPG](https://commons.wikimedia.org/wiki/File:Summer_Dream.JPG) | 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/neighborhood.jpg` | Ken Gallager at English Wikipedia | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) | [WestLebNH2012.jpg](https://commons.wikimedia.org/wiki/File:WestLebNH2012.jpg) | 크기 조정 |
| 다트머스 대학교 | `story_photos/dartmouth/weekend.jpg` | Robert Linsdell from St. Andrews, Canada | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Echo Lake, Profile Rd, Franconia (494041) (11865772445).jpg](https://commons.wikimedia.org/wiki/File:Echo_Lake,_Profile_Rd,_Franconia_%28494041%29_%2811865772445%29.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/hero.jpg` | Lectrician2 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Ohio Stadium Aerial.jpg](https://commons.wikimedia.org/wiki/File:Ohio_Stadium_Aerial.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/dept.jpg` | Maria Rimmel | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Cunz Hall.JPG](https://commons.wikimedia.org/wiki/File:Cunz_Hall.JPG) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/city.jpg` | Ɱ | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Columbus, OH - Short North 04.jpg](https://commons.wikimedia.org/wiki/File:Columbus,_OH_-_Short_North_04.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/nature.jpg` | James St. John | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Olentangy River (Kelley Park-Delawanda Park, Columbus, Ohio, USA) 2 (25869953554).jpg](https://commons.wikimedia.org/wiki/File:Olentangy_River_%28Kelley_Park-Delawanda_Park,_Columbus,_Ohio,_USA%29_2_%2825869953554%29.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/neighborhood.jpg` | Ohio Redevelopment Projects - ODSA | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Grandview Heights-Grandview Yard (CORF) - 15803287166.jpg](https://commons.wikimedia.org/wiki/File:Grandview_Heights-Grandview_Yard_%28CORF%29_-_15803287166.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/weekend.jpg` | James St. John | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [Upper Falls (Old Man's Cave Gorge, Hocking Hills, Ohio, USA) 6 (34875512815).jpg](https://commons.wikimedia.org/wiki/File:Upper_Falls_%28Old_Man%27s_Cave_Gorge,_Hocking_Hills,_Ohio,_USA%29_6_%2834875512815%29.jpg) | 크기 조정 |
| 오하이오 주립대학교 | `story_photos/osu/season.jpg` | Michael Barera | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [The Ohio State University December 2013 22 (Mirror Lake).jpg](https://commons.wikimedia.org/wiki/File:The_Ohio_State_University_December_2013_22_%28Mirror_Lake%29.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/hero.jpg` | Cbaile19 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Cathedral of Learning and Carnegie, Oakland, Pittsburgh, 2015-03-30.jpg](https://commons.wikimedia.org/wiki/File:Cathedral_of_Learning_and_Carnegie,_Oakland,_Pittsburgh,_2015-03-30.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/dept.jpg` | TheZachMorrisExperience | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [CrabtreeHallPitt.jpg](https://commons.wikimedia.org/wiki/File:CrabtreeHallPitt.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/city.jpg` | RealNordyNed | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [A view of Cathedral of Learning from Forbes Avenue.jpg](https://commons.wikimedia.org/wiki/File:A_view_of_Cathedral_of_Learning_from_Forbes_Avenue.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/nature.jpg` | Cbaile19 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Point from Mount Washington, 2015-10-26, 01.jpg](https://commons.wikimedia.org/wiki/File:Point_from_Mount_Washington,_2015-10-26,_01.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/neighborhood.jpg` | Cbaile19 | [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en) | [Corner of Walnut and Copeland Streets, Shadyside, 2025-08-13.jpg](https://commons.wikimedia.org/wiki/File:Corner_of_Walnut_and_Copeland_Streets,_Shadyside,_2025-08-13.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/weekend.jpg` | Indies1 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Ohiopyle Falls, Pennsylvania.jpg](https://commons.wikimedia.org/wiki/File:Ohiopyle_Falls,_Pennsylvania.jpg) | 크기 조정 |
| 피츠버그 대학교 | `story_photos/pitt/season.jpg` | Benjamin Hollis from Seattle, WA, USA | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0) | [CathedralofLearningLawinWinter.jpg](https://commons.wikimedia.org/wiki/File:CathedralofLearningLawinWinter.jpg) | 크기 조정 |
| 노스캐롤라이나 주립대학 | `story_photos/ncsu/hero.jpg` | Abhiram Juvvadi | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Raleigh Skyline.jpg](https://commons.wikimedia.org/wiki/File:Raleigh_Skyline.jpg) | 크기 조정 |
| 노스캐롤라이나 주립대학 | `story_photos/ncsu/dept.jpg` | Surrahwall | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0) | [Brickyard.JPG](https://commons.wikimedia.org/wiki/File:Brickyard.JPG) | 크기 조정 |
| 노스캐롤라이나 주립대학 | `story_photos/ncsu/city.jpg` | www.fayettevillestreet.com | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Fayetteville Street in Raleigh, North Carolina - long view.jpg](https://commons.wikimedia.org/wiki/File:Fayetteville_Street_in_Raleigh,_North_Carolina_-_long_view.jpg) | 크기 조정 |
| 노스캐롤라이나 주립대학 | `story_photos/ncsu/nature.jpg` | Monumenteer2014camper | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Water and boathouse at Umstead State Park 2014.jpg](https://commons.wikimedia.org/wiki/File:Water_and_boathouse_at_Umstead_State_Park_2014.jpg) | 크기 조정 |
| 노스캐롤라이나 주립대학 | `story_photos/ncsu/weekend.jpg` | FOCIIS Photography | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) | [Wrightsville Beach Aerial Photo.jpg](https://commons.wikimedia.org/wiki/File:Wrightsville_Beach_Aerial_Photo.jpg) | 크기 조정 |

## 라이선스

- 사진: 위 표에 적은 각 사진의 라이선스
- 지도 경계선: 위 ISC 고지
- 캠퍼스 지도 자료(`campus_osm/*.json`): OpenStreetMap 자료에서 만든 파생 데이터베이스, © OpenStreetMap contributors, [Open Database License(ODbL 1.0)](https://opendatacommons.org/licenses/odbl/1-0/)
- 이 페이지의 글과 코드: 따로 라이선스를 붙이지 않았습니다.
