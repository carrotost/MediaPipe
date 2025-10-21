# 🧠 MediaPipe Computer Vision Examples

이 저장소에는 **MediaPipe**를 이용한 세 가지 주요 비전 인식 예제가 포함되어 있습니다:

1. 👋 **Hand Detection** — 손 인식 및 랜드마크 시각화
2. 🙂 **Face Detection** — 얼굴 감지 및 바운딩 박스 표시
3. 🪞 **Selfie Segmentation** — 인물 배경 분리 및 블러 효과

---

## 📁 1. Hand Detection (`hand_detector.py`)

**기능:**
- MediaPipe Hands 솔루션을 사용하여 손을 실시간으로 인식하고, 각 손의 21개 랜드마크를 시각화합니다.
- 최대 2개의 손을 감지하며, 탐지 및 추적 신뢰도를 설정할 수 있습니다.

**핵심 코드:**
```python
mp_hands = mp.solutions.hands
hands = mp_hands.Hands(static_image_mode=False, max_num_hands=2,
                       min_detection_confidence=0.5, min_tracking_confidence=0.5)
```

**실행 예시:**
```bash
python hand_detector.py
```
> 동영상 파일(`hand.mp4`) 또는 웹캠 입력(0)을 선택하여 실시간 손 검출 가능.

---

## 🙂 2. Face Detection (`face_detector.py`)

**기능:**
- MediaPipe Face Detection을 활용하여 얼굴을 감지하고, 감지된 영역에 바운딩 박스와 키포인트를 표시합니다.
- 근거리(`model_selection=0`)와 원거리(`model_selection=1`) 모드를 지원합니다.

**핵심 코드:**
```python
mp_face = mp.solutions.face_detection
face = mp_face.FaceDetection(model_selection=0, min_detection_confidence=0.5)
```

**실행 예시:**
```bash
python face_detector.py
```
> 동영상(`face.mp4`) 또는 웹캠 입력을 이용할 수 있습니다.

---

## 🪞 3. Selfie Segmentation (`selfie_segmentation.py`)

**기능:**
- MediaPipe Selfie Segmentation을 사용하여 전경(사람)과 배경을 분리합니다.
- 배경을 블러 처리하여 인물만 강조하는 효과를 제공합니다.

**핵심 코드:**
```python
mp_selfie = mp.solutions.selfie_segmentation
segmenter = mp_selfie.SelfieSegmentation(model_selection=0)
```

**블러 강도 조절:**
```python
blur = cv2.GaussianBlur(frame, (61, 61), 0)  # 숫자를 크게 하면 블러가 더 강해짐
```

**실행 예시:**
```bash
python selfie_segmentation.py
```
> 카메라 입력 또는 동영상(`face.mp4`) 파일을 이용할 수 있습니다.

---

## ⚙️ 공통 구성 요소

- **OpenCV (`cv2`)**: 비디오 캡처 및 결과 시각화
- **MediaPipe (`mediapipe`)**: 구글의 실시간 ML 기반 비전 프레임워크
- **ESC 키**로 모든 프로그램 종료

---

## 📦 의존성 설치

```bash
pip install mediapipe opencv-python numpy
```

---

## 📘 참고

- [MediaPipe 공식 문서](https://developers.google.com/mediapipe/solutions/vision)
- 각 스크립트는 독립적으로 실행 가능하며, 실시간 웹캠 또는 동영상 파일 입력을 지원합니다.

---

> 제작자: 오재언 프로젝트 실습용 — Face / Hand / Selfie Segmentation 통합 예제

