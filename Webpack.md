
https://webpack.js.org/concepts/

> webpack is a static module bundler for modern JavaScript applications.

webpack은 모듈을 정적으로 묶어주는 번들러입니다.

예를 들어 `index.js`가 `a.js`와 `b.js` 를 `import`, `require` 등으로 의존하는 경우,

`index.js`를 기준으로 번들링을 한다면 `a.js`와 `b.js` 를 `index.js`에 포함시켜 하나의 파일로 만듭니다.

## 왜 번들링해야 하는데?

html 페이지 내에서 웹 서버에서 파일을 로드 해야되는 경우, 각 파일을 HTTP를 통해 받습니다. 문제는 각 파일별로 HTTP Connection이 성립된다는 것이고, 이 Connection 비용은 결코 저렴하지 않습니다. 따라서 굉장히 많은 javascript 파일들을 불러와야 하는 경우 이를 하나로 묶는 것이 비용 절감에 유리합니다.

하지만 단순하게 파일을 하나로 뭉치는 것은 유지 보수도 어려울 뿐더러, 가독성도 떨어집니다. 또한 scope 문제를 야기할 수 있습니다.

webpack은 위에서 언급한 문제들을 해소하는 번들러입니다.

## 용어 설명

webpack 을 설명하기에 앞서 알아두어야 할 webpack 용어가 있습니다.

### Entry

웹팩은 무작정 디렉토리 내의 모든 파일을 하나로 번들링하지는 않습니다. 어떤 파일이 어떤 파일에 의존하더라- 하는 정보를 담은 의존성 그래프(dependency graph)를 빌드하여, 필요로 하는 파일만을 번들링합니다. 이때, 이 의존성 그래프의 root에 해당하는 것이 Entry 입니다.

즉, 엔트리를 지정하면, (예를 들어 `./sources/index.js`) 해당 엔트리를 기점으로 의존성 그래프를 빌드하여, 번들링해야하는 파일들을 파악하고 번들링합니다.

### Output

output은 webpack이 번들을 어디에 출력할지 결정합니다.

```javascript
const path = require('path');

module.exports = {
  entry: './path/to/my/entry/file.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'my-first-webpack.bundle.js',
  },
};
```

참고로 output 으로 상대 경로를 지정할 수 없습니다. 반드시 절대 경로를 지정해야 하며 위의 예시에서는 이를 위해 `path` 모듈을 사용하였습니다.

### Loaders

Loader는 webpack이 Javascript와 JSON 파일 뿐만 아니라 다른 유형의 파일들도 처리하도록 허용합니다.

다음의 두 가지 속성이 필요합니다.
1. test : 어떠한 파일들이 전환되어야 하는지 지정합니다.
2. use : 어떤 로더를 사용해야 하는지 지정합니다.

### Plugins

Loader의 역할이 특정 유형의 파일을 다루는 것이었다면 Plugin은 더 넓고, 다양한 일을 할 수 있습니다. 예를 들어 번들 최적화, 에셋 관리, 환경 변수 주입, 번들 결과물 출력 이전에 출력 디렉토리 정리, HTML 에 번들된 스크립트 주입 등이 있습니다.

플러그인의 역할은 정말 다양하므로 직접 확인하는 것이 좋습니다. [Plugins | webpack](https://webpack.js.org/plugins/)

### Mode

Mode 에는 `none`, `development`, `production` 세 가지가 있으며, 지정하는 모드에 따라 사용하는 최적화 또한 달라집니다. 기본값은 `production` 입니다.

```javascript
module.exports = {
  mode: 'development',
};
```

설정에서는 위와 같이 지정할 수 있으며, CLI에서는 `--mode development` 와 같이 사용합니다.

만약 mode에 따라 config을 다르게 조성하고 싶다면 아래와 같이 object 대신 function을 export해야 합니다:

```javascript
var config = {
  entry: './app.js',
  //...
};

module.exports = (env, argv) => {
  if (argv.mode === 'development') {
    config.devtool = 'source-map';
  }

  if (argv.mode === 'production') {
    //...
  }

  return config;
};
```

