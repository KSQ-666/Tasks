## 1.CSS 到底是干啥的

为HTML网页设置样式

三种写法：

```html
<行内样式>
<p style="xxx">xxx</p>

<2. 写在 head 里的 style 标签>
<style>
  p {xxx}
</style>

<3. 单独写在一个 css 文件>
<link rel="stylesheet" href="./css/style.css" />

```


## 2. 选择器：

```css
p { }              /* 标签：所有 p */
.card { }          /* 类：class="card" 的元素，用得最多 */
#app { }           /* id：一个页面只能有一个 */
nav a { }          /* 后代：nav 里面的 a */
.btn:hover { }     /* 悬停的时候 */
---

优先级（越具体越优先，相同优先级谁写在后面谁优先）

大概顺序：行内样式 > id > 类 > 标签

以后更难改。

```

## 3. 盒模型

每个元素在浏览器眼里都是一个方盒子，从里到外四层：


margin: 外边距，盒子之间的空隙
borde :边框
padding:内边距，内容和边框之间的距离
content:真正的内容


---

## 4. 常用属性

```css
.box {
  color: #333;
  font-size: 16px;
  font-family: "Microsoft YaHei", sans-serif;
  line-height: 1.6; 
  text-align: center;

  width: 300px;
  padding: 16px;
  margin: 0 auto;        
  border: 1px solid #ddd;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);

  background: #fff;
  background-image: url("./bg.jpg");
  background-size: cover; 
  background-position: center;
}

```

## 5.居中写法

```css
/* 块级元素水平居中 */
margin: 0 auto;

/* 用 flex  */
display: flex;
justify-content: center;
align-items: center;

/* 绝对定位居中 */
position: absolute;
top: 50%;
left: 50%;
```