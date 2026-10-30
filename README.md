# 心語｜教師輔導日記

## 專案介紹
「心語」是一套提供教師使用的學生輔導日記管理系統，協助教師記錄學生近況、提供日記回饋，以及追蹤後續關懷事項。

## 主要功能
- 教師帳號登入
- 學生日記新增、編輯及刪除
- 學生心情與關懷程度紀錄
- 教師批改與回饋
- 後續關懷事項追蹤
- Supabase 雲端資料儲存

## 使用技術
- HTML、CSS、JavaScript
- Supabase Authentication
- Supabase Database
- Cloudflare Workers

## 資料安全
系統透過 Supabase Row Level Security（RLS）控管資料存取，僅允許核准的教師帳號操作日記資料。

請勿在日記中輸入不必要的學生個人識別資訊。
