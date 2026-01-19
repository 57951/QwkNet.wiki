# Frequently Asked Questions

This FAQ answers common questions about QWK.NET. For detailed explanations, see the linked canonical documentation.

## Validation and Mode Selection

### Which validation mode should I use?

**Lenient mode (default)** is recommended for most scenarios. It handles real-world format variations gracefully whilst logging warnings. Use **Strict mode** only when specification compliance is critical. Use **Salvage mode** for damaged or corrupted packets. See [Validation Modes](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Validation-Modes) for detailed behaviour and examples.

### Why do I get validation warnings even though my packet works?

Real-world QWK packets often contain format variations (date formats, missing fields, etc.) that differ from the specification but are still valid. Warnings in Lenient mode indicate these variations but don't prevent parsing. See [QWK Format Observations](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-QWK-Format-Observations) for common variations and [Validation Modes](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Validation-Modes) for when warnings are normal vs problematic.

### What's the difference between errors and warnings?

Errors indicate structural problems that prevent correct parsing (e.g., corrupted headers, missing required files). Warnings indicate format variations or missing optional data that don't prevent parsing. See [Validation Modes](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Validation-Modes) for the distinction and [Troubleshooting](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Troubleshooting) for diagnosing specific issues.

## Encoding and Character Display

### What encoding does QWK.NET use?

QWK.NET uses **CP437** (Code Page 437, DOS Latin US), the historical encoding used by DOS-based BBS systems. All text in QWK packets is decoded from and encoded to CP437. See [Encoding and CP437](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Encoding-and-CP437) for complete details.

### Why are box-drawing characters or accented letters displaying incorrectly?

This usually indicates a console/terminal encoding issue, not a library problem. QWK.NET correctly decodes CP437, but your terminal must be configured for UTF-8 to display the Unicode equivalents. See [Troubleshooting](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Troubleshooting) for platform-specific console configuration guidance.

### What is byte 0xE3 and why is it important?

Byte 0xE3 is the QWK line terminator (π in CP437). QWK messages use this byte instead of CR/LF to separate lines. QWK.NET handles this automatically during parsing and encoding. See [Encoding and CP437](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Encoding-and-CP437) for details on line ending handling.

## Format Support and Compatibility

### What's the difference between QWK and QWKE?

QWKE (QWK Extended) adds enhanced features like extended header fields, reader configuration, and file attachments. QWK.NET supports both formats. Packets are identified by the presence of `TOREADER.EXT` or `TODOOR.EXT` files. See [QWKE Observations](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-QWKE-Observations) for complete details.

### Does QWK.NET handle malformed or non-standard packets?

Yes. Lenient mode (default) handles common format variations gracefully. Salvage mode attempts best-effort recovery from damaged packets. See [Validation Modes](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Validation-Modes) for mode behaviour and [QWK Format Observations](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-QWK-Format-Observations) for common real-world variations.

### What archive formats are supported?

ZIP format is built-in (via `System.IO.Compression`). Additional formats (TAR, RAR, 7z, LHA, ZIP (pre-1991), etc.) can be added via the extension system. See [API Overview](https://github.com/57951/QwkNet/blob/main/docs/api-overview.md) for archive handling and [Architecture](https://github.com/57951/QwkNet/blob/main/docs/architecture.md) for extension development.

## Library Scope and Limitations

### Does QWK.NET detect backtick-escaped ANSI codes?

No. QWK.NET only detects standard ANSI CSI sequences (ESC followed by '['). Backtick-escaped ANSI (`[36m`) and other BBS-specific conventions are presentation-layer concerns and are out of scope. See [Backtick-Escaped ANSI Codes](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Backtick%E2%80%90Escaped-ANSI) for the architectural rationale and guidance for application developers.

### What's the difference between the diagnostics tool and the core library?

The diagnostics tool (`QwkNet.Diagnostics`) is a separate command-line application for analysing packets. The core library (`QwkNet`) is the parsing and generation engine. The tool uses the library but adds analysis, reporting, and validation features. See tool READMEs for usage.

### Can I modify QWK packets after opening them?

No. `QwkPacket` is read-only. To create modified packets, use `RepPacket` to build new reply packets from existing message data. See [API Overview](https://github.com/57951/QwkNet/blob/main/docs/api-overview.md) for creating reply packets.

## Performance and Platform Support

### What performance can I expect?

QWK.NET is optimised for speed: typical packets (<100 messages) parse in under 1ms. Throughput is 30,000-35,000 messages/second, depending on hardware. Memory usage is approximately 1 KB per message. See tool READMEs for benchmarking capabilities.

### What platforms and .NET versions are supported?

QWK.NET targets .NET 10 and is tested on macOS 26+ (Tahoe) and Windows 11. Linux support is untested but should work with .NET 10 runtime. See [Compatibility](https://github.com/57951/QwkNet/blob/main/docs/compatibility.md) for platform details.

### Can I extend QWK.NET to support additional archive formats?

Yes. The extension system allows third-party packages to add archive format support without modifying the core library. See [Architecture](https://github.com/57951/QwkNet/blob/main/docs/architecture.md) for extension development guidelines and the TAR extension example.

## Troubleshooting

### My packet fails to open. What should I check?

Verify the archive format is supported (ZIP built-in, others require extensions), the file exists and is readable, and required files (`CONTROL.DAT`, `MESSAGES.DAT`) are present. Try Salvage mode for corrupted archives. See [Troubleshooting](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Troubleshooting) for detailed diagnosis.

### My ZIP packet fails to open. Why?

Pre-1991, ZIP archive files often used legacy compression methods, non-standard headers, or omitted fields required by ZIP from 1991 onwards. Most contemporary ZIP libraries (including .NET's built-in support) only guarantee compatibility with ZIP 1.0 and later archives. If you try to open a Pre-1991 ZIP packet in QWK.NET, it may fail unless you use an archive extension that adds explicit support for legacy ZIP formats. See [Architecture](https://github.com/57951/QwkNet/blob/main/docs/architecture.md) for guidance on supporting additional archive variants.

### Messages are missing or not parsing correctly. Why?

Check the validation report for warnings about message parsing. Verify whether messages appear in Lenient/Salvage modes but not Strict (indicates format variations). See [Troubleshooting](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Troubleshooting) for message parsing issues and [Index Files (.NDX)](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-.NDX-Files-%E2%80%90-A-Primer) for index-related problems.

### Index files (.NDX) are causing validation errors. What does this mean?

Index files may be incorrect, missing, or corrupted in real-world packets. QWK.NET falls back to sequential scanning when indexes are invalid. See [Index Files (.NDX)](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-.NDX-Files-%E2%80%90-A-Primer) for index file structure, common problems, and how validation modes handle them.

## If Your Question Is Not Answered

- Check [Troubleshooting](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Troubleshooting) for common problems and solutions
- Review [API Overview](https://github.com/57951/QwkNet/blob/main/docs/api-overview.md) for library usage patterns
- Consult [Glossary](https://github.com/57951/QwkNet/wiki/QWK.NET-%E2%80%90-Glossary) for terminology definitions
