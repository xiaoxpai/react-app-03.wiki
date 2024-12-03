## 创建和嵌套组件

<font style="color:rgb(35, 39, 47);">React 组件是返回标签的 JavaScript 函数：</font>

```js
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```





<font style="color:rgb(35, 39, 47);">已经声明了 </font>`MyButton`<font style="color:rgb(35, 39, 47);">，现在把它嵌套到另一个组件中</font>

```js
export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
```

<font style="color:rgb(35, 39, 47);"></font>

<font style="color:rgb(35, 39, 47);">React 组件必须以</font>**<font style="color:#DF2A3F;">大写字母开头</font>**<font style="color:rgb(35, 39, 47);">，而 HTML 标签则</font>**<font style="color:#DF2A3F;">必须是小写字母</font>**<font style="color:rgb(35, 39, 47);">。</font>

<font style="color:rgb(35, 39, 47);"></font>

<font style="color:rgb(35, 39, 47);">效果</font>

`<font style="color:rgb(35, 39, 47);">App.js</font>`

```js
function MyButton() {
  return (
    <button>
      I'm a button
    </button>
  );
}

  //这里为什么要用export声明？
  //声明用于从 JavaScript 模块中导出值
export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
  //export default 一个模块一件事 
```

`export default`<font style="color:rgb(35, 39, 47);"> 关键字指定了文件中的主要组件</font>

[[export-MDN的相关解释](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/export)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/export)

[https://javascript.info/import-export](https://javascript.info/import-export)



## <font style="color:rgb(35, 39, 47);">使用 JSX 编写标签</font>

<font style="color:rgb(35, 39, 47);">上面所使用的标签语法被称为 </font>_<font style="color:rgb(35, 39, 47);">JSX</font>_



```js
function AboutPage() {
  return (
    <>
      <h1>About</h1>
      <p>Hello there.<br />How do you do?</p>
    </>
  );
}
```

<font style="color:rgb(35, 39, 47);">如果你有大量的 HTML 需要移植到 JSX 中，你可以使用 </font>[[在线转换器](https://transform.tools/html-to-jsx)](https://transform.tools/html-to-jsx)<font style="color:rgb(35, 39, 47);">。</font>

<font style="color:rgb(35, 39, 47);"></font>

## <font style="color:rgb(35, 39, 47);">添加样式</font>

<font style="color:rgb(35, 39, 47);">在 React 中，你可以使用 </font>`className`<font style="color:rgb(35, 39, 47);"> 来指定一个 CSS 的 class</font>

```js
<img className="avatar" />
```



## <font style="color:rgb(35, 39, 47);">显示数据</font>

`className="avatar"`<font style="color:rgb(35, 39, 47);"> 是将 </font>`"avatar"`<font style="color:rgb(35, 39, 47);"> 字符串传递给 </font>`className`<font style="color:rgb(35, 39, 47);">，作为 CSS 的 class。但 </font>`src={user.imageUrl}`<font style="color:rgb(35, 39, 47);"> 会读取 JavaScript 的 </font>`user.imageUrl`<font style="color:rgb(35, 39, 47);"> 变量，然后将该值作为 </font>`src`<font style="color:rgb(35, 39, 47);"> 属性传递</font>

```js
const user = {
  name: 'Hedy Lamarr',
  imageUrl: 'https://i.imgur.com/yXOvdOSs.jpg',
  imageSize: 90,
};

export default function Profile() {
  return (
    <>
      <h1>{user.name}</h1>
      <img
        className="avatar"
        src={user.imageUrl}
        alt={'Photo of ' + user.name}
        style={{
          width: user.imageSize,
          height: user.imageSize
        }}
      />
    </>
  );
}
```



## <font style="color:rgb(35, 39, 47);">条件渲染 </font>


```js
if
if...else
?
//逻辑运算符
&&
  
```



## <font style="color:rgb(35, 39, 47);">渲染列表 </font>

[[for 循环](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/for)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/for)<font style="color:rgb(35, 39, 47);"> 和 </font>[[array 的 map() 函数](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/map)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/map)<font style="color:rgb(35, 39, 47);"> 来渲染组件列表。</font>

<font style="color:rgb(35, 39, 47);"></font>

```js
const products = [
  { title: 'Cabbage', id: 1 },
  { title: 'Garlic', id: 2 },
  { title: 'Apple', id: 3 },
];
```



使用`map()`函数转换`<li>`标签构成的列表

```js
const listItems = products.map(product =>
  <li key={product.id}>//这里的key，指的是每一个元素（可以是唯一键ID)
    {product.title}
  </li>
);

return (
  <ul>{listItems}</ul>
);
```

一个完整的`App.js`

```js
const products = [
  { title: 'Cabbage', isFruit: false, id: 1 },
  { title: 'Garlic', isFruit: false, id: 2 },
  { title: 'Apple', isFruit: true, id: 3 },
];

export default function ShoppingList() {
  const listItems = products.map(product =>
    <li
      key={product.id}
      style={{
        color: product.isFruit ? 'magenta' : 'darkgreen'
      }}
    >
      {product.title}
    </li>
  );

  return (
    <ul>{listItems}</ul>
  );
}

```



## <font style="color:rgb(35, 39, 47);">响应事件</font>

事件的处理

```javascript
function MyButton() {
  function handleClick() {
    alert('You clicked me!');
  }

  return (
    <button onClick={handleClick}>
    Click me
    </button>
  );
}
```

`onClick={handleClick}`<font style="color:rgb(35, 39, 47);"> 的结尾没有小括号！不要 </font>**<font style="color:rgb(35, 39, 47);">调用</font>**<font style="color:rgb(35, 39, 47);"> 事件处理函数：你只需 </font>**<font style="color:rgb(35, 39, 47);">把函数传递给事件</font>**<font style="color:rgb(35, 39, 47);"> 即可。当用户点击按钮时 React 会调用你传递的事件处理函数。</font>

<font style="color:rgb(35, 39, 47);"></font>

<font style="color:rgb(35, 39, 47);"></font>

## <font style="color:rgb(35, 39, 47);">更新界面</font>

<font style="color:rgb(35, 39, 47);">通常你会希望你的组件 “记住” 一些信息并展示出来，比如一个按钮被点击的次数。要做到这一点，你需要在你的组件中添加 </font>**<font style="color:rgb(35, 39, 47);">state</font>**<font style="color:rgb(35, 39, 47);">。</font>

<font style="color:rgb(35, 39, 47);">首先，从 React 引入 </font>[<font style="color:rgb(35, 39, 47);">[useState](https://zh-hans.react.dev/reference/react/useState)</font>](https://zh-hans.react.dev/reference/react/useState)<font style="color:rgb(35, 39, 47);">：</font>



```jsx
import { useState } from 'react';

//在组件声明一个变量
function MyButton() {
  const [count, setCount] = useState(0);
  // ...
```

<font style="color:rgb(35, 39, 47);">你将从 </font>`useState`<font style="color:rgb(35, 39, 47);"> 中获得两样东西：当前的 state（</font>`count`<font style="color:rgb(35, 39, 47);">），以及用于更新它的函数（</font>`setCount`<font style="color:rgb(35, 39, 47);">）。你可以给它们起任何名字，但按照惯例会像 </font>`[something, setSomething]`<font style="color:rgb(35, 39, 47);"> 这样为它们命名。</font>

<font style="color:rgb(35, 39, 47);">第一次显示按钮时，</font>`count`<font style="color:rgb(35, 39, 47);"> 的值为 </font>`0`<font style="color:rgb(35, 39, 47);">，因为你把 </font>`0`<font style="color:rgb(35, 39, 47);"> 传给了 </font>`useState()`<font style="color:rgb(35, 39, 47);">。当你想改变 state 时，调用 </font>`setCount()`<font style="color:rgb(35, 39, 47);"> 并将新的值传递给它。点击该按钮计数器将递增：</font>

<font style="color:rgb(35, 39, 47);"></font>

```jsx
function MyButton() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}
```

<font style="color:rgb(35, 39, 47);">React 将再次调用你的组件函数。第一次 </font>`count`<font style="color:rgb(35, 39, 47);"> 变成 </font>`1`<font style="color:rgb(35, 39, 47);">。接着点击会变成 </font>`2`<font style="color:rgb(35, 39, 47);">。继续点击会逐步递增。</font>

<font style="color:rgb(35, 39, 47);">如果你多次渲染同一个组件，每个组件都会拥有自己的 state。你可以尝试点击不同的按钮：</font>

<font style="color:rgb(35, 39, 47);">一个完整的</font>`<font style="color:rgb(35, 39, 47);">App.js</font>`

```jsx
import { useState } from 'react';
export default function MyApp() {
  //ste1: 共享数据第一步移动到MyApp
    /**const [count, setCount] = useState(0); //step:1 共享第一步，*/

  
   /** //step4:
   function handleClick() {
    setCount(count + 1);
  }**/
  return (
    <div>
      <h1>Counters that update separately</h1>
      <MyButton />
      <MyButton />
      //step3: <MyButton count={count} onClick={handleClick} />
     // step3: <MyButton count={count} onClick={handleClick} /> **/
    </div>
  );
}

function MyButton() {
  const [count, setCount] = useState(0); //step:1 共享第一步，

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}

```

<font style="color:rgb(35, 39, 47);">每个按钮会 “记住” 自己的 </font>`count`<font style="color:rgb(35, 39, 47);">，而不影响其他按钮</font>

<font style="color:rgb(35, 39, 47);"></font>

## <font style="color:rgb(35, 39, 47);">使用 Hook </font>

属于编程式功能的其中一种

`<font style="color:rgb(35, 39, 47);">Hook</font>`<font style="color:rgb(35, 39, 47);"> </font>**<font style="color:#DF2A3F;">在组件中使用不同的 React 特性</font>**

<font style="color:rgb(35, 39, 47);"></font>

<font style="color:rgb(35, 39, 47);">特点</font>

**<font style="color:#DF2A3F;">以 </font>**`**<font style="color:#DF2A3F;">use</font>**`**<font style="color:#DF2A3F;"> 开头的函数被称为 Hook</font>**

`useState`<font style="color:rgb(35, 39, 47);"> 是 React 提供的一个</font>**<font style="color:#DF2A3F;">内置 Hook。</font>**

<font style="color:rgb(35, 39, 47);">本质</font>

<font style="color:rgb(35, 39, 47);">Hook 比普通函数更为严格。你只能在你的组件（或其他 Hook）的 </font>**<font style="color:rgb(35, 39, 47);">顶层</font>**<font style="color:rgb(35, 39, 47);"> 调用 Hook。如果你想在一个条件或循环中使用 </font>`useState`<font style="color:rgb(35, 39, 47);">，请提取一个新的组件并在组件内部使用它。</font>

<font style="color:rgb(35, 39, 47);"></font>

<font style="color:rgb(35, 39, 47);"></font>

## <font style="color:rgb(35, 39, 47);">组件间共享数据</font>


<font style="color:rgb(35, 39, 47);">每个 </font>`MyButton`<font style="color:rgb(35, 39, 47);"> 都有自己独立的 </font>`count`<font style="color:rgb(35, 39, 47);">，当每个按钮被点击时，只有被点击按钮的 </font>`count`<font style="color:rgb(35, 39, 47);"> 才会发生改变：</font>

<font style="color:rgb(35, 39, 47);">你经常需要组件 </font>**<font style="color:rgb(35, 39, 47);">共享数据并一起更新</font>**<font style="color:rgb(35, 39, 47);">。</font>

![](https://cdn.nlark.com/yuque/0/2024/png/1451917/1724939285299-4b5eb94d-4b38-4947-adc9-5c011faf8793.png)



如何操作？

<font style="color:rgb(35, 39, 47);">为了使得 </font>`MyButton`<font style="color:rgb(35, 39, 47);"> 组件显示相同的 </font>`count`<font style="color:rgb(35, 39, 47);"> 并一起更新，你需要将各个按钮的 state “向上” 移动到最接近包含所有按钮的组件之中。</font>

![](https://cdn.nlark.com/yuque/0/2024/png/1451917/1724939315487-54af60f8-8eb1-42bd-ad57-847ff1611705.png)



<font style="color:rgb(35, 39, 47);">当你点击任何一个按钮时，</font>`MyApp`<font style="color:rgb(35, 39, 47);"> 中的 </font>`count`<font style="color:rgb(35, 39, 47);"> 都将改变，同时会改变 </font>`MyButton`<font style="color:rgb(35, 39, 47);"> 中的两个 count。具体代码如下：</font>

<font style="color:rgb(35, 39, 47);"></font>

```jsx
export default function MyApp() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <h1>Counters that update separately</h1>
      <MyButton />
      <MyButton />
    </div>
  );
}

function MyButton() {
  // ... we're moving code from here ...
}
```

一个完整的`App.js`

```jsx
import { useState } from 'react';

export default function MyApp() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <h1>Counters that update together</h1>
      <MyButton count={count} onClick={handleClick} />
      <MyButton count={count} onClick={handleClick} />
    </div>
  );
}

function MyButton({ count, onClick }) {
  return (
    <button onClick={onClick}>
      Clicked {count} times
    </button>
  );
}

```