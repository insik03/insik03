<h1 align="center">Insik Yoo · 유인식</h1>
<p align="center"><strong>Robot learning at MICLAB · Backend education at BCSD Lab</strong><br>
<sub>Computer Science and Engineering undergraduate at KOREATECH</sub></p>

<p align="center">
  <a href="https://insik03.github.io/"><img alt="Portfolio in English" src="https://img.shields.io/badge/Portfolio-English-205C73?style=flat-square"></a>
  <a href="https://insik03.github.io/ko.html"><img alt="한국어 포트폴리오" src="https://img.shields.io/badge/Portfolio-%ED%95%9C%EA%B5%AD%EC%96%B4-36596A?style=flat-square"></a>
</p>

I study how four-legged robots learn to navigate around obstacles. What interests me most is what happens on a failed run. Did the robot turn in place? Did it stop moving toward the goal? I use rollout videos and logs to answer those questions in simulation. Next, I’d like to study how navigation and manipulation policies behave on real robots.

## From my experiments

**[ANYmal-C obstacle navigation](https://insik03.github.io/anymal-c.html)** · I trained PPO and SAC on the same simulated course, with the same LiDAR inputs, rewards, and locomotion controller. PPO reached the goal more often, but it also hit the rotation limit more often. Timeouts were a common failure for SAC.

| PPO · Rotation-limit stop | SAC · Timeout |
| :--- | :--- |
| [![ANYmal-C turning near the start of the course in a PPO rollout](https://insik03.github.io/assets/anymal-ppo-turn.webp)](https://insik03.github.io/anymal-c.html#results) | [![ANYmal-C near the start of the course when a SAC rollout timed out](https://insik03.github.io/assets/anymal-sac-timeout.webp)](https://insik03.github.io/anymal-c.html#results) |

## Things I’ve built

**[Sumeungil · 숨은길](https://github.com/insik03/sumeungil)** is the travel planner I led. I built the controls travelers use to specify their preferences and the map that shows their itinerary. I also updated the planner to choose destinations from real candidate spots when someone describes a trip in their own words. [Planner PR #95](https://github.com/insik03/sumeungil/pull/95) · [All my Sumeungil PRs](https://github.com/insik03/sumeungil/pulls?q=is%3Apr+author%3Ainsik03)

- **[Recycling sorting robot](https://insik03.github.io/#so101)** · For our capstone, I designed rubber-padded gripper jaws and a separate attachment for picking up empty 2 L bottles by the neck. So far I’ve checked the fit in CAD.
- **[Night Rules](https://github.com/insik03/night-rules)** · My solo Unreal Engine horror prototype. A handprint on the boarding-house wall only appears when the player shines a UV flashlight on it.

## Tools I use

| Robot learning & simulation | Backend |
| :--- | :--- |
| Python · Isaac Lab · Stable-Baselines3 · HighwayEnv | Java · Spring Boot · Redis · PostgreSQL |

## Recognition

- **Best Paper Award** · 7th Symposium of the Cyber-Physical Convergence Industry Forum, 2026. First author of the ANYmal-C navigation study.
- **Honorable Mention, Technology Entrepreneurship** · 2026 Chungnam Anchor Startup Idea Competition.

I welcome inquiries about internships and industry-sponsored scholarships. [dbdlstlr25@koreatech.ac.kr](mailto:dbdlstlr25@koreatech.ac.kr)
