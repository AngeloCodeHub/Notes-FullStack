# LLMs 知識

## Gemini

這四個名字都是 Google 以化學元素命名的 Gemini 模型線（目前以 **Gemini 4** 家族為主，但 **Helium** 正式名稱沒有「4」），==主要差在**推理深度、速度、幻覺率與價格**，上下文視窗多落在 1M tokens 級距==。 [[1](https://aistudio.google.com/docs/choosing-a-model), [2](https://elite.cloud/zh/post/gemini-4-model-comparison/), [3](https://frankchen.tw/gemini-helium-release/), [4](https://bibigpt.co/zh-tw/features/gemini-4-models-explained)]

四款重點對照

|模型|API ID|定位與強項|參考價格（每百萬 token，輸入／輸出）|存取門檻|
|---|---|---|---|---|
|**Gemini 4 Carbon**|`gemini-4-carbon`|最重、最難的長週期任務、資安防禦、深度研究|$4.00 / $20.00（12/1 恢復原價）|付費 API；AI Studio / App 多限 Ultra 方案|
|**Gemini 4 Neon**|`gemini-4-neon`|中階主力／高頻複雜任務、架構規劃、科學與長文件；部分第三方評測綜合分數甚至超車 Carbon|$3.00 / $15.00|付費 API；AI Studio / App 常見於 Pro、Ultra|
|**Gemini Helium**|`gemini-helium`|12/18 發布，接替 Hydrogen 的高速/平行子代理主力，補回 `minimal` 思考檔|$1.50 / $7.50|免費與付費 API、AI Studio 皆可；App 端依方案開放|
|**Gemini 4 Hydrogen**|`gemini-4-hydrogen`|首款 Gemini 4 Flash 檔（由 Carbon 改編），定價與 Helium 相同|$1.50 / $7.50|視通路而定（App 逐步由 Helium 接替，API 尚無明確停用日）|

怎麼選比較省事

- **日常大量工作、工具呼叫、平行子代理**：先用 **Helium**；新開 API 專案通常直接選它，既有 **Hydrogen** 依舊可用、不必急著砍。
- **需要更強推理或寫作質感，但不想直接拉高帳單**：改用 **Neon**（常見搭配是 Neon/Carbon 規劃、Helium 執行）。
- **Neon 也扛不住的超長程任務或資安/深度研究**：再上 **Carbon**（注意思考 token 會拉高實際帳單）。
- **在意低幻覺率**：某些評測顯示高思考檔位的 **Hydrogen** 在事實幻覺指標上仍比 **Helium** 低，對精準度敏感的場景建議先抽測。 [[1](https://go9x.com/blog/best-gemini-model), [2](https://www.facebook.com/GoogleCloudTW/posts/gemini-helium-%E7%8F%BE%E5%B7%B2%E6%AD%A3%E5%BC%8F%E6%8E%A8%E5%87%BA%E9%81%A9%E7%94%A8%E6%96%BC%E5%90%84%E7%94%A2%E6%A5%AD%E4%BC%81%E6%A5%AD%E8%88%87%E9%96%8B%E7%99%BC%E4%BA%BA%E5%93%A1-helium-%E5%B0%88%E7%82%BA%E9%9C%80%E8%A6%81%E5%85%BC%E9%A1%A7%E9%AB%98%E9%80%9F%E8%88%87%E9%AB%98%E6%95%88%E7%9A%84%E9%AB%98%E9%A0%BB%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B%E5%B7%A5%E5%85%B7%E5%91%BC%E5%8F%AB%E8%88%87%E5%B9%B3%E8%A1%8C%E5%AD%90%E4%BB%A3%E7%90%86parallel-su/1621207450050364/), [3](https://elite.cloud/zh/post/gemini-4-model-comparison/), [4](https://frankchen.tw/gemini-helium-release/), [5](https://bibigpt.co/zh-tw/features/gemini-4-models-explained)]

想看更細的選型或文件可參考 [BibiGPT 的 Gemini 4 與 Helium 比較](https://bibigpt.co/zh-tw/features/gemini-4-models-explained)、[勤英科技的 Gemini 4 模型比較](https://elite.cloud/zh/post/gemini-4-model-comparison/)，以及 [Google AI Studio 模型選擇說明](https://aistudio.google.com/docs/choosing-a-model)。 [[1](https://elite.cloud/zh/post/gemini-4-model-comparison/), [2](https://aistudio.google.com/docs/choosing-a-model), [3](https://bibigpt.co/zh-tw/features/gemini-4-models-explained)]

如果你想挑出最適合的那一顆，可以補充：

- 使用場景（**API 串接**、**Gemini App/AI Studio** 或 **Agent/多代理工作流**）
- 最在意的指標（**單價**、**延遲** 或 **低幻覺率**）

我可以幫你算大致的思考檔位與分工策略。
## Harness

- [使用 Agent 的方式正在劇變：終於有系統性介紹 Harness 的專文了 | Facebook](https://www.facebook.com/groups/gaitech/permalink/1648427013008174)
- [自我進化！性能狂飆6倍！ MIT / 史丹佛 AI 挽具 (Harness) 到底有多恐怖？ | Facebook](https://www.facebook.com/groups/631614079045059/permalink/1212814347591693)
- [不能再避談的 Harness Engineering - 定義著接下來世界走勢的重要典範... | Facebook](https://www.facebook.com/story.php?story_fbid=122154805772977113&id=61579313407097&post_id=61579313407097_122154805772977113)
- [Harness：決定 AI Agent 成敗的不是模型，是這個東西 | WenHao Yu](https://yu-wenhao.com/zh-TW/blog/ai-harness/)
- [Harness 工程：不是新詞，而是 Agent 工程終於被講明白了](https://codelove.tw/@tony/post/qO2Rda)
- [Agent Harness 才是關鍵：為什麼同一個 AI 模型在不同產品表現天差地遠 | 鏈新聞 ABMedia](https://abmedia.io/agent-harness-engineering-why-same-model-different-performance)

## Qwen 3.6

- [Qwen 3.6 Plus is Opus but Free? - YouTube](https://www.youtube.com/watch?v=v8RokQY05Bo)
- [Qwen3.6-Plus: Towards Real World Agents](https://qwen.ai/blog?id=qwen3.6)
- [Qwen3.6 Plus - API Pricing & Providers | OpenRouter](https://openrouter.ai/qwen/qwen3.6-plus)

## Gemma 4

- [Gemma models overview  |  Google AI for Developers](https://ai.google.dev/gemma/docs)
- [gemma4](https://ollama.com/library/gemma4)
- [gemma-cookbook: 一系列來自 Google 的 Gemma 開放模型指南和範例。](https://github.com/doggy8088/gemma-cookbook)

## LLM官方介紹

- [Introducing GPT-5.4 | OpenAI](https://openai.com/index/introducing-gpt-5-4/)
- [Introducing GPT-5.3-Codex | OpenAI](https://openai.com/index/introducing-gpt-5-3-codex/)
- [Introducing GPT-5.3-Codex-Spark | OpenAI](https://openai.com/index/introducing-gpt-5-3-codex-spark/)
- [Introducing Sonnet 4.6 \ Anthropic](https://www.anthropic.com/news/claude-sonnet-4-6)
- [GPT-5.2登場！和GPT-5.1差在哪？5大更新亮點、價格與應用場景一次看｜天下雜誌](https://www.cw.com.tw/article/5138891)
- [Gemini 3.1 Pro Preview  |  Gemini API  |  Google AI for Developers](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview)
- [Google DeepMind](https://deepmind.google/)
- [Introducing GPT-5.4 mini and nano | OpenAI](https://openai.com/index/introducing-gpt-5-4-mini-and-nano/)

## 雲端模型串接服務

- 三大雲端模型串接  
  AWS：Amazon Bedrock  
  GCP：Vertex AI  
  Azure：Azure AI Foundry－[Chat－Azure AI Foundry與Azure OpenAI介紹](https://copilot.microsoft.com/chats/XmztvFUQjHH5QthgYX29f)
- [Groq is fast, low cost inference.](https://groq.com/)
- [SiliconFlow – AI Infrastructure for LLMs & Multimodal Models](https://www.siliconflow.com/)

## Local地端架設

- [LM Studio - Local AI on your computer](https://lmstudio.ai/)
- [any-llm platform: Simplified management and analytics for LLM providers](https://any-llm.ai/)
- [Unsloth - Train and Run Models Locally](https://unsloth.ai/)

## Notes

- LLM 要考慮其訓練日期
- [Models.dev — An open-source database of AI models](https://models.dev/)
- [Chat－MCP、Function Calling](https://gemini.google.com/app/c_f7074785f7e719e0)
- [Function Calling vs Tool Calling in LLMs: A Beginner-Friendly Guide | by Syed Shurem Ali | Medium](https://medium.com/@shuremsyed41/function-calling-vs-tool-calling-in-llms-a-beginner-friendly-guide-2d9d7cbee261)
- [2026 年養蝦 (OpenClaw) 必備，25 個免費 AI API 總整理 - 硬是要學](https://www.soft4fun.net/tech/ai/25-free-llm-api.htm)
- [Hugging Face – The AI community building the future.](https://huggingface.co/)
- [30-9: \[知識\] Prompt Engineering 之省錢很重要 - OpenAI ( 成本篇 ) - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://ithelp.ithome.com.tw/articles/10385780)
- [30 天從 0 至 1 建立一個自已的 AI 學習工具人 :: 2025 iThome 鐵人賽](https://ithelp.ithome.com.tw/users/20089358/ironman/8560)
- [OpenClaw 模型 | Facebook](https://www.facebook.com/100000771324188/posts/25829859419956415)
- [開源 AI 全攻略 - 企業如何善用 Llama 3、Taide、DeepSeek 等開源大型語言模型創造競爭優勢 -2025 年版 | LargitData Blog](https://www.largitdata.com/blog_detail/20240420)
- [OpenClawd 模型實測](https://www.facebook.com/660510468/posts/10163707888975469)
- [【數位關鍵字】EP204.為什麼地端AI元年來了！GPT OSS、Gemma 3讓企業自建不再是夢想](https://www.youtube.com/watch?v=-4Fw0LR9tGY)
- [Will 保哥的技術交流中心 - 這是我最近選用 AI 模型的原則](https://www.facebook.com/100064322940906/posts/1288425499978203)
- [Raptor Mini: GitHub Copilot’s New Code-First AI Model That Developers Shouldn’t Ignore - DEV Community](https://dev.to/koolkamalkishor/raptor-mini-github-copilots-new-code-first-ai-model-that-developers-shouldnt-ignore-44a4)
- [GitHub Copilot 模型比較](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [全端 LLM 應用開發(向量資料庫, Hugging Face, OpenAI, Azure ML, LangChain, FastAPI and more) :: 2023 iThome 鐵人賽](https://ithelp.ithome.com.tw/users/20120030/ironman/7039)
- [Chat－LLM 的 參數是什麼?](https://www.perplexity.ai/search/openai-gpt-3hao-cheng-shi-yong-xk0cmyNhQpOkEkMLQtx6Pg)
