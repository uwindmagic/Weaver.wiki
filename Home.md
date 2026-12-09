**English** · [简体中文](https://github.com/uwindmagic/Weaver/wiki/Home%E2%80%90zh%E2%80%90CN) · [Repository](https://github.com/uwindmagic/Weaver)

Weaver is an embeddable runtime for connecting user-built tools through typed ports. Unreal Engine is the first host integration target.

| Start here | What you will learn |
| --- | --- |
| [Quick start](#quick-start) | Run the character counter and send an integer to WeaverHost. |
| [Web tool contract](#web-tool-contract) | Declare an entry page and output ports. |
| [C++ SDK](#c-sdk) | Install the CMake package and link a client. |
| [Community publishing](#community-publishing) | Understand public website links and static hosting. |

The public repository is in early development. The examples below apply to a development checkout containing the referenced tools and samples.

## Quick start

Use Python 3.12 or newer. From the Weaver checkout, run:

```sh
python -B tools/weaver_project.py plugins/char-counter
```

Open the printed `viewUrl`. Enter `织网` and select the count button. The page should display `2`. Ctrl+C stops the preview. In an existing WeaverHost build, open the same sample and repeat the action to check the native status line for `counted = 2`.

### With a coding agent

```text
Run the Weaver character-counter sample from this checkout. Open the viewUrl, enter 织网, and check that the count is 2. Stop the preview process you started and report the observed result.
```

## Web tool contract

A project can start at `index.html`. To declare a document root and output ports, add `weaver.project.json` to the project root:

```json
{
  "schemaVersion": 1,
  "view": { "kind": "web", "root": "web", "entry": "index.html" },
  "outputs": { "counted": "integer" }
}
```

Send a result with `window.weaver?.emit('counted', count)`. A page that only displays content can omit `outputs`.

## C++ SDK

Run these commands with a C++20 toolchain from a checkout that includes Weaver Core:

```sh
cmake -S . -B build/engine -DCMAKE_BUILD_TYPE=Release
cmake --build build/engine --config Release
cmake --install build/engine --config Release --prefix build/sdk
```

Point the consumer’s `CMAKE_PREFIX_PATH` at the install directory, call `find_package(Weaver CONFIG REQUIRED)`, and link `Weaver::weaver`. The host registers capabilities and connects their ports. See `examples/client` for an independent consumer.

## Community publishing

An author can submit a public HTTPS URL for a self-hosted site. Platform hosting can accept static web assets after a server-side entitlement check and return a fixed release URL for the board. Availability depends on the product deployment.
