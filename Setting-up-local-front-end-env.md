Pull [前端專案](https://github.com/kengoson/kengoson-web-client)後，請參考 [README](https://github.com/kengoson/kengoson-web-client#kengoson-web-client) 內容完成初始化。

----

### 與後端連接

請於 root folder 新增 `.env.local`， 並在其中定義所需環境變數，本機開發下權重 `.env.local` > `.env.development`
例：
```
NEXT_PUBLIC_API_HOST=https://api.test.kengoson.com
NEXT_PUBLIC_API_BASE_PATH=/
```
此為測試站（https://api.test.kengoson.com）API 設定，如需與本機後端連接，請調整 `NEXT_PUBLIC_API_HOST` 及 `NEXT_PUBLIC_API_BASE_PATH` 即可。

現有參數：
1. `NEXT_PUBLIC_ENV`：前端辨別開發環境用
2. `NEXT_PUBLIC_ROLLBAR_ACCESS_TOKEN`
3. `NEXT_PUBLIC_SENDBIRD_APP_ID`：Sendbird app id
4. `NEXT_PUBLIC_API_HOST`：Api host
5. `NEXT_PUBLIC_API_BASE_PATH`：Api base path

----

### .env 用途

1. `.env.local` & `.env.development`: local
2. `.env.dev`: 測試站（https://app.test.kengoson.com）
3. `.env.production`：正式站