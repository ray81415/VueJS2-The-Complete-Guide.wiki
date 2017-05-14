## Objective
- vue的filter可以用來做text format，filter只被允許用在{{}}和v-bind裡面
- filter的定義方式有兩種，local和global
- 若要做複雜的filter則建議使用computed，因為vue的filter是被設計用在text transformation
- mixins property可以將重複的code merge進多個component，達到reusable的目的
- mixin的code在merge時會優先被執行，最後才執行component內部的code
- mixin內的data會copy給每個有使用該mixin的component或vue instance，所以他們之間的data不會共享

***
## Reflective
個人覺得這個章節難度不高，重點在用熟就好!最喜歡的部份當屬mixin，因為它可以讓code變乾淨，同時也提高維護效率^^

***
## Interpretive
- mixin很適合用在重複使用的method或computed上
- filter只能用在{{}}和v-bind上，再加上因為有computed的關係，個人認為用到的機會不算太多

***
## Decision
filter是用來做text transformation，mixin是用來做reusable