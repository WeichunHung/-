# 水果庫存、銷售實體-關係圖
```mermaid
erDiagram
direction TB
    PRODUCT ||--o{ RESTOCK : "進貨"
    STOCK ||--o{ RESTOCK : "庫存變動"
    RESTOCK ||--o{ DAMAGE : "產生耗損"
    RESTOCK ||--o{ ORDER_DETAIL : "被銷售"
    SALES_ORDER ||--|{ ORDER_DETAIL : "包含"

    PRODUCT {
        string 品項_ID PK
        string 品項名稱
        string 類別
        string 產地
    }
    
    STOCK {
        string 品項_ID FK
        float 剩餘重量_kg
        date 最後更新時間
    }

    RESTOCK {
        string 進貨批次_ID PK
        string 品項_ID FK
        date 進貨日期
        string 進貨單位
        float 換算率_kg
        float 進貨總重量_kg
    }
    
    DAMAGE {
        string 損耗_ID PK
        string 進貨批次_ID FK
        date 耗損日期
        float 耗損總重量_kg
        string 備註
    }

    SALES_ORDER {
        string 訂單_ID PK
        date 訂單日期
        float 總金額
        string 付款方式
    }

    ORDER_DETAIL {
        string 訂單_ID PK
        int 項次 PK
        string 品項_ID FK
        string 進貨批次_ID FK
        string 銷售單位
        float 數量
        float 金額
    }
