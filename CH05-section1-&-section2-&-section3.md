## Objective
- vue component的data property必須是function
- vue component的data的return value如果是同一個object會有data sharing的情況產生。若某一data改變會影響到其他data。
- component有分local和global(代表任意vue instance都能使用)。使用Vue.component()產生的component是global，寫在vue instance裡面的component是local。
- 使用.vue file開發vue可以將vue component分離成一個個file，然後依據需求import相對應的component。
- `<style scoped></style>`的scoped可將css限制在該component

***
## Reflective
學習component遇到最大的痛點應該是對vue-cli產生畏懼，由於單純在JS file裡面撰寫vue component無法對component寫入css，而且當template一旦變大會很難維護，所以vue就提供一個component一個file的開發方式。在這樣的開發模式下，我們要利用vue-cli這個工具幫我們生成、編譯檔案，而vue-cli因為把許多指令壓縮起來，所以剛開始使用時很不踏實，感覺太多東西在自己不知道的情況下完成，出了問題會很難偵錯。目前想到的解決方法只有透過開發經驗慢慢熟悉vue-cli，若是有多餘的時間，再去看細節操作^^

***
## Interprtive
- 使用component的關鍵是要將一張web page想像成多個component所組成，component裡面也可以再引入component。
- 分清楚component是global還是local，.vue file的style tag影響範圍多大

***
## Decision
總結只能說vue寫出的web page是由component組成