# scalemeter

마이크 입력으로 음계와 주파수를 측정하고, 감지한 음을 악보로 보여주는 웹 애플리케이션입니다.

## 주요 기능

- 음계, 음정, 옥타브 및 주파수 감지
- 감지한 음의 실시간 악보 표시
- BPM·볼륨 조절이 가능한 메트로놈
- 사용자 지정 박자표

## 실행 방법

마이크 권한을 사용하므로 HTTPS 환경이나 로컬 웹 서버에서 실행합니다.

```bash
cd Melody
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 열고 **시작**을 누릅니다.

## 사용 기술

HTML, CSS, JavaScript, Web Audio API, VexFlow

