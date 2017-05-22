## Objective
**vuex是vue用來做state management的套件，由於透過props和event bus做component的通訊，在大型app中容易出現多個view share同一data(state)，如果有許多view同時對data做修改，會造成data(state)的值難以維護，所以大在大型app中引入vuex管理state是有必要的。**
***
- vuex的state management主要包含四個部份
  1. state，相當於component的data，白話來說就是data的值(但vuex的mapState是對應到computed)
  2. getters，相當於component的computed，用來存取vuex store裡面的data
  3. mutations，相當於component的methods，用來修改data，但是只能用於synchronous function
  4. actions，相當於component的methods，用來修改data，通常用在asynchronous function
  5. modules，利用JS的import、export將抽象概念相進的state、getters、mutations、actions組合成module
- state、getters、mutations、actions、modules都是寫在Vuex.store裡面
- synchronous function一般直接用mutation，不會用action
- state、getter、mutation、action都可以使用vuex的map function，直接map到computed、和mehtods
- state、getter是map到computed；mutation、action是map到methods
- 若要使用v-model綁定vuex store的data，需對相對應的computed設定setter，因為vuex的state只能轉換成computed，所以不能使用舊有的方法
- 當vuex store因為專案關係而變大時，需要將其state、getters、mutations、actions模組化，以方便我們管理data
- 使用modules管理vuex data時，要注意其namespace不能互相衝突，建議使用namespaced: true，讓每個module有獨立的名稱

***
## Reflective
學習vuex的概念及使用方式都是非常容易，沒有太多的困難。真正困難的部份在於，app變大之後，要如何做module的設計，parent module和children module之間如何做mutation...等等。這才是後續使用vuex的挑戰。

***
## Interpretive
我認為使用vuex做data management除了管理方便之外還有一件需要注意的事情，因為隨著專案變大，我們一定會使用到modules這個property。使用module時，難免會在不同的module之間進行mutation，這時一定要特別注意module的設計，千萬不要將module間的mutation設計的過於繁雜，否則一樣會造成data管理上的困難。

***
## Decision
vuex適合用在大型app做data management，它讓我們在做mutation時保持one-way data flow，容易追蹤data如何change。並且還提供module和map幫助我們做模組化，及將state、getters、mutations、actions映射到component上~^^