# Demo script (60 seconds)

Spoken form: numbers and versions are written out for text-to-speech.
Total: ~150 words, about one minute at natural pace.

---

[0:00-0:08 | ON SCREEN: terminal with the repo README]

Most robots break the moment their map goes stale. This one rewrites itself instead.

[0:08-0:20 | ON SCREEN: demo running, version zero colliding]

Meet the recursive harness. Version zero starts with an outdated warehouse map.
It collides two hundred sixty-nine times and succeeds in only two out of four runs.

[0:20-0:38 | ON SCREEN: MongoDB collections, diagnosis output, mutation log]

Every failure is stored in Mongo D B: trajectories, diagnoses, lessons.
The evolver reads that experience, proposes a bounded fix, a collision-check verifier,
and validates it before promoting version one.
When version one keeps relearning blocked cells, the harness adds spatial memory.

[0:38-0:50 | ON SCREEN: benchmark table, evolution chart]

Version two: four out of four runs succeed, with zero collisions.
Then the real test: a maze the robot never trained on.
Three out of three deliveries succeed, no new mutations needed. The learning generalized.

[0:50-1:00 | ON SCREEN: code, architecture version files]

Eleven frozen collections hold every experience, lesson, skill, and architecture version.
The agent does not just learn the task. It evolves the machine that learns.
