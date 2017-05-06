## Objective
- new Vue({})可以用JS variable存取，EX: var vm1 = new Vue({})，利用vm1可以直接操作內部data、method...等等
- 一個JS file可以建造多個vue instance來使用
- vm1.$el可以呼叫vue instance的el property
- vm1.$data可以呼叫vue instance的data property
- vm1.$refs可以用來存取有設定ref atrribute的element，並對DOM進行操作(類似querySelector)。但是它是直接對DOM進行操作，並非與vue template進行互動，所以它沒有data-binding的特性。
- vm1.$mount([html element])可以將vue instance mount到element上，而不使用vue el property。若$mount()不給參數會mount到vue instance的template。
- vue instance的lifecycle一共有8個階段，分別是
  1. beforeCreate
  2. created
  3. beforeMount
  4. mounted (mount是將template掛到指定element的階段)
  5. beforeUpdate
  6. updated (update是vue data更新的階段)
  7. beforeDestroy
  8. destroyed (destroy是將data binding、method、event listener全部銷毀的階段)

***
## Reflective
了解vue instance的痛點應該是我們沒法一次完全理解vue instance能做的所有事情，但是我們可以就我們之前時做過的功能，來理解vue instance可以做什麼事。隨著使用vue的時間愈長，對vue instance的了解就會愈透澈。

***
## Interpretive
- 真要說最大的領悟的話，應該是對vue instance的lifecycle有所理解，以前剛看到mount、destroy會搞不懂到底是在幹嘛，尤其是mount一整個抽象不好懂。現在至少知道他是將compile好的template掛到指定的element上。
- 其餘instance的用法真的要靠實作和讀API文件，因為功能很多無法一次全部掌握

***
## Decision
這一chapter主要是介紹vue instance的相關用法讓我們知道，如果要知道詳細用法，要靠實作和閱讀API文件。