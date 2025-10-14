# Sourcemap Handling

Sourcemap handling is a critical feature of the debugger, allowing it to map from the compiled or transpiled JavaScript code that is being executed back to the original source code. This enables developers to debug their code as it was written, even if it has been transformed by a tool like Babel or TypeScript.

## Key Concepts

- **Sourcemap**: A sourcemap is a JSON file that contains the mapping between the generated code and the original source code. It includes information about the original file paths, names, and line and column numbers.
- **Path Mapping**: The debugger needs to be able to find the original source files on disk. Path mapping is the process of resolving the paths in the sourcemap to their actual locations in the local file system. The `sourceMapPathOverrides` launch configuration option can be used to configure these mappings.
- **Location Resolving**: When the debugger needs to display a location in the source code, it uses the sourcemap to resolve the generated location to the original location. This is done by the `Source` and `SourceMap` classes, which provide methods for mapping between the two.

## Core Components

- **`Source`**: The `Source` class represents a source file, which can be either a compiled script or an original source file from a sourcemap. It provides methods for retrieving the content of the file and for mapping locations.
- **`SourceMap`**: The `SourceMap` class represents a parsed sourcemap. It provides methods for mapping between generated and original positions.
- **`SourceContainer`**: The `SourceContainer` class manages all of the sources and sourcemaps in the debugging session. It is responsible for loading sourcemaps, resolving source paths, and providing a unified view of the sources to the debugger.

## Interactions

When a script is loaded in the target, the `Debugger.scriptParsed` event is sent to the debugger. The `SourceContainer` then attempts to load the sourcemap for the script, if one is available. It does this by looking for a `sourceMappingURL` comment in the script or by using the `sourceMapPathOverrides` to find the sourcemap on disk.

Once the sourcemap is loaded, the `SourceContainer` creates a `SourceMap` object and adds it to its collection. When the debugger needs to display a location in the source code, such as in a stack trace or when setting a breakpoint, it calls the `Source.originalPositionFor` method to map the generated location to the original location. This allows the debugger to display the correct file, line, and column number in the editor.
