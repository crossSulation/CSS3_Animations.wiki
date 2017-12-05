@keyframes
### 两种用法,对于简单效果，@keyframe选择器可以简单的指定开始和结束
`-webkit-@keyframes {`
  `from {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `to {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
`}`
`@keyframes {`
  `from {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `to {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
`}`
### 对于复杂的用法，以百分比指定一段动画的进度
`-webkit-@keyframes {`
  `20%{`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `30% {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `...`
  `100% {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
`}`

`@keyframes {`
  `20%{`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `30% {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
  `...`
  `100% {`
   `/*`
     `transform ,transition`
   `*/`
  `}`
`}`