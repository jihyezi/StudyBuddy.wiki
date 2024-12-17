## 1. 상황

프로젝트를 Vercel을 통해 배포했지만, 클라이언트 측에서 네이버 API 호출 로직이 동작하지 않는 문제가 발생했습니다. 네이버 API는 JavaScript 환경에서 보안상의 이유로 CORS를 허용하지 않아, 클라이언트에서 직접 API 요청을 보내는 방식으로는 동작하지 않았습니다.

<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/e38cbf5b-f771-414a-85a8-deccd1a5ffbf" />
</p>

<br>

## 2. 원인 분석

1. **CORS 정책 위반**
    - 네이버 API는 보안상의 이유로 브라우저에서 직접 호출하는 JavaScript 환경을 허용하지 않습니다.
    
2. **개발 환경과 배포 환경의 차이**
    - 개발 환경에서는 `http-proxy-middleware` 라이브러리를 사용해 CORS 문제를 우회했지만, 배포 환경에서는 프록시 서버가 없어 클라이언트에서 직접 API 요청이 이루어졌습니다.
    
3. **네이버 API의 권장 방식 미준수**
    - 네이버 API 호출 시, Backend 서버를 통해 요청할 것을 권장하지만 이를 따르지 않고 클라이언트에서 직접 요청을 보냈습니다.

<br>

## 3. 시도한 해결 방안

1. **CORS 우회 시도**
    - `express` 서버와 `axios`를 이용해 프론트엔드에서 직접 API 요청을 보내는 방식으로 시도했지만, 여전히 CORS 에러가 발생했습니다. 이는 네이버의 CORS 정책을 우회하는 방법으로 충분하지 않았습니다.
    
2. **백엔드 서버 구축**
    - 여러 시행착오 끝에 CORS 문제를 해결하기 위해 백엔드 서버를 구축하기로 결정하고, 클라이언트에서 요청을 백엔드 서버로 보내면, 백엔드 서버에서 네이버 API에 대한 요청을 처리하도록 했습니다.

<br>

## 4. 최종 해결 방안

### 1. Backend 서버 구축

- `Express.js`를 이용해 간단한 Backend 서버를 구축하고, 네이버 API 요청을 해당 서버를 통해 처리하도록 수정했습니다.
- 백엔드 서버에서 API 요청 후, 클라이언트로 데이터를 전달하는 방식으로 CORS 문제를 해결했습니다.

```js
const express = require("express");
const axios = require("axios");
require("dotenv").config();

const router = express.Router();

// 책 검색 API
router.get("/api/searchBook", async (req, res) => {
    const query = req.query.query;
    const api_url = `https://openapi.naver.com/v1/search/book.json?query=${encodeURIComponent(query)}`;

    try {
        const response = await axios.get(api_url, {
            headers: {
                "X-Naver-Client-Id": process.env.X_NAVER_CLIENT_ID,
                "X-Naver-Client-Secret": process.env.X_NAVER_CLIENT_SECRET,
            },
        });

        res.status(200).json(response.data);
    } catch (error) {
        console.error("Error fetching data from Naver API:", error);
        res.status(500).json({ message: "Error fetching data", error: error.message });
    }
});

// 장소 검색 API
router.get("/api/searchPlace", async (req, res) => {
    const query = req.query.query;
    const api_url = `https://openapi.naver.com/v1/search/local.json?query=${encodeURIComponent(query)}&display=10`;

    try {
        const response = await axios.get(api_url, {
            headers: {
                "X-Naver-Client-Id": process.env.X_NAVER_CLIENT_ID,
                "X-Naver-Client-Secret": process.env.X_NAVER_CLIENT_SECRET,
            },
        });

        res.status(200).json(response.data);
    } catch (error) {
        console.error("Error fetching data from Naver API:", error);
        res.status(500).json({ message: "Error fetching data", error: error.message });
    }
});

module.exports = router;
```

<br>

### 2. 서버 배포 및 연동
- 새로 구축한 Backend 서버를 CloudeType으로 배포하고, 클라이언트는 이제 백엔드 서버로 요청을 보낸다.
- CloudType을 선택한 이유는 한국 내 서버 위치와 간편한 설정 관리, 스케일링 지원 때문이다.

<br>

## 5. 결론
백엔드 서버를 구축하고 CloudType에 배포하여 CORS 문제를 해결하고, 클라이언트는 백엔드 서버를 통해 네이버 API와 통신하도록 수정했다.
- Backend server: https://github.com/jihyezi/studybuddy-server
<p align="center">
<img width="80%" src="https://github.com/user-attachments/assets/d6aefe63-8fc8-4504-ad02-6c6e706c1e3d" />
</p>

