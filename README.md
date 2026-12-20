# Critter Catch and Hero Patrol

Two camera games for kids.

**Critter Catch** (https://muijiachang.github.io/critter-catch/) is a bubble-shooting game. Open it on a phone, choose **Live camera**, and every person the camera sees gets a monster on their head: five people, five monsters. Tap to fire bubbles, catch the monsters, and fill the critter book. There are also a cartoon park and a "my room" photo mode.

**Hero Patrol** (https://muijiachang.github.io/critter-catch/hero-patrol/) finds the cars and people the camera sees and secretly marks some of them as bad guys. Blow up bad cars with cartoon rockets and stop bad guys with a toy blaster (they turn into cartoon tombstones), but don't hit the good guys.

In both games the camera picture is processed on the phone itself and is never uploaded or saved.

**Reading Time** (https://muijiachang.github.io/critter-catch/reading/) is a read-aloud page. It shows a short sentence, listens while the child reads it out loud, and turns each word green as it is heard. After three sentences it can run a Shortcuts shortcut called "Reading Unlock" to unlock the iPad. Behind a parent PIN you can paste the week's reading passage, choose how many sentences and how exact, and see a reading log. Settings stay on the device; the listening is done by Safari's built-in speech recognition (Apple's dictation service). Works in Safari on iPad and iPhone.

## Credits

- People finder: MoveNet MultiPose Lightning by Google (Apache License 2.0), as packaged in the vladmandic/human-models npm package.
- TensorFlow.js 4.22.0 (Apache License 2.0).
- Car and people finder for Hero Patrol: the Human library by Vladimir Mandic (MIT License) with its CenterNet object model.
