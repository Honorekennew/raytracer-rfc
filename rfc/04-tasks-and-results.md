# 4. Tasks and results

Status: Draft

## Questions this part must answer

- What is a piece of work: a tile, a row, a range of pixels? Who chooses its size?
- How does the scene reach a worker, models included? Once, or with every task?
- Does the controller push work, or does a free worker ask for it? One task at a time, or several?
- What is in a task, and in a result? How are pixels encoded, without loss?
- What does a worker do with a task it can't render?

## Specification

A task is one rectangle of pixels. The controller chooses its position and its size. A worker MUST render the rectangle it is given and MUST NOT choose another cut.

A rectangle SHOULD NOT be larger than 64 by 64 pixels. The controller does not know how fast a worker is, so a rule about "finishing before the silence delay" cannot be checked. One rectangle for a whole image larger than that MUST NOT be sent. Part 05 may add a keep-alive that a worker sends while it renders. Until it does, silence means the worker has sent nothing, including while it renders.

One connection carries one scene. The controller sends that scene once, after `welcome` (part 03) and before any task. It MUST NOT send a second `scene` on the same connection, so the scene cannot change between this message and a later `task`. Every `task` on the connection is for that scene. The worker forgets the scene when the connection closes. The next render is a new connection: `welcome`, then a new `scene`. A worker therefore never keeps a scene from a previous session.

The message carries the scene object and the bytes of every distinct OBJ file it names. A worker MUST NOT read the scene from its own disk: only the controller is given the scene folder.

A free worker asks for work. It sends `ready` and the controller answers with exactly one `task`, `idle`, or `done`. This is not a free exchange: the controller MUST NOT send a `task` the worker did not ask for, and MUST NOT send a second `task` until the first comes back as `result` or `task-error`, or part 05 gives that rectangle to someone else.

The controller MUST answer every `ready`. If the worker has sent `ready` and received no `task`, `idle`, or `done` within 1 second, it MUST send `ready` again. A repeated `ready`, while that worker has no task outstanding, is the same request. It does not ask for a second task, and the worker is not lost.

If a `task` arrives while the worker is still rendering, the worker MUST NOT start it. It sends `task-error` for that id, with the reason `busy`, keeps the connection open, and finishes the task it already has.

### scene

```json
{
  "type": "scene",
  "scene": "<base64 of the scene file>",
  "files": [{ "path": "models/monkey.obj", "bytes": "<base64>" }]
}
```

`scene` is the scene object from part 01. It is not a file, and it is not an entry of `files`. The worker MUST read this object with the rules of part 01, not those of part 03: an unknown field is refused, not ignored. `files` holds each distinct `obj` string once, even when two meshes name the same file. Each `path` MUST be exactly that string, character for character, so a worker can match a file to its objects. `bytes` is the base64 of that file. `.mtl` files are not sent: part 01 ignores them. The worker MUST NOT send `ready` before this message.

A worker that cannot decode the scene object, or cannot decode or use one of the files, MUST close the connection. It MUST NOT ask for a task with a scene it cannot render.

### task

```json
{ "type": "task", "id": "t-0001", "x": 0, "y": 0, "width": 64, "height": 64 }
```

`id` identifies the rectangle, not one attempt. The controller MUST NOT use an id for two different rectangles. When part 05 gives the same rectangle to another worker, it MUST send the same id. `x` and `y` are the column and the row of the top-left pixel. Pixel (0, 0) is the top left. `width` and `height` are in pixels, at least 1, and the rectangle MUST lie inside the image.

### result

```json
{ "type": "result", "id": "t-0001", "width": 64, "height": 64, "pixels": "<base64>" }
```

`pixels` is the base64 of `width * height * 3` bytes: red, green, blue, each row from left to right, rows from the top, no header. The bytes are already converted with the rule of part 02. The worker MUST send this only for a task it has just rendered. It MUST NOT reuse pixels from an earlier render.

A result fails the format checks when its id is not the id of the task this worker was given, or its width or height differs from that task, or the decoded bytes are not `width * height * 3` long. The controller MUST NOT place those pixels. Part 05 decides what happens to the task.

The controller MUST complete the rectangle with the first result that passes the format checks above and the comparison of part 07. If an earlier result fails the format checks or that comparison, a later result that passes both MUST still be able to complete the rectangle. Once the rectangle is complete, a later result MUST NOT overwrite its pixels.

Part 07 does not yet say how that comparison is done. This part uses whatever part 07 says. Until part 07 defines it, a result that passes the format checks completes the rectangle.

### task-error, idle, done

A worker that cannot render a task sends `{ "type": "task-error", "id": "t-0001", "reason": "busy" }` and no pixels. `reason` MUST be a non-empty string. The connection stays open. This is not the `error` of part 03: that message has no id, and the controller closes the connection after it.

`idle` means there is nothing to give yet. The worker MUST wait 200 ms, then send `ready` again. `done` means this render is finished. The worker MUST NOT ask for another task on this connection. The controller MUST close the connection after `done`. The worker forgets the scene, then treats that close as part 03 says: it waits at least 1 second, then connects again, for the next render.

## Examples

A worker joins during the render. It receives `welcome`, then one `scene`. The scene object is the content of `set.json`. `files` holds `models/monkey.obj` and `models/cube.obj`, each path copied from the `obj` field of a mesh. Two meshes that name `models/cube.obj` produce one entry. It sends `ready`. The controller answers:

```json
{ "type": "task", "id": "t-0042", "x": 1280, "y": 0, "width": 64, "height": 64 }
```

The worker answers:

```json
{ "type": "result", "id": "t-0042", "width": 64, "height": 64, "pixels": "<base64 of 12288 bytes>" }
```

It sends `ready` again. `12288` is `64 * 64 * 3`. The first byte of `pixels` is the red of pixel (1280, 0), then its green, then its blue, then the pixel to its right.

A second `task` that arrives before this `result` gets `{ "type": "task-error", "id": "<that id>", "reason": "busy" }`. The worker still returns `t-0042`.

## Rationale

A rectangle leaves the cut to the controller. 64 by 64 is a size two groups can check. A rule that says "small enough for this worker" cannot be checked, because a debug build and a laptop are not in the message.

The scene is sent once per connection, and the connection ends with the render. Sending it with every task would repeat the models. Keeping it across a new scene would let a worker render with the wrong files. Closing the connection throws the old scene away, which is the same rule part 03 already uses when the controller goes away.

The worker asks, one task at a time. A free chat would let a task arrive while the worker is busy. `task-error` with `busy` tells the controller that this task was not taken, without dropping the one already running. A `ready` that gets no answer is sent again, so one lost reply does not retire the worker. TCP usually delivers the bytes. The repeat covers a controller that did not answer.

The id names the rectangle. Issue 5 says a second worker on a slow tile is a second attempt of the same id, not a new one. The controller keeps the first result that passes the format checks and the part 07 comparison. A result that fails either does not complete the rectangle, so a later one still can.

`task-error` is a different type from part 03's `error`, so a receiver does not have to guess from the presence of an id. `reason` is a non-empty string, as part 03 requires for its own `error`.

Pixels are raw bytes, not a PNG. Every group already agrees the byte rule in part 02, and a second encoding would make two correct renders look different. Left to right is the order of the bytes inside a row. Without it, one group could send columns.
