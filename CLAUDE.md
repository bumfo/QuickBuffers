# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

QuickBuffers is a Java implementation of Google's Protocol Buffers optimized for low-latency, zero-allocation environments. The project is organized as a multi-module Maven build with the following key modules:

- **quickbuf-runtime**: Core runtime library with message types, serialization, and JSON support
- **protoc-gen-quickbuf**: Protocol buffers compiler plugin that generates QuickBuffers messages
- **protoc-gen-request**: Helper plugin for capturing protoc requests during development
- **quickbuf-compat**: Compatibility layer for Jackson and GSON JSON libraries
- **conformance**: Protobuf conformance test runner
- **benchmarks**: JMH performance benchmarks

## Common Maven Commands

### Build and Test
- `mvn clean package` - Full build with tests (always use package, not just compile)
- `mvn clean package -DskipTests` - Build without tests
- `mvn clean package --projects protoc-gen-quickbuf,quickbuf-runtime -am` - Build core modules only
- `mvn test` - Run tests (note: requires prior `mvn package` due to plugin dependencies)

### Individual Module Commands
- `mvn package -pl quickbuf-runtime` - Build specific module
- `mvn test -pl quickbuf-runtime` - Test specific module

### Special Build Requirements

The build has an unusual dependency: `protoc-gen-quickbuf` depends on the packaged output of `protoc-gen-request` because the protoc plugin mechanism exchanges information via stdin/stdout, making standard unit testing difficult. Always use `mvn package` rather than just `mvn compile` or `mvn test`.

## Architecture Overview

### Code Generation Flow
1. **protoc** (Protocol Buffers compiler) processes .proto files
2. **protoc-gen-quickbuf** plugin generates mutable Java message classes
3. Generated messages use **quickbuf-runtime** for serialization/deserialization

### Key Design Principles
- **Zero-allocation in steady state**: All message fields are pre-allocated and reusable
- **Mutable messages**: Unlike protobuf-java, all messages are mutable for performance
- **Sequential memory access**: Optimized field ordering for cache efficiency
- **No reflection**: Supports GraalVM native-image and R8/ProGuard out of the box

### Runtime Architecture
The runtime is built around several key abstractions:
- `ProtoMessage`: Base interface for all generated messages
- `ProtoSource`/`ProtoSink`: Abstraction for reading/writing binary data
- `JsonSource`/`JsonSink`: JSON serialization support
- `RepeatedField` types: Zero-allocation collections for repeated fields

### Plugin Architecture
The code generator follows a request-response pattern:
- `QuickbufPlugin`: Main entry point that processes CodeGeneratorRequest
- `RequestInfo`: Analyzes proto definitions and dependencies
- `MessageGenerator`/`EnumGenerator`: Generate Java classes using JavaPoet
- `TypeRegistry`: Manages type resolution and dependencies

## Development Workflow

### Adding New Features
1. Modify runtime classes in `quickbuf-runtime` if needed
2. Update code generation in `protoc-gen-quickbuf` 
3. Add tests to appropriate modules
4. Run conformance tests to ensure protobuf compatibility
5. Update benchmarks if performance-relevant

### Testing Strategy
- Unit tests in each module test module-specific functionality
- Conformance tests (`conformance/`) verify protobuf specification compliance
- Integration tests in `quickbuf-runtime` test generated messages
- Benchmarks compare performance against protobuf-java and other implementations

### Proto Files Location
Test proto files are located in `quickbuf-runtime/src/test/resources/protos/` and are shared across modules via the `proto.dir` property.

## Code Generation Options

The plugin supports various options that affect generated code behavior:
- `allocation`: Controls when nested objects are allocated (eager/lazy/lazymsg)
- `input_order`/`output_order`: Affects field ordering for performance
- `java8_optional`: Adds Optional-based accessors
- `store_unknown_fields`: Enables unknown field retention

Refer to README.md for complete option documentation.