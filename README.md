## ⚙️ Requirements & Build Notes (Windows)

본 프로젝트는 Windows 환경에서 실행되며,  
일부 패키지 호환성 및 빌드 이슈를 방지하기 위해 **패키지 버전 제한**이 필요합니다.

---

## 📌 필수 패키지 버전 조건

아래 조건을 반드시 만족해야 합니다:

- `cython < 3`
- `numpy < 2.0`

### 🔍 이유
- `cython 3.x`는 기존 C-extension 기반 라이브러리들과의 **호환성 문제가 발생**할 수 있습니다.
- `numpy 2.0` 이상은 ABI 변경으로 인해  
  일부 라이브러리에서 **빌드 실패 또는 런타임 오류**가 발생할 수 있습니다.

---

## 📦 uv를 이용한 패키지 설치 방법 (권장)

본 프로젝트는 `uv`를 사용한 의존성 관리를 권장합니다.

### 🔹 패키지 추가
```bash
uv add "cython<3" "numpy<2.0"
````

### 🔹 이미 설치된 패키지 버전이 맞지 않는 경우

```bash
uv add --force "cython<3" "numpy<2.0"
```

설치 후 `pyproject.toml`과 `uv.lock` 파일에 버전 제약이 자동으로 반영됩니다.

---

## 🛠️ Visual Studio Build Tools 설치 안내 (Windows 전용)

일부 패키지는 사전 빌드된 wheel이 없을 경우 **소스 빌드**가 필요합니다.
이때 **Visual Studio Build Tools**가 설치되어 있지 않으면 오류가 발생할 수 있습니다.

### 🔹 설치가 필요한 경우

`uv add` 또는 `pip` 실행 중 아래와 같은 오류가 발생하면 설치가 필요합니다:

* `error: Microsoft Visual C++ 14.x is required`
* `Failed building wheel`
* `Unable to find vcvarsall.bat`

### 🔹 설치 시 체크 항목

Visual Studio Build Tools 설치 시 다음 항목을 반드시 선택하세요:

* **C++ build tools**
* **MSVC v14.x**
* **Windows 10/11 SDK**

⚠️ 설치 완료 후 **터미널을 완전히 종료했다가 다시 실행**해야 합니다.

---

## ✅ 설치 확인

아래 명령으로 정상 설치 여부를 확인할 수 있습니다:

```bash
uv run python -c "import numpy, Cython; print(numpy.__version__, Cython.__version__)"
```

출력된 버전이 아래 조건을 만족하면 정상입니다:

* numpy < 2.0
* Cython < 3.0

---

## ⚠️ 주의 사항

* 가상환경은 `uv`가 자동으로 관리합니다.
* 시스템 Python에 직접 패키지를 설치하지 않는 것을 권장합니다.
* Windows 환경에서는 빌드 도구 미설치로 인한 오류가 가장 흔한 문제입니다.
