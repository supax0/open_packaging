<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# open_packaging

**Parts, content types and relationships of OOXML files**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The Open Packaging Conventions (OPC, ISO/IEC 29500-2): a ZIP archive of parts, each with a content type, joined by relationships. Excel workbooks and Word documents are built on it.

## Features

- Reading and writing packages, and finding the main part and what belongs to it
- Part names are checked and relative targets of relationships are resolved
- Core properties: title, author, dates and the others
- XML parts are read whatever their namespace prefixes, and written with every value escaped
- Safe with untrusted files: limits on the number of entries, on sizes after decompression and on the depth of XML; paths that leave the package and document type declarations are refused

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add open_packaging
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `open_packaging.package` | `تغليف_مفتوح.حزمة` | The package, its parts, reading and writing |
| `open_packaging.relationships` | `تغليف_مفتوح.العلاقات` | Relationships between parts |
| `open_packaging.part_name` | `تغليف_مفتوح.اسم_الجزء` | Part names and targets |
| `open_packaging.core_properties` | `تغليف_مفتوح.الخصائص_الأساسية` | Properties of the package |
| `open_packaging.xml_part` | `تغليف_مفتوح.جزء_إكس_إم_إل` | Reading XML parts |
| `open_packaging.xml_writer` | `تغليف_مفتوح.كاتب_إكس_إم_إل` | Writing XML parts |
| `open_packaging.error` | `تغليف_مفتوح.أخطاء` | Errors |

## Notes

- Packages encrypted with a password are not read, and digital signatures are not verified.
- ZIP entries whose size follows their data are not accepted.

## License

[MIT](../../LICENSE)
