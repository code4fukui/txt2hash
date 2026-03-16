# txt2hash
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A simple web-based tool to convert text to SHA256 and BLAKE3 hashes.

## Demo
The demo is available at https://code4fukui.github.io/txt2hash/

## Features
- Supports UTF-8, Base64, and Hex input encoding
- Outputs SHA256 and BLAKE3 hashes in Hex and Base64 encoding
- Adjustable output byte length

## Requirements
None, the tool runs entirely in the browser.

## Usage
1. Enter the text you want to hash in the "Input" text area.
2. Select the input encoding (UTF-8, Base64, or Hex).
3. Select the output encoding (Hex or Base64) and the desired number of output bytes.
4. The SHA256 and BLAKE3 hashes will be displayed in the "Output" section.

## Data / API
This tool uses the following open-source libraries:
- [SHA256](https://github.com/code4fukui/SHA256)
- [BLAKE3](https://github.com/code4fukui/BLAKE3)
- [Base16](https://github.com/code4fukui/Base16)
- [Base64](https://github.com/code4fukui/Base64)

## License
This project is licensed under the [MIT License](LICENSE).
