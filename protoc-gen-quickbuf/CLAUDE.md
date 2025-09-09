# CLAUDE.md - protoc-gen-quickbuf Module

This file provides guidance to Claude Code when working with the QuickBuffers code generator.

## Module Overview

This module implements a protoc plugin that generates mutable Java message classes from Protocol Buffer definitions. The generator produces zero-allocation, reusable message types optimized for high-frequency serialization scenarios.

## Key Architecture Components

### Entry Point and Request Processing
- `QuickbufPlugin.java` - Main plugin class that implements the protoc plugin interface
- `RequestInfo.java` - Processes and analyzes the CodeGeneratorRequest from protoc
- `PluginOptions.java` - Parses and manages code generation options

### Code Generation Pipeline
1. **Request Analysis**: `RequestInfo` parses proto files, resolves dependencies, and builds type information
2. **Type Registration**: `TypeRegistry` manages Java type mappings and import resolution  
3. **Code Generation**: `MessageGenerator` and `EnumGenerator` create Java source using JavaPoet
4. **Source Locations**: `SourceLocations` preserves proto source comments in generated code

### Core Generators
- `MessageGenerator.java` - Generates message classes with fields, accessors, and serialization methods
- `EnumGenerator.java` - Generates enum types with proto3/proto2 compatibility
- `FieldGenerator.java` - Handles field-specific code generation (primitives, messages, repeated fields)
- `OneOfGenerator.java` - Generates oneof field support
- `DescriptorGenerator.java` - Optional descriptor information for reflection

### Utilities and Support
- `FieldUtil.java` - Field analysis and type mapping utilities
- `NamingUtil.java` - Java naming conventions and conflict resolution
- `RuntimeClasses.java` - Constants for runtime class references
- `BitField.java` - Manages has-bit field generation for optional fields
- `Javadoc.java` - Preserves proto comments as Javadoc

## Development Workflow

### Testing the Generator
Due to the protoc plugin architecture, standard unit testing is challenging. The module includes:
- `TestRequestLoader.java` - Loads captured protoc requests for testing
- Test proto files in `src/test/resources/protos/`
- Integration tests that generate and compile code

### Adding New Features
1. **Modify Generation Logic**: Update appropriate generator classes
2. **Update Options**: Add new options to `PluginOptions` if needed  
3. **Test Generation**: Use test protos to verify output
4. **Runtime Support**: Ensure runtime classes support new features

### Testing Generated Code
The generator produces code that depends on `quickbuf-runtime`. Always test with:
```bash
mvn clean package -am  # Build dependencies first
mvn test -pl protoc-gen-quickbuf
```

## Code Generation Patterns

### Field Generation Strategy
- **Primitive Fields**: Direct field access with has-bits for optional fields
- **Message Fields**: Pre-allocated final fields with mutable accessors
- **Repeated Fields**: Custom collection types (`RepeatedMessage`, `RepeatedInt32`, etc.)
- **OneOf Fields**: Union-style fields with discriminator tracking

### Memory Management
- **Eager Allocation**: All nested messages allocated at construction (default)
- **Lazy Allocation**: Nested messages allocated on first access
- **LazyMsg Allocation**: Lazy for messages, eager for collections

### Serialization Generation
- **Binary I/O**: Direct ProtoSink/ProtoSource integration
- **JSON I/O**: JsonSink/JsonSource with proto3 JSON mapping compliance
- **Size Calculation**: Cached serialized size computation

## Important Implementation Details

### Plugin Communication
The plugin reads CodeGeneratorRequest from stdin and writes CodeGeneratorResponse to stdout. This makes debugging difficult - use `protoc-gen-request` to capture requests for offline analysis.

### Type Resolution
`TypeRegistry` handles complex scenarios:
- Cross-file message dependencies
- Import resolution and conflict avoidance  
- Well-known type mappings
- Package name transformations

### Extension Handling
Extensions can be embedded directly into extended messages when the `extensions=embedded` option is used. This requires all extensions to be known at generation time.

### Source Location Preservation
The generator preserves proto source comments and converts them to appropriate Javadoc, maintaining documentation across the generation boundary.