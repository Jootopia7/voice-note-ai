VOICE NOTE AI - GitHub Pages 배포용 파일

1. GitHub에서 New repository를 만듭니다.
2. Repository name 예: voice-note-ai
3. Public을 선택하고 Create repository를 누릅니다.
4. Add file > Upload files를 선택합니다.
5. 이 폴더 안의 index.html, manifest.webmanifest, sw.js, icon.svg 파일을 모두 업로드합니다.
6. Commit changes를 누릅니다.
7. 저장소 Settings > Pages로 이동합니다.
8. Build and deployment에서 Deploy from a branch를 선택합니다.
9. Branch: main, Folder: /(root)를 선택하고 Save를 누릅니다.
10. 배포가 완료되면 https://깃허브사용자명.github.io/저장소명/ 으로 접속합니다.

앱은 OpenAI API나 유료 API를 호출하지 않습니다. 음성 인식은 브라우저 지원 여부에 따라 다르고, 일부 브라우저에서는 음성 처리에 네트워크가 사용될 수 있습니다. 요약은 생성형 AI가 아닌 문장 추출 방식입니다. 데이터는 해당 기기의 브라우저 저장소에 보관되며 기기 간 자동 동기화되지 않습니다.
