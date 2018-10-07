本頁內容簡要概括開發一個Code表錄入功能涉及到的內容，以address_codes為例。

## 1. Route

文件路徑`[/routes/web.php](../)`

```php
Route::resource('addresscodes', 'AddressCodesController', ['name' => [
    'show' => 'addresscode.show',
    'create' => 'addresscode.create',
    'edit' => 'addresscode.edit',
    'update' => 'addresscode.update'
]]);
```

`addresscodes`是自己定義的名稱，`AddressCodesController`是控制器的名稱，路徑位於`/app/Http/Controllers` 。

## 2. Controller

Laravel為資源控制器預設了機種方法，這裡只用到了`index()`和`edit()`，分別跳轉到`/resources/views/addresscodes/`下的`index.blade.php`和`edit.blade.php`

控制器部分比較簡單是因為code表數據量大，頁面需要局部刷新，所以前端採用了vue開發，業務部分代碼都在前端。

## 3. View

### 3.1 index.blade.php

這部分用於顯示code列表，并包含搜索功能。

```html
<address-code-list></address-code-list>
```

這裡就是vue框架的模板功能，定義模板的文件路徑為`resources/assets/js/app.js`

```js
Vue.component('address-code-list', require('./components/AddrCodeList.vue'));
```

所以模板的內容都在`AddrCodeLis.vue`中。

### 3.2 edit.blade.php

詳情見代碼。