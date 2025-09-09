# CLAUDE.md - conformance Module

This file provides guidance to Claude Code when working with the QuickBuffers conformance test module.

## Module Overview

This module implements the Protocol Buffers conformance test runner that validates QuickBuffers compatibility with the official protobuf specification. It ensures that QuickBuffers can correctly parse and serialize messages that are interoperable with other protobuf implementations.

## Architecture

### Conformance Test Protocol
The conformance test follows the standard protobuf testing protocol:
1. **External Test Runner**: Official `conformance_test_runner` binary drives the tests
2. **Test Implementation**: `ConformanceQuickbuf.java` reads test requests from stdin and writes responses to stdout
3. **Message Translation**: Tests use generated conformance message types to validate serialization/deserialization

### Test Categories
- **Binary Tests**: Protobuf wire format parsing and serialization  
- **JSON Tests**: Proto3 JSON mapping compliance
- **Round-trip Tests**: Ensure data integrity across serialization boundaries
- **Error Handling**: Malformed input rejection and error reporting

## Key Implementation Details

### ConformanceQuickbuf Class
The main test harness that:
- Reads `ConformanceRequest` messages from stdin
- Dispatches to appropriate test handlers (binary, JSON, etc.)
- Generates `ConformanceResponse` messages with results or errors
- Handles test timeouts and resource management

### Test Message Generation
The conformance tests use proto definitions from the official protobuf repository, ensuring compatibility testing against the canonical specification. These are generated using the same code generation pipeline as user messages.

### Native Image Support
The module is configured to build native executables using GraalVM, providing:
- Fast startup times for test execution
- Self-contained binaries for CI/CD environments
- Cross-platform compatibility testing

## Development Workflow

### Running Conformance Tests Locally
```bash
# Build the conformance executable
mvn clean package -pl conformance -am

# Run against specific protobuf version (requires test runner binary)
./conformance_test_runner --enforce_recommended conformance/target/conformance-shaded.jar
```

### CI/CD Integration
The GitHub workflow (`conformance.yml`) automatically:
1. Builds native executables using GraalVM
2. Downloads pre-built conformance test runners for multiple protobuf versions
3. Runs comprehensive conformance test suites
4. Reports compatibility status across protobuf versions

### Debugging Test Failures
When conformance tests fail:
1. **Identify Test Category**: Binary vs JSON vs specific message types
2. **Check Error Messages**: ConformanceResponse includes detailed error information
3. **Compare with Reference**: Use protobuf-java to verify expected behavior
4. **Isolate Changes**: Test against multiple protobuf versions to identify regressions

## Test Coverage

### Supported Features
- All proto2 message types and features
- Proto3 message compatibility (wire format)
- JSON serialization with proto3 mapping
- Unknown field preservation (when enabled)
- Extension handling (embedded mode)

### Current Limitations
- Proto3 behavioral differences are not fully implemented
- Some edge cases around default values and presence detection
- Well-known type JSON representations use standard field mapping

## Performance Considerations

### Execution Efficiency
The conformance test runner is optimized for:
- **Fast Startup**: Native compilation eliminates JVM startup overhead
- **Memory Efficiency**: Reuses message instances across tests
- **I/O Performance**: Streaming stdin/stdout processing

### Resource Management
- Tests run in isolated processes to prevent memory leaks
- Timeout handling prevents hanging on malformed inputs
- Clean shutdown ensures proper resource cleanup

## Integration with Main Development

### Regression Testing
Conformance tests serve as a comprehensive regression test suite that:
- Validates code generation changes don't break compatibility
- Ensures runtime modifications maintain spec compliance  
- Catches serialization bugs across different message types

### Version Compatibility
The test suite validates compatibility against multiple protobuf versions, ensuring QuickBuffers remains interoperable as the protobuf specification evolves.

### Release Validation
Passing conformance tests is a prerequisite for releases, providing confidence that QuickBuffers maintains compatibility with the broader protobuf ecosystem.