# WorldMechBench

**Do video generation models and world models follow the laws of physics?**

Yubo Tang¹, Wen-Jie Shu², Xinjun Wu³, Jiafei Wu¹, Zhe Liu¹, Xiaogang Xu¹

¹ Zhejiang University · ² MolarData · ³ MolarData Intelligence

[Project page](https://badsikh.github.io/WorldMechBench/) · [中文](https://badsikh.github.io/WorldMechBench/?lang=zh) · [Project video](https://badsikh.github.io/WorldMechBench/#video) · [Paper](https://badsikh.github.io/WorldMechBench/assets/WorldMechBench.pdf) · [Video explorer](https://badsikh.github.io/WorldMechBench/#videos) · [Results](https://badsikh.github.io/WorldMechBench/#results) · [Data](https://badsikh.github.io/WorldMechBench/materials/)

WorldMechBench tests whether video generation models and world models preserve object properties and follow the laws of classical mechanics. We used OpenAI Astra in Codex to write Blender scripts for gravity, collisions, friction, inertia and pendulums. The same scripts render the starting frames and record camera parameters, object dimensions and motion planes for metric measurements. The main evaluation includes 462 videos from 22 of the 42 scene configurations, seven model configurations and three seeds.

## Offline use

[Download the complete website and materials](https://github.com/badsikh/WorldMechBench/releases/latest/download/WorldMechBench-public.zip) from the [project release](https://github.com/badsikh/WorldMechBench/releases/latest). Extract the ZIP and open `index.html` in a browser. The package includes the site source, project video, paper, prompts, videos, measurements and scores.
