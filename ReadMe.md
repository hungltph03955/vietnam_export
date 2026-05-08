# Data Pipeline Tu Dong Crawl Du Lieu Hang Hai

## 1. Muc tieu bai toan

Xay dung mot data pipeline tu dong thu thap, chuan hoa va phan tich du lieu hang hai de tra loi cau hoi:

**Mat hang nao duoc xuat khau nhieu nhat tu Viet Nam sang cac nuoc chau Au?**

Pipeline can:

- Thu thap du lieu tu nhieu nguon lien quan den van tai bien, khai bao hai quan, cang bien, trade statistics.
- Chuan hoa thong tin shipment, cang di, cang den, quoc gia dich, ten hang hoa, HS code, trong luong, so container, ETA/ETD.
- Ghep noi du lieu hang hai voi du lieu thuong mai de xac dinh top commodity theo gia tri, san luong, so luong chuyen.
- Cap nhat dinh ky hang ngay hoac hang tuan.

## 2. KPI dau ra

Pipeline can sinh ra cac chi so chinh:

- Top 10 mat hang xuat khau tu Viet Nam sang chau Au theo:
  - Tong trong luong
  - Tong so container
  - Tong gia tri FOB/CIF neu co
  - So chuyen hang
- Top 10 quoc gia chau Au nhap khau hang tu Viet Nam
- Top cang xuat phat tai Viet Nam
- Xu huong theo thang/quy
- Mapping giua `commodity_name` va `hs_code`

## 3. Nguon du lieu de crawl

Nen chia nguon thanh 4 nhom, nhung khong nen crawl tat ca ngay tu dau. He thong phan tich can uu tien nguon co tinh on dinh, co schema ro rang, co kha nang tu dong hoa, va co gia tri truc tiep cho cau hoi "mat hang nao xuat khau nhieu nhat".

Quy uoc muc uu tien:

- `P0`: bat buoc cho MVP, nen lam truoc.
- `P1`: nen them sau khi MVP chay on dinh.
- `P2`: bo sung khi can realtime, shipment-level hoac buyer/supplier intelligence.
- `P3`: chi dung neu co license, ngan sach hoac nhu cau chuyen sau.

### 3.1. Nguon trade statistics

Day la nhom nen uu tien cao nhat vi tra loi truc tiep duoc top commodity theo HS code, gia tri va khoi luong. Nen dung lam "source of truth" cho analytics mart, sau do moi enrich bang shipment/vessel data.

| Nguon | Loai truy cap | Du lieu lay duoc | Han che | Uu tien |
| --- | --- | --- | --- | --- |
| UN Comtrade Plus | REST API JSON/CSV, bulk/async cho goi premium | Export/import theo reporter, partner, HS code, thang/nam, trade value, quantity, gross/net weight, mode of transport neu co | Can API key de dung on dinh; free tier bi gioi han request/record; du lieu phu thuoc ky bao cao cua tung nuoc; co latency theo thang | `P0` |
| Eurostat Comext | REST API SDMX/JSON-stat/CSV, bulk CSV hang thang | EU import tu Vietnam theo member state, HS/CN code, thang/nam, value, quantity | Comext dataset rat lon, API can filter chat; CN8 can map ve HS6; khong phai du lieu shipment-level | `P0` |
| National Statistics Office of Vietnam (NSO/GSO) | Download Excel/CSV tu website, crawl HTML listing | Tong kim ngach xuat nhap khau theo thang, nhom hang, thi truong lon | Do chi tiet thuong khong den shipment-level; format file co the thay doi; can parse Excel tieng Viet/Anh | `P1` |
| Vietnam Customs / Hai quan Viet Nam | Website report, Excel/PDF/HTML; API neu co quyen truy cap rieng | So lieu chinh thuc ve xuat nhap khau, HS code, thi truong, ky bao cao | API cong khai khong phai luc nao cung san co; PDF/Excel khong on dinh; shipment-level thuong can mua/license | `P1` |
| ITC Trade Map | Web portal, export Excel thu cong sau dang nhap | Trade indicator, market share, trend, unit value, du lieu annual/monthly/quarterly | Khong phu hop crawl tu dong neu khong co dieu khoan/API ro rang; co gioi han truy cap theo subscription | `P2` |
| Commercial Vietnam customs data providers | API/CSV/XLSX theo hop dong | Shipment-level, exporter/importer, HS code, port, value, quantity | Chi phi cao; can kiem tra license; chat luong va coverage tuy vendor | `P3` |

Khuyen nghi cho MVP:

- Dung `UN Comtrade` de lay export cua Vietnam sang tung nuoc chau Au theo HS6 va thang.
- Dung `Eurostat Comext` de doi chieu mirror data: EU import tu Vietnam theo HS/CN va thang.
- Dung `NSO/GSO` lam nguon tham chieu tong hop va sanity check theo thang.

### 3.2. Nguon shipment / vessel / port call

Nhom nay giup bo sung dau moi van chuyen thuc te: tau nao, cang nao, ETA/ETD, carrier nao. Tuy nhien, no khong luon co commodity/HS code, nen khong nen dung mot minh de xep hang mat hang.

| Nguon | Loai truy cap | Du lieu lay duoc | Han che | Uu tien |
| --- | --- | --- | --- | --- |
| Portal cang/terminal Viet Nam: Cat Lai, Cai Mep, Gemalink, CMIT, Hai Phong, Da Nang | HTML table, file Excel/PDF, doi khi co API noi bo | Lich tau, ETA/ETD, vessel, voyage, terminal, carrier | HTML de thay doi; nhieu site dung JS/captcha; thuong khong co commodity/HS; can mapping port/terminal | `P1` |
| Shipping line schedule: Maersk, CMA CGM, MSC, Hapag-Lloyd, ONE, Evergreen, Yang Ming | Web schedule, API/EDI neu co hop dong | Route, POL/POD, vessel, voyage, cut-off, ETA/ETD | Public website co rate limit/captcha; API thuong can customer/partner access; khong co commodity | `P1` |
| AIS provider: MarineTraffic, VesselFinder, Spire Maritime, exactEarth | REST API JSON/XML, GraphQL, webhook/batch tuy vendor | Vessel position, destination, ETA, draught, port calls, voyage, vessel master data | Co phi; coverage phu thuoc terrestrial/satellite AIS; destination/ETA do thuyen truong nhap co the sai; khong co commodity | `P2` |
| Public vessel/port pages: MarineTraffic public, VesselFinder public, SeaRates, Maritime Optima, ShipInfo | HTML crawl | Vessel in port, arrivals/departures, port metadata | Dieu khoan crawl can kiem tra; layout thay doi; du lieu co the bi che/missing; khong on dinh cho production | `P2` |
| Bill of Lading / customs shipment vendors: Panjiva, ImportGenius, Export Genius, VietnamTrade data vendors | API/CSV/XLSX theo license | Shipment-level, shipper/consignee, HS, commodity, weight, value, port | Rat co gia tri nhung chi phi cao; phu thuoc license; can xu ly PII/compliance; coverage khong dong deu | `P3` |

Khuyen nghi cho MVP:

- Neu chua co license shipment-level, chi nen crawl `port/terminal schedule` de co fact phu ve vessel/port.
- Khong dung AIS de suy luan commodity. AIS chi nen dung de xac thuc movement, ETA/ETD va port call.
- Neu co ngan sach, uu tien vendor co `bill of lading + HS code + weight/value` hon AIS, vi phu hop cau hoi phan tich mat hang hon.

### 3.3. Nguon danh muc tham chieu

Nhom nay bat buoc de chuan hoa du lieu. Nen tai ve dinh ky, luu version, va khong phu thuoc vao crawl runtime.

| Nguon | Loai truy cap | Du lieu lay duoc | Han che | Uu tien |
| --- | --- | --- | --- | --- |
| UNECE UN/LOCODE | CSV/TXT/MDB download | Ma cang/dia diem 5 ky tu, country code, location name, function, coordinates neu co | Cap nhat theo ky, ten cang co bien the; can map terminal noi bo ve port LOCODE | `P0` |
| ISO 3166 / UN M49 | CSV/XML/XLS hoac reference package | Country code ISO2/ISO3/numeric, region/subregion | ISO dataset chinh thuc co the can goi download/subscription; can them flag EU rieng | `P0` |
| WCO HS Nomenclature | Web reference, CSV/XML co phi; file correlation table | HS2/HS4/HS6, mo ta HS, mapping phien ban 2017/2022 | Full CSV/XML chinh thuc co phi; HS quoc gia co the mo rong 8-10 digit; can quan ly version | `P0` |
| Eurostat CN/HS correspondence | CSV/bulk metadata | Mapping CN8 ve HS6, EU commodity description | Can xu ly nhieu phien ban theo nam; dataset metadata lon | `P1` |
| Carrier / shipping line master | Tu dien noi bo CSV + website carrier/alliance | Carrier code, ten chuan, alias, alliance | Khong co mot nguon mo hoan hao; phai maintain alias thu cong | `P1` |
| Port terminal master Viet Nam | Tu dien noi bo CSV | Mapping terminal -> port -> UN/LOCODE, region, operator | Can build thu cong tu nhieu nguon; cap nhat khi them terminal moi | `P1` |

Khuyen nghi cho MVP:

- Tao truoc `dim_country`, `dim_port`, `dim_hs_code`.
- Luu version cho `hs_code_version`, `locode_version`, `country_code_version`.
- Tach `dim_terminal` rieng neu crawl lich tau tu nhieu terminal.

### 3.4. Nguon bo sung

Nhom nay khong tra loi cau hoi chinh, nhung can cho quy doi gia tri, giai thich bien dong va lam dashboard tot hon.

| Nguon | Loai truy cap | Du lieu lay duoc | Han che | Uu tien |
| --- | --- | --- | --- | --- |
| Ty gia: State Bank of Vietnam, IMF, World Bank, exchangerate API | API/CSV/HTML | VND/USD, EUR/USD, ty gia theo ngay/thang | Ty gia theo ngay co nhieu loai: buy/sell/central; can chon 1 rule quy doi nhat quan | `P1` |
| Calendar ngay nghi: Vietnam va EU countries | CSV/ICS/API | Ngay nghi, le, working day flag | Khac nhau theo tung nuoc EU; chi dung de giai thich trend, khong phai fact chinh | `P2` |
| Commodity alias dictionary | CSV noi bo, manual review queue | Tu dong nghia commodity, mapping keyword -> HS/commodity group | Can review thu cong; fuzzy match co nguy co sai HS | `P0` |
| Company master / exporter directory | CSV/API/vendor | Ten doanh nghiep, ma so thue, nganh, dia chi | Co van de license/privacy; ten cong ty co nhieu bien the; khong can cho MVP neu chi phan tich commodity | `P3` |

### 3.5. Thu tu uu tien trien khai nguon

Nen trien khai theo thu tu sau:

1. `P0 - Reference`: UN/LOCODE, country/EU list, HS code, commodity alias dictionary.
2. `P0 - Trade statistics`: UN Comtrade + Eurostat Comext de build mart top commodity.
3. `P1 - Vietnam official summary`: NSO/GSO hoac Vietnam Customs report de sanity check tong kim ngach.
4. `P1 - Port/terminal schedules`: crawl 1-2 cang lon nhu Cat Lai/Cai Mep/Hai Phong de enrich POL/ETD/ETA.
5. `P2 - AIS`: chi them khi can realtime vessel tracking hoac doi chieu port call.
6. `P3 - Bill of lading/vendor`: them khi can shipment-level, exporter/importer, buyer/supplier hoac do chinh xac cao theo shipment.

Ket luan uu tien:

- De tra loi "mat hang nao xuat khau nhieu nhat", uu tien `trade statistics + HS reference`.
- De tra loi "di qua cang nao, tau nao, carrier nao", them `port schedule + AIS`.
- De tra loi "cong ty nao xuat, nguoi mua nao nhap", can `bill of lading/customs shipment vendor`.

## 4. Pham vi phan tich

### 4.1. Dau vao can loc

- Origin country = `Vietnam`
- Destination country thuoc `EU/Europe target list`
- Mode = `Sea freight`

### 4.2. Danh sach quoc gia chau Au muc tieu

Toi thieu nen gom:

- Germany
- Netherlands
- Belgium
- France
- Italy
- Spain
- Portugal
- Poland
- Czech Republic
- Romania
- Sweden
- Denmark
- Finland
- Ireland
- Austria
- Greece

Nen luu danh sach nay trong bang dimension rieng de de mo rong.

## 5. Kien truc tong the

```text
[Crawler/API Collectors]
        |
        v
[Raw Landing Zone]
        |
        v
[Data Validation + Parsing + Normalization]
        |
        +--> [Reference Mapping: HS / Port / Country / Carrier]
        |
        v
[Curated Warehouse]
        |
        +--> [Analytics Mart: VN -> EU Exports]
        |
        v
[Dashboard / Report / Alerts]
```

## 6. De xuat cau truc thu muc

```text
project/
  crawlers/
    maritime/
    trade_stats/
    reference/
  configs/
    sources/
    countries/
    hs_mapping/
  data/
    raw/
    staging/
    curated/
    marts/
  sql/
    ddl/
    transforms/
    marts/
  orchestration/
    airflow_dags/
  notebooks/
  tests/
  docs/
```

## 7. Thiet ke pipeline theo layer

### 7.1. Layer 1 - Ingestion

Muc tieu:

- Crawl HTML, download CSV/XLSX, goi API
- Luu du lieu goc de audit va reprocess

Output:

- File raw theo ngay crawl
- Metadata crawl: source, timestamp, status code, checksum

Quy uoc dat ten:

```text
data/raw/{source_name}/{yyyy}/{mm}/{dd}/payload_{timestamp}.json
data/raw/{source_name}/{yyyy}/{mm}/{dd}/payload_{timestamp}.csv
```

Bang metadata ingestion:

- `source_name`
- `crawl_time`
- `file_path`
- `http_status`
- `row_count`
- `checksum`
- `job_id`

### 7.2. Layer 2 - Staging

Muc tieu:

- Parse du lieu raw
- Chuan ten cot
- Convert timezone, date, number format
- Loai bo duplicate co ban

Schema staging goi y:

- `shipment_id`
- `source_name`
- `vessel_name`
- `voyage_no`
- `carrier_name`
- `origin_port`
- `origin_country`
- `destination_port`
- `destination_country`
- `etd`
- `eta`
- `commodity_raw`
- `container_count`
- `gross_weight_kg`
- `volume_cbm`
- `shipper_name`
- `consignee_name`
- `hs_code_raw`
- `crawl_time`

### 7.3. Layer 3 - Normalization

Muc tieu:

- Chuan hoa `commodity_raw` thanh `commodity_normalized`
- Map `origin_port`, `destination_port` vao UN/LOCODE
- Chuan hoa quoc gia dich
- Suy luan `eu_flag`
- Map `hs_code_raw` hoac commodity text sang HS code chuan

Ky thuat de xac dinh mat hang:

- Rule-based keyword mapping
- Tu dien dong nghia cho ten hang
- Fuzzy matching
- Embedding/text similarity neu ten hang qua nhieu bien the
- Uu tien HS code chinh thuc neu nguon co san

### 7.4. Layer 4 - Curated Warehouse

Bang fact chinh:

#### `fact_maritime_shipments`

- `shipment_sk`
- `shipment_id`
- `shipment_date`
- `origin_port_sk`
- `destination_port_sk`
- `origin_country_sk`
- `destination_country_sk`
- `carrier_sk`
- `commodity_sk`
- `hs_sk`
- `container_count`
- `gross_weight_kg`
- `volume_cbm`
- `source_name`
- `is_eu_destination`

Bang dimension:

- `dim_country`
- `dim_port`
- `dim_carrier`
- `dim_commodity`
- `dim_hs_code`
- `dim_date`

### 7.5. Layer 5 - Analytics Mart

Bang tong hop muc tieu:

#### `mart_vn_eu_export_commodity`

- `year_month`
- `destination_country`
- `hs_code`
- `commodity_name`
- `shipment_count`
- `total_container_count`
- `total_weight_kg`
- `total_volume_cbm`
- `total_trade_value_usd`

## 8. Logic business chinh

### 8.1. Dieu kien xac dinh shipment hop le

- `origin_country = Vietnam`
- `destination_country in EU_country_list`
- Shipment co thong tin commodity hoac HS code
- Khong bi danh dau duplicate

### 8.2. Ranking top mat hang

Co 3 cach ranking:

1. Theo `total_trade_value_usd`
2. Theo `total_weight_kg`
3. Theo `shipment_count` hoac `total_container_count`

Uu tien:

- Neu co gia tri thuong mai: dung `total_trade_value_usd`
- Neu khong co gia tri: dung `gross_weight_kg`
- Neu khong co khoi luong: dung `container_count`

### 8.3. Match shipment voi du lieu trade stats

Neu du lieu shipment khong co gia tri tien te:

- Tong hop shipment theo `month + destination_country + hs_code`
- Join voi bang trade stats theo khoa tren
- Dung trade stats de bo sung `trade_value_usd`

## 9. De xuat cong nghe

### 9.1. Crawl

- Python
- `requests`, `httpx`
- `beautifulsoup4`, `lxml`
- `playwright` cho site dung JS
- Retry + backoff + rotating headers

### 9.2. Xu ly du lieu

- `pandas` hoac `polars`
- `pyarrow`
- `duckdb` cho local analytics nhanh

### 9.3. Luu tru

- Raw: local disk / object storage
- Curated: PostgreSQL, SQL Server, DuckDB, hoac BigQuery tuy quy mo

### 9.4. Orchestration

- Airflow
- Hoac Prefect neu muon nhe hon
- Cron cho ban MVP

### 9.5. Monitoring

- Log file
- Slack/Email alert
- Bang `pipeline_run_log`

## 10. Workflow jobs de xuat

### Job 1 - Crawl maritime sources

- Chay moi 6h hoac hang ngay
- Thu du lieu tau, cang, shipment, container movement
- Luu vao `raw`

### Job 2 - Crawl trade statistics

- Chay hang ngay hoac hang tuan
- Lay du lieu theo HS code, nuoc dich, thang
- Luu vao `raw`

### Job 3 - Normalize staging

- Parse raw thanh bang staging
- Validate schema
- Deduplicate

### Job 4 - Enrichment

- Map port
- Map country
- Map HS code
- Gan co `eu_flag`

### Job 5 - Build marts

- Tong hop shipment tu Viet Nam sang chau Au
- Xep hang top commodity

### Job 6 - Reporting

- Xuat bang CSV/parquet
- Cap nhat dashboard
- Gui alert neu co bien dong lon

## 11. Data quality rules

Can co it nhat cac rule sau:

- `origin_country` khong duoc null
- `destination_country` khong duoc null
- `commodity_raw` hoac `hs_code_raw` phai ton tai
- `etd <= eta` neu ca hai cung ton tai
- `gross_weight_kg >= 0`
- `container_count >= 0`
- Port phai map duoc vao danh muc, neu khong thi dua vao bang exception

Bang exception de review:

- `unmapped_ports`
- `unmapped_commodities`
- `invalid_shipments`

## 12. Chien luoc deduplication

Vi du lieu co the den tu nhieu nguon, can xay khoa mem:

```text
dedupe_key =
hash(
  vessel_name,
  voyage_no,
  origin_port,
  destination_port,
  etd,
  eta,
  commodity_normalized,
  gross_weight_kg
)
```

Co the them logic:

- Giu nguon co do tin cay cao hon
- Giu record moi nhat
- Merge thong tin bo sung tu cac nguon khac nhau

## 13. De xuat schema SQL toi thieu

```sql
create table dim_country (
  country_sk int primary key,
  country_name varchar(255),
  iso2 varchar(2),
  region varchar(100),
  is_eu bit
);

create table dim_hs_code (
  hs_sk int primary key,
  hs_code varchar(20),
  hs_description varchar(500)
);

create table fact_maritime_shipments (
  shipment_sk bigint primary key,
  shipment_id varchar(255),
  shipment_date date,
  origin_country_sk int,
  destination_country_sk int,
  commodity_sk int,
  hs_sk int,
  container_count int,
  gross_weight_kg decimal(18,2),
  total_trade_value_usd decimal(18,2),
  source_name varchar(100)
);
```

## 14. Truy van phan tich mau

```sql
select
  c.country_name as destination_country,
  h.hs_code,
  h.hs_description,
  count(*) as shipment_count,
  sum(f.container_count) as total_container_count,
  sum(f.gross_weight_kg) as total_weight_kg,
  sum(f.total_trade_value_usd) as total_trade_value_usd
from fact_maritime_shipments f
join dim_country c on f.destination_country_sk = c.country_sk
join dim_hs_code h on f.hs_sk = h.hs_sk
join dim_country o on f.origin_country_sk = o.country_sk
where o.country_name = 'Vietnam'
  and c.is_eu = 1
group by c.country_name, h.hs_code, h.hs_description
order by total_trade_value_usd desc, total_weight_kg desc;
```

## 15. Dashboard de xuat

Can co cac widget:

- Top 10 mat hang xuat khau sang chau Au
- Top 10 nuoc nhap khau tai chau Au
- Ban do flow Viet Nam -> EU
- Trend theo thang cua tung HS code
- Top carriers van chuyen
- Top cang xuat phat tai Viet Nam

Cong cu:

- Power BI
- Metabase
- Superset

## 16. Lo trinh trien khai

### Phase 1 - MVP

- Chon 2 nguon shipment + 1 nguon trade stats
- Crawl batch hang ngay
- Build bang tong hop top commodity

### Phase 2 - Mo rong

- Them nhieu nguon maritime
- Them mapping HS code thong minh
- Them dashboard

### Phase 3 - Production

- Airflow
- Monitoring
- Alerting
- Data quality checks
- Incremental loading

## 17. Rui ro va cach giam thieu

- Website thay doi HTML structure
  - Giam thieu: parser versioning, fallback selectors
- Block bot / rate limit
  - Giam thieu: retry, cache, crawl scheduling hop ly
- Commodity text khong dong nhat
  - Giam thieu: tu dien mapping + manual review queue
- Thieu gia tri thuong mai trong shipment data
  - Giam thieu: join trade statistics theo HS code va thoi gian
- Duplicate tu nhieu nguon
  - Giam thieu: dedupe key + source priority

## 18. Dau ra cuoi cung mong muon

Sau khi pipeline hoan chinh, he thong phai tra loi duoc:

- Trong thang nay, mat hang nao duoc xuat khau nhieu nhat tu Viet Nam sang chau Au?
- Nuoc chau Au nao nhap khau nhieu nhat?
- Cang nao tai Viet Nam dong vai tro xuat khau lon nhat?
- Xu huong theo quy cua tung nhom HS code ra sao?

## 19. Buoc tiep theo de code

Neu chuyen sang giai doan implement, thu tu nen la:

1. Tao danh muc `configs/countries/eu_countries.csv`
2. Tao crawler cho 1 nguon maritime dau tien
3. Tao crawler cho 1 nguon trade statistics
4. Tao schema `staging` va `curated`
5. Viet job normalize + dedupe
6. Viet truy van build `mart_vn_eu_export_commodity`
7. Tao dashboard

## 20. Dinh nghia thanh cong

Du an dat yeu cau khi:

- Pipeline chay tu dong theo lich
- Du lieu co the truy vet tu raw -> mart
- Top mat hang xuat khau sang chau Au duoc cap nhat dinh ky
- Co the drill down theo quoc gia, cang, HS code, thoi gian
