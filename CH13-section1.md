## Objective
- vue-router是vue用來做route的第三方套件，需要用Vue.use()引入
- 定義route的方式是，寫一個routes array，array裡面包含path和相對應的component，再把routes引入VueRouter instance裡面
- VueRouter instance完成後，需要將其放入vue instance裡面的router property
- 使用VueRouter時，需要在vue file裡面加入`<router-view></router-view>`才會啟動VueRouter
- VueRouter的mode可以更改url的顯示mode，預設是hash mode，history mode是我們常見的url mode
- `<router-link to="[path]"></router-link>`可以用來製作vue-router的超連結
- router-link的tag attribute可以替換router-link預設的tag(預設為a tag)
- query property可以對router-link和this.$router.push()的目的地發送query
- `<router-link active-class="[class]" exact></router-link>`active-class會隨著當前的page而被觸發，exact通常會搭配active-class使用。由於active-class是inclusive match，所有我們需要在home page加入exact，確保home page只會在/觸發
- this.$router.push()是JS code的跳轉頁面方法
- 若path為/.../:id表示id是動態產生
- this.$route.params可以存取dynamic path
- web page若有多個相同component被使用，其不會互相recreate。意思是，有相同component在同一頁面就只會create一次，所以要注意其data的改變是否合理
  - 1.可使用watch監控this.$route
  - 2.可傳遞props給component(vue2.2後新增)
- route裡面還可以有child route，只要在routes裡面新增即可
- 用name property給VueRouter的routes命名，可以取代url直接用在router-link的to attribute和this.$router.push裡面
- routes的component property可以改寫為components，components可以在一個path裡面放多個component。讓`<router-view name="">`用name attribute決定要輸出哪個component
- routes的redirect property可以做轉址
- $route.hash可以在url後面加入hash tag
- scrollBehavior可以用來控制route之後的頁面的scrollbar的位置，其在VueRouter instance裡面設定
- Navigation Guard是會在router進入下個route的，之前之後做事情，其概念很累似vue的lifecycle (目前lifecycle還在持續增加中~~)
- Navigation Resolution Flow
  1. beforeRouteLeave (component)多用在edit page
  2. beforeEach (global)
  3. beforeEnter (routes)
  4. beforeRouteEnter (component)
  5. afterEach (global)
- Lazy Loading Route非常適合用在大型app，它不會一次load所有的component，它只會load當前route所需的component。簡單來說就是不寫import，改寫webpack提供的語法來import component

***
## Reflective
我覺得vue-router學習上最大的痛點是，設定比較繁複，有很多API需要熟悉。雖然概念簡單，但都不是一下子就能掌握。例如，routes的設定，this.$route的運用，scrollBehavior搭配hash的操作。除了設定繁雜之外，其餘都很簡單^^

***
## Interpretive
我在vue-router最大的領悟是，vue-router主要是靠`<router-view></router-view>`，`<router-link></router-link>`，Navigation Guards所組成。換句話說，只要把這三樣東西掌握好，應該可以對vue-router有一定程度的熟悉。

- router-view是依賴定義在routes裡面的path、components、name、children、redirect所組成。
- router-link(this.$router.push())通常用來做超連結，或button跳轉頁面的link主要靠to attibute運作
- Navigation Guards的重點在掌握flow的順序，beforeRouteLeave多用在檢查edit page

***
## Decision
vue-router的重點在router-view、router-link、navigation guards的設定，學好這三樣的操作就OK啦~XD
