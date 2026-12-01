# JavaScript 学习笔记

---

## 1. JS 是干啥的、写在哪

HTML 是骨架，CSS 是衣服，**JS 负责「有反应」**：点按钮展开菜单、滚动时导航变色、表单填错了给个提示。

写在哪：
1.通常我们都把JavaScript代码放到<  head   >中
2.把JavaScript代码放到一个单独的.js文件，然后在HTML中通过<  script src="..."  ><   /script   >引入这个文件

---

## 2. 变量：let 和 const

```js
const name = "xx";   // 以后不再改的，用 const
let age = xx;          // 后面要改的，用 let

age = xxx;             
```

## 3. 数据类型:

```js
const s = "xx";          // 字符串，引号包起来
const n = xx;              // 数字，不分整数小数
const b = true / false;            // 布尔：true / false
const arr = [1, 2, 3];     // 数组：一串东西
const obj = { xx: "xx", xx: xx};  // 对象：一个东西的几个属性
```

还有两个「空」：`undefined`（声明了没给值，系统给的）和 `null`（自己写的，表示这里没有东西）。


---

## 4. 运算符：

```js
1 + 2;        // 3
"1" + 2;      // "12"，字符串加数字是拼起来
10 % 3;       // 1，取余数

1 === 1;      // true
1 === "1";    // false   ← 比较一律用三个等号
1 == "1";     // true    ← 两个等号会偷偷换类型，别用

a && b;       // 两个都成立
a || b;       // 有一个成立
!a;           // 取反

// 简单的二选一
const label = age >= 18 ? "成年" : "未成年";


```

## 5. if 和 for

```js
if (score >= 60) {
  console.log("及格");
} else {
  console.log("不及格");
}
```

```js
// 跑固定次数
for (let i = 0; i < 3; i++) {
  console.log(i);
}

// 把数组里的东西一个个拿出来
for (const item of list) {
  console.log(item);
}
```

---
和c语言的差不多。。。
## 6. 函数

```js
// 普通写法
function add(a, b) {
  return a + b;
}

// 箭头函数：
const add2 = (a, b) => a+b
```