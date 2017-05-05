## The Monster Slayer實作領悟
- 若是computed需要傳入argument來get value，可以回傳function，再對該function傳值 (project1 computed的healthWidth)
- data、method、computed千萬不能重複命名
- 在v-bind裡面使用v-for傳出的value不用加{{}}