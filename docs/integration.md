# Integration of Components

The debug adapter, Chrome DevTools Protocol (CDP), and sourcemap handling are the three main pillars of the debugger. They work together to provide a seamless debugging experience, allowing developers to debug their original source code even when it is running in a compiled or transpiled form.

## Overview

The following diagram illustrates the high-level architecture of the debugger and the interactions between its components:

```
+-----------------+      +----------------------+      +----------------+
|  DAP Frontend   |<---->|     Debug Adapter    |<---->|      CDP       |
| (e.g., VS Code) |      |                      |      | (e.g., Chrome) |
+-----------------+      +----------------------+      +----------------+
                           |           ^
                           |           |
                           v           |
                       +----------------------+
                       |  Sourcemap Handling  |
                       +----------------------+
```

- The **DAP Frontend** is the user interface that the developer interacts with, such as the Visual Studio Code editor. It sends Debug Adapter Protocol (DAP) requests to the debug adapter to perform actions like setting breakpoints and stepping through code.
- The **Debug Adapter** is the core component that orchestrates the debugging session. It translates DAP requests into CDP commands and CDP events into DAP events.
- The **CDP** is the protocol used to communicate with the target process. The debug adapter sends CDP commands to the target to control its execution and receive events when the state of the target changes.
- **Sourcemap Handling** is responsible for mapping between the compiled code and the original source code. It is used by the debug adapter to resolve locations and display the correct source code to the user.

## Example: Setting a Breakpoint

Here is an example of how the components work together to set a breakpoint:

1. The user sets a breakpoint in the DAP frontend.
2. The frontend sends a `setBreakpoints` request to the debug adapter, specifying the file and line number of the breakpoint.
3. The debug adapter receives the request and uses the `SourceContainer` to find the corresponding `Source` object.
4. If the source has a sourcemap, the `SourceContainer` uses it to map the original location to the generated location in the compiled code.
5. The debug adapter then sends a `Debugger.setBreakpointByUrl` command to the target via CDP, specifying the URL of the compiled script and the generated line and column number.
6. The target receives the command and sets the breakpoint in the JavaScript engine.
7. When the breakpoint is hit, the target sends a `Debugger.paused` event to the debug adapter.
8. The debug adapter receives the event and uses the `SourceContainer` to map the generated location back to the original location in the source code.
9. The debug adapter then sends a `stopped` event to the DAP frontend, specifying the original file, line, and column number.
10. The frontend receives the event and highlights the corresponding location in the editor, allowing the user to inspect the state of the program.
