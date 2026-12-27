
## Fetch Tutorial

- （影音07:58）[Fetch API JavaScript in Easiest way | Fetch API Tutorial](https://www.youtube.com/watch?v=Pnlt1NiBt68)
- （影音）[NextJS MySQL example. Get MySQL data into a react app using Node JS](https://www.youtube.com/watch?v=aprLiG34b50)
- （影音05:58）[Using Next.js Server Actions to Call External APIs](https://www.youtube.com/watch?v=z4JnIYIrvSE)
- （文章）[Getting started with Application Programming Interface (API)](https://ijaycent.hashnode.dev/getting-started-with-application-programming-interface-api)
- （文章）[How to Fetch API Data in React](https://ijaycent.hashnode.dev/how-to-fetch-api-data-in-react)
- （文章）[JavaScript Fetch API For Beginners – Explained With Code Examples](https://www.freecodecamp.org/news/javascript-fetch-api-for-beginners)
- （文章）[5 ways to make HTTP requests in Node.js](https://blog.logrocket.com/5-ways-make-http-requests-node-js)
- （Cheat Sheet）[4 Ways To Make an API Call in JavaScript](https://www.facebook.com/techtheworld480/posts/pfbid0222tdhEAjQSm2C3sj9ZZeHBFEi4gcT493t2aRrcyELa5zFh7quJAhJbshnCj1yE8zl)
- [JavaScript 和 React 中的 API 處理：從基礎到專業級](https://codelove.tw/@tony/post/qZW2lx#react)

## cURL

- 下載檔案  
  `curl -O -L https://example.com/a.zip`
- 看是否為http/2，header  
  `curl -I --http2 http://localhost`
## Notes

- 程式或系統透過API互相溝通
- API不限於http或是https協定、也可以使用更底層的TCP協定
- rest-api、soap-api、xml-rpc、GraphQL都是web API的一種
- rest-api是跑在http協定上且具有rest風格的web api，使用json格式
- soap-api交換是使用xml
- fetch方法返回promise物件後，promise物件resolve解析為response物件
- 各式 Runtime 的 fetch  
  - [Browser WebAPI](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)  
  - [Global objects | Node.js Documentation](https://nodejs.org/api/globals.html#fetch)｜幾乎等同 Browser Web API  
  - [Functions: fetch | Next.js](https://nextjs.org/docs/app/api-reference/functions/fetch)｜從Web APis擴充而來，而非瀏覽器原生Web APis，並且可直接在Server端使用.所有原生的功能都可以使用，並擴充了一些功能如option.cache等功能  
  - [Fetch - Bun](https://bun.com/docs/runtime/networking/fetch)
- Javascript 套件：[Axios](https://axios-http.com/)、[SWR](https://swr.vercel.app/)

## http版本

- [HTTP/3 傳輸協議 - QUIC 原理簡介. | Medium](https://medium.com/@chester.yw.chu/http-3-%E5%82%B3%E8%BC%B8%E5%8D%94%E8%AD%B0-quic-%E7%B0%A1%E4%BB%8B-5f8806d6c8cd)
- [你的網站升級到 HTTP/2 了嗎？ - ALPHA Camp](https://tw.alphacamp.co/blog/2016-07-12-http2)
- [全球已有25.5%網站採用HTTP/3 | iThome](https://www.ithome.com.tw/news/152044)
- [HTTP/2 從零到一. 介紹 HTTP 一路以來的演進，以及 HTTP/2… | by Even Chang | Medium](https://hieven.medium.com/http-2-%E5%BE%9E%E9%9B%B6%E5%88%B0%E4%B8%80-be221087cd35)
- [http status code](https://www.facebook.com/reel/1421419782756133)
- [HTTP/1.1、HTTP/2 和 HTTP/3 仍然在使用中。什麼變了，三個連接總是更快嗎？](https://www.facebook.com/reel/1695463508687846)
- [\[Day16\] 簡單搞懂HTTP1.X / HTTP2 名詞解釋 - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://ithelp.ithome.com.tw/articles/10301404)

## References

- [public-apis/public-apis: A collective list of free APIs](https://github.com/public-apis/public-apis)
- [Kikobeats/awesome-api: A curated list of awesome resources for design and implement RESTful API's.](https://github.com/Kikobeats/awesome-api)
- [cporter202/API-mega-list: This GitHub repo is a powerhouse collection of APIs you can start using immediately to build everything from simple automations to full-scale applications. One of the most valuable API lists on GitHub—period. 💪](https://github.com/cporter202/API-mega-list?tab=readme-ov-file)
- [Chat－cURL下載檔案-1](https://www.perplexity.ai/search/curl-o-https-github-com-supaba-IBR3M2qcSayWF7gVudKgUg)
- [Chat－cURL下載檔案-2](https://www.perplexity.ai/search/yi-xia-wang-zhi-ge-shi-zai-liu-on8p4o8JQue1AsUgt3qzVg)
- [Chat－cURL在Linux下版本問題](https://www.perplexity.ai/search/curlshi-ubuntu-linuxxia-chang-F5CfJs6rR4SP9VKEzWQWPw)
- [HTTP Methods GET vs POST](https://www.w3schools.com/tags/ref_httpmethods.asp)
- [Using HTTP cookies - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [HTTP headers - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [HTTP 簡介，以及使用telnet、nc、curl等指令來探索 | HoMuChen](https://homuchen.com/posts/http-introduction-telnet-nc-curl/)
- [HTTP headers 簡介: 一些常用的headers | HoMuChen](https://homuchen.com/posts/http-headers/)
- [cURL－官網](https://curl.se/)
- [後知後覺新發現 - 原來 Windows 已內建 curl (附常用語法範例)-黑暗執行緒](https://blog.darkthread.net/blog/win-builtin-curl/)
- [Main HTTP Methods | Facebook](https://www.facebook.com/100012372696048/posts/2332283827194018)
- [Everything curl - everything curl](https://everything.curl.dev/)
- [Linux Curl Command 指令與基本操作入門教學 | TechBridge 技術共筆部落格](https://blog.techbridge.cc/2019/02/01/linux-curl-command-tutorial/)
- [Chat－網站封鎖 curl 的原因與繞過](https://gemini.google.com/app/b80bf21397094c6e)
- [Invoke-RestMethod (Microsoft.PowerShell.Utility) - PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod)
- [\[指令日記\] 004 深入探討 cURL：從 HTTP 請求方法到資安應用 - 飛飛](https://feifei.tw/deep-dive-into-curl/)
- [如何在任意主機查詢對外的 IP 地址 | The Will Will Web](https://blog.miniasp.com/post/2024/08/19/How-to-query-the-external-IP-address-on-any-host)
- [http Post 和 Get 差異](https://totoroliu.medium.com/http-post-%E5%92%8C-get-%E5%B7%AE%E7%95%B0-928829d29914)
- [ipify - A Simple Public IP Address API](https://www.ipify.org/)
- [Change reuqest method 甚麼是 HTTP Method？ - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://ithelp.ithome.com.tw/articles/10250980)
- [\[week 4\] 網路基礎概論 - HTTP 協定、TCP/IP、API - HackMD](https://hackmd.io/@Heidi-Liu/note-net101)
- [深入了解 CORS (跨來源資源共用): 如何正確設定 CORS？ - Shubo 的程式開發筆記](https://www.shubo.io/what-is-cors/)
