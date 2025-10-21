<p align="center">
<strong>=================================================================</strong><br>
<strong>Test Document (Raspberry Pi 3B V1.2)</strong><br><br>
<strong>Date:</strong> 10/2025<br><br>
<strong>Moderator:</strong> Daniel.J.Q.Goh<br>
<strong>=================================================================</strong>
</p>

---

## Real-Time People Detection System for Raspberry Pi 3B V1.2

### Document Information
- **Project**: Real-Time People Detection System
- **Version**: 1.0
- **Date**: October 2025
- **Author**: D.J.Q.GOH
- **Technology Stack**: Python, YOLOv11, OpenCV, NCNN, ONNX

---

## Overview
This document outlines testing procedures and test cases for the object detection system.

## Test Environment Setup

### Prerequisites
- Python 3.8 or higher
- Required packages: opencv-python, numpy, ultralytics, psutil
- Test images dataset
- Ground truth annotations

### Test Data
- **Unit Test Images**: Small set of labeled images for basic functionality
- **Integration Test Images**: Larger dataset for end-to-end testing
- **Performance Test Images**: High-resolution images for performance benchmarks

---

## Test Cases

### 1. Pi Environment & Dependency Check
- **Test ID**: PI-001
- **Description**: Verify Pi hardware and software environment
- **Input**: System info, installed packages
- **Expected Output**: ARM arch, OpenCV, 1GB RAM, 4 cores
- **Status**: 🟢 Green Light

### 2. Ultralytics Import (Memory Optimized)
- **Test ID**: PI-002
- **Description**: Import YOLO, check memory usage
- **Input**: Python import
- **Expected Output**: YOLO callable, <50MB memory increase
- **Status**: 🟢 Green Light

### 3. Model Loading (Pi Optimized)
- **Test ID**: PI-003
- **Description**: Load YOLO model, check memory and time
- **Input**: yolo11n.pt
- **Expected Output**: Model loaded, 80 classes, <800MB memory
- **Status**: 🟢 Green Light

### 4. Camera Detection (Pi)
- **Test ID**: PI-004
- **Description**: Detect camera, capture frame
- **Input**: Camera device
- **Expected Output**: Frame captured, correct shape
- **Status**: 🟢 Green Light

### 5. Inference Speed (Pi Optimized)
- **Test ID**: PI-005
- **Description**: Run inference, measure FPS
- **Input**: Random image
- **Expected Output**: FPS ≥ 0.3
- **Status**: 🟢 Green Light

### 6. Memory Stress (Pi Constraints)
- **Test ID**: PI-006
- **Description**: Multiple inferences, monitor peak memory
- **Input**: Random image batch
- **Expected Output**: <800MB memory increase
- **Status**: 🟢 Green Light

### 7. obj_detection.py Integration
- **Test ID**: PI-007
- **Description**: Import and run is_raspberry_pi
- **Input**: obj_detection.py
- **Expected Output**: Boolean and info string
- **Status**: 🟢 Green Light

### 8. Pi Performance Benchmark
- **Test ID**: PI-008
- **Description**: Measure CPU/memory before/after inference
- **Input**: Random image
- **Expected Output**: Inference <6000ms, memory <90%
- **Status**: 🟢 Green Light

---

## Test Execution

### Manual Testing Checklist
- [x] Environment setup completed
- [x] Test data prepared
- [x] All Pi tests executed
- [x] Results documented

### Automated Testing
```bash
# Run all tests
python3 test_raspi_detection.py

# Auto-install dependencies
python3 test_raspi_detection.py --install-deps
```

---

## Test Results

### Summary
- **Total Tests**: 8
- **Passed**: 8
- **Failed**: 0
- **Pending**: 0
- **Test Coverage**: 100%

### Detailed Results
| Test ID | Description | Status | Notes |
|---------|-------------|--------|-------|
| PI-001 | Pi Environment & Dependency Check | 🟢 Green Light | - |
| PI-002 | Ultralytics Import | 🟢 Green Light | - |
| PI-003 | Model Loading | 🟢 Green Light | - |
| PI-004 | Camera Detection | 🟢 Green Light | - |
| PI-005 | Inference Speed | 🟢 Green Light | - |
| PI-006 | Memory Stress | 🟢 Green Light | - |
| PI-007 | obj_detection.py Integration | 🟢 Green Light | - |
| PI-008 | Pi Performance Benchmark | 🟢 Green Light | - |

## Test Execution Sequence Diagram

```mermaid
sequenceDiagram
	participant TM as Test Manager
	participant TS as Test System
	participant ML as ML Model
	participant CV as Camera/Video
	participant DB as Input/Output
	participant LOG as Logger

	Note over TM,LOG: Test Execution Flow

	%% Pi Environment & Dependency Check
	rect rgb(240, 248, 255)
		TM->>TS: Execute PI-001 (Env & Dependency)
		TS->>LOG: Log environment result
	end

	%% Ultralytics Import
	rect rgb(240, 248, 255)
		TM->>TS: Execute PI-002 (Ultralytics Import)
		TS->>ML: Import YOLO
		ML-->>TS: Return callable
		TS->>LOG: Log import result
	end

	%% Model Loading
	rect rgb(240, 248, 255)
		TM->>TS: Execute PI-003 (Model Loading)
		TS->>ML: Load YOLO model
		ML-->>TS: Return model object
		TS->>LOG: Log model result
	end

	%% Camera Detection
	rect rgb(240, 255, 240)
		TM->>TS: Execute PI-004 (Camera Detection)
		TS->>CV: Detect camera
		CV-->>TS: Return frame
		TS->>LOG: Log camera result
	end

	%% Inference Speed
	rect rgb(255, 248, 240)
		TM->>TS: Execute PI-005 (Inference Speed)
		TS->>ML: Run inference
		ML-->>TS: Return timing
		TS->>LOG: Log speed result
	end

	%% Memory Stress
	rect rgb(255, 248, 240)
		TM->>TS: Execute PI-006 (Memory Stress)
		TS->>ML: Run batch inference
		ML-->>TS: Return memory usage
		TS->>LOG: Log memory result
	end

	%% obj_detection.py Integration
	rect rgb(255, 240, 255)
		TM->>TS: Execute PI-007 (Integration)
		TS->>ML: Import obj_detection.py
		ML-->>TS: Return Pi status
		TS->>LOG: Log integration result
	end

	%% Pi Performance Benchmark
	rect rgb(255, 240, 255)
		TM->>TS: Execute PI-008 (Performance Benchmark)
		TS->>ML: Run benchmark
		ML-->>TS: Return CPU/memory
		TS->>LOG: Log benchmark result
	end

	Note over TM,LOG: Test Execution Complete
	TS->>TM: Generate final report
```

---

## Bug Reports

### Known Issues
- None currently identified

### Bug Template
All bugs are required to be reported by issuing a **ticket** in **GITHUB/GITLAB**.
```
**Bug ID**: BUG-XXX
**Title**: Brief description
**Severity**: Critical/High/Medium/Low
**Description**: Detailed description of the issue
**Steps to Reproduce**: 
1. Step 1
2. Step 2
3. Step 3
**Expected Result**: What should happen
**Actual Result**: What actually happens
**Environment**: OS, Python version, dependencies
**Status**: Open/In Progress/Resolved
```

---

## Test Maintenance

### Regular Tasks
- [▲] Update test data monthly
- [▲] Review and update test cases quarterly
- [▲] Performance baseline review
- [▲] Test automation maintenance

### Version History
| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2025-10-21 | Initial test document | D.J.Q.GOH |

---

<p align="center">
<strong>Document Control</strong><br>
<strong>Version:</strong> 1.0<br>
<strong>Status:</strong> Final<br>
<strong>Review Date:</strong> October 21, 2025<br>
<strong>Next Review:</strong> January 2026<br>
<strong>Approval:</strong> Pending technical review
</p>

---

<p align="center">
<em>End of Document</em>
</p>
