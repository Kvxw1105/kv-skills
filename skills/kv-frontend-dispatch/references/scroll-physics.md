# 从松手速度接到目标

长文保留原生滚动。横向卡组使用 touch-action: pan-y，判定横向意图后捕获指针。保存最近 100 ms 的位置与时间，剔除过期样本，停住再放手时速度归零。统一使用 CSS px、秒和 px/s。

自由滑行可用 v(t)=v0·exp(-λt)，λ=-1000·ln(0.998)。一帧位移为 v·(1-exp(-λdt))/λ。用 x+v/λ 选最近合法吸附点，把当前位置和速度传给弹簧。越界距离 d 可显示为 sign(d)·L·0.55·abs(d)/(L+0.55·abs(d))，L 为可用滑动长度。回弹从显示位置开始。

~~~js
function step(s, target, dt, k=280, c=33.5, m=1) {
  let left = Math.min(dt, 0.064)
  while (left > 0) {
    const h = Math.min(left, 1/120)
    s.v += ((target-s.x)*k - c*s.v) * h/m
    s.x += s.v*h
    left -= h
  }
  if (Math.abs(target-s.x)<0.1 && Math.abs(s.v)<0.5) {
    s.x=target
    s.v=0
  }
  return s
}
~~~

再抓时停止旧循环，读取当前显示位置。测试 60 Hz 和 120 Hz 下轻拖、甩动、反向再抓、边缘松手和中途旋转屏幕。减动模式直接落到目标。
