# Sky Pilot 3D

A 3D flight shooter that runs in the browser. Fly a propeller fighter through the sky and shoot down enemy planes and a heavy bomber boss.

**Play:** https://fmatulic.github.io/sky-pilot-3d/

## Controls
- **Mobile:** drag anywhere to steer, hold the red FIRE button to shoot
- **PC:** arrow keys / WASD or mouse to fly, Space or mouse button to fire
- Pause: button at bottom left (or P / Esc)

## Balloon courses

The first course has no mines. Each later course adds two, spread evenly between the rings, until every gap has a mine. Shoot them or steer around them. A mine hit damages your plane and breaks the streak. Clear every ring without hitting a mine to earn a perfect course and perform the victory loop.

To test mines immediately, open `index.html?test=balloon-mines` on the game server and select **Start Course**. The test starts at course four with 11 rings and six evenly spaced mines. Select **Run Again** on the results screen to fly a fresh ring layout with mines in the same gaps.

## Weapon testing

Press **T** after takeoff to toggle weapon debug mode. During combat it drops a purple upgrade gem ahead of the plane and a weapon switch pickup to one side every 1.5 seconds. Switch pickups cycle through laser, rockets, and cannons. Fly straight for upgrades or steer toward the weapon icon to switch.

With rockets equipped, an amber chevron marks the target of the next rocket. For an airborne target, get close and line up at its altitude. Guidance corrects left and right. Surface targets use the usual low-altitude lock. If the target moves out of view, the chevron points toward it from the screen edge. Upgrades increase damage, blast radius, and lateral lock range.

Debug mode suspends the countdown to the next balloon course. If you press **T** during a course, you can finish it and then test weapons when combat resumes. Press **T** again to clear remaining debug pickups and resume the course countdown. Each new flight starts with debug mode off.

Built with [three.js](https://threejs.org/).
