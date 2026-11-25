Went into a rabbit hole today, and ended up generating Rollup Visualizer's output to check out our build:

Our development build (set by the node env var):
[bundle-analysis-development.html](https://github.com/user-attachments/files/35435818/bundle-analysis-development.html)
Which looks like this:

<img width="1238" height="581" alt="image" src="https://github.com/user-attachments/assets/fd91a68b-c156-4bcd-8cf6-40c6a542bfb8" />


------


Our production build:
[bundle-analysis-production.html](https://github.com/user-attachments/files/35435829/bundle-analysis-production.html)

Which looks like this:
<img width="1247" height="584" alt="image" src="https://github.com/user-attachments/assets/a6560a4d-41c5-4874-a37f-7942af9d3d81" />



Overall, i don't think we have much to optimize, vite is doing a pretty good work of it.

The vite polyfill and the node modules constitute most of it, so that's... a thing to know, i guess.