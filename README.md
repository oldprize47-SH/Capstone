<a id="korean"></a>

# 저가형 무인기의 입사각 제어와 하드웨어 구현

**한동대학교 졸업연구**　2026년 6월　[English](#english)  
박상헌(제1저자), 전세인(제2저자)

피동 영상센서로는 목표점까지의 거리를 직접 측정할 수 없어 남은 비행시간을 추정하기 어렵습니다. 전세인과 함께 **잔여 비행시간 추정값 없이 입사각을 제어하는 복합 유도기법**을 설계했습니다.

<a href="docs/results/airframe.jpg"><picture><source media="(max-width: 700px)" srcset="docs/results/prototype-mobile.png"><img src="docs/results/prototype.png" width="100%" alt="팀에서 제작한 무인기 시제품의 전체 형상과 자세제어 시험 장면"></picture></a>

이 기법을 적용할 기체의 동역학 모델을 만들고, 자세제어기를 PX4에서 실행되는 모듈로 구현했습니다. 지상에서 기체가 기준 자세로 돌아오는지 확인하기 위해 시험 프레임도 직접 설계하고 제작했습니다.

[유도기법](#복합-유도기법)　[자세제어](#기체-모델링과-자세제어)　[시험 장치](#시험-프레임-설계)　[시연 영상](#자세-복원-시연)　[논문](#관련-학술-기록)

<a id="자료-읽는-순서"></a><a id="결과와-확인-범위"></a>

## 복합 유도기법

먼저 관측각 기반 선회유도로 기체의 진행 방향을 목표 입사선에 맞춘 뒤, 비례항법유도(PNG)로 전환해 목표점에 접근하도록 했습니다. 저가형 관성센서의 편향이 전환 위치와 입사각에 미치는 영향을 고려해 선회반경과 전환 거리를 정했습니다.

2차원 모의실험에서 목표 종말 헤딩각을 −60°로 설정했습니다. 센서 편향이 없을 때의 오차는 **0.47°**였고, 자이로와 가속도계의 편향을 조합한 여덟 가지 조건 중 가장 불리한 경우에는 **1.47°**였습니다.

<a href="docs/results/trajectory.png"><picture><source media="(max-width: 700px)" srcset="docs/results/simulation-mobile.png"><img src="docs/results/simulation.png" width="100%" alt="졸업논문 그림 3과 표 2. 편향이 없을 때와 편향을 적용한 경우의 접근 궤적 및 종말 헤딩각 오차"></picture></a>

<details>
<summary>기존 유도기법과 비교한 조건</summary>

같은 초기 조건에서 OGL-2에 미리 계산한 잔여 비행시간을 입력해 비교했습니다. 위 편향 조건에서 OGL-2는 목표점 도달 반경에 들어오지 못했고, 복합 유도기법은 도달했습니다. 이 결과는 논문에서 설정한 초기 조건과 잔여시간 산정 방식에 한정됩니다.

</details>

## 기체 모델링과 자세제어

기체 형상과 모터 배치를 반영해 MATLAB과 Simulink로 **6자유도 비선형 동역학 모델**을 만들었습니다. 팀원과 함께 호버링 상태에서 피치축과 요축의 PD 자세제어기를 설계하고, 모델에 1°의 계단 명령을 입력해 응답을 확인했습니다. 시뮬레이션에서 명령값의 90%에 도달하기까지 0.19초가 걸렸습니다.

<details>
<summary>자세제어 시뮬레이션 그래프 보기</summary>

<img src="docs/results/attitude-response.png" width="100%" alt="졸업논문 그림 10. 비선형 모델의 계단 응답과 선형화 모델의 나이퀴스트 선도">

왼쪽은 비선형 모델의 계단 응답이고, 오른쪽은 호버링 상태에서 선형화한 모델의 나이퀴스트 선도입니다.

</details>

## 시험 프레임 설계

시험 장치의 마찰과 흔들림이 기체의 움직임에 미치는 영향을 줄이는 데 중점을 뒀습니다. 기체의 무게중심에 맞춰 회전축을 배치하고, 기체가 한 바퀴 돌아도 프레임에 닿지 않도록 여유 공간을 뒀습니다. 회전축에는 베어링을 달아 마찰을 줄이고 프레임 양쪽을 보강했습니다.

<a href="docs/results/test-rig.jpg"><picture><source media="(max-width: 700px)" srcset="docs/results/frame-mobile.png"><img src="docs/results/frame.png" width="100%" alt="박상헌이 설계한 자세제어 시험 프레임의 초기 도면과 실제 기체를 장착한 모습"></picture></a>

관성센서의 측정값을 바탕으로 자세제어기가 각 모터의 출력을 조절하도록 했습니다. 졸업 발표에서는 프레임에 장착한 기체를 기울인 뒤 **기준 자세로 복원되는 동작**을 시연했습니다.

### 자세 복원 시연

<p align="center">
  <a href="docs/results/attitude-demo.mp4"><picture><source media="(prefers-reduced-motion: no-preference)" srcset="docs/results/attitude-demo.webp"><img width="472" src="docs/results/attitude-demo.jpg" alt="두 차례의 지상 시험에서 서로 반대쪽으로 기울어진 기체가 기준 자세로 돌아오는 모습"></picture></a>
</p>

서로 반대 방향으로 기울인 두 번의 시험을 나란히 배치했습니다. 먼저 실제 속도로 보여 주고, 자세가 돌아오는 구간을 0.25배속으로 다시 보여 줍니다.

[시연 영상 내려받기 (MP4, 9초)](https://raw.githubusercontent.com/oldprize47-SH/Capstone/main/docs/results/attitude-demo.mp4)

통신 장비 고장으로 실물 응답 곡선은 기록하지 못했습니다. 입사각 유도부터 모터 출력까지 연결한 비행시험은 진행하지 않았습니다.

## 프로젝트 구성과 역할

- **박상헌**　6자유도 모델링, PX4 모듈 구현, 센서와 모터 연동, 시험 프레임 설계 및 제작
- **전세인**　기체 형상 설계, 3D 프린팅을 통한 기체 제작
- **공동**　복합 유도기법과 PD 자세제어기 설계, 모터 추력 측정, 지상 시험, 논문 집필

## 관련 학술 기록

- **졸업논문 공동저자(제1저자)**　*Composite Guidance-Based Impact-Angle Control and Hardware Implementation for Low-Cost UAVs*. 박상헌, 전세인. 한동대학교, 2026년 6월.
- **학술대회 논문 공동저자(제2저자)**　[저가형 무인기의 입사각 제어를 위한 복합 유도기법 설계](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12938793). 전세인, 박상헌, 나원상(교신저자). 2026년도 대한전기학회 하계학술대회 논문집, 2275–2276쪽. 7월 9일 포스터 발표는 전세인이 맡았습니다.

나원상 교수의 지도로 연구했으며 구현 과정에서 AI 코딩 도구를 활용했습니다.

<details>
<summary>초기 연구 계획과 자료 출처</summary>

[초기 시험 계획](docs/flowcharts/capstone.png) / [벡터 파일](docs/flowcharts/capstone.svg)

초기 계획에는 실측 응답과 시뮬레이션의 정량 비교가 포함돼 있었습니다. 이 페이지의 궤적, 기체 시제품 사진과 응답 그래프는 졸업논문 그림 3, 6, 10을 사용했습니다. 시험 프레임 도면은 설계 당시의 초안이며 제작 사진과 세부 구조에 차이가 있습니다.

</details>

---

<a id="english"></a>

## Impact-angle control and hardware implementation for a low-cost UAV

**Handong Global University**　Bachelor’s thesis, June 2026　 [한국어](#korean)

Se-In Jeon and I studied how to control the direction from which a UAV approaches a given point. A passive camera provides a bearing but no direct range measurement, which makes time to go difficult to estimate. We combined bearing-based turn guidance with proportional navigation to control the approach angle without a time-to-go estimate.

### Results and scope

**Guidance simulation.** We chose the turn radius and the transition distance with inertial sensor bias in mind. In a two-dimensional simulation with a desired terminal heading of −60°, the absolute heading error was 0.47° without bias and 1.47° in the most adverse of eight bias combinations. [Simulated trajectories](docs/results/trajectory.png)

**Attitude simulation.** I modeled the airframe and motor layout in MATLAB and Simulink. We designed pitch and yaw PD controllers near hover. In the nonlinear six-degree-of-freedom simulation, the response reached 90% of a 1° step command in 0.19 seconds. [Simulation plots](docs/results/attitude-response.png)

<a id="reading-the-research-record"></a>

### Test rig

I positioned the rotation axis at the aircraft’s center of mass and allowed clearance for a full turn. Bearings reduced friction at the axis, and side braces stiffened the frame.

<p align="center">
  <img src="docs/results/test-rig.jpg" width="47%" alt="The aircraft mounted on the test rig">
  <img src="docs/results/airframe.jpg" width="46%" alt="The airframe during the ground demonstration">
</p>

I implemented the controllers in a PX4 module and connected the inertial sensor inputs to the motor outputs. We demonstrated attitude recovery on the rig. The [video](#자세-복원-시연) shows two separate trials side by side at normal speed, followed by a quarter-speed replay. [Download the MP4](https://raw.githubusercontent.com/oldprize47-SH/Capstone/main/docs/results/attitude-demo.mp4). A communication equipment failure prevented us from recording a hardware response curve. We did not conduct an integrated guidance and control flight test.

### Responsibilities

| Contributor | Work |
|---|---|
| **Sang-Heon Park** | Nonlinear dynamics model, PX4 module, sensor and motor integration, rig design and fabrication |
| Se-In Jeon | Airframe design and 3D printing |
| Joint work | Guidance design, thrust measurements, PD controller design, ground tests and both manuscripts |

### Publications

- **Bachelor’s thesis**　*Composite Guidance-Based Impact-Angle Control and Hardware Implementation for Low-Cost UAVs*. Sang-Heon Park (first author) and Se-In Jeon. Handong Global University, June 2026.
- **Conference paper**　[저가형 무인기의 입사각 제어를 위한 복합 유도기법 설계](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12938793). Se-In Jeon (first author and poster presenter), Sang-Heon Park (second author) and Won-Sang Ra (corresponding author). *Proceedings of the 2026 KIEE Summer Conference*, pp. 2275–2276, July 9, 2026.

Professor Won-Sang Ra supervised our research. We used AI coding tools during implementation.

<details>
<summary>Project planning and sources</summary>

[Initial test plan](docs/flowcharts/capstone.png) / [SVG](docs/flowcharts/capstone.svg)

The original plan included a quantitative comparison with hardware measurements. The trajectory, prototype photo and response plots come from Figures 3, 6 and 10 of our thesis. The early rig drawing differs in detail from the finished frame.

</details>
