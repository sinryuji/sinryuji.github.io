---
title: "Embodied AI: A Survey on the Evolution from Perceptive to Behavioral Intelligence"
date: 2026-12-31 17:03:00 +0900
categories: [AI, 논문 정리]
tags: [AI, Embodied-AI]
math: true
toc: true
pin: false
---

## 논문 출처

| 항목 | 내용 |
| --- | --- |
| 논문명 | Embodied AI: A Survey on the Evolution from Perceptive to Behavioral Intelligence |
| 저자 | Chen Yifan et al. (2025) |
| 게재처 | *SmartBot*, 1(3), e70003. Wiley |
| 논문 원문 | [https://doi.org/10.1002/smb2.70003](https://doi.org/10.1002/smb2.70003) |
| 라이선스 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 저작권 | Copyright © 2025 The Author(s). |

본 게시글은 개인 학습을 목적으로 위 논문의 주요 내용을 한국어로 요약하고 재구성한 글입니다. 작성자의 해석이 포함되어 있어 원문의 의도와 일부 차이가 있을 수 있습니다.

‘원문 그림’으로 표시한 이미지는 위 논문에서 가져왔습니다. 그림 번호는 원문을 따랐으며, 캡션은 한국어로 요약했습니다.

# 0. 용어 정리

| 용어 | 설명 |
| --- | --- |
| RL | 강화 학습(Reinforcement Learning) |
| VN | Visual Navigation(시각 기반 내비게이션) |
| VLN | Vision-and-Language Navigation(VLN)(시각  언어  내비게이션) |
| Grounding | 추상적인 언어, 기호, 개념을 에이전트가 실제 환경에서 지각한 정보 및 수행 가능한 행동과 연결하여 구체적인 의미를 부여하는 과정 |
| RNN | 순환 신경망(recurrent neural network) |
| EQA | 체화 질의응답(Embodied Question Answering) |
| DoF | 자유도(Degrees of Freedom) |
| VLA | 시각-언어-행동(vision-language-action, VLA)  |
| Locomotion | 한 지점에서 다른 지점으로 이동하는 행위 |
| IL | 모방학습(imitation learning, IL) |
| Skill Learning(기술 학습) | 에이전트가 특정 목적을 달성하기 위한 행동 능력을 학습하는 것을 의미 |
| 엔드 투 엔드 패러다임(End-to-End Paradigm) | 입력부터 최종 출력까지의 전체 과정을 하나의 학습 체계로 연결하여 최종 목표를 기준으로 최적화하는 접근 방식 |
| 암시적 임베딩(Implicit Embeddings) | 데이터에 내재된 의미, 특징, 관계 등을 학습을 통해 고차원 벡터로 표현하는 방식 ⇒ 사람이 해석하기 어려움 |

| Embodied AI | 컴파일 과정에 비유 |
| --- | --- |
| 자연어 명령 이해 | 구문 분석 (Parsing) |
| Grounding | 심볼 해석 (Symbol Resolution) |
| Task Planning | 중간 코드 생성 |
| Motion Planning | 기계어 코드 생성 |
| Execution | 프로그램 실행 |

# 1. 개요

- 체화 AI는 물리적 신체를 갖춘 인공 에이전트가 주변 환경과 상호작용하며 학습할 수 있게 한다.
- 로봇의 지능형 행동에 대한 구현체를 다음과 같이 3계층으로 나눌 수 있음. 이는 구체적인 방법론 보다는 기능적 역할에 기반함.

![로봇의 신체 구조, 제어, 체화 AI가 맡는 역할](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image.png)
_원문 그림 1. 로봇의 신체 구조, 제어, 체화 AI가 맡는 역할_

- 임베디드 AI를 임베디드 지각, 의사결정, 실행으로 분류

![체화 AI의 세 모듈인 지각, 의사결정, 실행의 관계](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%201.png)
_원문 그림 2. 체화 AI의 세 모듈인 지각, 의사결정, 실행의 관계_

- Perception(지각)
    - 체화 지각은 조작 및 이동 능력을 활용하여 환경을 감지하고 이해하는 것을 의미, 물체 지각/장면 지각으로 나눔
    - **체화 지각이 비체화 지각과 가지는 가장 큰 차이는 로봇의 행동을 지각 과정에 포함하여 더 많은 환경 정보를 얻고 더 나은 이해를 한다는 점 ⇒ 피드백 활용**
    - 물체지각 →매니퓰레이션을 움직이고, 장면 지각 → 터틀봇을 이동시키고 이걸 **행동을 위한 지각**이라고 부른다. 그리고 이거 자체가 **지각을 위한 행동**으로 사용되어 다시 행동을 위한 지각에 사용되는 루프 구조를 이룬다.
- Decision-Marking(의사결정)
    - 환경 관측값과 로봇 후보 행동 집합을 기반으로 인간의 지시를 완수하기 위한 **로봇 행동 시퀀스를 생성**하는 것.
    - 행동 유형에 따라 내비게이션(navigation)과 과제 계획(task planning)으로 구분
    - 로봇의 행동은 **실행 세부 사항을 고려하지 않고 개별 이산 단위로 취급**
    - 동시에 물체가 조작 범위 밖에 있는지 확인하는 일처럼 가상 정보 공간에서는 발생하지 않는 다양한 상황도 다뤄야 함
- Execution(실행)
    - 로봇에게 어떻게 행동해야 할지 지시하는 **행동 정책(behavior policy)을 학습하는 것**
    - 조작 기술 학습(manipulation skill learning)은 언어 지시와 시각적 관측을 입력으로 받아 조작을 위한 7자유도(seven degrees of freedom, 7-DoF) 궤적(trajectory)을 생성
    - Embodied execution은 로봇의 동작 방식을 지시하는 행동 정책을 학습하는 것을 포함함. 핵심은 객체, 장면, 기술 및 지시에 대한 일반화를 달성하는 것.

| **Acronym** | **Full name** |
| --- | --- |
| CV | Computer vision |
| DoF | Degree of freedom |
| IL | Imitation learning |
| RT | Robotics transformer |
| VN | Visual navigation |
| NLP | Natural language processing |
| PDDL | Planning domain definition language |
| RL | Reinforcement learning |
| VINN | Visual imitation through nearest neighbors |
| VLN | Vision-language navigation |
| LLM | Large language model |
| URDF | Unified robot description format |
| TAMP | Task and motion planning |
| VLA | Vision-language-action model |
| EQA | Embodied question answering |
|  |  |

# 2. Perception(지각)

- 로봇공학에서 지각은 로봇이 주변 환경을 이해하는 방식
- 많은 연구에서 로봇의 행동을 지각 과정에 통합하는 것을 강조, 이는 임베디드 지각의 핵심
- 위 원칙은 능동적 지각과 상호작용적 지각 이라는 두 가지 기존 개념의 중심
- 상호작용 지각은 다른 에이전트 또는 물리적 현상을 일으킨 상호작용을 관찰하는 것 까지 포함하므로 더 광범위한 개념. →즉 조작도 포함
- 능동적 지각은 대다수가 지각을 위한 이동 행동에 집중하고 조작은 제외하기에 더 좁음 → 보통 이동 개념만 포함
- 예외도 있지만 일반적으로 조작은 물체 지각에, 이동은 장면 지각에 의존한다.

## 2.1 **Object Perception(**물체 지각)

### 2.1.1 기하학적 형상

3차원 물체의 기하학적 형상을 나타내는 주요 데이터 형식에는 세 가지가 있다.

![같은 구를 점군, 메시, 복셀로 표현한 모습](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%202.png)
_보충 그림(출처 미확인). 같은 구를 점군, 메시, 복셀로 표현한 모습_

- 점군(point cloud)은  좌표와 각 점의 색이나 재질 같은 특징을 가진 점들의 집합이다. 3D 스캐너, 라이다(LiDAR), RGB-D 카메라 같은 3차원 센서로 획득할 수 있다
- 메시(mesh)는 삼각형으로 3차원 물체를 모델링하며, 꼭짓점 좌표와 각 삼각형의 꼭짓점 인덱스를 저장한다. CAD 모델을 변환하거나 스캐닝 도구로 얻을 수 있다.
- 복셀(voxel) 표현은 미리 정해진 부피와 좌표, 특징을 지닌 작은 정육면체들로 구성된다. 점군을 래스터화(rasterization)해 복셀로 변환할 수도 있다.

| 구분 | Point Cloud | Mesh | Voxel |
| --- | --- | --- | --- |
| 표현 단위 | 점 | 면 | 공간 격자 |
| 핵심 정보 | 표면의 측정 좌표 | 표면의 연결 구조 | 공간 내부의 점유 및 특징 |
| Perception | 환경 및 거리 인식 | 형상 복원 | 공간 점유 인식 |
| Object Detection | 점군 분리 및 형상 분석 | 기존 모델과 형상 비교 | 격자 기반 특징 분석 |
| Manipulation | 물체 위치 추정 | 파지 지점 및 자세 계산 | 충돌 검사 |
| 대표 기술 | RANSAC, DBSCAN | CAD Matching, ICP 기반 정합 | OctoMap, VoxelNet |

- 파지를 한다고 무조건 mesh를 쓰는건 아님. 간단한 물체는 point cloud로 가능. 머그컵, 가위 같이 정밀한 조작이 필요한 경우 mesh가 필요.

![물체의 형상, 관절 구조, 물리적 특성에 따라 달라지는 조작 방식](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%203.png)
_원문 그림 3. 물체의 형상, 관절 구조, 물리적 특성에 따라 달라지는 조작 방식_

### 2.1.2 관절 구조

- URDF는 ROS에서 로봇의 물리적인 정보를 저장하기 위한 표준 형식, 관절 구조를 정리할 때도 쓰임.
- 강체에 대한 행동은 대체로 집고 놓는 것이며 이때 파지 추정과 위치와 자세 추정이 필요하다. 하지만 관절형 물체의 조작은 구성 요소가 병진 또는 회전하기 때문에 복잡하다.

### 2.1.3 물리적 특성

- 물체의 물리적 특성(physical properties)에는 재질 유형, 강성(stiffness), 무게, 온도 등이 있다.

### 2.1.4 로봇 행동을 통한 물체 지각 개선

- 행동을 포함할 때 얻는 이점은 두 가지이다. (1) 더 많은 정보와 새로운 신호를 감지하는 것, (2) 행동과 관측 사이의 인과관계를 학습하는 것.

![전자레인지 문을 여는 예로 본 환경 속성, 로봇 행동, 관측 결과의 관계](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/Screenshot_2026-12-26_at_5.45.50_PM.png)
_원문 그림 4. 전자레인지 문을 여는 예로 본 환경 속성, 로봇 행동, 관측 결과의 관계_

로봇 행동, 피드백 관측, 환경 속성 사이의 인과관계. 상호작용 과정에서 (1) 환경 속성이 주어지면 로봇 행동으로 피드백 관측을 예측할 수 있다. 이어 (2) 행동 결과의 예측과 실제 피드백 사이의 불일치에 따라 환경 속성을 갱신할 수 있다. 역으로 (3) 환경 속성으로부터 원하는 피드백 관측을 얻기 위해 어떤 로봇 행동이 필요한지 추론할 수 있다.

## 2.2 장면 지각

- 장면에 관한 정보를 지각하고 이해하는 과정

### 2.2.1 장면 지각의 기초

- 널리 연구되고 활용되는 장면 정보의 출처는 시각, 레이저**[[124](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [125](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 레이더**[[126](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [127](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)** 입력
- 장면 표현(scene representation)을 구축하는 것은 로봇 지각 능력의 핵심이다**[[123](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 장면 정보의 표현은 계량적(metric), 위상적(topological), 의미적(semantic) 표현으로 분류

### 2.2.2 로봇 행동을 통한 장면 재구성 개선

- 장면 재구성(scene reconstruction)은 로봇이 장면을 모델링하고 인식할 수 있게 한다**[[137](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 로봇공학의 장면 재구성 문헌은 주로 동시적 위치 추정 및 지도 작성(Simultaneous Localization and Mapping, SLAM)과 관련된다**[[138](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.
- SLAM은 이동 로봇이 환경과 자신의 위치를 모르는 상태에서 주변 지도를 점진적으로 구축하면서 그 지도에서 자신의 위치도 함께 추정하는 기술
- 기존 SLAM 알고리즘은 대체로 수동적
- 능동 SLAM(active SLAM)은 더 좋은 관측을 얻기 위한 다음 시점을 로봇이 자율적으로 선택하도록 하거나(능동 매핑), 모호한 위치 추정 문제를 해소하도록 경로를 계획

#### 능동 매핑(**active mapping)**

- 다음 최적 관측 시점(next best view, NBV) 과제라고도 하는 능동 매핑은 더 나은 지도 작성을 위해 더 좋은 관측 시점이나 효율적인 관측 전략을 찾는다**[[140](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 시점 평가 기준은 보통 정보 이득(information gain), 커버리지, 불확실성, 장면 재구성의 품질**[[142](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [143](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 심지어 로봇 운동 비용**[[144](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**을 포함
- 핵심은 에이전트가 아직 보지 못한 시각 특징을 최대한 많이 기억하게 만드는 것

#### **능동 위치 추정(active localization)**

- 참조 지도에서 자신의 위치와 자세에 관한 모호성을 최대한 줄이도록 로봇이 경로를 계획하는 것
- 기존 위치 추정 기법은 행동 선택과 독립적이다. 반면 능동 위치 추정은 보다 나은 위치 추정을 위한 행동을 선택

![주어진 경로를 따르는 기존 SLAM과 탐색 경로를 스스로 선택하는 능동 SLAM](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%204.png)
_원문 그림 5. 주어진 경로를 따르는 기존 SLAM과 탐색 경로를 스스로 선택하는 능동 SLAM_

기존 SLAM은 미리 정해진 경로나 수동 제어에 따라 움직이며 지도 구축과 로봇 위치 추정에 주력한다. 반면 능동 SLAM은 더 나은 매핑 및 위치 추정을 위해 다음 움직임을 로봇이 자율적으로 결정할 수 있게 한다.

### 2.2.3 **로봇 행동으로 향상된 장면 이해**

- 장면 정보를 이해하는 것은 장면 지각의 필수 구성 요소
- 장면 이해(scene understanding)에는 영상 분류, 물체 검출, 의미론적 분할(semantic segmentation), 3차원 재구성 등이 포함
- 로봇은 실제 세계에서 행동하여 더 많은 정보를 획득하고 행동과 관측 사이의 관계를 분석할 수 있다. 이를 통해 행동 정책을 개발하고 지각을 개선할 수 있다. 조작과 이동 행동 모두 장면 이해에 기여할 수 있다.

# 3. **Decision-Making(의사결정)**

- 아직 체화 의사결정에 관해 널리 받아들여지는 정의는 없다**[[162](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)–[165](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.
- 체화 의사결정을 물체, 상태, 행동, 목표, 궤적을 포함하는 마르코프 결정 과정(Markov decision process, MDP)으로 모델링.
- 본 논문은 한 걸음 더 나아가 ‘물체(object)’와 ‘상태(state)’를 ‘관측(observation)’으로 대체
- 최종적으로 정의할 것은 관측(observation), 행동(action), 목표(goal), 궤적(trajectory)의 네 가지
- 체화 의사결정은 환경 관측과 후보 로봇 행동 집합이 주어졌을 때 사람의 지시를 이행하기 위한 로봇 행동 순서를 생성하는 것

#### 분류

- 로봇 행동의 유형에 따라 체화 의사결정 관련 연구를 내비게이션과 과제 계획으로 분류
- 좌회전, 우회전, 직진 등 이동 행동에 관하여 내비게이션은 특정 위치에 도달하거나 사람의 지시에 맞춰 이동할 일련의 운동 명령을 추론

#### **비체화 의사결정과의 차이**

- 본 논문은 체화 의사결정과 비체화 의사결정 사이의 차이가 실제 세계 그라운딩(real-world grounding)에 있다고 본다.

![사람의 지시를 행동 순서로 바꾸는 세 가지 의사결정 방식](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%205.png)
_원문 그림 6. 사람의 지시를 행동 순서로 바꾸는 세 가지 의사결정 방식_

로봇이 사람의 지시를 어떻게 완료할지 관측, 사람의 지시, 후보 로봇 행동을 포함하는 의사결정 문제로 표현한 후 적절한 추론 방법으로 해결한다.

## **3.1 과제 계획(Task Planning)**

- 과제 계획은 추상적이어서 로봇이 곧바로 실행할 수 없는 사람의 지시를 구체적으로 실행 가능한 기술로 분해하는 것
- 로봇공학의 한 연구 분야인 과제 및 동작 계획(Task and Motion Planning, TAMP)**[[183](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [184](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 과제 계획과 동작 계획으로 구성된다. 함께 다뤄지지만 두 가지는 상당히 다르다.
- 과제 계획의 목표는 이산적인 기술 순서를 추론하는 것이며, 동작 계획(motion planning)은 경로 계획(path planning)과 궤적 계획(trajectory planning)을 포함
- 경로 계획에서는 7-DoF 궤적과 같은 기하학적 경로를 생성, 궤적 계획에서는 위치·속도·토크 형태의 모터 명령을 생성

### 3.1.1 **과제 계획의 입력 표현**

- 일반적으로 사람의 지시의 원시 신호는 자연어**[[171](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [185](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [186](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 환경 관측은 영상**[[172](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [187](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [188](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 기술 집합은 인터페이스 정의(interface definition)**[[177](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [189](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**이다. 이러한 입력은 엔드투엔드 패러다임에서 암시적 임베딩(implicit embeddings)으로 인코딩되거나 추가 추론을 위해 형식 기호(formal symbols)로 변환

#### **암시적 임베딩**

- CV와 NLP가 발전하면서 원시 신호를 입력으로 사용하는 엔드투엔드 과제 계획이 가능해짐. 원시 신호를 암시적 임베딩으로 인코딩하는 것은 추가적인 모델링이 필요 없어 간단하지만 강력한 추론 능력이 필요하고 해석 가능성이 부족하다. 지각 방법을 활용하여 원시 신호의 일부를 형식 기호로 변환하면 추론 난도를 줄일 수 있다.
- 명시적 표현 (Explicit Representation)
    
    ```json
    {
        "class": "cup",
        "color": "red",
        "position": [1.2, 0.5, 0.8],
        "material": "ceramic"
    }
    ```
    
    - 각 정보의 의미를 사람이 해석할 수 있음.
- 암시적 임베딩 (Implicit Embeddings)
    
    ```python
    [0.23, -0.81, 0.42, 0.15, ..., 0.67]
    ```
    
    - 정보가 벡터로 표현되어 있기 때문에 사람이 보고 직접 해석하기 어려움.

#### 형식 기호

- 영상으로 된 환경 관측은 장면 그래프**[[186](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [190](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 물체 목록**[[171](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [177](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 장면 설명**[[191](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**으로 표현
- 자연어의 사람의 지시(“콜라를 탁자 위에 놓아라”)는 `on(coke, table)`로 정식화
- 기술 집합은 보통 각각의 후보 기술의 인자(argument)와 효과(effect)를 기술하는 텍스트 기반 인터페이스 정의

### 3.1.2 **과제 계획 문제의 추론 방법**

#### **규칙 기반 방법**

- DFS, BFS, A-start 같이 형식 언어로 모델링한 문제를 해결할 탐색 규칙을 설계

#### 딥러닝 기반 방법

- 기술 순서를 탐색하기 위해 사람이 만들었던 규칙을 신경망으로 대체
- 과제 계획의 대표적인 딥러닝 방법인 행동 복제(behavior cloning, BC)는 언어와 영상을 기술에 직접 매핑하도록 학습한다**[[172](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [212](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 일부 연구는 환경 상태의 미래를 예측하는 동역학 모델(dynamics model)로 계획을 지원하는 모델 기반 접근법을 사용

#### 대규모 파운데이션 모델

- 구조화(structure). 대규모 파운데이션 모델의 출력은 일반적으로 자연어이므로 기술 집합의 구체적 기술과 해당 인자들을 포함한 구조화된 계획 결과로 파싱해야 한다.
- 실행 가능성(feasibility). 구조화된 계획 결과는 현재 상태에서 실행 가능한지 확인해야 한다. 대규모 파운데이션 모델은 인터넷 데이터로 학습해 실제 세계 그라운딩이 충분하지 않기 때문에 실행 가능성이 큰 우려 사항이다.
- 유용성(usefulness). 실행 가능성을 검증한 후에는 각 기술이 사람의 지시를 이행하는 데 도움이 되어야 한다. 과제와 세부 하위 목표의 완료 여부는 과제 계획 벤치마크의 중요한 평가 지표이다**[[6](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [172](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [192](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

![언어 모델이 세운 과제 계획의 평가 기준인 구조, 실행 가능성, 유용성](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%206.png)
_원문 그림 7. 언어 모델이 세운 과제 계획의 평가 기준인 구조, 실행 가능성, 유용성_

### 3.1.3 평가

- 필수적인 시뮬레이션 환경과 평가 데이터셋을 제공하지만 몇 가지 한계가 있다. 주요 문제는 입력과 출력 사양에 대한 통일된 표준이 없다는 것이다**[[6](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

| 벤치마크 | 시뮬레이터 | 과제 수 | 장면 수 | 관측 | 지표 |
| --- | --- | --- | --- | --- | --- |
| Behavior-1K **[[219](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | OMNIGIBSON | 1000 | 50 | 영상 | SR, 효율성 |
| VirtualHome **[[220](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VirtualHome | 8014 | 6 | 영상 | 정확도, LCS |
| ALFRED **[[172](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | AI2-THOR | 8055 | 120 | 영상 | SR, GC, PWM |
| EAI **[[6](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VirtualHome, iGibson 2.0 | 438 | — | 장면 그래프 | 실행 가능성, SR, GC |
| ALFWorld **[[221](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | TextWorld | 3827 | 120 | 물체 목록 | GC |
| TASKOGRAPHY **[[222](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | — | 3734 | 140 | 장면 그래프 | SR, PL, 시간 |

## 3.2 내비게이션

내비게이션은 로봇이 3차원 환경을 자율적으로 이동하는 것이다**[[225](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. A 지점에서 B 지점으로 이동하는 기본 능력뿐 아니라 환경 이해, 장애물 식별·회피, 시각 또는 언어 기반 목표에 따라 의사결정하는 능력도 포함

### 3.2.1  **실제 환경 표현**

- 기존 체화 내비게이션은 기하학적 지도 작성 및 자기 위치 추정을 위해 SLAM을 이용. 이런 규칙 기반 방법의 효과는 여러 경우 입증되었지만 특정 환경 가정이 필요하고 특정 과제나 환경 조건에 맞추기 위해 복잡한 매개변수 조정에 의존하는 경우가 많음
- 학습 기반 방법은 복잡한 환경과 새로운 상황에 대한 모델의 일반화 능력을 높일 수 있으므로 내비게이션 시스템과 통합하는 것이 필수적

### **3.2.2 이동 행동 추론**

- 고전적인 내비게이션 시스템은 (1) 지도 작성(mapping), (2) 위치 추정(localization), (3) 계획(planning), (4) 이동 운동(locomotion)의 네 모듈을 포함
- 학습 기반 방법과 비교하여 전통적인 이동 행동 계획 추론 방법은 (1) RGB 영상을 처리하지 못하고, (2) 강건하지 않으며, (3) 보지 못한 환경에서는 비효율적이라는 단점이 있다**[[235](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [239](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

#### **시각 내비게이션(Visual Navigation, VN)**

- 로봇이 시각 입력만으로 공간을 이동하는 과제
- 네 가지 이산적 이동 동작을 행동으로, 과제 완료 여부를 보상으로 설정
- 대규모 파운데이션 모델은 제로샷 추론 능력을 가지므로 추가 학습 없이도 시각 내비게이션에 사용할 수 있다.

#### **시각-언어 내비게이션(Vision-and-Language Navigation, VLN)**

- 시각 관측을 통해 로봇이 이동하면서 자연어 지시를 완료하는 과제
- 시각 내비게이션에는 목표에 도달하기 위한 경로와 이동 행동 계획이 필요하다. 반면 VLN은 언어를 시각 정보에 연결해 그라운딩함으로써 사람의 지시를 따르는 것이 중요
- RNN이 VLN에 널리 사용

#### **체화 질의응답(Embodied Question Answering, EQA)**

- 로봇이 환경을 이동하며 1인칭 시각(egocentric vision)으로 정보를 수집하고 주어진 질문에 답하는 과제
- EQA는 VLN과 마찬가지로 사용자의 언어를 그라운딩 해야하지만 질문에 대한 답 또한 언어로 해야하기에 요구되는 추론 능력이 크다. 다만 **근본적인 차이는 VLN은 사용자의 ‘명령’에 목적이로 ‘이동’하는 것이고 EQA는 사용자의 ‘질문’에 ‘대답’하기 위해 환경을 ‘탐색’하는 것**이다.
- 구체적으로 경로 계획 모듈은 내비게이션을 관리하고, 시각 인식 모듈은 목표 물체를 식별하며, 질의응답 모듈은 자연어로 답변을 생성

### 3.2.3 평가

| 벤치마크 | 유형 | 시뮬레이터 | 장면 데이터셋 | 장면 수 | 지표 |
| --- | --- | --- | --- | --- | --- |
| Gibson **[[264](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VN | Gibson | Gibson | 572 | SR, SPL |
| Habitat **[[265](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VN | Habitat-Sim | Gibson, Matterport3D **[[266](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 185 | SR, SPL |
| R2R **[[167](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VLN | Matterport3D | Matterport3D | 90 | NE |
| CVDN **[[267](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VLN | Matterport3D | Matterport3D | 90 | SPL |
| TEACh **[[268](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | VLN | AI2-THOR | TEACh | 109 | SR, GC, PWM |
| MT-EQA **[[261](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | EQA | House3D **[[269](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | SUNCG **[[269](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 588 | 정확도 |
| OpenEQA **[[270](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | EQA | Habitat | ScanNet **[[271](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, HM3D **[[272](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 187 | LLM-Match, 효율성 |

- LLM-Match는 대규모 언어 모델(large language model, LLM)이 답변을 1~5점으로 평가한 점수이다.
- GC는 달성한 목표 조건으로 가중한 성공률, NE는 에이전트의 최종 위치와 목표 위치 사이의 거리인 내비게이션 오차(navigation error),
- PWM은 경로 가중 지표(path weighted metrics),
- SPL은 경로 길이 가중 성공률(success weighted by path length),
- SR은 성공률(success rate)이다.

# 4. **Execution(실행)**

#### 범위

- 본 절은 로봇이 자신의 동역학을 제어하는 방법이나 하드웨어로 물리적 행동을 구현하는 방법을 소개하지 않는다. 대신 운동 제어를 추상화하고 로봇이 인지의 관점에서 어떻게 행동하는지를 논의
- 이동 운동은 운동 제어를 통해 로봇이 한 지점에서 다른 지점으로 이동하는 것. 하지만 점프, 균형 유지, 팔 흔들기처럼 로봇 위치가 변하지 않는 동작도 포함. 따라서 이동 운동을 전신 운동 제어(whole-body motion control)로 보는 것이 적절.

#### 정의

- 체화 실행은 로봇에게 어떻게 행동할지 지시하는 행동 정책을 학습하는 것

> 7자유도 표현

그림 8의 한 시점에 해당하는 벡터는 (x,y,z,φ,θ,ψ,g)이다. 앞의 세 성분은 위치, 다음 세 성분은 회전 방향(orientation), 마지막g 는 그리퍼 상태를 나타낸다. 로봇공학에서 포즈(pose)는 일반적으로 위치와 방향을 합친 개념이다. 여기서 논문이 말하는 ‘7-DoF’는 6자유도 포즈에 그리퍼 상태를 더한 행동 표현이므로 로봇 팔의 관절 수와 구별해야 한다
> 

![과제에서 기술, 기본 동작, 서보 제어로 이어지는 행동 실행의 네 수준](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%207.png)
_원문 그림 8. 과제에서 기술, 기본 동작, 서보 제어로 이어지는 행동 실행의 네 수준_

행동 실행의 네 수준. 사람의 지시는 과제 수준(task level)이다. 과제 계획과 내비게이션을 거쳐 조작 및 이동 운동으로 분해할 수 있다[[275](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)–[278](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]. 이동 운동 기술을 위해 모터를 직접 제어하는 많은 연구는 로봇의 동역학 설계를 고려해야 한다[[277](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [279](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [280](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]. 대조적으로 조작은 7-DoF 궤적으로 정식화될 수 있으며[[274](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)], 운동 제어를 통해 이 궤적으로 로봇 모터 동작을 지시할 수 있다. 그림의 네 수준은 과제, 기술(skill), 기본 동작(primitive), 서보(servo)이다.

#### **방법 및 핵심 연구 문제**

manipulation skill learning의 두 주요 알고리즘 유형은 모방학습(imitation learning, IL, 4.1.1절)과 강화학습(reinforcement learning, RL, 4.1.2절)이다.

**모방학습은 시연에서 행동 정책을 학습**하는 한편 **강화학습은 상호작용으로부터 행동 정책을 학습**한다는 차이가 있다.

skill learning의 핵심 연구 문제는 물체, 장면, 기술 및 지시에 대한 일반화

조작 기술의 일반화 부족 때문에 많은 고전 알고리즘은 단일 기술을 학습하고 새로운 기술은 처음부터 학습해야 한다**[[290](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [301](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [302](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 이에 대비되는 범용 실행 모델은 하나의 모델로 여러 기술을 실행할 수 있다**[[34](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

본 논문은 이를 체화 실행의 미래 방향으로 본다.

## 4.1 고전 알고리즘

### 4.1.1 모방학습(**Imitation Learning, IL)**

모방학습은 주로 수집된 시연을 바탕으로 사람 또는 로봇의 행동을 재현하는 방법. 보통 **시연은 관측과 행동의 순서열이다.** 

#### **행동 복제(Behavior cloning, BC)**

행동 정책 학습의 가장 직관적인 접근이다. 지도 학습 프레임워크로 신경망이 관측을 행동에 매핑하도록 한다**[[307](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 조작의 행동 공간은 연속적이며 각 궤적은 일련의 포즈로 이루어진다. (**궤적(Trajectory)은 시작 포즈에서 목표 포즈까지 이동하는 과정에서 시간 순서대로 나열된 포즈들의 집합)**  많은 AI 과제가 유한하고 이산적인 어휘에서 분류 또는 생성을 수행하기 때문에**[[308](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [309](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, 신경망으로 연속 출력을 생성하는 것은 어렵다.

연속 행동을 표현하는 세 가지 주요 접근

1. 회귀 접근
2. 확률 분포 접근
3. 행동 양자화

#### **행동 트랜스포머(Behavior transformer)**

연속 행동 생성 문제를 다룬 뒤에도 회귀 기반 모방학습에는 한 가지 문제가 남는다. 전문가가 기술을 단 하나의 방식으로만 수행한다고 가정하는 점이다**[294]**. 하지만 같은 관측과 지시에서 실행 가능한 궤적이 여럿일 수 있으므로 현실적인 가정이 아니다. 유사하거나 동일한 입력에 대조적인 행동 레이블이 대응한다면 관측과 지시를 행동에 직접 매핑할 때 수렴이 어려울 수 있으며 성능도 떨어질 수 있다 ⇒ **정답이 여러 개인 상황에서 로봇이 정답들의 평균을 학습해 버리면 오히려 잘못된 행동을 할 수 있다는 뜻. 왜냐하며 선형 회귀는 결국 한 케이스로 회귀하기 때문!!**

이를 해결하기 위해 Behavior Transformer는 k개의 모드(mode)로 행동 정책을 모델링

![모방학습에서 다루는 다양한 시범 경로, 불연속 지점, 데이터 분포의 변화](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%208.png)
_원문 그림 9. 모방학습에서 다루는 다양한 시범 경로, 불연속 지점, 데이터 분포의 변화_

모방학습 알고리즘의 여러 도전 과제. 궤적 모델링 시 연속 값 생성[[36](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [305](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)], 여러 행동 양식이 나타나는 시연(multimodal demonstrations, 왼쪽)[[302](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)], 불연속점(중앙)[[301](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)], 오차 누적(오른쪽)[[306](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)] 문제를 해결해야 한다. 아래 세 하위 그림의 좌표계에서 각 점은 (관측, 행동) 쌍을 나타내며 곡선 위의 점은 사람의 시연에서 수집한 쌍에 대응한다.

#### **암시적 행동 복제(Implicit behavior cloning) [이해 못함]**

연속 값 생성과 다봉형 분포(multimodal distribution)를 해결한 후에도 불연속점이라는 문제가 있다**[[301](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 가령 두 개의 궤적을 수행해야 완료되는 기술에서 첫 궤적을 끝낸 로봇 팔은 다음 궤적을 시작하기 위해 자세를 조정해야 한다. 각 궤적 자체는 연속적이지만 그 사이에는 불연속 또는 가파른 기울기가 존재한다. 관측에서 행동으로 직접 매핑하는 명시적 정책으로는 불연속점이나 동일한 관측에 여러 행동이 대응하는 지점(multi-value points)을 잘 근사하기 어렵다.

그 결과 전문가 데이터 분포를 벗어나는 인위적인 중간값이 생성되기도 한다**[[301](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. Florence 등**[[301](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 에너지 기반 모델(energy-based model, EBM)에 기반한 암시적 정책을 제안하여 관측과 행동을 모두 입력받고 상태-행동 쌍의 에너지 값을 출력하도록 한다. 이 프레임워크의 학습은 대조 학습(contrastive learning)을 이용해 매핑을 배우며, 추론은 최적화를 통해 가장 낮은 에너지를 출력하는 최적 행동을 찾는 것이다. 실험 결과 이 전략은 명시적 행동 복제에서 나타나는 큰 기울기 문제 없이 가파르거나 불연속적인 함수를 근사할 수 있다.

#### **트랜스포머를 이용한 행동 청킹(Action Chunking with Transformers, ACT)  [이해 못함]**

앞선 문제 외에도 추론 중 피할 수 없는 문제가 오차 누적(compounding error)이다**[[306](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. Zhao 등**[[285](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 오차 누적을 해결하기 위해 ACT 알고리즘을 제안했다.

#### **확산 정책(Diffusion Policy)  [이해 못함]**

확산 정책**[[290](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 관측으로부터 행동을 직접 예측하지 않는다. 대신 관측을 조건으로 현재 행동과 최적 행동의 차이인 행동 스코어의 기울기(action-score gradient)를 노이즈로 추론한다.

확산 정책과 암시적 행동 복제는 조건부 확률분포(conditional probability distribution) p(a∣o)를 직접 모델링하지 않는 비명시적 정책(nonexplicit policy)이다. 여기서 a는 행동(action), o는 관측(observation)이다.

#### **k-최근접 이웃 기반 국소 가중 회귀(K-nearest neighbors based locally weighted regression)  [이해 못함]**

행동 데이터로 학습시키지 않고 입력 시각 관측과 가장 유사한 소수의 시연 행동을 결합하여 출력 행동을 예측한다. 입력 관측과 각 시연 관측의 시각 표현 간 거리에 따라 최근접 이웃을 선택한다.네ㅐ

### **4.1.2 강화학습(Reinforcement Learning, RL)**

사람의 시연에 의존하는 모방학습과 달리 **강화학습(RL)은 에이전트가 환경과 상호작용하면서 누적 보상을 최대화하도록 자율적으로 학습**하게 한다**[[315](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 로봇 조작 기술에 RL을 활용하기 위한 핵심 개념은 상태(state), 행동(action), 보상(reward), 정책(policy), 전이 확률(transition probability)이다. 

- 상태(state): 로봇의 위치와 자세, 환경 관측이 포함
- 행동(action): 그리퍼 상태까지 포함하는 7-DoF 포즈
- 보상(reward): 일반적으로 사람이 설계하는 보상 함수가 제공하며 에이전트가 기술을 성공적으로 학습할 수 있는지에 큰 영향을 미침
- 정책(policy): 학습 과정의 결과로서 상태가 주어졌을 때 어떤 행동을 실행할지 결정
- 전이 확률(transition probability): 현재 상태에서 행동을 실행할 때 다음 상태의 분포

#### **모델 프리 RL**

환경 동역학을 명시적으로 모델링하지 않고 환경과 상호작용하여 직접 학습한다. **가치 함수(value function) 또는 정책 함수(policy function)에 기반하여 에이전트 행동을 지시**하고 주로 **시행착오를 통해 정책을 반복 개선**한다**[[286](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 일반성과 유연성이 장점이어서 복잡하고 알려지지 않은 환경에 적응할 수 있다. 그러나 충분한 학습 경험을 얻으려면 많은 상호작용이 필요한 경우가 많아, 실제 응용에서 표본 효율(sample efficiency)이 낮고 학습 과정이 느리다.

#### **모델 기반 RL**

**상태와 행동이 주어졌을 때 미래 상태와 보상을 예측**하는 환경 동역학 모델을 도입한다**[[320](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 동역학 모델로 결과를 ‘머릿속에서’ 예측하여 환경 피드백을 얻기 위해 실제 상호작용할 필요를 줄여 학습 효율을 향상시키는 것이 핵심 장점이다. 그러나 효과는 동역학 모델의 정확성에 크게 의존한다. 예측이 부정확하면 이를 기반으로 한 행동 정책의 성능이 저하될 수 있다.

### **4.1.3 평가와 일반화**

| 벤치마크 | 시뮬레이터 | 과제 수 | 일반화 | 물체 수 | 지표 |
| --- | --- | --- | --- | --- | --- |
| RLBench **[[324](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | V-REP | 100 | 설명, 기술, 물체 수, 물체 포즈, 물체 색 | 28 | SR |
| LIBERO **[[325](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | RoboSuite | 130 | 기술, 물체 유형, 물체 포즈, 배경 질감 | — | SR, FWT, NBT, AUC |
| CALVIN **[[284](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | PyBullet | 34 | 설명, 기술, 물체 포즈, 물체 색, 배경 질감 | 7 | SR, MTLC, LH-MTLC |
| RoboMIND **[[326](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | Isaac Sim | 479 | 설명, 기술, 로봇의 신체, 물체 유형, 물체 포즈 | 96 | SR |
| Meta-world **[[327](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | MuJoCo | 50 | 기술, 물체 유형, 물체 포즈 | 80 | SR, MT-K, ML-K |
| ManiSkill2 **[[328](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | SAPIEN | 20 | 물체 형상, 물체 포즈 | 2000+ | SR |

기본 평가 지표는 성공률(success rate, SR)이다. 이를 바탕으로 순방향 전이(forward transfer, FWT), 부정적 역방향 전이(negative backward transfer, NBT), 성공률 곡선 아래 면적(area under the success rate curve, AUC), 다중 과제 언어 제어(multi-task language control, MTLC), 장기 다중 과제 언어 제어(long-horizon MTLC, LH-MTLC), MT-K(multi-task K), ML-K(meta-learning K) 등의 지표로 다중 과제 및 퓨샷(few-shot) 성능을 평가한다.

## 4.2 범용 실행 모델(**General-Purpose Execution Model)**

사람의 지시를 실행할 수 있는 지능형 로봇을 개발하기 위해 체화 실행에는 그림 10의 두 전략이 있다. 첫 번째는 **수십 또는 수백 개의 사람의 시연이나 상호작용 데이터를 수집하고 앞선 알고리즘을 이용해 독립된 기술 모델을 학습하는 것**이다. 각 모델은 하나의 특정 기술을 개별적으로 수행할 수 있으며 과제 계획 모델로 결합하여 사람의 지시를 처리할 수 있다**[[169](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [190](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [332](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 두 번째는 **기술 모델 라이브러리 대신 하나의 모델로 여러 기술을 처리하는 범용 실행 모델(general-purpose execution model)을 개발하는 것**이다**[[34](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [35](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [37](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 이는 멀티모달 대규모 언어 모델을 로봇공학에 직접 적용한 패러다임이다. 두 전략 모두 사람의 지시와 관측을 입력으로 받아 로봇 제어를 위한 궤적을 출력한다.

- 첫 번째 전략에는 과제를 하위 과제로 분해할 뿐 아니라 주**어진 기술 라이브러리(skill library)에 맞는 구조화된 단계를 출력하는 과제 계획 모델이 필요**하다**[[5](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.
- 두 번째 전략은 **하나의 모델로 여러 기술을 처리하는 범용 실행 모델을 강조**한다.

미래 방향에 관해 본 논문은 범용 지능형 로봇에 범용 실행 모델이 필요하다고 생각한다.  

![과제별 기술을 선택하는 방식과 범용 모델로 행동을 생성하는 방식의 비교](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%209.png)
_원문 그림 10. 과제별 기술을 선택하는 방식과 범용 모델로 행동을 생성하는 방식의 비교_

체화 실행의 두 전략. 첫 번째 전략(왼쪽)은 각 하위 과제에 적절한 기술 모델을 명확히 식별하고 실행에 필요한 인자를 설정해야 한다. 다양한 사람의 지시를 이행하려면 많은 기술이 필요하나 그만큼 적절한 기술 모델을 선택하기 어렵다. 두 번째 전략(오른쪽)은 범용 실행 모델로 이 문제를 회피한다.

**표 5. 주요 범용 실행 모델**

| 모델 | 모델 크기 | 데이터셋 규모 | 추론 속도 | 행동 디코더 | 오픈소스 |
| --- | --- | --- | --- | --- | --- |
| RT-1 **[[305](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 35M | 130K | 3 Hz | 분류 | 예 |
| RT-2 **[[34](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 55B | 130K + 1B 웹 데이터 | 1–3 Hz | 분류 | 아니오 |
| Octo **[[37](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 93M | 800K | — | 확산 | 예 |
| OpenVLA **[[35](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 7B | 970K | 6 Hz | 분류 | 예 |
| OpenVLA-OFT **[[338](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 7B | 970K | 25 Hz | 회귀 | 예 |
| RDT **[[331](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 1.2B | 1M+ | 381 Hz | 확산 | 예 |
| π0 **[[330](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** | 3.3B | 10,000시간 | 50 Hz | 확산 | 예 |

### **4.2.1 데이터**

우수한 일반화 능력을 달성하려면 다양하고 품질이 높은 대규모 학습 데이터가 요구된다. 로봇 조작 데이터 수집의 주요 접근법은 사람이 로봇을 제어하는 것이다**[[32](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 가장 기본적인 방법은 사람이 물리적 접촉을 통해 로봇을 직접 조작하는 직접 교시(kinesthetic teaching)**[[339](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**이다.

#### **사람이 직접 수집한 대규모 데이터.**

Open X-Embodiment 데이터셋**[[343](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 **100만 개가 넘는 실제 환경 조작 궤적을 포함하며 기존 로봇 데이터셋 60개를 다운로드하고 사용하기 쉽도록 통일된 형식으로 통합**한다. 이 데이터셋은 광범위한 로봇의 신체, 조작 기술, 물체를 포함한다. 이 데이터셋으로 학습한 RT-X**[[343](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, Octo**[[37](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**, OpenVLA**[[35](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** 등의 모델은 이전 모델보다 일반화 능력이 크게 향상된 것으로 나타났다.

RT-X**[[343](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 신체 구조가 다른 여러 로봇에서 수집한 데이터를 혼합하여 실행 모델을 학습하면 서로 다른 신체에서 분포 내(in-distribution) 과제의 성능을 향상시키고 분포 외 과제의 일반화 능력도 개선할 수 있는지 평가하기 위해 많은 실험을 수행한다.

Octo**[[37](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 체화 실행에서 정책 학습을 위한 사전학습 후 미세 조정하는 방식(pretrain–fine-tune paradigm)을 제안한다. 저자들은 Open X-Embodiment 데이터셋의 80만 개 궤적으로 Octo를 사전학습하였다.

OpenVLA**[[35](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 Open X-Embodiment의 97만 궤적으로 매개변수 70억 개(7B)의 시각-언어 모델을 학습한다. 추가적인 조정 없이 사용할 수 있는(out-of-the-box) 로봇의 신체에 배포할 수 있는지, 그리고 보지 못한 로봇의 신체에 미세 조정으로 적응할 수 있는지 평가한다.

요약하면, 이 모델들은 대규모 로봇 데이터를 활용하고 정책 디코더 알고리즘을 대규모 파운데이션 모델과 통합하여 로봇의 신체, 목표 물체, 조작 기술, 장면 배경 등 여러 축에서 좋은 일반화 능력을 달성하는 데 중점을 둔다.

#### **자동으로 구축된 데이터.**

수동 수집 방식은 시간, 노동력, 로봇의 신체 측면의 비용이 높아 더 좋은 성능과 일반화를 위해 데이터를 대규모로 늘리기 어렵다. 데이터의 문제를 완화하기 위해 일부 연구는 데이터를 자동 구축하는 방법을 탐구한다.

GraspNeRF**[[96](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 투명하거나 정반사(specular reflection)를 일으키는 물체에 특화된 다중 시점 RGB 기반 6-DoF 파지 검출 방법을 제안한다.

RoboGen**[[332](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 로봇이 시뮬레이션 환경에서 여러 기술을 자율적으로 학습하도록 한다. 저자들은 사람의 노동 없이 시뮬레이션에서 기술 학습의 모든 단계에 정보를 제공하는 생성 모델을 이용한 생성형 시뮬레이션(generative simulation)을 제안한다.

MANIPULATE-ANYTHING**[[344](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 대규모 시각-언어 모델(vision-language model, VLM)과 파지 검출 모델을 사용해 실제 및 시뮬레이션 과제에서 높은 제로샷 성능을 달성한다.

요약하면 GraspNeRF는 기존 데이터셋을 처리하여 대규모 데이터셋을 만들고, RoboGen은 실행 모델 학습을 위한 LLM 기반 자율 시뮬레이션 파이프라인을 제안하며, MANIPULATE-ANYTHING은 기존 방법들을 활용해 고품질 데이터를 생성한다.

#### **레이블 없는 데이터(Unlabeled data).**

로봇 행동 데이터를 얻는 비용은 높지만 인터넷에는 실제 환경의 인간 일상 활동을 기록한 대규모 데이터가 있다. 이는 로봇이 모방할 훌륭한 교시 자원이 될 수 있다. 그러나 이러한 데이터에는 궤적을 표시하는 레이블이 없다.

VideoDex**[[345](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 대량의 레이블 없는 인간 영상 데이터를 이용해 정교한 손 조작을 학습하는 방법을 소개한다. 인간의 손 동작 영상을 수집하고 영상에서 시각적·행동적·물리적 사전 지식(prior)을 활용한다.

DexMV**[[346](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 정교한 조작의 시연을 수집하는 새로운 플랫폼과 파이프라인을 제안하고 여기서 여러 모방학습 및 강화학습 알고리즘을 벤치마킹한다.

H2R**[[347](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 사람 영상 기반의 제로샷 로봇 조작 방법을 개발한다. 레이블 없는 인간 손 동작을 로봇 조작 궤적으로 전환하여 지도학습 방식으로 정책을 학습하는 데 사용하는 VideoDex 및 DexMV와 달리 H2R은 인간 손 궤적 예측 모델을 학습한다.

요약하면 이들 방법은 레이블이 없는 데이터, 특히 인터넷의 인간 행동 영상을 활용하는 방법을 탐구한다. VideoDex와 DexMV는 이를 바탕으로 레이블 데이터를 만드는 반면 H2R은 영상 속 인간 궤적을 CV와 NLP의 비지도 학습과 유사한 방식으로 학습해 로봇을 제어한다.

### **4.2.2 모델 아키텍처와 학습 방법**

학습 데이터뿐 아니라 모델 아키텍처 설계 및 학습 방법도 중요하다. 최적의 설계 방식은 아직 불확실하지만, 미래의 범용 실행 모델 개발에 참고가 될 통찰과 경험을 소개할 수 있다.

#### **인코딩 단계에서의 시각 관측 표현 학습(representation learning for visual observation).**

기술 학습 방법에서 주목할 만한 경험은 무작위로 초기화한 시각 인코더가 아니라 사전학습된 시각 인코더의 시각 표현을 이용하는 것이다**[[35](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [290](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [305](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

VINN**[[314](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 시각 표현이 기존에 생각한 것보다 더 놀라운 효과를 발휘할 수 있음을 시사한다. 이 방법은 자기지도 학습으로 시각 인코더를 독립적으로 학습하고 이후 비모수 국소 가중 회귀(nonparametric locally weighted regression)로 행동을 예측한다.

Real-MVP**[[349](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 우수한 시각 표현을 자기지도 학습하여 높은 실행 성능을 달성한다. 450만 장의 영상으로 마스크드 오토인코더(Masked Autoencoder, MAE)를 사전학습하고 실행 모델을 학습하는 동안 이를 고정함으로써 해당 인코더는 후속 조작 과제에서 CLIP, 지도 ImageNet 사전학습, 처음부터 학습하기 등 다른 비교 방법들을 일관되게 능가한다.

GAPartNet**[[101](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 부품 분할, 부품의 위치와 자세 추정, 부품 기반 물체 조작이라는 세 가지 후속 과제를 위해 부품의 더 나은 시각 표현을 얻는 도메인 일반화(domain generalization) 방법을 채택한다.

요약하면 이 세 가지 연구는 더 나은 시각 표현이 실행 성능을 높일 수 있음을 입증한다. 차이는 시각 표현을 학습하기 위해 사용하는 대리 과제(proxy task)에 있다.

#### **디코딩 단계에서의 추론을 위한 느린 사고(slow thinking for inference).**

범용 실행 모델과 관련된 용어는 시각-언어-행동 모델(VLA)이다. 일반적으로 시각 관측과 언어 지시를 입력받아 행동을 출력한다**[[350](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 그림 11과 같이 VLA 모델의 아키텍처 설계에는 두 유형이 있다**[[350](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21), [351](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 두 유형 모두 대형 백본(backbone)을 사용해 지시와 관측을 암시적 임베딩으로 처리한다.

![VLA 모델에서 다층 퍼셉트론과 정책 헤드로 행동을 예측하는 두 구조](/assets/img/posts/ai/embodied_ai/paper/2026-12-31-Embodied-AI-survey/image%2010.png)
_원문 그림 11. VLA 모델에서 다층 퍼셉트론과 정책 헤드로 행동을 예측하는 두 구조_

VLA 모델의 두 가지 대표적 아키텍처. 일반적으로 Transformer 기반의 대형 백본이 필수적이다. 행동 디코딩을 위해 하나의 접근은 다층 퍼셉트론(multilayer perceptron, MLP) 계층을 회귀 또는 분류에 이용하고, 다른 접근은 잠재 표현(latent representation)에서 행동을 디코딩하는 복잡한 정책 헤드를 이용한다.

『생각에 관한 생각(Thinking, Fast and Slow)』**[[352](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**은 인간의 의사결정이 서로 다른 두 시스템에 의해 이루어진다고 제안한다. 시스템 1은 직관적이고 부정확하며 빠르고 흔히 무의식적인 의사결정(‘빠른 사고’)을 담당하고, 시스템 2는 복잡한 결정을 위한 느리고 의식적·숙고적인 사고(‘느린 사고’)를 담당한다**[[353](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. AI 분야에서 중간 추론 단계들의 연쇄인 사고의 연쇄(chain-of-thought, CoT)는 LLM의 성능을 향상시킬 수 있다**[[354](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

Embodied CoT**[[357](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 CoT를 체화 실행에 처음 적용한다. 저자들은 **OpenVLA가 상위 수준의 언어적 CoT와 하위 수준의 체화 CoT를 수행하도록 학습**한다. 전자는 사람의 지시를 과제(TASK)로 다시 쓰고, 이를 계획(PLAN)으로 분해한 후 다음 단계의 하위 과제(SUBTASK)를 선택한다. 예를 들어 “수박을 수건 위에 놓아라”(사람의 지시)는 “수박으로 이동하라”(하위 과제)로 처리된다. 후자는 그리퍼 운동 명령(예: 뒤로 이동), 그리퍼 픽셀 위치, 장면의 모든 물체 이름과 경계 상자(bounding box)의 픽셀 좌표 등 중간 결과를 생성한다. 이러한 중간 결과를 생성한 다음 VLA 모델은 최종 행동을 출력한다. 기존 OpenVLA와 비교해 CoT를 결합하면 난도가 높은 일반화 과제 전반에서 성공률이 28%포인트 상승한다. 또한 실험은 CoT로 VLA를 학습하면 정책 실패를 더 쉽게 해석하고 상호작용을 통해 수정할 수 있음을 보여 준다.

GR-2**[[358](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 행동 토큰을 생성하기 전에 중간 결과로 미래 이미지(future image)를 예측한다. 3,800만 개 영상 클립의 대규모 동영상 데이터셋으로 사전학습한 후 로봇 데이터로 미세 조정한다.

Moto**[[359](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**는 동영상 데이터에서 학습한 운동 토큰(motion token)을 중간 결과로 사용한다. 저자들은 로봇 조작 동영상에서 연속되는 두 프레임 사이에는 상태 변화를 나타내는, 잠재적이며 신체에 독립적인 운동이 존재한다고 본다.

요약하면 세 연구 모두 행동 토큰을 출력하기 전에 중간 결과를 생성한다. 차이는 중간 결과의 종류이다. Embodied CoT는 계획, 운동 텍스트, 좌표를 사용한다. GR-2는 미래 영상을 사용하며 Moto는 학습한 운동 토큰을 사용한다. 모두 추가적인 사고 절차를 갖지만, 추가 사고 절차가 더 길수록 성능이 더 좋다는 관계는 확인하지 못했다.

본 종설은 범용 실행 모델의 데이터, 모델 아키텍처 및 학습 방법에 주목하지만 이러한 능력을 가능하게 하는 복잡한 학습 패러다임도 인식해야 한다. OpenVLA와 RT-2 등의 성공은 정교한 두 단계 학습 전략에 의존한다. 우선 감각 양식별 인코더를 사전학습 LLM과 정렬하고, 이후 과제 특화 로봇 데이터로 미세 조정한다. 데이터를 신중하게 선별하고 정렬하는 이 과정은 파국적 망각(catastrophic forgetting)과 같은 문제를 완화하고 강건한 실제 환경 성능을 구현하는 데 중요하다.

# **5. 도전 과제와 향후 방향**

체화 AI는 로봇의 지능적 행동 실현을 목표로 한다. AI의 하위 분야인 체화 AI는 로봇공학과 통합될 때 불확실성과 안전 문제에 직면한다. 체화 AI의 지각, 의사결정, 실행 각 부분에 대해서도 도전 과제와 향후 방향을 제시한다.

#### **로봇공학을 위한 체화 AI.**

체화 AI 또는 AI는 데이터에 기반하여 통계적 모델을 구축하는 데이터 중심 접근법이다. 이에 비해 고전적 로봇공학 연구는 물리적 과정을 바탕으로 메커니즘 모델(mechanism model)을 구축한다**[[360](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 신경망을 이용하여 데이터에 적합한 모델을 만드는 패러다임은 인지 과제에 매우 효과적이지만 불확실성의 문제가 있다. AI의 중요한 개념인 불확실성(uncertainty)은 모델 예측에 대한 신뢰도를 반영한다**[[361](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**.

#### **체화 지각.**

2차원 영상, 언어, 3차원 정보의 정적 지각은 상당한 진전을 이루었다. 또한 대규모 파운데이션 모델은 2차원 영상과 언어의 이해를 지배하게 되었으며 유사한 아키텍처가 3차원 데이터에도 확장되었다**[[369](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 그러나 **지각과 행동 정보를 결합하는 데 널리 인정받는 패러다임은 없다고 판단한다.** 상호작용 지각에 대규모 파운데이션 모델을 활용하는 방법을 탐구하는 것은 중요한 향후 방향이다.

#### **체화 의사결정.**

실제 세계에서 조작과 이동 모두 예상치 못한 상황을 만날 것이므로(제3절 참조) **실제 세계 그라운딩(real-world grounding)이 이 범주의 주된 도전 과제**라고 본다. 이러한 상황에서 발생한 오류는 장기 과제 계획(long-horizon task planning)에서 누적되며**[[370](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]** 이는 연구할 가치가 있는 미래 방향이다.

#### **체화 실행.**

앞서 말한 **물체, 장면, 기술, 지시에 대한 일반화(로봇이 기존에 학습하거나 경험하지 않은 상황에서도 과제를 수행할 수 있는 능력)는 체화 실행의 주요 도전 과제**이다. 이에 범용 실행 모델이 유망한 미래 방향을 나타내지만 대량의 데이터 요구, 낮은 추론 속도, 높은 메모리 사용량 등의 문제에 직면한다**[[374](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 또한 체화 AI 연구자가 로컬 환경에서 방법을 재현했을 때 문헌에 발표된 성능과 일치하지 않는 문제도 있다**[[364](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 이를 해결하기 위해 실제 성능을 충실히 반영할 수 있는 표준화된 평가가 요구된다.

향후 방향으로 본 논문은 대규모 파운데이션 모델을 위한 지속 학습(continuous learning)과 상호작용 학습(interactive learning)을 강조한다**[[378](https://app.notion.com/p/Embodied-AI-A-Survey-on-the-Evolution-from-Perceptive-to-Behavioral-Intelligence-4409eeaebdd880bb87fcf657e55eb685?pvs=21)]**. 범용 지능형 로봇에는 새로운 상황에 적응할 수 있는 능력이 필요하다. 미래에는 기업에서 범용 실행 모델을 사전학습한 뒤 가정에서 운용하며 지속적으로 새로운 기술을 상호작용하며 학습하는 모습을 상상할 수 있다.

체화 AI는 아직 탐구되지 않은 문제가 많은 신흥 분야이다. AI와 로봇공학의 학제간 영역으로서 로봇이 실제 세계에 적응하는 지능을 갖추도록 여러 분야의 전문지식이 필요하다. 다양한 상황에 대한 높은 일반화를 달성하는 데 대규모 파운데이션 모델은 가장 유망하면서도 도전적인 방향 중 하나이다.

# 6. 결론

본 종설은 로봇 행동의 관점에서 체화 AI를 포괄적으로 검토하였다. 로봇의 행동 과정을 기준으로 체화 AI를 체화 지각, 체화 의사결정, 체화 실행이라는 세 모듈로 나누었다. 각 모듈의 과제와 방법 및 도전 과제를 상세하게 소개하였다. 본 종설이 체화 AI 연구의 구조적 틀을 제공할 수 있기를 기대한다.
