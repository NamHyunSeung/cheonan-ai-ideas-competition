# Cheonan AI Ideas Competition

Village-level transit accessibility in Dong-myeon, Buk-myeon, Seongnam-myeon, Susin-myeon, and Gwangdeok-myeon, Dongnam-gu, Cheonan. This project uses December 2026 research to identify where walking to a bus stop is difficult and to document the available alternatives.

## Open the results

- [Latest interactive accessibility map](maps/천안_5개면_정류장_지번_행정리_판정지도.html) — walking distance, steepest 90 m segment, bus-stop evidence, and parcel checks. Download the HTML and open it in a browser.
- [Final village accessibility results](data/천안_5개면_행정리별_도보접근성_최종.csv) and [slope estimates](data/천안_5개면_행정리별_도보접근성_경사도추정.csv).
- [Bus-stop verification record](data/천안_5개면_시내버스_정차_재검증_근거.csv) and [31 stops for official administrative-village confirmation](data/천안시_행정리_관할_공식확인_대상정류장_31건.csv).
- [Demand-responsive transport map](images/천안_DRT_운행지역.png) — representative locations confirmed by the available sources. Earlier versions of the maps and tables are also included.

![Demand-responsive transport locations in Cheonan](images/천안_DRT_운행지역.png)

## Findings

- The comparison covers 133 administrative villages. Ten village origins are at least 1 km on foot from the selected bus stop. Five additional villages are below 1 km and have an estimated grade of at least 10% on their steepest 90 m segment.
- The bus-stop review found 91 village-level stop matches, 5 shared-service cases, and 3 stops in adjoining legal villages. Within 31 cases with bus service in the same legal village, the parcel review identified 4 same-main-number candidates and left 27 cases with insufficient evidence. Three villages had no registered stop point within their legal-village boundaries.
- Distances describe walking routes from the mapped village origins. Grades are estimates. Demand-responsive transport points show documented examples, and the full current list of Majung Taxi villages and pickup/drop-off locations remains unverified.

## Sources

- [Cheonan bus timetables](https://its.cheonan.go.kr/bis/timeTable.do) and [national bus stop locations](https://www.data.go.kr/data/15067528/fileData.do)
- [Cheonan village jurisdiction ordinance](https://www.elis.go.kr/alrpop/alrDtlsPop?alrNo=44130103249062&histNo=049), [LX legal-village boundaries](https://geomarket.kr/user/dataset/view.do?data_sn=165), and [VWorld continuous cadastral map](https://www.vworld.kr/dtmk/dtmk_ntads_s002.do?dsId=30563&pageIndex=2)
- [SGIS administrative boundaries](https://sgis.mods.go.kr/view/pss/openDataIntrcn) and [OpenStreetMap data attribution](https://www.openstreetmap.org/copyright)
- [Chungcheongnam-do public taxi guide](https://transport.chungnam.go.kr/guide/taxi.do) and [Cheonan Majung Taxi reporting, December 2026](https://m.joongdo.co.kr/view.php?key=20261214010004599)
