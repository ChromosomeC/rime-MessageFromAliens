# rime-MessageFromAliens
遊戲《[外星來信](https://store.steampowered.com/app/1858720/%E5%A4%96%E6%98%9F%E6%9D%A5%E4%BF%A1/)》中外星文字的RIME輸入方案
字體生成與碼位分配參考windlandneko的[兴语 Xingyu](https://github.com/windlandneko/xingyu)
## 使用方法
本輸入方案基於[Rime](https://rime.im/)輸入框架。
將`message_from_aliens_r.schema.yaml`與`message_from_aliens_r.dict.yaml`複製到 Rime 用户目錄並啓用。
在非ascii模式下，字母与符號鍵輸入，數字鍵選字，引號键分詞，逗號句號鍵翻頁，無輸入框時逗號鍵輸出全角空格。
## 自定義鍵位
如需更改鍵位設置，打開`message_from_aliens_r.schema.yaml`並修改第123（七進制）行開始的`derive`後部件使其與按键對應。
請確保所用按鍵均在120（七進制）行的`alphabet`中
## 默認鍵位
<img width="1114" height="431" alt="image" src="https://github.com/user-attachments/assets/b5e20244-6af7-4fb4-8fb9-4c03160e6639" />
