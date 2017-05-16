## Objective
當我們做insert、update或remove時，vue提供transition effects做動畫的處理(包含css transition和animation)

**CSS transition and animation:**
- 使用transition的方式是將element或component加入transition tag，一個transition tag裡面只能有一個element或component
- 如果transition tag內的element同時使用css transition和animation，需要在transition tag內定義type決定以transition還是animation為主做監聽，來決定由誰結束動畫
- appear attribute可以在page loading時產生transition或animation
- animate css是css第三方的animation套件，可以下載來用
- custom transition class可以直接在transition tag裡面塞入自己做的class
- custom transition class(與html class attribute用法相同)有六種，分別對應transition的六種class
  1. enter-class
  2. enter-active-class
  3. enter-to-class
  4. leave-class
  5. leave-active-class
  6. leave-to-class
- 若是tranistion tag裡有多個element做條件選擇，必需為每個element加入key值
- tranistion tag的mode attribute可以決定多個element切換時，是要先將原element移除，再添加新element。還是先添加新element，再移除原element。(預設是同時進行)

***
**JS hooks(需用v-on綁定)**
- JS hooks一共有八種(類似transition的六個class)
  1. before-enter
  2. enter
  3. after-enter
  4. enter-cancelled
  5. before-leave
  6. leave
  7. after-leave
  8. cancelled-leave
- 如果JS hook沒有搭配transition使用，必需在enter和leave加入done()，告訴vue什麼時候要離開enter和leave

***
**Transition Group**
- transition-group tag可以用來對多個list做vue transition
- transition-group包裹的list都要加入key值，簡言之，transition tag裡面有多個element時，都要加入key
- transition-group在做animation或transition時，會改變css position，但是在改變position的過程中不會有transition產生。因此，要加入v-move(move-class)，讓其在position改變的過程中有transition
- v-move(move-class)相當於多了一個transition class

***
## Reflective
學習transition最大的痛點在，我CSS transition和animation實在是太不熟悉了，導致我在學習這個章節時一直跑回去看CSS transition和animation的運作原理，直到對transition和animation有基本觀念後才比較能理解這個章節在做的事情!

最開心的部份莫過於，了解基本網頁動畫如何產生，知道有animate css這個第三方CSS可以拿來套用、修改，對做網站幫助很大^^

***
## Interpretive
我覺得如果不是專做動畫的人，在使用vue transition時只要把握，transtion tag要用哪個
  - type
  - mode
  - 是否appear
  - transition tag裡面是單一element，還是多個element
  - transition tag+transition-group tag的九種class
  - 八種JS hooks

就可以完成大部分的事情了!

***
## Decision
Vue transition effects包含css transition和animation，vue transition只是讓css transition和animation做起來更順暢。