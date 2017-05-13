## Objective
- 使用Vue.directive()可定義custom directive在global。定義在custom的方法和comonent相同
- Vue.directive()提供五種hook function(類似lifecycle)供使用者使用，一般通常只用bind和update
  1. bind
  2. inserted
  3. update
  4. componentUpdated
  5. unbind
- hook function有四個預設的argument
  1. el
  2. binding
  3. vnode
  4. oldValue

***
## Reflective
學習這章的重點是將API和argument用熟，就沒事了~XD因為整體用法都和一般的directive差不多!

***
## Interpretive
如果要對custom directive傳入function，並且利用該function做DOM manipulate必需用該function return一個function，才能用this直接操作html element。

***
## Decision
Custom directive用法和一般的directive一樣，只是要自己定義argument、modifier、value。