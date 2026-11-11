# Changelog — 0.1.9e Build 10

The Build 10 section of the in-app CHANGELOG, verbatim. The full changelog lives in the app under Docs, and on the edge branch.

### Build 10

- **The bottom of the chat stays at the bottom of the screen** (issue #131). On a phone, the Chat frame's height was reckoned as the viewport minus the top bar alone — the presence bar above the thread, the page's own padding, and the frame's foot were never in the sum — so the whole frame stood taller than the screen by exactly their height, the composer's foot sat that far below the screen's edge, and the page's scroll was what carried it in and out of view: scrolling could drag the composer along with the page. The frame is height-bound on phones now: while Chat is up, the app frame takes the viewport's height exactly, the centre column flexes inside it under the presence bar, and the chat view flexes inside that — so the composer's place at the foot is the frame's own geometry, not a number anyone has to keep true, and nothing that rides above it can push it off the edge. The message list is the only thing in Chat that scrolls; the composer does not move, and its width is untouched.