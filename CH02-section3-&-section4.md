## Objective

- v-model可以對input、select、textarea進行vue data的雙向綁定
- computed porperty是data property的一種，雖然它的實作方式是以function實作，因為它的return value是depend vue instance的data。也就是說只有vue instance的data改變時，computed preoperty才會改變(就如同一般的vue data)。
- computed property和method的區別在於，computed property會cache住data，除非其depending data改變不然不會執行computed的function。但是method不一樣，只要網頁發生render、re-render method都會被執行。
- watch是用來監控vue data property，只要vue data property一改變，就執行相對應的動作。computed property也是data property的一種，所以它可以被watch。
- watch和computed功能雖然類似，但如果只是單純要depend某些vue data還是使用computed較為合適，因為watch一次只能監控一個vue data。
- 通常watch會被用在某vue data改變時，要執行非同步操作的情境。
- v-on:可以縮寫成@
- v-bind:可以縮寫成: