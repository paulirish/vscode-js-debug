# Debug Adapter

The debug adapter is a core component of the debugger, acting as a bridge between the Visual Studio Code Debug Protocol (DAP) frontend and the Chrome DevTools Protocol (CDP) backend. It is responsible for translating DAP requests from the client into CDP commands that the target browser or Node.js process can understand.

## Key Responsibilities

- **Session Management**: The adapter manages the debugging session lifecycle, including launching and attaching to targets, handling termination events, and managing the connection to the target.
- **Breakpoint Management**: It handles setting, removing, and updating breakpoints. The `BreakpointManager` class is responsible for this, tracking breakpoint locations and ensuring they are correctly set in the target.
- **Source Mapping**: The adapter is responsible for mapping between the original source code and the compiled code that is being executed. The `SourceContainer` class manages sources and their sourcemaps, allowing the debugger to show the correct location in the source code.
- **Thread and Stack Trace Management**: It manages threads and provides stack trace information to the client. The `Thread` class represents a single thread of execution in the target.
- **Variable and Expression Evaluation**: The adapter handles requests for variables and expression evaluation. The `VariableStore` and `Evaluator` classes are used to manage variables and evaluate expressions in the current execution context.
- **Console and Logging**: It provides a console for interacting with the target and logs messages from the debugger and the target.

## Core Components

- **`DebugAdapter`**: The main class that implements the DAP and orchestrates the debugging session. It receives requests from the client and delegates them to the appropriate components.
- **`SourceContainer`**: Manages all sources and their sourcemaps, providing a unified view of the source code to the debugger.
- **`BreakpointManager`**: Handles the logic for setting and managing breakpoints.
- **`Thread`**: Represents a thread of execution and manages the stack trace and scopes.
- **`VariableStore`**: Stores and retrieves variables for a given scope.
- **`Evaluator`**: Evaluates expressions in the context of a stack frame.

## Interactions

The debug adapter communicates with the DAP frontend (e.g., VS Code) and the CDP backend (e.g., Chrome). It translates DAP requests into CDP commands and CDP events into DAP events. For example, when a user sets a breakpoint in the editor, the `setBreakpoints` request is sent to the adapter, which then uses the `BreakpointManager` to set the breakpoint in the target via CDP. When a breakpoint is hit, the target sends a `Debugger.paused` event, which the adapter translates into a `stopped` event for the client.
