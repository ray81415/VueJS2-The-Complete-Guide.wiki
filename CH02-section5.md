## Objective
- v-bind可以利用object literal的型式附加class到html element上面，或是用array添加多個class到html element上
- html的style attribute也可以用上述方法實現
- v-on和v-bind+computed很適合用來改變web的css

***
## Reflective
一開始練習在class裡面加入array和object時會很不知所措，因為不知道什麼時候該用object，什麼時候該用array。我發現遇到這種情況只有多多實作，從實作中去發現使用情境比較有效率。

***
## Interpretive

- 個人覺得在v-bind:class="[]"裡面比較適合放入array，因為array可以直接抓到vue data property(包含computed)及css class。如果要修改css就使用v-on加入event listener修改data property可以達到control和view分離的效果。
- 在array裡面直接引入css class要用單引號包裹，使其變成字串

***
## Decision
這一section比較重視實作及應用，練習時要用真的寫code才有效果^^