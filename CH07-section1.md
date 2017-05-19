## Objective:
- 如果要在parent component的chlid component template插入html tag，必需在child component寫入slot tag
- 透過slot傳遞進child的data、html tag都是在parent進行compile，但是其style必需在child進行設計，這點比較需要注意
- 如果要讓傳遞進child的html放進不同的slot，則要為slot命名，方法是`<slot name=""></slot>`
- `<slot name=""></slot>`裡面可以放置default data，如果parent沒有傳data進child，default data就會生效
- 動態綁定component可以用`<component :is="[component]"></component>`將component綁到is attribute動態生成
- dynamic component每次生成都會重新create，若是維持不重新create需要使用keep-alive tag。keep-alive的include和exclude attribute可以決定哪些component會被保存和銷毀
- activated和deactivated是keep-alive的component多出的lifecycle，分別代表component的啟動、關閉

***
## Reflective
我認為這個chapter就功能性來說沒什麼特別難理解的部份，但是與其他章節結合之後，可能會產生不知道使用時機的問題。舉例來說，我可以利用slot將data在parent顯示，也可以用props將data傳入child。如果我要在child component顯示資料，要選擇誰來用呢?我覺得可能要看對data後續處理的程度而定，若data需要經過比較多的處理，我會用props，因為parent有parent的工作，child有child的工作，沒有必要為了方便就將data留在parent處理。

***
## Interpretive
- 我覺得slot特別適合用在重複外觀，但是內容會依據使用者不同而替換的頁面，因為child component可以定義外觀，content則從parent置入。
- dynamic component適合用在頻繁切換component到相同頁面的情境

***
## Decision
CH07的重點就兩個，slot和dynamic component