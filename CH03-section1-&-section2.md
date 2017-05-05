## Objective
- v-if、v-else、v-else-if在html elment加入條件判斷，多和@click搭配使用控制顯示的element
- v-show用來控制使否顯示html element，用法上和v-if沒有區別。但實質上v-if是在DOM tree新增、刪除element，v-show只是在element用display: none控制element顯示與否。
- v-for將for loop的功用帶入html，可以重複複製多個html tag，也可以在v-for中加入data property在html裡面顯示
- 在v-for裡面使用v-bind:key=""可以在data property添加新東西時，依據key去抓出element來使用，而不是重新建造一個element(多用在html list)

***
## Reflective
這個chapter比較簡單，因為和一般的for、if else差不多，除了v-bind:key=""多花了些時間，其餘都很好XD

***
## Interpretive
- 用法其實和一般的for loop、if else沒什麼不同，比較不一樣的地方是可以用v-for遍歷object的所有key和value

***
## Decision
當成一般的for、if else來用就好，不要怕XD~注意v-for有key這個比較特別的attribute就好!