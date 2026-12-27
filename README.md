# 무인기 자세제어와 시험 프레임 제작

[한국어](#korean) / [English](#english)

<a id="korean"></a>
## 한국어

2026년 한동대학교 졸업연구에서 전세인과 함께 저가형 무인기의 입사각을 제어하는 방법을 연구했습니다. 유도기법은 2차원 모의실험으로 평가했습니다. 실제 기체에서는 자세제어기의 동작을 확인하기 위해 기체가 지상에서도 회전할 수 있는 시험 프레임을 제작했습니다.

<p align="center">
  <img src="docs/results/test-rig.jpg" width="39%" alt="기체를 장착한 시험 프레임">
  <img src="docs/results/airframe.jpg" width="38%" alt="자세제어 시연 영상의 한 장면">
</p>

<p align="center">
  <sub>기체를 장착한 시험 프레임과 졸업 발표 당시 자세제어 시연 장면</sub>
</p>

### 프로젝트 구성과 역할

| 담당 | 수행 내용 |
|---|---|
| 박상헌 | 기체 형상과 모터 배치를 반영해 MATLAB으로 6자유도 비선형 동역학 모델을 구현했습니다. 시험 프레임을 설계하고 제작했으며, 센서 입력과 모터 출력을 연동하고 PX4에서 실행되는 자세제어 모듈을 작성했습니다. |
| 전세인 | 기체 형상을 설계하고 3D 프린팅으로 기체를 제작했습니다. |
| 공동 | 두 사람이 함께 유도기법을 설계하고 모터 추력을 측정했습니다. 피치축과 요축의 PD 자세제어기를 설계하고 프레임에서 기체의 동작을 시험했습니다. 졸업논문과 학술대회 논문도 함께 작성했습니다. |

### 시험 프레임 설계

기체의 무게중심과 길이를 고려해 회전축의 위치를 정했습니다. 기체가 한 바퀴 돌아도 프레임에 닿지 않도록 공간을 확보하고, 시험 중 프레임이 흔들리지 않도록 측면을 보강했습니다. 회전축에는 베어링을 달아 마찰을 줄였습니다.

<a id="자료-읽는-순서"></a>
### 결과와 확인 범위

| 시험 | 확인한 내용 |
|---|---|
| 유도기법 모의실험 | 센서 편향을 반영한 2차원 모의실험으로 목표 지점에서의 입사각 오차를 확인했습니다. |
| 자세제어 시뮬레이션 | Simulink에서 피치축과 요축의 계단 응답을 분석했습니다. |
| 실물 시연 | 졸업 발표에서 프레임에 장착한 기체를 기울인 뒤 기준 자세로 복원되는 동작을 시연했습니다. |

통신 장비 고장으로 실물의 응답 곡선을 기록하지 못해 시뮬레이션과 정량적으로 비교하지는 못했습니다. 실물 시연은 지상 시험 프레임에서 진행했습니다.

### 관련 학술 기록

- **졸업논문**　*Composite Guidance-Based Impact-Angle Control and Hardware Implementation for Low-Cost UAVs*. 한동대학교, 2026년 6월. 박상헌 제1저자, 전세인 제2저자.
- **학술대회 논문**　[저가형 무인기의 입사각 제어를 위한 복합 유도기법 설계](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12938793). 2026년도 대한전기학회 하계학술대회 논문집, 2275–2276쪽. 전세인 제1저자, 박상헌 제2저자, 나원상 교신저자. 2026년 7월 9일 포스터 발표는 전세인이 맡았습니다.

나원상 교수의 지도로 진행한 연구입니다. 구현 과정에서 AI 코딩 도구를 활용했습니다.

<details>
<summary>연구 구상 자료</summary>

[초기 시험 계획](docs/flowcharts/capstone.png) / [벡터 파일](docs/flowcharts/capstone.svg)

초기 계획에는 실물과 모델의 응답 비교가 포함돼 있었습니다. 실제 시험에서 확인한 내용은 위 결과 표에 정리했습니다.

</details>

---

<a id="english"></a>
## English

Se-In Jeon and I studied impact-angle control for a low-cost UAV in our 2026 capstone project at Handong Global University. We evaluated the guidance method in a two-dimensional simulation. To test attitude control on the ground, we mounted the aircraft on a rotating rig.

<p align="center">
  <img src="docs/results/test-rig.jpg" width="39%" alt="Ground rig">
  <img src="docs/results/airframe.jpg" width="38%" alt="Attitude control demonstration">
</p>

<p align="center">
  <sub>Ground test rig and a frame from the attitude control demonstration.</sub>
</p>

### Responsibilities

| Contributor | Work |
|---|---|
| Sang-Heon Park | Built a nonlinear six-degree-of-freedom model in MATLAB using the aircraft geometry and motor layout. Designed and built the test rig, integrated sensor inputs and motor outputs, and implemented an attitude control module in PX4. |
| Se-In Jeon | Designed and 3D-printed the airframe. |
| Joint work | Developed the guidance method, measured motor thrust, designed pitch and yaw PD controllers, tested the aircraft on the rig and co-wrote both papers. |

### Test rig

I used the aircraft’s center of mass and length to position the axis and allow a full rotation without contact with the frame. I braced the sides to reduce movement and fitted bearings to reduce friction at the axis.

<a id="reading-the-research-record"></a>
### Results and scope

| Test | Evidence |
|---|---|
| Guidance simulation | We evaluated impact-angle error at the target in a two-dimensional simulation with sensor bias. |
| Attitude simulation | We analyzed pitch and yaw step responses in Simulink. |
| Hardware demonstration | At our capstone presentation, we tilted the aircraft on the rig and demonstrated its return to the reference attitude. |

A communication equipment failure prevented us from recording the hardware response curve for a quantitative comparison with the simulation. The physical demonstration was confined to the ground test rig.

### Publications

- **Bachelor’s thesis**　*Composite Guidance-Based Impact-Angle Control and Hardware Implementation for Low-Cost UAVs*. Handong Global University, June 2026. Sang-Heon Park (first author) and Se-In Jeon (second author).
- **Conference paper**　[저가형 무인기의 입사각 제어를 위한 복합 유도기법 설계](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12938793). *Proceedings of the 2026 KIEE Summer Conference*, pp. 2275–2276. Se-In Jeon (first author and poster presenter on July 9, 2026), Sang-Heon Park (second author) and Won-Sang Ra (corresponding author).

Professor Won-Sang Ra supervised the research. We used AI coding tools during implementation.

<details>
<summary>Planning materials</summary>

[Initial test plan](docs/flowcharts/capstone.png) / [SVG](docs/flowcharts/capstone.svg)

The plan included comparing measured and simulated responses. The results table above describes the completed tests.

</details>
