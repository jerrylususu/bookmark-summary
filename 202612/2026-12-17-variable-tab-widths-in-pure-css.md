# Variable Tab Widths in Pure CSS
- URL: https://shkspr.mobi/blog/2026/12/variable-tab-widths-in-pure-css/
- Added At: 2026-12-17 16:20:36
- Tags: #read #hack

## TL;DR
文章介绍如何纯CSS让访客自调代码Tab宽度：用:checked选择器配合CSS变量实现radio和select方案，range滑块则借用滚动驱动动画。前两者需穷举取值，后者依赖前沿特性，精度与兼容性欠佳。

## Summary
## 文章想解决什么问题

代码缩进用 Tab 还是空格是程序员的老梗,作者站 Tab 一边,理由是 Tab 的宽度可以由阅读者自己决定。CSS 早就有 `tab-size` 属性,可以控制一个 Tab 字符渲染成多宽(无单位时表示"当前字体下一个空格的几个倍数",也可以写 `5px` 这类具体长度)。

但作者想要的是:**让访问者自己调整页面上代码示例的 Tab 宽度**,而且只用 CSS、不用 JavaScript。浏览器允许 CSS 读取部分表单控件的状态(checkbox、radio、select;`<input type="number">` 不行,因为 DOM 不会随用户输入实时更新;range 要绕点弯),这就是整个方案的基础。

## 方案一:单选按钮 (radio)

思路:一组 radio 互斥,`:checked` 加上兄弟选择器 `~` 就能在"某个选项被选中"时给代码块赋一个 CSS 变量,`tab-size` 读这个变量。

```css
#radio-1:checked ~ #demo1 { --size: 1; }
#radio-2:checked ~ #demo1 { --size: 3; }
#radio-3:checked ~ #demo1 { --size: 8; }

#demo1 {
  tab-size: var(--size);
}
```

关键点:`--size` 是不带单位的数字,`tab-size: var(--size)` 于是按字符宽度倍数生效。想按像素就用 `calc()`。

## 方案二:select / option

思路一样,只是选择器换成 `:has()`:

```css
#select-demo:has(option[value="1"]:checked)   { --option-size: 1; }
#select-demo:has(option[value="2.5"]:checked) { --option-size: 2.5; }
#select-demo:has(option[value="9"]:checked)   { --option-size: 9; }

#demo2 { tab-size: var(--option-size); }
```

局限也相同:必须把所有允许的宽度**逐个穷举**出来,用户没法输入任意数值。

## 方案三:range 滑块(最花哨也最脆弱)

这段是作者借鉴 Temani Afif 的技巧,核心是"滥用"新的 **Scroll-Driven Animation(滚动驱动动画)**:

- 用 `@property` 注册一个数字类型的自定义属性 `--_f`(继承),
- 用 `input[type=range]::-webkit-slider-thumb` / `::-moz-range-thumb` 给滑块拇指设置 `view-timeline`,把拇指在轨道里的位置伪装成一条"视图时间线",
- `timeline-scope: --_f` 让页面根节点能看到这条时间线,再用 `animation-timeline` + `animation-range: entry 100% exit 0%` 把动画进度绑定到拇指位置,
- `@keyframes` 把 `--_f` 从 1 推到 0(或反),于是 `--_f` 成为 0~1 的进度值,
- 最后 `--range-tab-size: calc(25 * var(--_f))` 换算成 Tab 宽度,`#demo3 { tab-size: var(--range-tab-size); }`。

作者坦白自己只是"模糊地知道它怎么工作",并引用了一句玩笑:"别想了,Jake,这是 CSS 城。"

这个方案的坑:

1. 结果不是整齐的等宽缩进,想要整齐得用 CSS 的 `round()` 去取整;
2. 数值是按**页面总宽度的百分比**算的,不是按滑块宽度,所以在小屏或大屏上表现可能怪;
3. 特性很新,需要浏览器前缀,兼容性差。

## 评论区的实际反馈

- Safari 27.3 下滚动驱动动画版本失效(27.2 还行),有人猜测 Safari 不把 range 拇指的移动当成"滚动";暗色模式下滑块轨道样式也不对。
- 好几个人被作者的脚注吸引了:一条脚注解释了 radio(收音机)按钮这个命名的由来,有人做了二十多年 HTML 才反应过来;另一条脚注说"三个空格是唯一符合圣经的答案"。

## 总结与评价

文章结论只有一句反讽式的客套:"CSS 是一门有用且多才多艺的编程语言。"

真正值得带走的知识点:

- `tab-size` 本身很简单,难点在"让 CSS 感知用户输入";
- CSS 只能读取部分表单控件的实时状态,checkbox/radio/select 是可靠的,number input 不行,range 需要借 view-timeline 这种高级技巧;
- 前两种方案实用但需要穷举选项,第三种能连续调节但依赖前沿特性、兼容性和精度都有问题;
- 如果真要认真做,作者本人都希望浏览器直接提供"用户默认 Tab 宽度"的设置项,而不是靠这种 CSS 杂技。
