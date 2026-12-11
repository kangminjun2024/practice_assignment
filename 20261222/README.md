# Day03 · 수강생용 TODO 실습

- 최종 강의자료: `20261222_Day03_Unstructured_Data_Processing_강의자료_v2.html` (77p)
- Word/Excel에서 9종 실무 문서를 직접 작성. CSV/JSON/JSONL/PNG는 Python 자동 생성.
- 난이도는 하나만 선택. 프로젝트 루트에서 아래 명령을 실행합니다.

## 환경
```powershell
python -m pip install -r ../requirements.txt
python -c "import cv2; print(cv2.__version__)"
# cv2가 없는 경우에만 다음 설치 명령 실행
# python -m pip install opencv-python==4.13.0.92
python ../check_environment.py
```
NumPy 고정 버전은 Python 3.11/3.12 기준. 기존 Torch/CUDA 등 환경 충돌 시 이 수업 전용 venv를 사용하세요. OpenCV GUI/Headless를 동시에 새로 설치하지 마세요. Windows 직접 실행은 강사 PC에서 사전 확인 필요.

선택 실습: `python -m pip install -r ../requirements_optional.txt`. Tesseract와 eng 언어팩은 별도 준비합니다. `python 04_ocr_processing/check_tesseract.py`; 필요한 경우 `$env:TESSERACT_CMD = "C:/Program Files/Tesseract-OCR/tesseract.exe"`. 미설치 시 not_run이며 기본 과정은 진행합니다.

## 실행 순서
```powershell
python 01_file_inspection/inspect_files.py
python 02_pdf_parsing/parse_pdf.py
python 03_excel_html_parsing/parse_documents.py
python 04_ocr_processing/preprocess_ocr.py
python 05_image_preprocessing/preprocess_image.py
python 06_dataset_labeling/build_dataset.py
python 07_metadata_chunking/create_chunks.py
python 08_preprocessing_pipeline/main.py
python 08_preprocessing_pipeline/verify_outputs.py
```
각 교시 폴더의 README 및 TODO_목록 참고. VS Code 실행 버튼으로 각 대표 파일 실행도 가능(경로는 `__file__` 기준).
실행 결과: 교시별 `outputs/run_*`와 `latest.json`; 마지막 `outputs/preprocess_*`. 이전 파일을 덮어쓰지 않음. 실패 실행 폴더와 정상 결과 구분.
`project.json` 변경 또는 원천 변경 후 1교시부터 다시 실행. 6교시 Excel 검수표 변경 후 6~7교시 재실행.

## 그래프
기본적으로 Matplotlib PNG를 저장합니다. GUI 창까지 보려면 `$env:SHOW_PLOTS = "1"` (GUI backend가 있는 환경).

## 원천과 업무 승인
공통 데이터의 14개 파일과 출처/이용조건은 Day01 Starter v2를 그대로 포함. 제공된 데이터를 반드시 써야 하는 것은 아니며 호환 자율 원천을 추가할 수 있습니다. `자율데이터_사용안내.md` 참고. OCR·EEG·DICOM·영상은 별도 시연; 통합 Chunk/학습 데이터에 합치지 않습니다. 제공 영상의 촬영 출처, EEG 단위/샘플링, 실제 임상 DICOM 여부 등 한계를 구분합니다. 모든 최종 결과는 review_required 후보이며 학습/운영 승인이 아닙니다.
