This page defines the structure of the binary file format used to store IR read results. Each file consists of a **resolution header** followed by a series of **64-bit measurements**.

## File Structure
1. **Version Header**: The file begins with a 16-bit unsigned integer that specifies the version of the file format.
2. **Resolution Header**: 16-bit unsigned integer that represents the delay between each measurement in milliseconds
3. **Measurement Data**: After the headers, the file contains a series of 64-bit entries, each representing a single measurement.

## 64-bit Measurement Format

Each measurement is 64 bits in size and contains the following data:

| **Bits** | **Description**                                | **Type**      |
|----------|------------------------------------------------|---------------|
| 63-48    | Left Motor Frequency                           | 16-bit uint   |
| 47-32    | Right Motor Frequency                          | 16-bit uint   |
| 31       | Left Wheel Driving Direction (1 = forward)     | Boolean       |
| 30       | Right Wheel Driving Direction (1 = forward)    | Boolean       |
| 29-20    | Left IR Sensor Reading                         | 10-bit uint   |
| 19-10    | Middle IR Sensor Reading                       | 10-bit uint   |
| 9-0      | Right IR Sensor Reading                        | 10-bit uint   |

### Breakdown of a Measurement

Let's break down an example 64-bit measurement in hexadecimal and binary format to illustrate how the fields are represented.

#### Example Measurement
Hexadecimal: `07d075305f44b0c8`

Binary: `0000011111010000011101010011000001011111010001001011000011001000`

| Bits                       | Value          | Field Description                  |
|----------------------------|----------------|------------------------------------|
| `0000011111010000` (63-48)  | `0x07d0` (2000)| Left Motor Frequency               |
| `0111010100110000` (47-32)  | `0x7530` (30000)| Right Motor Frequency              |
| `0` (31)                    | `0`            | Left Wheel Driving Direction (Reverse) |
| `1` (30)                    | `1`            | Right Wheel Driving Direction (Forward) |
| `0111110100` (29-20)        | `0x1f4` (500)  | Left IR Sensor Reading             |
| `0100101100` (19-10)        | `0x12c` (300)  | Middle IR Sensor Reading           |
| `0011001000` (9-0)          | `0x0c8` (200)  | Right IR Sensor Reading            |

## Encoding Function

To encode the measurement data into a 64-bit binary format, you can use the following Python function:

```python
def encode_data(
        freq_left: int,
        freq_right: int,
        left_direction: bool,
        right_direction: bool,
        raw_l: int,
        raw_m: int,
        raw_r: int,
) -> bytes:
    return (
            freq_left.to_bytes(2, "big")
            + freq_right.to_bytes(2, "big")
            + (
                    (int(left_direction == FWD) << 31)
                    | (int(right_direction == FWD) << 30)
                    | raw_l << 20
                    | raw_m << 10
                    | raw_r
            ).to_bytes(4, "big")
    )
```

### Function Details
- **`freq_left`**: 16-bit unsigned integer representing the left motor frequency.
- **`freq_right`**: 16-bit unsigned integer representing the right motor frequency.
- **`left_direction`**: Boolean indicating if the left wheel drives forward.
- **`right_direction`**: Boolean indicating if the right wheel drives forward.
- **`raw_l`**: 10-bit unsigned integer representing the left IR sensor reading.
- **`raw_m`**: 10-bit unsigned integer representing the middle IR sensor reading.
- **`raw_r`**: 10-bit unsigned integer representing the right IR sensor reading.

The function encodes each field into bytes, concatenates them, and returns the result as a `bytes` object suitable for writing to a binary file.

## Notes
- **Motor Frequencies**: Represent the current operating frequency of the motors in hertz.
- **IR Sensor Readings**: Provide a 10-bit measurement of the infrared sensor values.
- **Wheel Driving Direction**: Represented as boolean values (1 for forward, 0 for reverse).
