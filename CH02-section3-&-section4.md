## Objective

- v-model可以對input、select、textarea進行vue data的雙向綁定
- computed porperty是data property的一種，雖然它的實作方式是以function實作，因為它的return value是depend vue instance的data。也就是說只有vue instance的data改變時，computed preoperty才會改變(就如同一般的vue data)。
- computed property和method的區別在於，computed property會cache住data，除非其depending data改變不然不會執行computed的function。但是method不一樣，只要網頁發生render、re-render method都會被執行。
- watch是用來監控vue data property，只要vue data property一改變，就執行相對應的動作。computed property也是data property的一種，所以它可以被watch。
- watch和computed功能雖然類似，但如果只是單純要depend某些vue data還是使用computed較為合適，因為watch一次只能監控一個vue data。
- 通常watch會被用在某vue data改變時，要執行非同步操作的情境。
- v-on:可以縮寫成@
- v-bind:可以縮寫成:

***
## Reflective
發現method在render和re-render時都會執行，這點是以前沒發現，而且它是區別method和computed的關鍵之一~XDDD還有搞懂watch的重點在data property改變後執行的動作，而不是建立data property，這是和computed之間最大的區別 哈哈

***
## Interpretive
- 如果要watch一串data property，可以先用computed包裝起來，再使用watch監控該computed property

***
## Decision
了解method、computed、watch之間的不同點，切記computed是data property的一種，watch不是data property，它只是用來監控data property是否改變，一旦改變就執行某些動作。