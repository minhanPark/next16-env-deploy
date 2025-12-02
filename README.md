# nextjs에서 env 파일로 각각 배포하기

## .env 파일생성

```
npm run dev
```

위와 같이 명령어 입력 시 개발 모드가 실행되고, .env.development 파일이 우선 적용된다.

```
npm run build
npm run start
```

위와 같이 명령어 입력 시 프로덕션 모드가 실행되고, .env.production 파일이 우선 적용된다.

## 배포 전 standalone 설정

```ts
const nextConfig: NextConfig = {
  output: "standalone",
};
```

원래 배포할때는 "npm run start"를 하기 위해서 node_modules 등 전체가 필요하지만 standalone 설정을 하면 nextjs에서 프로덕션 배포에 필요한 필요한 파일들만 모아서 배포할 수 있게 된다.

standalone 폴더와 함께 최소한의 server.js 파일이 함께 생성되면서 해당 파일을 node로 실행시키면 프로덕션으로 서비스를 실행할 수 있다.
