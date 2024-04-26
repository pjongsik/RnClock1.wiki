1. assets폴더 생성
  ./android/app/src/main/assets   : 없으면 생성

2. bundle 파일 생성
npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res/

3. apk 파일 복사
 ./android/app/build/outputs/apk/debug/app-debug.apk


[참고블로그](https://velog.io/@ioijhioi/React-native-.apk%ED%8C%8C%EC%9D%BC-%EC%B6%94%EC%B6%9C%ED%95%98%EA%B8%B0)

-----
2를 하고 실행해야 apk 파일이 업데이트됨