# Icon Cutter (아이콘 자동 분할기)

여러 개의 아이콘이 한 장의 이미지에 무작위로 혹은 특정 배열로 뭉쳐져 있을 때, 배경을 자동으로 감지하고 개별 아이콘 단위로 정확하게 잘라내어 저장해 주는 자동 분할 애플리케이션 가이드라인입니다.

---

## 🤖 핵심 질문: "아이콘을 자를 때 AI가 필요할까?"

**결론부터 말씀드리면, "일반적인 상황에서는 AI가 필요 없고, 컴퓨터 비전 알고리즘(OpenCV 등)으로 해결하는 것이 훨씬 빠르고 정확합니다."**

### 왜 AI가 필요 없을까요?
1. **속도 및 성능**: AI 객체 탐지 모델(YOLO 등)을 사용하면 무겁고, 연산 속도가 느리며, 브라우저나 데스크톱 앱에서 단독 실행 시 크기가 거대해집니다. 반면 컴퓨터 비전(OpenCV) 알고리즘은 0.01초 내에 실시간 처리가 가능합니다.
2. **픽셀 단위의 정확성**: AI는 경계선(Bounding Box)을 예측할 때 미세하게 픽셀이 빗나갈 수 있습니다. 그러나 알고리즘 기반 처리는 알파 채널(투명도)이나 색상 경계를 정확하게 추적하므로 오차 없이 픽셀 단위로 완벽하게 잘라냅니다.
3. **학습 데이터 불필요**: 새로운 형태의 아이콘이 들어와도 추가 학습 없이 이미지 상태에 따른 이진화(Threshold) 조절만으로 100% 인식할 수 있습니다.

> 💡 **예외적으로 AI가 유용한 경우**:
> 배경이 투명하거나 단색이 아닌, **실제 인스타그램 사진 같은 복잡한 실사 사진 속에서 아이콘을 뽑아내야 하는 경우**에만 누끼 따기용 AI(Segment Anything 등)가 필요합니다. 하지만 일반적인 개발용 아이콘 스프라이트 시트 분리에는 단순 OpenCV 알고리즘이 정답입니다.

---

## 📐 모든 이미지 레이아웃 예외 상황 대응 알고리즘

구현 시 다음 3가지 핵심 레이아웃 케이스를 완벽하게 극복해야 최고의 사용자 경험을 줄 수 있습니다.

### Case 1. 여백이 매우 크고 가운데에 그림들이 뭉쳐 있는 경우
* **현상**: 여백이 너무 크면 여백 전체가 거대한 하나의 검정/흰색 사각형(컨투어)으로 감지되어 무의미한 결과가 생깁니다.
* **해결 알고리즘 (ROI 추출)**:
  1. 전체 이미지 크기(가로 $\times$ 세로) 대비 **80% 이상의 면적을 차지하는 컨투어는 노이즈(배경)로 취급하여 무시**합니다.
  2. 실질적으로 픽셀 값(알파 채널이 0이 아니거나 배경색과 다른 픽셀)이 존재하는 최초와 최후의 $x, y$ 좌표를 스캔하여 **최소 콘텐츠 영역(ROI, Region of Interest)**으로 먼저 1차 Crop을 수행한 뒤 분할 로직을 적용합니다.

### Case 2. 여백이 거의 없이 이미지 테두리에 가득 차 있는 경우
* **현상**: 그림이 외곽 테두리에 바짝 붙어 있으면, OpenCV의 외곽선 감지 알고리즘이 닫힌 곡선(Closed Contour)을 완성하지 못해 탐지에 실패하거나 잘릴 수 있습니다.
* **해결 알고리즘 (가상 패딩)**:
  * 이미지를 업로드받은 즉시, 사방에 **10px ~ 20px 크기의 투명(혹은 배경색) 가상 여백(Padding)을 캔버스 크기 자체를 늘려 추가**합니다.
  * 여백이 확보된 이미지에서 외곽선 검출을 수행하면 가장자리에 밀착된 모든 아이콘이 안전하게 안쪽으로 들어와 완벽하게 인식됩니다.

### Case 3. 개별 아이콘(예: 9개)이 일정한 간격 또는 바둑판식으로 배치된 경우
* **현상**: 아이콘들 사이의 거리가 미세하게 가까워 하나의 물체로 묶여서 인식될 수 있습니다.
* **해결 알고리즘 (격자 투영 검출 - Projection Profile)**:
  * 이미지를 수평(Horizontal) 및 수직(Vertical) 방향으로 한 줄씩 픽셀을 스캔하여 색상이 있거나 불투명한 픽셀의 개수를 카운트합니다.
  * 카운트 값이 0이 되는 지점(혹은 극소값이 되는 골짜기 지점)이 바로 아이콘 간의 경계선(Grid Line)입니다. 이 좌표를 기준으로 물리적인 격자를 생성하여 자르면 간격이 매우 좁더라도 깨끗하게 9개로 조각낼 수 있습니다.

---

## 🛠️ 앱 구현을 위한 추천 스택 & 핵심 코드

구현은 **웹 브라우저에서 서버 없이 즉시 동작하는 React + HTML5 Canvas API** 조합이나 **Python 데스크톱 프로그램**으로 개발할 수 있습니다.

### 1. Web (React / JS) 버전 핵심 로직 (Canvas API 활용)
사용자가 웹브라우저에서 직접 이미지를 올리고 슬라이더로 감도를 조절하며 즉시 다운로드하는 방식입니다.

```javascript
// 웹 브라우저에서 투명도(Alpha)를 기준으로 경계 상자를 구하는 핵심 로직
function detectIconBounds(canvas, threshold = 10) {
  const ctx = canvas.getContext('2d');
  const imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  const data = imgData.data;
  const width = canvas.width;
  const height = canvas.height;

  let visited = new Uint8Array(width * height);
  const bounds = [];

  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const idx = (y * width + x) * 4;
      const alpha = data[idx + 3]; // Alpha channel (0 ~ 255)

      // 불투명하면서 아직 방문하지 않은 픽셀 발견 시 BFS(너비 우선 탐색)로 덩어리 탐색
      if (alpha > threshold && !visited[y * width + x]) {
        let minX = x, maxX = x, minY = y, maxY = y;
        let queue = [[x, y]];
        visited[y * width + x] = 1;

        while (queue.length > 0) {
          const [cx, cy] = queue.shift();
          
          if (cx < minX) minX = cx;
          if (cx > maxX) maxX = cx;
          if (cy < minY) minY = cy;
          if (cy > maxY) maxY = cy;

          // 상하좌우 인접 픽셀 탐색
          const neighbors = [[cx+1, cy], [cx-1, cy], [cx, cy+1], [cx, cy-1]];
          for (const [nx, ny] of neighbors) {
            if (nx >= 0 && nx < width && ny >= 0 && ny < height) {
              const nIdx = (ny * width + nx) * 4;
              if (data[nIdx + 3] > threshold && !visited[ny * width + nx]) {
                visited[ny * width + nx] = 1;
                queue.push([nx, ny]);
              }
            }
          }
        }
        
        // 너무 작은 노이즈(예: 4x4 이하)는 패스하고 바운딩 박스 등록
        if ((maxX - minX) > 4 && (maxY - minY) > 4) {
          bounds.push({ x: minX, y: minY, w: maxX - minX + 1, h: maxY - minY + 1 });
        }
      }
    }
  }
  return bounds;
}
```

### 2. Python (OpenCV) 버전 개량 코드
여백 추가 및 노이즈 필터링이 보완된 고성능 파이썬 스크립트입니다.

```python
import cv2
import numpy as np

# 1. 이미지 불러오기
image = cv2.imread('icons_sheet.png', cv2.IMREAD_UNCHANGED)
h, w, c = image.shape

# [해결책: Case 2] 사방에 20px의 여백을 강제로 붙여 가장자리 밀착 아이콘 구제
padded = cv2.copyMakeBorder(image, 20, 20, 20, 20, cv2.BORDER_CONSTANT, value=[0, 0, 0, 0])

# 2. 그레이스케일 및 알파 채널 활용 이진화
if c == 4: # 알파채널이 있는 경우
    alpha = padded[:, :, 3]
    _, thresh = cv2.threshold(alpha, 10, 255, cv2.THRESH_BINARY)
else: # 알파채널이 없는 일반 단색 배경 이미지인 경우
    gray = cv2.cvtColor(padded, cv2.COLOR_BGR2GRAY)
    # 흰색 배경 가정 (필요에 따라 반전)
    _, thresh = cv2.threshold(gray, 240, 255, cv2.THRESH_BINARY_INV)

# 3. 외곽선 찾기
contours, _ = cv2.findContours(thresh, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

img_area = padded.shape[0] * padded.shape[1]

for i, contour in enumerate(contours):
    x, y, w_box, h_box = cv2.boundingRect(contour)
    
    # [해결책: Case 1] 전체 이미지의 80% 이상을 차지하는 거대 박스(배경 테두리 등) 제외
    if (w_box * h_box) > (img_area * 0.8):
        continue
        
    # 최소 크기 조건 (노이즈 방지)
    if w_box > 8 and h_box > 8:
        # 가상 패딩 20px을 고려하여 다시 원본 영역에 가깝게 잘라내거나 패딩을 포함해 저장
        cropped = padded[y:y+h_box, x:x+w_box]
        cv2.imwrite(f'icon_{i}.png', cropped)

print("분리 및 저장 완료!")
```

---

## 🚀 Web 기반 무설치형 앱 구현 사양 (최종 결정)

프로젝트 구현 스택을 **순수 웹 브라우저(무설치형 HTML/JS)** 방식으로 최종 결정하였습니다. 파이썬이나 로컬 애플리케이션 설치 등의 번거로움 없이 웹 브라우저 접속만으로 직관적으로 동작하도록 설계합니다.

### 🌟 주요 이점 (웹 버전을 선택한 이유)
1. **무설치 & 즉시 실행**: 파이썬 가상환경 설정이나 OpenCV 라이브러리 설치 없이 `index.html`을 브라우저에 띄우는 것만으로 즉시 사용 가능합니다.
2. **실시간 시각화(WYSIWYG)**: 캔버스를 통해 어떤 영역이 잘려 나가는지 경계 사각형(Bounding Box)을 실시간으로 확인하면서 조절 가능합니다.
3. **감도 슬라이더 컨트롤**: 이진화(Threshold) 감도 및 최소/최대 크기 필터 값을 슬라이더로 조절하여 레이아웃의 다양한 여백(무여백 ~ 여백 과다) 조건에 유연하게 대처할 수 있습니다.
4. **일괄 다운로드**: 개별 저장뿐 아니라 **JSZip 라이브러리**를 연동하여 추출된 모든 아이콘 조각을 폴더명과 번호로 정렬된 **하나의 ZIP 파일로 압축**하여 다운로드할 수 있습니다.

### 🛠️ 구현할 핵심 기능 명세
- **드래그 앤 드롭 업로드**: 이미지 파일을 드래그하여 업로드하거나 탐색기에서 선택할 수 있는 Drop Zone 제공.
- **가상 패딩(Virtual Padding) 및 노이즈 필터링**:
  - 가장자리에 딱 붙어 있는 아이콘을 위해 이미지 사방에 임시 여백을 줘서 깨끗하게 탐지.
  - 너무 큰 배경이나 너무 작은 노이즈(먼지) 영역은 자동으로 스킵.
- **시각화 컨트롤패널**:
  - *배경 임계값(Threshold)* 조절 슬라이더.
  - *최소 아이콘 크기(Minimum Size)* 조절 슬라이더.
- **프리미엄 UI/UX**:
  * 모던하고 세련된 다크 테마 및 유리 효과(Glassmorphism) 스타일링.
  * 반응형 레이아웃 및 업로드 유도 애니메이션 적용.
  * 일괄 저장(ZIP 다운로드) 및 개별 조각 클릭 다운로드 지원.
