# nvm 使用筆記

- 更換版本時 npm 安裝的packages會消失  
  @ghgrab/ghgrab

## Linux

[nvm-sh/nvm](https://github.com/nvm-sh/nvm#install--update-script)   
基於bash寫的，不能使用pwsh

- 列出可用 long-term 版本  
  `nvm list-remote --lts`
- 安裝 long-term 版本  
  `nvm install 24.20.0 --default --save --latest-npm`
- 設定預設 Node.js 版本為 24.20.0(等同於 install --default)  
  `nvm alias default node`
- 開啟 Corepack，讓 pnpm 可用  
  `corepack enable`
- 移除舊版本  
  `nvm uninstall v24.20.0`

## Winodws

[NVM for Windows](https://nvm-windows.com/)

- 升級 nvm-Windows  
  `nvm upgrade`
- 列出 long-term  
  `nvm ls releases`
- 安裝  
  `nvm install 24.22.0`
- 使用指定版本  
  `nvm use 26.14.0`
