# PIM/CIM 학회 동향 → 스타트업 경쟁 지형 (2026-12-17)

- **범위:** ISSCC 2025·2026, VLSI Symposium 2025(교토)·2026(호놀룰루). 네 행사에서 나온 PIM/CIM(Processing/Compute-in-Memory), 근접 메모리 연산(near-memory), DRAM-PIM 논문을 조사했다. 디지털 CIM과 아날로그 CIM을 모두 포함한다.
- **목적:** 경쟁사·시장 파악. 학회에서 풀려던 문제가 무엇인지, 그 문제를 제품으로 풀고 있는 스타트업이 누구인지 연결한다.
- **확인 날짜:** 모든 출처는 2026-12-17에 확인했다.
- **표기:**
  - 수치는 논문 제목, 학회 프로그램 초록, 회사 보도자료에 적힌 값 그대로다. 독립적으로 검증한 수치가 아니다.
  - 확인하지 못한 항목은 "미확인", 배경지식으로 채운 항목은 "(추정)"으로 표시했다.
- **용어:** 표의 "A/D"는 아날로그/디지털을 뜻한다.

---

## v2 보강 (2026-12-17 무료 자료로 보강)

논문별 상세(셀 종류, 공정, 정밀도, 핵심 기법, 측정 조건, DOI)는 HTML판에 정리했다: https://danielmcpark.github.io/pim-cim-startup-research/

- **보강에 쓴 자료:** IEEE 초록(Semantic Scholar·OpenAlex), 학회 프레스킷과 프로그램 초록, JSSC 후속 논문, 저자 공개 원문(Samsung SAIT 37.3), 회사 블로그·포스터
- **v1 대비 정정**
  - ISSCC26 VoxCAD는 7.2다(7.3 아님).
  - ISSCC26 31.1과 30.7은 CIM이 아니라 근접 메모리 연산(PNM)이다.
  - ISSCC26 18.3은 DRAM 기반 LUT-CIM이다.
  - VLSI26 C8.1(TSMC 2nm)은 INT 포맷만 확인된다(FP 아님).
  - VLSI25 T2-2는 NUS·SHINE·Marvell 공동 연구이고, 구조는 전기광학 LNOI 변조기다.
- **새로 추가한 논문**
  - ISSCC26 7.8: 완전 아날로그 RRAM 비전 SoC. SUSTech, Pixelcore, Hefei Reliance Memory. MAC 8,791 TOPS/W
  - ISSCC26 36.6: BCI용 CIM
  - VLSI25 C1-4: POSTECH 8K-spin Ising
  - VLSI25 T4-5: Fudan VCMA-MRAM 저장소 컴퓨팅
- **FP CIM의 핵심 난제는 정렬 손실이다.** 해법이 논문마다 다르다.
  - 방송 정렬: ISSCC25 14.3
  - 사후 정렬: 14.4
  - 벡터 단위 사전 정렬: 14.5
  - 지수·가수 공동 정렬, 손실 3.97배 감소: VLSI26 C8.3
  - 이상치 분리 이중 지수 정렬: C8.5
- **수치 비교 시 주의**
  - **최고 효율과 최고 밀도는 서로 다른 전압에서 잰 값이다.** 예: TSMC 0.5V 대 1.1V, Intel 0.4V 대 1.1V
  - **매크로 값과 시스템 값은 최대 3배 차이 난다.** 예: Samsung SAIT 37.3은 크로스바 59.8 TOPS/W, 시스템 20 TOPS/W다.
  - **30.8의 444 TOPS/W는 SNN 1-bit 기준이다.** 같은 칩의 CNN 8-bit는 62.84 TOPS/W다.
- **회사와 학계 연결**
  - Hefei Reliance Memory(RRAM)가 3편에 참여했다(ISSCC26 7.8, 31.1, VLSI26 C21.4).
  - 그 밖의 공저사: Weebit Nano(VLSI25 JFS3-5), Elemem·ByteDance·Huawei(ISSCC26 13.1), Xiaomi(30.1), Xi'an UniIC(30.7)
- **Samsung·SK hynix:** 4개 행사 모두 DRAM-PIM 논문이 없다(프로그램 전체 확인). 예외는 SK hynix FTJ 아날로그 CIM 셀(VLSI25 TFS1-4)과 Samsung SAIT MRAM CIM 프로세서(ISSCC25 37.3)다.

---

## 1. 핵심 요약

1. **학회의 중심 문제는 바뀌었다.**
   - 예전: ADC 부담과 아날로그 정확도
   - 지금: 부동소수점·마이크로스케일링(MX) 포맷 지원, LLM 메모리 대역폭
   - 근거: ISSCC 2025 CIM 세션 7편 중 4편이 FP/MX 논문이다. 2026년에는 대부분의 매크로가 TFLOPS/W로 성능을 보고한다.
2. **LLM/트랜스포머가 CIM의 주 대상이 됐다.**
   - 문제 영역: KV 캐시, 디코딩 단계의 메모리 병목, 이상치(outlier), 비선형 연산
   - 해법 방향: 3D DRAM 근접 연산, RRAM을 로직 위에 쌓는 구조, CIM과 NPU를 섞은 SoC
   - 시장 쪽에서도 같은 흐름이 보인다. d-Matrix, Fractile, Houmo, 微纳核芯이 "HBM 대역폭 벽 돌파"를 내세운다.
3. **메모리 종류가 다양해졌다.**
   - SRAM 외에 gain-cell, MLC ReRAM(96Mb), charge-trap, FeFET NAND, 3D VRRAM, FTJ가 나온다.
   - 목적은 큰 모델을 칩 안에 두어 가중치 로딩을 줄이는 것이다.
   - 아날로그의 정확도 문제는 "아날로그로 예측, 디지털로 계산" 같은 하이브리드 구조로 푸는 추세다.
4. **양산 단계에 있는 것은 디지털 SRAM CIM이다.**
   - 제품: Axelera Europa, d-Matrix Corsair, Houmo M50
   - 학회에서도 TSMC(3nm→2nm DCIM 컴파일러), Intel(18A 합성 가능 DCIM), MediaTek(3nm DCIM NPU)이 같은 방향을 보여 준다.
   - 아날로그 CIM 회사들(EnCharge, TetraMem, Mythic의 차세대 칩)은 아직 출시·샘플·테이프아웃 단계다. 규모 있는 아날로그 매출을 보고한 곳은 知存(Witmem, NOR 플래시) 정도다.
5. **산업계 DRAM-PIM 논문은 네 행사 모두에 없었다.**
   - Samsung HBM-PIM, SK hynix AiM 같은 논문은 없었다. 2025년 Samsung 기조연설에서 언급만 됐다.
   - 대신 학계가 3D DRAM 근접 연산(Fudan), KAIST-Samsung의 DRAM-IMC를 냈다.
   - 한국은 독립 CIM 스타트업보다 메모리 회사가 주도하는 구도다: DeepX가 Samsung LPDDR5X-PIM 채택, SK hynix의 TetraMem 투자, XCENA의 CXL 연산 메모리.
6. **지역별 동향**
   - **중국:** CIM 스타트업이 가장 밀집해 있다. 2026년에만 수억~수십억 위안 라운드가 5곳 이상이다. 학회 논문도 Tsinghua, PKU, Southeast, IMECAS 비중이 크다.
   - **미국·유럽:** 대형 자금이 데이터센터 LLM 추론으로 몰린다.
   - **정리 사례:** Untether AI(AMD가 인력만 흡수), Rain AI(파산).

---

## 2. 학회에서 나온 문제 → 대응 스타트업 (핵심 매핑)

| 풀려는 문제 | 대표 논문 (학회·번호·기관) | 같은 문제를 제품으로 겨냥하는 스타트업 |
|---|---|---|
| **LLM 디코딩의 메모리 대역폭 벽 / KV 캐시** | VLSI25 C17-3 CELLA(Tsinghua), VLSI26 C7.4(PKU, KV 압축), ISSCC26 30.7(Fudan 3D DRAM 근접 연산), ISSCC26 31.1(ReRAM-on-logic LLM), ISSCC26 18.3 SMoLPU(KAIST·MIT) | **d-Matrix**(SRAM DIMC → 3D DRAM Raptor), **Fractile**(DRAM-on-logic), **Houmo AI**(3D CIM), **微纳核芯**(3D-CIM), **亿铸科技**(3D DRAM CIM), **XCENA**(CXL 연산 메모리) |
| **부동소수점/MX 포맷 지원** (정렬·지수 처리 오버헤드) | ISSCC25 14.2(TSMC MX gain-cell), 14.3·14.5, ISSCC26 30.1(MXFP6/8), 30.5, VLSI25 C1-1(TSMC FP16 DCIM), VLSI26 C8.3·C8.5(FP8) | 직접 내세우는 스타트업은 드물다. 데이터센터용 디지털 CIM(**d-Matrix**, **Axelera**)이 사실상 해당한다. 학계와 파운드리(TSMC)가 앞서 있다. |
| **아날로그 정확도 / ADC 부담** | ISSCC25 14.6(하이브리드 CIM), ISSCC26 30.2(아날로그 예측-디지털 연산), VLSI25 C17-1(KAIST-Samsung 차동 ADC), VLSI26 T19.4(15-bit 광전 CIM) | **EnCharge AI**(전하 도메인 커패시터로 정밀도 확보), **TetraMem**(MLC RRAM 수천 레벨), **Areanna**(배열 안 ADC, 2021년 이후 소식 없음), **Sagence AI**(NOR 플래시 8-bit) |
| **비휘발 고밀도 가중치 저장** (가중치 로딩 감소) | ISSCC26 30.3(NTHU-TSMC 96Mb MLC ReRAM), 30.2(charge-trap), 30.6(FeFET NAND), VLSI25 T4-2(3D VRRAM), T14-1(TSMC 12nm MLC RRAM), VLSI26 T18.1(3-bit/cell RRAM) | **TetraMem**(RRAM), **Mythic**·**Sagence**·**知存 Witmem**·**Floadia**(플래시), **铭芯启睿**(RRAM), **Weebit Nano**·**Crossbar**(ReRAM IP), **SEMRON**(memcapacitor), **Gemesys**(멤리스터) |
| **엣지·상시 동작 초저전력** (웨어러블·음성·센서) | VLSI26 C21.1(MediaTek 3nm TinyNPU), C8.2(U. Macau KWS 1.16µW), ISSCC26 18.4 SpikeRAM, 36.6, VLSI26 C9.x(BCI·뇌전증) | **Blumind**, **Ambient Scientific**, **知存 Witmem**(TWS·보청기), **Synthara**(CIM IP), **Semunite**(한국), **Alpenglow Tek**(대만), **MemryX** |
| **디지털 CIM의 제품화·설계 자동화** | VLSI25 C1-1 / VLSI26 C8.1(TSMC 3nm→2nm DCIM 컴파일러), ISSCC26 30.9(Intel 18A 합성 가능 DCIM), 30.4(무손실 압축 adder tree) | **Axelera AI**, **d-Matrix**, **Houmo AI**, **苹芯 PIMCHIP**, **Synthara**(IP 라이선스) |
| **비선형 연산·이상치 처리** (트랜스포머) | VLSI25 C1-3 LLM-CIM(LUT), VLSI26 C8.5(이상치 인지 FP8), ISSCC26 31.1(outlier-free) | 직접 대응하는 스타트업은 명확하지 않다(학계 우위). |
| **온디바이스 학습** (쓰기 내구성) | ISSCC25 14.5(전치 SRAM, 학습 겸용), VLSI25 JFS3-5(Weebit·CEA-Leti), T9-4(PKU 3D FeFET), VLSI26 C7.4(RL 파인튜닝) | **Gemesys**(학습 지원 멤리스터), **Weebit Nano** |
| **DNN 밖의 활용** (추천, 벡터 검색, SAT, Ising) | ISSCC26 13.1 HYDAR(Tsinghua·ByteDance·Huawei, RRAM 추천), 30.6(ANN 검색), 10.7·10.10(SAT), VLSI25 C1-5·C17-4(Ising/SAT) | 상용 스타트업은 거의 없다. 13.1에 참여한 **Elemem(亿元)**은 RRAM 회사로 보이나 상세는 미확인. 빈 영역 후보다. |
| **DRAM-PIM** (HBM/LPDDR 안 연산) | 산업계 논문 없음. 학계: VLSI25 C17-1 DIAL(KAIST-Samsung), ISSCC26 30.7 | **UPMEM**(DDR-PIM, 2025~26 소식 없음), **NeuroBlade**(AWS 인수설, 미확인), **DeepX**(Samsung LPDDR5X-PIM 채택 예정, 2027) |

---

## 3. 학회별 PIM/CIM 논문

### 3-1. ISSCC 2025 (2025-02, 샌프란시스코) — Session 14 "Compute-in-Memory" 외
출처: [Advance Program](https://static1.squarespace.com/static/6130ef779c7a2574bd4b8888/t/683f3fe9980549107bd59c92/1748975595199/ISSCC2025AdvanceProgram.pdf), [Press Kit](https://static1.squarespace.com/static/6130ef779c7a2574bd4b8888/t/683f41498b09f01a5864a5fc/1748975949054/ISSCC2025PressKit.pdf)

| # | 내용 | 기관 | 메모리 | A/D | 풀려는 문제 | 주요 수치 |
|---|---|---|---|---|---|---|
| 14.1 | 베이지안 NN용 STT-MRAM 이종(근접+인메모리) CIM | NTHU, TSMC | STT-MRAM | 하이브리드 | NVM 잡음·비이상성 | 104.5 TOPS/W |
| 14.2 | 마이크로스케일링 멀티모드 gain-cell CIM | TSMC, NTHU, ITRI | Gain-cell | 미확인 | MX/FP 포맷 호환 | 133.5 TFLOPS/W (MXINT8) |
| 14.3 | broadcast-alignment FP CIM (CNN·트랜스포머) | Southeast Univ., Tsinghua | SRAM(추정) | 미확인 | FP 정렬 오버헤드 | 62.84 TFLOPS/W |
| 14.4 | 희소성 한계 근접 full-datapath CIM | Tsinghua | SRAM(추정) | 미확인 | 희소성 활용, FP 오차 | 51.6 TFLOPS/W (FP16) |
| 14.5 | 정확/근사 이중모드 전치 6T-SRAM CIM (FP 학습·추론) | IME-CAS 외 | 6T SRAM | 디지털 | 엣지 FP 학습 | 192.3 TFLOPS/W |
| 14.6 | 비트 회전 하이브리드 CIM + 협조 양자화기 | Southeast Univ. | SRAM(추정) | 하이브리드 | 디지털/아날로그 분업, ADC 부담 | 67.8 TOPS/W |
| 14.7 | NeuroPilot 경로 탐색 CIM | Southeast Univ. | 미확인 | 미확인 | 그래프 탐색 | 69.4 fJ/node |
| 37.3 | MRAM 내장 28nm 인메모리 연산 프로세서(종단 간) | Samsung SAIT, SNU, Harvard | eMRAM | IMC | 매크로→프로세서 확장, 보정 | 20 TOPS/W |
| 37.6 | 확산 모델 가속기, BL 분할 CIM | Peking Univ. | SRAM DCIM + eDRAM | 디지털 | 대역폭·매크로 활용률 | 60.81 TFLOPS/W |
| 15.3 | 불확실성 정량화 부정맥 검출(아날로그 인메모리 GRNG) | Notre Dame | 미확인 | 아날로그 | 베이지안 연산 비용 | 1.75 µJ/추론 |
| 37.5 | SKADI K-SAT 솔버 (경계 사례) | Peking Univ. | SRAM | 미확인 | SAT | 17.1 ms |

DRAM-PIM 기술 논문은 없다. Samsung 기조연설(1.3)과 Memory Wall 포럼에서만 다뤘다.

### 3-2. ISSCC 2026 (2026-02, 샌프란시스코) — Session 30 "Compute-in-Memory" 외
출처: [Advance Program](https://submissions.mirasmart.com/ISSCC2026/PDF/ISSCC2026AdvanceProgram.pdf), [Press Kit](https://static1.squarespace.com/static/6130ef779c7a2574bd4b8888/t/69a9c050c62f5720adbc05eb/1772732500368/ISSCC2026PressKit.pdf). 프로그램에는 제목만 있어서 "풀려는 문제"는 제목을 보고 해석한 것이다.

| # | 내용 | 기관 | 메모리 | A/D | 풀려는 문제 | 수치(제목) |
|---|---|---|---|---|---|---|
| 30.1 | MXFP6/MXFP8 CIM 매크로 | Southeast, Xiaomi, PKU | SRAM(추정) | 디지털(추정) | MX-FP 정확도·에너지 균형 | 127.54 TFLOPS/W |
| 30.2 | 12nm 4Mb charge-trap CIM, 아날로그 예측-디지털 연산 | IMECAS, Columbia | Charge-trap | 하이브리드 | 아날로그 효율과 디지털 정확도 동시 확보 | 104.56~137.75 TFLOPS/W |
| 30.3 | 22nm 96Mb 비선형 MLC ReRAM CIM | NTHU, TSMC | MLC ReRAM | 아날로그 | 밀도·보존성, Mamba 지원 | 50.6~90.2 TFLOPS/W |
| 30.4 | 무손실 압축기 CIM (INT+FP) | Xidian | SRAM(추정) | 디지털(추정) | adder tree 면적·에너지 | 106.85 TOPS/W |
| 30.5 | 다중 포맷 gain-cell CIM | NTHU, TSMC | Gain-cell | 미확인 | 포맷 범용성, 밀도 | 120.5 TFLOPS/W |
| 30.6 | FeFET NAND 위상 도메인 근접 연산, 근사 최근접 이웃 검색 | IMECAS, Columbia | FeFET NAND | 아날로그 | 대용량 벡터 검색 | 166.8 TOPS/W |
| 30.7 | 3D 2-DRAM-1-로직 근접 연산 (엣지 LLM) | Fudan 외 | 3D DRAM | 디지털 PNM | 엣지 LLM 대역폭 | 12.77 GB/s/mm² |
| 30.8 | 1~8b 가변 완전 디지털 SRAM CIM (SNN-CNN) | NTHU, ITRI | SRAM | 디지털 | 가변 정밀도 | 444.21 TOPS/W |
| 30.9 | 완전 합성 가능 디지털 CIM, Intel 18A | Intel | SRAM(추정) | 디지털 | 설계 이식성, zero-point INT8 | 147 TOPS/W, 250 TOPS/mm² |
| 13.1 | HYDAR 하이브리드 RRAM 추천 시스템 가속기 | Tsinghua, ByteDance, Huawei, Elemem 외 | RRAM | 하이브리드 | 추천 시스템 | 1574K QPS/W |
| 18.3 | SMoLPU MoE 추측 디코딩 LPU, NPU-CIM | KAIST, MIT | CIM(미확인) | — | MoE LLM 분담 | 122.1 µJ/token |
| 18.2 | 스트리밍 ASR, MX CIM + TCAM | PKU | SRAM CIM | — | 음성 인식 중복 제거 | 1.87 ms/frame |
| 18.4 | SpikeRAM 이벤트 기반 SNN, 온칩 학습 | HKUST(GZ), SynSense | 미확인 | — | 초저전력 학습 | 48.1 pW/synapse/bit |
| 7.3 | VoxCAD dToF SoC, eDRAM CIM | U. Macau, KAIST | eDRAM | — | 3D 인식 | — |
| 10.7 / 10.10 | SAT 솔버 (CAM-CIM / 확률적 CIM) | PKU / UCSB | SRAM·혼성 | — | SAT | — |
| 31.1 | ReRAM-on-logic 이상치 없는 LLM 가속기 (CIM 여부 미확인) | HKUST, Hefei Reliance Memory | 적층 ReRAM | — | 가중치 온칩화 | 14~136 token/s |

Samsung과 SK hynix의 DRAM 논문(HBM4, LPDDR6, GDDR7)은 있었지만 PIM 논문은 없었다.

### 3-3. VLSI 2025 (2025-06, 교토)
출처: [Advance Program](https://archive.vlsisymposium.org/25web/wp-content/uploads/VLSI2025_Advanceprogram0611.pdf). C는 Circuits 트랙, T는 Technology 트랙이다.

| ID | 내용 | 기관 | 메모리 | A/D | 풀려는 문제 | 수치 |
|---|---|---|---|---|---|---|
| C1-1 | 3nm INT8/FP16 디지털 CIM 컴파일러 | TSMC | SRAM | 디지털 | 선단 공정 DCIM 제품화, FP | 124.6 TOPS/W, 28.6 TFLOPS/W |
| C1-3 | LLM-CIM, 입력 LUT 기반 | Tsinghua, HKUST | SRAM | 디지털 | LLM 이상치·비선형 연산 | 126.7 TOPS/W |
| C17-1 | DIAL DRAM 인메모리 가속기, twisted 차동 ADC | KAIST, Samsung | DRAM | 혼성 | DRAM-IMC의 ADC·LUT 부담 | 55.4 TFLOPS/W (GPT-2) |
| C17-2 | ReRAM-CIM + 전치 SRAM-CIM 하이브리드 nvProcessor | NTHU, TSMC | ReRAM+SRAM | 하이브리드 | 어텐션의 동적 가중치 | 41.8 TFLOPS/W |
| C17-3 | CELLA 엣지 LLM 가속기 | Tsinghua, HKUST | SRAM(MAC+CAM) | 디지털 | 디코딩 병목, KV 캐시 | 31.32 token/s |
| C1-2 | NeuC-CIM 전하 도메인 SNN | HKUST(GZ) | SRAM | 아날로그 | 비선형성·불일치 | 1.3 pJ/SOP |
| C1-5 / C17-4 | Ising·SAT CIM | UCSB, KAIST, 1QBit | SRAM | 디지털/혼성 | 조합 최적화 | — |
| C23-4 | 암호화+처리 매크로 (차등 프라이버시) | ITRI, NYCU | 미확인 | — | 프라이버시 | 5827 TOPS/W |
| T4-2 | 8층 3D VRRAM 모놀리식 CIM | CAS, BIT | 3D RRAM | 아날로그 | 밀도 | 204.8 GOPS/mm² |
| TFS1-3 | 2T0C DRAM + RRAM M3D 점구름 가속 | Peking Univ. | DRAM+RRAM | 아날로그 | 데이터 이동 | 2.56배 효율 |
| TFS1-4 | 하이브리드 FTJ 아날로그 CIM 셀 | **SK hynix** | HZO FTJ | 아날로그 | FTJ 온전도·온오프비 | 224.4 TOPS/W |
| T14-1 | 12nm 8Mb MLC RRAM (CIM용) | TSMC | RRAM | 아날로그 | MLC 내구성·보존성 | 1만 회, 10년 |
| T9-4 | 3D NOR FeFET 온칩 학습 | Peking Univ. | 3D FeFET | 소자 | 학습용 내구성 | 10¹¹ 회 |
| JFS3-5 | 저항 메모리 온칩 맞춤 학습 | **Weebit Nano**, CEA-Leti | ReRAM | 아날로그 | 쓰기 내구성 | Omniglot >97% |

### 3-4. VLSI 2026 (2026-06, 호놀룰루)
출처: [Technical Program](https://archive.vlsisymposium.org/26web/wp-content/uploads/2026/05/VLSI26_Program_Finalv2.pdf)

| ID | 내용 | 기관 | 메모리 | A/D | 풀려는 문제 | 수치 |
|---|---|---|---|---|---|---|
| C8.1 | 2nm 디지털 CIM 컴파일러 | TSMC | SRAM | 디지털 | 2nm 밀도·유연성 | 234.4 TOPS/W, 511.9 TOPS/mm² |
| C8.3 | joint-alignment FP CIM, ISO26262 ASIL-D | Tsinghua, HKUST | SRAM | 디지털 FP | FP 정렬 손실, 기능 안전(자동차) | 44.15 TFLOPS/W |
| C8.5 | 이상치 인지 FP8 CIM (엣지 트랜스포머) | HUST, HKUST | SRAM | 디지털 FP8 | FP 이상치 | 24.85~80.59 TFLOPS/W |
| C8.2 | Mask-ROM IMC + SRAM NMC 키워드 인식 | U. Macau, EPFL | ROM+SRAM | 혼성 | 가중치 로딩 에너지 | 1.16 µW |
| C8.4 | VCMA-MTJ 시냅스+뉴런 겸용 | HKUST 외 | MRAM | 아날로그 | 쓰기 에너지 | — |
| C7.4 | 추론 LLM 가속기, 2단계 KV 압축 + RL 파인튜닝 | Peking Univ. | SRAM CIM | 디지털 | KV 캐시, 온디바이스 학습 | KV 2.03배 감소 |
| C21.1 | TinyNPU 3nm DCIM (웨어러블 상시 추론) | **MediaTek** | SRAM | 디지털 | 상시 동작 에너지 | 배터리 최대 10일 |
| C21.4 | VLA 로봇 엣지 프로세서, 하이브리드 PNM | SUSTech, Hefei Reliance Memory | RRAM+SRAM | 디지털 | 외부 메모리 접근 | 6.7 ms |
| C23.3 | HCNP 하이브리드 CIM-NPU (HMD) | **UNIST, 연세대** | SRAM CIM | 디지털 | 혼합 워크로드, KV 메모리 | 70.2 TOPS/W |
| C9.1 / C9.3 | BCI·뇌전증 CIM SoC | EPFL 외 | SRAM CIM | — | 초저전력 생체 신호 | 47 µW / 1.18 µW/ch |
| T18.2 | M3D IGZO 2T0C gain cell 어텐션 + CFET SRAM DCIM | IME-CAS, Tsinghua | Gain cell+SRAM | 혼성 | 어텐션 K/V의 인메모리 저장 | 8.93배 |
| T19.4 | 15-bit 광전 하이브리드 CIM (FeFET) | HKUST(GZ) | FeFET 광메모리 | 아날로그 | 아날로그 정밀도 | 15-bit |
| JFS2.1 | 유연 M3D RRAM CIM (AR 콘택트렌즈) | Tsinghua, PKU | RRAM | 디지털 | 유연 집적 | — |
| T18.1 | 12nm 3-bit/cell RRAM (CIM 여부 미확인) | Tsinghua, InnoMem | RRAM | — | 엣지 AI용 밀도 | 10만 회 |

---

## 4. 스타트업 비교표

투자금은 출처에 적힌 것만 실었다. 성능은 회사 주장이다.

### 4-1. 핵심 CIM/PIM 스타트업 (중국 외)

| 회사 | 본사 | 기술 | 시장 | 현재 상태 (2026-12 기준) | 최근 투자 | 출처 |
|---|---|---|---|---|---|---|
| **d-Matrix** | 미국 | 디지털 SRAM IMC → 3D DRAM(Raptor) | 데이터센터 LLM 추론 | Corsair 양산 출하(2026-06). Raptor 초기 실리콘 공개 | 시리즈 C $275M, 기업가치 $2B (2025-11), 누적 약 $450M | [HPCwire](https://www.hpcwire.com/off-the-wire/d-matrix-closes-275m-series-c-funding-bringing-total-raised-to-450m), [STH](https://servethehome.com/d-matrix-raptor-3d-dram-accelerator-for-generative-inference-at-hot-chips-2026) |
| **Axelera AI** | 네덜란드 | 디지털 SRAM IMC + RISC-V | 엣지 → 엔터프라이즈·DC | Metis 출하 중. Europa(629 TOPS) 2026-09 출하 | $250M 이상 (2026-02) | [SiliconANGLE](https://siliconangle.com/2026/02/24/edge-ai-chip-startup-axelera-ai-raises-250m-funding-round/), [HPCwire](https://www.hpcwire.com/aiwire/2026/09/15/axelera-ai-launches-europa-aipu-for-enterprise-and-data-center-inference/) |
| **Fractile** | 영국 | 인메모리로 출발, 지금은 DRAM을 로직 위에 적층(근접 메모리) | DC LLM·에이전트 추론 | 미출시. 2027년 출시 목표 | 시리즈 C $720M (2026-11) | [TechCrunch](https://techcrunch.com/2026/11/11/with-720m-round-britains-fractile-gets-a-leg-up-in-the-race-for-ai-chips/) |
| **EnCharge AI** | 미국 | 아날로그 전하 도메인 SRAM CIM (Princeton Verma 교수) | PC·엣지 | EN100 발표(2025-05). 출하·가격 공개 없음 | 시리즈 B $100M 이상 (2025-02) | [TechCrunch](https://techcrunch.com/2025/02/13/encharge-raises-100m-to-accelerate-ai-using-analog-chips/), [JPR](https://www.jonpeddie.com/news/encharge-brings-analog-compute-to-m-2/) |
| **Mythic** | 미국 | 아날로그 플래시 CIM | 엣지·국방 → DC(Vanguard, 2027) | M1에서 Qwen 2.5 시연(2026-12) | $125M, DCVC 주도 (2025-12) | [BusinessWire](https://www.businesswire.com/news/home/20251217546249/en/), [Mythic](https://www.mythic.ai/vanguard) |
| **Sagence AI** (옛 Analog Inference) | 미국 | 아날로그 NOR 플래시 8-bit CIM | 엣지 → DC LLM | 2024-11 공개 후 2025~26 소식 없음 | 누적 약 $50~58M (미확인) | [TechCrunch](https://techcrunch.com/2024/11/18/sagence-is-building-analog-chips-to-run-ai/) |
| **TetraMem** | 미국 | 아날로그 MLC RRAM (UMass 출신, SK hynix와 협력) | 엣지 | 22nm 실리콘 검증(2026-05), 12nm 테이프아웃(2026-10) | 금액 미확인 (SK hynix·SK Square 투자) | [BusinessWire](https://www.businesswire.com/news/home/20261027687318/en), [Tom's HW](https://www.tomshardware.com/tech-industry/artificial-intelligence/sk-hynix-and-tetramem-collaborate-on-experimental-chip-to-bolster-energy-efficiency-for-edge-ai-devices-memristor-based-in-memory-soc-research-leaves-performance-questions-up-in-the-air) |
| **Blumind** | 캐나다 | 아날로그 (트랜지스터 하나에 8-bit) | 상시 동작 엣지 | 고객 PoC 단계 | 시리즈 A C$20M (2025-04) | [BetaKit](https://betakit.com/blumind-secures-20-million-series-a-to-build-the-ai-chip-wed-have-if-computers-didnt-exist) |
| **SEMRON** | 독일 | 아날로그 memcapacitor, 3D 적층 | 모바일 LLM | 제품 전 단계, 2025~26 소식 없음 | 시드 €7.3M (2024-01) | [tech.eu](https://tech.eu/2024/01/30/semron-secures-eur73m-seed-funding/) |
| **Gemesys** | 독일 | 아날로그 멤리스터, 온디바이스 학습 | 엣지 | 데모 단계 | 프리시드 €8.6M (2024-11) | [Amadeus](https://www.amadeuscapital.com/gemesys-secures-e8-6m-pre-seed-funding-to-transform-ai-on-edge-devices/) |
| **Synthara** | 스위스 | SRAM CIM IP 라이선스 | 임베디드·MCU | IP 사업 | $11M 이상 (2024-06) | [eeNews](https://www.eenewseurope.com/en/synthara-raises-11m-for-in-memory-compute-adds-hermann-hauser) |
| **Ambient Scientific** | 미국·인도 | SRAM 안 아날로그 MAC | 상시 동작 엣지 | 샘플은 나왔으나 양산 연기 보도 | 시리즈 A $17M (시기 미확인) | [TechInsights](https://techinsights.com/vendor/ambient-scientific) |
| **Floadia** | 일본 | SONOS 플래시 아날로그 CIM | 엣지 | 2021년 시제품, 최근 소식 없음 | 미확인 | [TechPowerUp](https://www.techpowerup.com/289944/floadia-develops-memory-technology-that-retains-ultra-high-precision-analog-data-for-extended-periods) |
| **Semunite** | 한국 | PIM 성격의 메모리 중심 NPU | 상시 음성 | 테스트칩 실리콘 확보(2026-06). 출처 1건 | 미확인 | [JPR](https://www.jonpeddie.com/techwatch/semunite-tests-memory-centric-npu-in-silicon/) |
| **Alpenglow Tek** | 대만 | CIM 기반 NPU | 초저전력 엣지 | SEMICON Taiwan 2026 스타트업 무대 | 미확인 | [SEMICON Taiwan](https://semicontaiwan.org/zh/startups_stage2026_Alpenglow) |
| **Areanna** | 미국 | 배열 안 ADC를 둔 아날로그 SRAM CIM | 엣지 | 2021년 이후 소식 없음 | 미확인 | [EE Times Asia](https://www.eetasia.com/areanna-transforms-compute-in-memory/) |
| ~~Untether AI~~ | 캐나다 | at-memory 디지털 | — | **2025-06 AMD가 인력만 흡수, 제품 단종** | — | [Tom's HW](https://www.tomshardware.com/tech-industry/amd-scoops-entire-untether-ai-chip-team-canada-ai-inference-outfit-will-cease-product-support) |
| ~~Rain AI~~ | 미국 | CIM + RISC-V | — | **투자 실패로 사실상 파산. 특허는 OpenAI가 인수했다는 보도** | — | [StartupWired](https://startupwired.com/2025/05/16/rain-ai-the-rise-and-fall-of-a-chipmaking-challenger/) |

### 4-2. 중국

| 회사 | 기술 | 시장 | 상태 | 최근 투자 | 출처 |
|---|---|---|---|---|---|
| **Houmo AI (后摩智能)** | 디지털 SRAM CIM → 3D CIM | 자동차 → 엣지·PC LLM | M50 출시(2025-07), 설계 수주 150건 이상, Lenovo PC 탑재 | B라운드 수십억 위안 (2026-11) | [Eastmoney](https://finance.eastmoney.com/a/202611053922568420.html) |
| **知存科技 Witmem** | 아날로그 NOR 플래시 CIM | TWS·보청기 → LLM | WTM2101 2022년부터 양산, 2024년 매출 1억 위안 이상 | B2 2억 위안 (2023-01)이 마지막 확인 | [10jqka](https://news.10jqka.com.cn/20260527/c677022517.shtml) |
| **微纳核芯** | 3D-CIM, SRAM CIM | 엣지~클라우드 LLM | 1세대 칩 3종 테이프아웃, 2027 초 샘플 공급 | C1 10억 위안 (2026-09) | [Eastmoney](https://finance.eastmoney.com/a/202609093869638380.html) |
| **九天睿芯 Reexen** | 혼성 신호 SRAM CIM | 휴대폰·PC | 양산 중 (vivo·Honor·Lenovo 협력 보도) | 누적 10억 위안 (2026-10) | [ChinaVenture](https://m.chinaventure.com.cn/news/114-20261023-393726.html) |
| **亿铸科技** | RRAM CIM → 3D DRAM CIM | DC LLM | WAIC 2026에서 발표 | 10억 위안 이상 (2026-10, 시기 불일치 있음) | [DoNews](https://www.donews.com/news/detail/1/6752119.html) |
| **铭芯启睿** | 고밀도 RRAM CIM | 소비자~DC | LPU 개발 중 (테이프아웃 전) | A라운드 4억 위안 이상 (2026-10) | [Eastmoney](https://finance.eastmoney.com/a/202610193899946064.html) |
| **苹芯 PIMCHIP** | SRAM CIM NPU | 엣지 | N300·S300 출시 (2025-08) | 시리즈 A 약 $10M (2022) | [Pandaily](https://pandaily.com/pimchip-technology-surpasses-10m-in-round-a-financing) |

### 4-3. 인접 영역 (근접 메모리, DRAM-PIM, 메모리 IP)

| 회사 | 본사 | 내용 | 상태 |
|---|---|---|---|
| **XCENA** (옛 MetisX) | 한국 | CXL 연산 메모리 (DRAM 옆에 RISC-V) | 시리즈 B $135M, 기업가치 $570M (2026-05) — [TechCrunch](https://techcrunch.com/2026/05/29/xcena-secures-135m-at-570m-valuation-betting-on-memory-as-ais-real-bottleneck/) |
| **DEEPX** | 한국 | CIM 아님. 2세대 칩에 Samsung LPDDR5X-PIM 채택 예정 (2027) | [ZDNet Korea](https://zdnet.co.kr/view?no=20260604144929) |
| **UPMEM** | 프랑스 | DDR-PIM (DPU), 차세대 LPDDR5X-PIM | 2025~26 소식 없음 — [Embedded Computing](https://embeddedcomputing.com/technology/storage/semidynamics-risc-v-technology-powers-upmems-next-gen-ai-processing-in-memory-chips) |
| **NeuroBlade** | 이스라엘 | DRAM 근접 연산, SQL 분석 | AWS(Annapurna) 인수설 (미확인) — [CB Insights](https://www.cbinsights.com/company/neuroblade-1) |
| **MemryX** | 미국 | at-memory 데이터플로우 엣지 가속기 | 시리즈 B $44M (2025-03) — [SiliconANGLE](https://siliconangle.com/2025/03/28/edge-ai-semiconductor-maker-memryx-raises-44m) |
| **Weebit Nano** | 이스라엘·호주 (상장사) | ReRAM IP, IMC 연구 키트 (2026-11), 한국 정부 아날로그 CIM 과제 참여 | [All About Circuits](https://www.allaboutcircuits.com/news/weebit-accelerates-future-of-in-memory-compute-with-new-research-program/) |

CIM이 아니라서 제외한 회사: Taalas(하드와이어드 ASIC, AMD 인수 발표), Neuchips, Mobilint, Rebellions, FuriosaAI, HyperAccel, Recogni, Graphcore, Lightmatter.

---

## 5. 시사점 (경쟁·시장 관점)

- **학회와 시장이 겹치는 영역: LLM 메모리 병목**
  - 학계는 3D DRAM 근접 연산, KV 압축, ReRAM-on-logic으로 풀고 있다.
  - 시장에서 같은 문제를 겨냥하는 회사: d-Matrix, Fractile, Houmo, 微纳核芯, 亿铸
  - 경쟁이 가장 치열하고 자금이 가장 많이 몰린 영역이다.
- **학계가 앞서고 스타트업은 아직 적은 영역**
  - FP/MX 포맷 CIM, 트랜스포머 이상치·비선형 연산 처리
  - CIM을 추천 시스템·벡터 검색·SAT에 쓰는 응용
  - 기능 안전(ASIL-D) CIM
  - 이 영역들은 차별화 여지가 있다.
- **아날로그 CIM의 상황**
  - 학계에서는 하이브리드 구조(아날로그 예측-디지털 연산, 비선형 MLC)로 정확도 문제를 풀고 있다.
  - 상용화는 늦다: EnCharge는 출하 미공개, Mythic의 차세대 칩은 2027년, Untether와 Rain은 정리됐다.
  - 투자 관점에서 리스크가 높은 영역이다.
- **파운드리·대기업의 직접 진입**
  - TSMC(2nm DCIM 컴파일러, MLC RRAM), Intel(18A DCIM), MediaTek(3nm DCIM NPU)
  - SRAM DCIM은 IP나 내장 블록으로 흡수될 가능성이 있어 독립 스타트업에는 위협이다.
- **한국**
  - 학계에서는 KAIST, UNIST, 연세대, SNU가 활발하다.
  - 상용 CIM 칩 스타트업은 드물고, 메모리 회사 중심(Samsung PIM, SK hynix와 TetraMem 협력)으로 움직인다.
  - 독립 CIM 스타트업은 공백 지대에 가깝다.

---

## 6. 한계와 미확인 사항

- **논문 정보의 출처**
  - 논문 정보는 학회 공식 프로그램과 프레스킷에서 뽑았다. IEEE Xplore 본문은 확인하지 않았다.
  - ISSCC 2026은 프로그램에 제목만 있어서, 메모리 종류와 A/D 구분 일부는 "추정"이다.
- **추출 손실**
  - VLSI 프로그램 PDF는 텍스트를 뽑는 과정에서 일부 글자가 깨졌다.
  - 그래서 "DRAM-PIM 논문 없음"은 "찾지 못함"으로 읽어야 한다.
- **스타트업 정보의 신뢰도**
  - 투자액이 서로 다르게 보도된 경우가 있다(EnCharge 누적액, Sagence, 亿铸 시점).
  - 설립 연도 일부는 추정이다.
  - 성능 수치는 모두 회사 주장이다.
- **커버리지**
  - 일본(Floadia 외)과 대만(Alpenglow 외) 스타트업은 덜 조사됐다.
  - 학회 논문 저자와 스타트업 사이의 직접 연결은 일부만 확인했다. 예: Weebit(VLSI25 JFS3-5), Hefei Reliance Memory(ISSCC26 31.1, VLSI26 C21.4), Elemem(ISSCC26 13.1).
