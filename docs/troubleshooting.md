# 문제 해결

## 의존성 해결 실패

저장소 연결 문제 또는 의존성 해결에 실패할 경우 확인해야 할 사항:

### 저장소 주소 확인

저장소는 HTTPS 주소를 씁니다. 예전 주소(`suh-project.synology.me:9999`)를 쓰고 있다면 아래처럼 바꿔 주세요. HTTPS라서 `allowInsecureProtocol` 설정은 필요 없습니다.

```gradle
maven {
    url "https://nexus.suhsaechan.kr/repository/maven-releases/"
}
```

### 네트워크 연결 문제

1. 저장소 URL에 접근 가능한지 확인: `https://nexus.suhsaechan.kr/repository/maven-releases/`
2. 저장소가 호스팅된 서버가 작동 중인지 확인
3. 방화벽이 443 포트(HTTPS)에 대한 아웃바운드 연결을 허용하는지 확인

## 기타 문제

문제가 지속되면 GitHub 이슈를 통해 문의해주세요.
