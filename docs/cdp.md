# Chrome DevTools Protocol (CDP)

The Chrome DevTools Protocol (CDP) is the protocol used to communicate with and control a Chromium-based browser or Node.js process. It provides a rich set of APIs for inspecting, debugging, and profiling the target. The debugger uses the CDP to interact with the target process, sending commands and receiving events.

## Key Concepts

- **Domains**: The CDP is organized into a number of domains, each representing a specific area of functionality. For example, the `Debugger` domain is used for controlling execution and setting breakpoints, while the `Runtime` domain is used for evaluating expressions and inspecting objects.
- **Commands**: Commands are requests sent from the client to the target to perform a specific action. For example, the `Debugger.enable` command enables the debugger, and the `Debugger.setBreakpointByUrl` command sets a breakpoint at a specific location.
- **Events**: Events are notifications sent from the target to the client to indicate that something has happened. For example, the `Debugger.paused` event is sent when the target has paused at a breakpoint, and the `Runtime.consoleAPICalled` event is sent when a message is logged to the console.
- **Transport**: The CDP is a JSON-based protocol that can be transported over a variety of channels, including WebSockets and pipes. The debugger uses a WebSocket connection to communicate with the target.

## Core Components

- **`Connection`**: The `Connection` class manages the connection to the CDP endpoint. It is responsible for sending commands and receiving events, as well as managing sessions.
- **`CDPSession`**: A `CDPSession` represents a single debugging session. It provides a typed API for interacting with the CDP domains and handles the routing of commands and events to the correct session.

## Interactions

The debugger establishes a connection to the target by creating a `Connection` object and connecting to the target's CDP endpoint. Once the connection is established, it can send commands to the target and receive events. For example, to set a breakpoint, the `BreakpointManager` sends a `Debugger.setBreakpointByUrl` command to the target. When the breakpoint is hit, the target sends a `Debugger.paused` event, which is received by the `Connection` and passed to the appropriate `CDPSession`. The session then notifies the `Thread` that the target has paused, which in turn notifies the `DebugAdapter` and the client.
