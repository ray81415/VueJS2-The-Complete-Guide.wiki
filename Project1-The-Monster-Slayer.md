## The Monster Slayer實作領悟
- 若是computed需要傳入argument來get value，可以回傳function，再對該function傳值 (project1 computed的healthWidth)
- data、method、computed千萬不能重複命名
- 在v-bind裡面使用v-for傳出的value不用加{{}}

***

### 如果html裡面使用v-bind bind某attribute，而且該attribute原本已經存在但是沒有被bind，vue會自動合併兩相同attribute
```html
<!--index.html-->
<div
    class="healthbar text-center"
    style="background-color: green; margin: 0; color: white;" 
    :style="{width: `${health.monster}%`}">
    {{ health.monster }}
</div>
```
