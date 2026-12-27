# Little Tug, Long Night

**Complete Game · 2D · rescue and navigation**

An original Moe Magic Games project by Mohammadreza Abolhassani. Made with Moe Magic Engine.

Start with **New Project > Complete Games > Little Tug, Long Night**. Choose an empty destination. Each new copy has its own progress identity. Open the title Scene and press Play. Select **Answer the call**.

## First rescue

1. Listen to the call and sound the horn. Follow the star above the stranded boat. Approach it slowly.
2. Watch the line behind the tug. Move north **before** the wall, then head east with enough room for the boat to clear the corner. The arrow points toward the objective, not necessarily through open water.
3. Reach the striped wooden pier. A second rescue is optional. Use the horn to reveal the second signal. Gold requires both boats, no damage and a finish within par.
4. The lit street and delivery card mark success. Choose the next route, retry for a better record, or head back to the harbor. Wait for **Progress saved** before closing. A guest session cannot guarantee records after relaunch.

| Action | Keyboard | Controller |
| --- | --- | --- |
| Steer | W A S D | Left stick |
| Horn / answer / open lock | Space | South |
| Slow and shorten line | Hold E | Hold West |
| Cast off last boat | Q | North |
| Recover | R | Left bumper |
| Pause | P | Start |

Use the on-screen hints after rebinding. In a menu, Tab or the D-pad acquires focus; Enter or South selects. The Web touch deck provides steering, horn, reel, cast and pause. Use landscape and leave room for two thumbs. This is a browser build, not a native mobile installer.

## The night watch

**First light** teaches the first call. **Trawler bend** and **Bell passage** introduce the tail clearance and timed locks. **Iron wash**, **Eastbound** and **Double shift** mix traffic, currents and crossings. Honk close to a lock and get both boats through before the red bar returns. **Glass reef** introduces the lighthouse, **Black squall** adds rain and a cross-current and **The last ferry** asks you to light the tower and escort the ferry. Check **Routes and records** at dawn. Aim for 27 stars, then beat your best times.

## Make a route of your own

Try **Two calls at First light** in a fresh New Project copy. You will cut through
the rock straight ahead, give Penny the teal launch and require both rescues.
The other eight routes keep their original rules.

### 1. Paint a passage

1. Open `assets/scenes/run_1.json` while stopped. In **Window > 2D Studio** select
   **Breakwater - paint collision here**, then **Frame selected**. Enable **Grid**
   and **Collision**. Count from the bottom-left cell (0, 0), including the border.
2. Find the two-column rock wall directly east of the first boat. In **Art** mode,
   choose **Erase**. Clear columns 15 and 16 in rows 4 through 7, leaving the short
   stump above the crane. One corner of this rectangle is already water. Choose
   **Solid**, select **Erase** again and clear the same cells. The solid overlay
   should disappear. Undo and Redo a stroke to see which channel changed.
3. Switch to **Art** and **Paint**. Hover the palette for tile numbers. Finish
   the stump with tiles 17 at (15, 3) and 11 at (16, 3). Finish the new island
   edge with tiles 20 at (17, 6) and 17 at (17, 7). Select **Wharf lights** and
   erase its artwork over the same opening.
4. Select **Water**. Paint tile 0 in the empty cells of the opening, leaving
   the corner that already has water alone. Do not add collision to this layer.
   Blank water cells mark dry land for the foam. If you see a hole or a line of
   foam across the new channel, check the Water artwork before changing Solid.

### 2. Swap the boats

In **Inspector > Plane 2D: Sprite / Tile Layer** keep the existing
`assets/images/harbor/fleet.png` sheet and its 48 × 48 cells. The two hulls each
have 16 headings, starting at east and turning counterclockwise. Use these values:

| Object | First frame | Pixels / unit |
| --- | ---: | ---: |
| Penny - rescue tug | 16 | 24 |
| Distress call | 0 | 36 |
| Optional rescue | 0 | 36 |

This changes the artwork and its size, not the collision shapes. Select **Stop
watch** and change the Script property `par` from 22 to 30. Save the Scene.

### 3. Keep the new hulls when turning and require both boats

Open your copy of `assets/scripts/watch.lua` in a text editor. Back it up outside
the project first: Scene Undo does not restore script files. Replace the two
calls to `bow` below, leaving the function definition alone:

- Replace `bow(c,s.tug,0,s.vx,s.vy)` with `bow(c,s.tug,s.index==1 and 16 or 0,s.vx,s.vy)`.
- Replace `bow(c,b.hull,16,dx,dy)` with `bow(c,b.hull,s.index==1 and 0 or 16,dx,dy)`.

Inside `target`, immediately after the line containing `"Follow the signal"`,
insert this line so the arrow leads to the second call before the pier:

```lua
if s.index==1 and not s.boats[2].on then return s.extra,"Call and tow the second boat" end
```

Near the bottom, replace only the line beginning `if s.main.on and s.lit and near`
with the following condition. The `s.index~=1` part keeps later missions unchanged.

```lua
if s.main.on and (s.index~=1 or s.boats[2].on) and s.lit and near(x,y,s.pier)<1.55 then
```

Save the UTF-8 script. Reopen the Scene and press Play. Sound the horn, sail
straight east through the gap and turn north under the pier. **One tow should
leave the windows dark.** Go two cells south, call again and head west to the
second boat. Tow both back east and turn north into the berth. The windows
should light and the delivery card should appear.

### 4. Ship your version

Stop Play. Keep the title Scene as startup and confirm that `run_1.json` is in
Build Settings. Use **File > Build Game** for Windows and Web with fresh output
locations. Keep the entire Windows folder. Use Web Preview to try the edited
route, then upload the unchanged Web ZIP as HTML with `index.html` at its root.
The shortcut and two-call rule are in your copy, not the installed original.

Music, sprites, tiles and original sounds: Moe Magic Games. No third-party game art or sound pack needed. Engine dependencies are listed in the packaged notices.
