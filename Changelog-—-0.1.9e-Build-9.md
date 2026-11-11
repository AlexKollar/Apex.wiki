# Changelog — 0.1.9e Build 9

The Build 9 section of the in-app CHANGELOG, verbatim. The full changelog lives in the app under Docs, and on the edge branch.

### Build 9

- **The pane button's face tells the truth** (issue #130). The presence bar's pane button could sit painted in the accent — the open face — over a closed dock, its own pressed state reading closed the whole time: the button is rebuilt by every render, and a button born under the operator's finger (the tap that opened the dock, on a phone) or a resting cursor picked the accent up from the generic ghost hover rule and kept it after the dock was dismissed another way. Its face is keyed to the frame itself now: the accent follows the same #app state classes that show and hide the column and the dock — the classes that *are* the visibility — its pressed state is read off those classes rather than re-derived from a parallel flag, its hover feedback is a background tint that can never wear the state accent, and its color no longer transitions, so the face cannot lag the fact either. One state, read from the one place it is rendered: the button cannot disagree with what is on screen.