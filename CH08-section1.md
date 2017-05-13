## Objective:
- 若要保留textarea的white space可以在html tag裡面使用style="white-space: pre"
- v-model綁定在checkbox的data type必需是array，因為checkbox是複選框要用可以添加元素的array來存資料
- v-model是由v-bind和v-on所合成，如下
``` html
<input
	type="password"
        id="password"
        class="form-control"
        :value="userData.password"
        @input="userData.password = $event.target.value">
```
- 如果使用的html input是存放在child component裡面，且用v-model綁定的value是在parent，必需在child使用$emit來改變parent value的值

***
## Reflective
這一章節最大的痛點就是搞清楚v-model是如何由v-bind、v-on組成。這部份搞清楚後，就可以學會Form input component，這一章也就結束啦XD

***
## Interpretive
- 在設計component之初，先將data的來源設計好有助於往後的API設計，因為data來源定義好後不容易搞不清楚data flow。
- data若是都定義在parent component有助於方便管理data。

***
## Decision
v-model是由v-bind和v-on:[event]所組成。如果要製作Form input component，則必需使用custom event來修改parent component裡面的v-model綁定的data。