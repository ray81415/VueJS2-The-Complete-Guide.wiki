## Objective

- v-on:[event listener]="[JS expression]"，可以註冊event listener，雙引號內可以直接寫expression
- $event可以傳入event給vue method，而不受到argument順序的限制
- directive的modifier可以讓我們不用去處理event的細節，EX: event.stopPropgation()。它可以利用modifier直接添加在directive上。
- modifier通常用在v-on搭配event listener