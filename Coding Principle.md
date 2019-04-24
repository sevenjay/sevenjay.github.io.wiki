---
title: Sevenjay's Coding Principle
---
1. 可讀性的程式優於快速的程式
1. 除了程式可容易閱讀之外，必定要寫註解
1. 不確定使用方法就別用
1. 盡量用你知道最安全的方法
1. 可重複使用的程式碼就不要複製貼上，獨立出來
1. 命名要有原則
1. 除了為了註解跟可讀性，盡量讓程式簡潔
1. 使用己經過標準驗證的，比如使用STL，atoi()，不要用itoa
1. 不要忽視warning
1. 使用版本控制
1. 不要的程式不要只是mark掉
1. 不要相信使用者及預設的環境，assert它或處理它。
1. 使用日誌(log)工具來隨時追蹤跟診斷。
1. 謹慎的使用任何型別轉換，比如int跟long int在各平台上不一定大小相同。
## OOP Principle
1. 減少使用Global Variable(Singleton也是)，除非在multi-thread才使用Singleton管理共同存取的單一資源。
