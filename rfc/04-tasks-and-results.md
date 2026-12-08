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

The controller sends the scene once per connection, after `welcome` (part 03) and before any task. The message carries the scene object and the bytes of every OBJ file it names. A worker MUST NOT read the scene from its own disk: only the controller is given the scene folder.

A free worker asks for work. It sends `ready` and the controller answers with exactly one `task`, `idle`, or `done`. The controller MUST NOT send a second task to that worker until the first comes back as `result` or `error`, or part 05 gives it to someone else.

### scene

```json
{
  "type": "scene",
  "scene": {},
  "files": [{ "path": "models/monkey.obj", "bytes": "<base64>" }]
}
```

`scene` is the scene object from part 01. Each `path` is relative to the scene file, uses `/`, and MUST NOT contain `..`. `bytes` is the base64 of that file. `.mtl` files are not sent: part 01 ignores them. The worker MUST NOT send `ready` before this message.

### task

```json
{ "type": "task", "id": "t-0001", "x": 0, "y": 0, "width": 64, "height": 64 }
```

`id` identifies this attempt. The controller MUST NOT reuse an id. `x` and `y` are the column and the row of the top-left pixel. Pixel (0, 0) is the top left. `width` and `height` are in pixels, at least 1, and the rectangle MUST lie inside the image.

### result

```json
{ "type": "result", "id": "t-0001", "width": 64, "height": 64, "pixels": "<base64>" }
```

`pixels` is the base64 of `width * height * 3` bytes: red, green, blue, row by row from the top, no header. The bytes are already converted with the rule of part 02. The worker MUST send this only for a task it has just rendered. It MUST NOT reuse pixels from an earlier render.

### error, idle, done

A worker that cannot render a task sends `{ "type": "error", "id": "t-0001", "reason": "..." }` and no pixels. The connection stays open. This is not the protocol `error` of part 03, which closes the connection.

`idle` means there is nothing to give yet. The worker MUST wait 200 ms, then send `ready` again. `done` means this render is finished. The worker MUST NOT ask for another task on this connection. It stays up for the next controller, as part 03 says.

## Examples

A worker joins during the render. It receives `welcome`, then one `scene` that holds `set.json` and `models/monkey.obj` and `models/cube.obj`. It sends `ready`. The controller answers `{ "type": "task", "id": "t-0042", "x": 1280, "y": 0, "width": 64, "height": 64 }`. The worker answers with 64 × 64 × 3 bytes. It sends `ready` again.

## Rationale

A rectangle leaves the cut to the controller, so a controller can use large tiles or one pixel without a change to the workers.

The scene is sent once per connection. Sending it with every task would repeat the models for every tile. The worker cannot open the controller's files: the scene folder is on the controller's machine, and it is read-only there.

The worker asks, one task at a time. The controller then knows who is free, which is what part 05 needs when it gives a lost task to someone else.

The task id is the handle part 05 uses to keep the first result and ignore a late one. Without it, two attempts of the same rectangle cannot be told apart.

Pixels are raw bytes, not a PNG. Every group already agrees the byte rule in part 02, and a second encoding would make two correct renders look different.
