## References

- [OpenSSH 官方網站](https://www.openssh.org/)
- [SSH 金鑰產生器(教學)：線上產生 SSH 金鑰 | SSH Key Generator](https://sshkeygenerator.com/zh-Hant/)
- [PowerShell/Win32-OpenSSH(wiki) - GitHub](https://github.com/PowerShell/Win32-OpenSSH)
- [如何在 Windows 正確的安裝與設定 OpenSSH Server 服務 | The Will Will Web](https://blog.miniasp.com/post/2021/12/11/How-to-setup-OpenSSH-Server-in-Windows)
---
Microsoft Learn  
- [OpenSSH for Windows overview | Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview)
- [PowerShell Remoting Over SSH - PowerShell | Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/ssh-remoting-in-powershell)
- [Upgrade in-box OpenSSH to the Latest OpenSSH Release - Windows Server | Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/upgrade-in-box-openssh-to-latest-openssh-release)
- [Key-Based Authentication in OpenSSH for Windows | Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

## Windows

- Git for Windows 自帶新版 ssh client  
  `C:\Program Files\Git\usr\bin`
- 將 PowerShell設定為OpenSSH的預設Shell  
  [[作業系統管理/OS-Windows/Registry]]

## Linux

## OpenSSH vs plink

**OpenSSH** 是一套完整的跨平台 SSH 工具組（含客戶端 `ssh`、`scp`、`sftp` 與伺服器端 `sshd`），而 **Plink** 則是 **PuTTY** 套件的命令列連線工具，主要在 Windows 上用來執行遠端指令、建立通道（Port Forwarding）或搭配既有 PuTTY 設定與金鑰。 [[1](https://stackoverflow.com/questions/22687/alternative-ssh-application-to-plink), [2](https://superuser.com/questions/1808368/putty-vs-openssh-on-windows-for-ssh-connections), [3](https://www.openssh.org/features.html), [4](https://blog.csdn.net/m0_63460124/article/details/170709313)]

核心差異

- **定位與完整性**：OpenSSH 涵蓋完整 SSH 協定與伺服器/客戶端工具；Plink 專注於命令列 SSH/Telnet/Rlogin 連線，本身不是獨立的完整 SSH 套件，而是 PuTTY 生態的一部分。 [[1](https://the.earth.li/~sgtatham/putty/0.58/htmldoc/Chapter7.html), [2](https://www.openssh.org/features.html), [3](https://stackoverflow.com/questions/22687/alternative-ssh-application-to-plink)]

- **跨平台支援**：OpenSSH 原生支援 Linux、macOS 與現代 Windows（內建於 Windows 10/11 與 Windows Server）；Plink 主要是 Windows 命令列工具（亦可在類 Unix 系統編譯使用）。 [[1](https://superuser.com/questions/1808368/putty-vs-openssh-on-windows-for-ssh-connections)]

- **設定與金鑰管理**：
    - OpenSSH 使用 `~/.ssh/config` 與標準 PEM / Ed25519 / RSA 金鑰，支援跳板機（`-J`）。
    - Plink 可直接讀取 PuTTY 儲存的 **Saved Sessions** 與 `.ppk` 金鑰格式，也支援直接在命令列帶入密碼（`-pw`，但腳本明文密碼有資安風險）。 [[1](https://blog.csdn.net/m0_63460124/article/details/170709313), [2](https://superuser.com/questions/1808368/putty-vs-openssh-on-windows-for-ssh-connections)]

- **自動化與 GUI 互動**：在 Windows 作為子程序被其他工具呼叫時，部分情境下 Plink 可搭配 PuTTY 的 GUI 提示或 Pageant 金鑰代理運作，而 OpenSSH 偏向標準終端機與系統憑證流程。 [[1](https://jira.atlassian.com/browse/SRCTREEWIN-116), [2](https://github.com/Xpra-org/xpra/issues/3113)]

該選哪一個？

- **選 OpenSSH**：想要跨平台一致體驗、使用現代 Windows 內建工具、需要 `ssh -J` 跳板或標準金鑰工作流程，以及架設 SSH 伺服器（`sshd`）。

- **選 Plink**：你的工作流已經大量依賴 PuTTY 儲存的連線設定、`.ppk` 金鑰或 Pageant，或特定舊工具／腳本明確要求 `plink.exe`。 [[1](https://github.com/Xpra-org/xpra/issues/3113), [2](https://superuser.com/questions/1808368/putty-vs-openssh-on-windows-for-ssh-connections), [3](https://www.openssh.org/features.html), [4](https://jira.atlassian.com/browse/SRCTREEWIN-116), [5](https://blog.csdn.net/m0_63460124/article/details/170709313)]

想進一步了解哪一部分？我可以幫你補充：

- **常見指令對照**（例如遠端執行指令、本機/遠端 Port Forwarding）
- **金鑰轉換方式**（`.ppk` 與 OpenSSH 金鑰互轉）
- **你的使用情境**（Windows 自動化腳本、Git/SFTP 工具整合，或跳板連線）
