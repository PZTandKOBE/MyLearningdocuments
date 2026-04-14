css 优先级 

!important  > 行内  > id > 类 > 标签  > 全局选择器 



px 还有 rem 的区别 

px 是像素  每个像素大小是一样的 是绝对单位长度 

rem 是 相对单位  相对于 html 根节点的 font-size 值  假如 直接 设置html 的 font-size 为 62.5% 

1 rem =10px   16px * 62.5%  = 10px 

rem 适合 创建可伸缩的布局  只需要改动根元素的字体大小 所有使用 rem 的元素都会按比例调整