# 🥊 펀치 타깃 · MOTION BOXING

카메라 모션으로 즐기는 네온 복싱 타깃 게임.

- 라이브: https://motion-punch.github.io/
- 파일: `index.html` (단일 파일)
- AI 추적(카메라 모드): MediaPipe Pose Landmarker Lite(`@mediapipe/tasks-vision`)를 jsDelivr CDN에서 지연 로드하며, 모델·추론은 기기 안에서만 처리됩니다. CDN/모델 로드 실패나 1.5초 이상 포즈 미검출 시 기존 ROI 픽셀 차분 엔진으로 자동 폴백합니다.
