## Objective

- v-on:[event listener]="[JS expression]"，可以註冊event listener，雙引號內可以直接寫expression
- $event可以傳入event給vue method，而不受到argument順序的限制
- directive的modifier可以讓我們不用去處理event的細節，EX: event.stopPropgation()。它可以利用modifier直接添加在directive上。
- modifier通常用在v-on搭配event listener

***
## Reflective
心情完全聚焦在expression、event listener、modifier身上，搞懂這之間的使用方法，以及不再跌進expression和不知道該綁哪些event，該去哪裡查event的坑~~真是太棒啦 哈哈

***
## Interpretive
- CH02-section2最大的領悟是v-on="[js expression]"的expression，以前一直以為雙引號裡面只能放methods，一直到今天才發現原來他可以直接用expression來操作XD
- modifier可以簡化event listener的撰寫，讓我們在html可以更清楚看出該listener的動作

***
## Decision
結論，v-on的用法，modifier的用法，發現expression可以直接寫在{{}}和""裡面
