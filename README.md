# HexaDecimal-Decimal Converter 🔢

A C++ console application that provides bidirectional conversion between hexadecimal and decimal number systems with an interactive user interface and animated output.

## 🌟 Features

- **Bidirectional Conversion**: Convert hexadecimal to decimal and decimal to hexadecimal
- **Smart Input Detection**: Automatically detects input format (0x prefix for hex, plain numbers for decimal)
- **Input Validation**: Validates hexadecimal inputs to ensure they contain only valid characters (0-9, A-F)
- **Animated Output**: Interactive console interface with typewriter-style animation
- **User-Friendly**: Clear prompts and error messages for better user experience

## 🚀 How It Works

The program uses two main conversion algorithms:

1. **Hexadecimal to Decimal**: Uses positional notation with base 16
2. **Decimal to Hexadecimal**: Uses division method with remainder collection

## 📋 Usage

### Input Formats

- **Hexadecimal Numbers**: Prefix with `0x` or `0X` (e.g., `0x1A3F`, `0XFF`)
- **Decimal Numbers**: Enter as plain numbers (e.g., `255`, `1024`)

### Example Conversions

| Input | Output | Description |
|-------|--------|-------------|
| `0xFF` | `255` | Hex to Decimal |
| `255` | `0XFF` | Decimal to Hex |
| `0x1A` | `26` | Hex to Decimal |
| `26` | `0X1A` | Decimal to Hex |

## 🛠️ Compilation and Execution

### Prerequisites
- C++ compiler (GCC, Clang, or MSVC)
- C++11 or later standard support

### Compile
```bash
g++ -std=c++11 -o converter main.cpp
```

### Run
```bash
./converter
```

## 💻 Code Structure

- **Input Validation**: `isValidHexadecimal()` function ensures hex inputs are valid
- **Hex to Decimal**: `convertToDecimal()` converts hexadecimal strings to integers
- **Decimal to Hex**: `decimalToHexadecimal()` converts integers to hexadecimal strings
- **User Interface**: Animated console output with timing delays for better UX

## 🎯 Technical Details

- Uses `std::unordered_map` for efficient hex digit lookup
- Implements mathematical conversion using positional notation
- Includes proper error handling for invalid inputs
- Features animated text output using `std::this_thread::sleep_for()`

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for any improvements or bug fixes.

## 📄 License

This project is open source and available under the MIT License.
