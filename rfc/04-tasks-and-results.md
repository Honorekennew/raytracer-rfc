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

The worker sends no bytes while it renders. The controller MUST choose each rectangle so that a worker can finish it before the silence delay of part 05. One rectangle for the whole image is too big for that delay: part 05 would treat the silence as a lost worker.

The controller sends the scene once per connection, after `welcome` (part 03) and before any task. The message carries the scene object and the bytes of every OBJ file it names. A worker MUST NOT read the scene from its own disk: only the controller is given the scene folder.

A free worker asks for work. It sends `ready` and the controller answers with exactly one `task`, `idle`, or `done`. The controller MUST NOT send a second task to that worker until the first comes back as `result` or `task-error`, or part 05 gives it to someone else.

### scene

```json
{
  "type": "scene",
  "scene": {},
  "files": [{ "path": "models/monkey.obj", "bytes": "<base64>" }]
}
```

`scene` is the scene object from part 01. It is not a file, and it is not an entry of `files`. Each `path` MUST be exactly the `obj` string of one mesh in that object, character for character, so a worker can match a file to its object. `bytes` is the base64 of that file. `.mtl` files are not sent: part 01 ignores them. The worker MUST NOT send `ready` before this message.

### task

```json
{ "type": "task", "id": "t-0001", "x": 0, "y": 0, "width": 64, "height": 64 }
```

`id` identifies the rectangle, not one attempt. The controller MUST NOT use an id for two different rectangles. When part 05 gives the same rectangle to another worker, it MUST send the same id. `x` and `y` are the column and the row of the top-left pixel. Pixel (0, 0) is the top left. `width` and `height` are in pixels, at least 1, and the rectangle MUST lie inside the image.

### result

```json
{ "type": "result", "id": "t-0001", "width": 64, "height": 64, "pixels": "<base64>" }
```

`pixels` is the base64 of `width * height * 3` bytes: red, green, blue, row by row from the top, no header. The bytes are already converted with the rule of part 02. The worker MUST send this only for a task it has just rendered. It MUST NOT reuse pixels from an earlier render.

A result counts as no result when its id is not the id of the task this worker was given, or its width or height differs from that task, or the decoded bytes are not `width * height * 3` long. The controller MUST NOT place those pixels. Part 05 decides what happens to the task.

The controller MUST complete the rectangle with the first result that passes both those checks and the comparison with the reference image in part 07. If an earlier result fails either check, a later result that passes both MUST still be able to complete the rectangle. Once the rectangle is complete, a later result MUST NOT overwrite its pixels.

### task-error, idle, done

A worker that cannot render a task sends `{ "type": "task-error", "id": "t-0001", "reason": "..." }` and no pixels. The connection stays open. This is not the `error` of part 03: that message has no id, and the controller closes the connection after it.

`idle` means there is nothing to give yet. The worker MUST wait 200 ms, then send `ready` again. `done` means this render is finished. The worker MUST NOT ask for another task on this connection. The controller MUST close the connection after `done`. The worker treats that close as part 03 says: it waits at least 1 second, then connects again, for the next render.

## Examples

A worker joins during the render. It receives `welcome`, then one `scene`. The scene object is the content of `set.json`. `files` holds `models/monkey.obj` and `models/cube.obj`, each path copied from the `obj` field of a mesh. It sends `ready`. The controller answers:

```json
{ "type": "task", "id": "t-0042", "x": 1280, "y": 0, "width": 64, "height": 64 }
```

The worker answers:

```json
{ "type": "result", "id": "t-0042", "width": 64, "height": 64, "pixels": "<base64 of 12288 bytes>" }
```

It sends `ready` again. `12288` is `64 * 64 * 3`.

## Rationale

A rectangle leaves the cut to the controller, so a controller can use large tiles or one pixel without a change to the workers. The silence delay of part 05 is the limit on that size. On issue 5 the delay discussed is 15 seconds with no bytes. A worker that is honestly rendering a whole 1920 by 1080 image sends nothing for longer than that, and the controller cannot tell it from a freeze.

The scene is sent once per connection. Sending it with every task would repeat the models for every tile. The worker cannot open the controller's files: the scene folder is on the controller's machine, and it is read-only there.

The worker asks, one task at a time. The controller then knows who is free, which is what part 05 needs when it gives a lost task to someone else.

The id names the rectangle. Issue 5 says a second worker on a slow tile is a second attempt of the same id, not a new one. The controller keeps the first result that also passes the part 07 comparison. A result that fails that comparison does not complete the rectangle, so a later one still can. One id per attempt would also work, but then part 05 would have to say the opposite. The two parts have to say the same thing.

`task-error` is a different type from part 03's `error`, so a receiver does not have to guess from the presence of an id. A result that does not match its task is not placed: part 05 already has to deal with a missing result.

Pixels are raw bytes, not a PNG. Every group already agrees the byte rule in part 02, and a second encoding would make two correct renders look different.
