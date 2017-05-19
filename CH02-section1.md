## Objective

- vue instance會把和其綁定的html轉換成template，依據使用者的需求render相對應的template
  - 綁定方法: el: '[element ID]'
- directive寫在html裡面，用來告訴vue要對DOM做什麼樣的操作。v-on、v-bind都是directive。
  - `<div v-bind:id.prop="rawId | formatId"></div>`
  - 解析上面的範例`<div prefix-directive_ID: [argument].[modifier]="[JS expression] [ | (filter)]...[expression]"></div>`
- v-bind用在綁定html attribute，因為{{}}不能用在html attribute
- v-once只render element一次，也就是說不會有雙向綁定的效果
- v-html可以輸出raw html，而不是plain text。使用{{}}輸出的data都是plain text，因為可以避免XSS攻擊。(plain text代表單純由字元組成的data)

***
## Reflective
弄清楚template其實是將html轉換成plain text輸出超開心。vue在render web時，會將template編譯成virtual DOM，
再render到web page。Virtual DOM就是在JS和DOM之間做一個暫存，每次user進行DOM操作時，就拿現在的操作形成的virtual DOM和前一次的virtual進行比較，只render差異的部份，所以可以提升渲染web的效能。  
話說template和virtual DOM之前一直困擾我很久，這次能簡單理解這兩樣東西的意思真的很有成就感XDDD

***
## Interpretive
- vue instance其實只是將綁定的html element(el那句)變成template，然後透過method及data去操作template，最後展現出給user看的網頁。
- Directive是用來操作DOM的一種方式。
```javascript
new Vue({
    el: '[element id]',
    data: {...},
    methods: {...}
});
```

***
## Decision
Section1學會使用directive，搞清楚什麼是template，如何用vue綁定html element使其變成template。

