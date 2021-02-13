Rendering graphics is done through [ebiten](https://github.com/hajimehoshi/ebiten), but generally abstracted through the `gfx.FrameBuffer` type.

Ebiten renders graphics according to some frames-per-second logic; when the computer we emulate boots up, we'll use that computer's `FrameBuffer` for updates to the screen. Whatever's in the `FrameBuffer` at that time will be rendered to screen.