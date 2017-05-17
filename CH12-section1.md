## Objective
- vue-resource是vue提供用來做http request和response的插件，其使用的方法有XMLHttpRequest、JSONP
- 使用Vue.use(VueResource)將vue-resource import進vue instance
- 如果chrome console顯示error message為Access-Control-Allow-Origin，表示client端欲進行cross-origin resource sharing，但是server端並未開放。解決error的方法就是令server端開放cross-origin resource sharing
- vue-resource的global config可以設定vue-resource的default值
- Vue.http.interceptors.push((req, next)=>{...})可以在request送達server前，預先攔截request，對request做修改後再送出
- Vue.http.interceptors.push((req, next)=>{...})的next((res)=>{...})可以攔截response，對response做修改在送回至client端
- Vue.resource(url, [params], [actions])和this.$resource(同上一個)可以讓我們使用vue-resource的resource method
- 使用Vue.resource(this.$resource)可以custom http action，達到簡化程式碼的功用
- Vue.resource(this.$resource)需在created()階段事先寫好
- Vue.resource有提供url template，可以讓url撰寫更簡便

***
## Reflective
學這個chapter最大的痛點還是http的debug，由於我對http header的撰寫並未達到熟練的地步，所以當出現bug時會花比較多的時間。經過這次的學習，我發現寫request response的一個要點應該是http header的撰寫，如果對header熟悉，應該可以處理絕大多數的狀況。

***
## Interpretive
我最大的領悟是發現，vue-resource的default option setting、this.$resource()、custom action在做的事情都是在簡化程式碼，把重複的code給去除。我在寫nodejs express時，也有相同的感受，這可能是現代主流框架的一個發展方向。

***
## Decision
vue-resource是client端用做http request、response的套件。它的好處在於，有resource methods可以簡化程式碼的撰寫，還可以custom Action(http verb)客製化自己的http verb使前端的code更乾淨。