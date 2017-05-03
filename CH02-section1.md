## CH02-section1

- vue instance會把和其綁定的html轉換成template，依據使用者的需求render相對應的template
  - 綁定方法: el: '[element ID]'
- directive寫在html裡面，用來告訴vue要對DOM做什麼樣的操作。v-on、v-bind都是directive。
  - `<div v-bind:id.prop="rawId | formatId"></div>`
  - 解析上面的範例<div prefix-directive_ID: [argument].[modifier]="[expression] [ | (filter)]...[expression]"></div>
- v-bind用在綁定html attribute，因為{{}}不能用在html attribute
- v-once只render element一次，也就是說不會有雙向綁定的效果
- v-html可以輸出raw html，而不是plain text。使用{{}}輸出的data都是plain text，因為可以避免XSS攻擊。(plain text代表單純由字元組成的data)

***
## Interpretive
vue instance其實只是將綁定的html element(el那句)變成template，然後透過method及data去操作template，最後展現出給user看的網頁。  
Directive則是用來操作DOM的一種方式。
```javascript
new Vue({
    el: '[element id]',
    data: {...},
    methods: {...}
});
```

