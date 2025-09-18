
# I2C Protocol Implementation in Verilog

## 📌 Project Overview
This project implements a complete **I2C (Inter-Integrated Circuit) communication protocol** using Verilog HDL.  
The design includes both **Master** and **Slave** modules, supporting bidirectional serial communication with standard I2C timing and handshaking.

The I2C bus is a widely used two-wire communication protocol consisting of:
- **SCL (Serial Clock)**
- **SDA (Serial Data)**

---

## ✨ Features
- Fully synthesizable **I2C Master** and **I2C Slave**.
- Implements **Start/Stop conditions**, **ACK/NACK**, and multi-byte data transfers.
- **Clock divider** for generating SCL from system clock.
- **Serialization/Deserialization** for parallel-to-serial data transfer.
- Modular design for easy integration into larger systems.
- Ready-to-use **testbench** for functional verification.

---

## 🖼️ Block Diagram
```
   +--------------------+          +--------------------+
   |    I2C Master      |<--SDA--->|     I2C Slave      |
   |  +-------------+   |          |  +-------------+   |
   |  | Master FSM  |   |          |  | Slave FSM   |   |
   |  +-------------+   |          |  +-------------+   |
   |   Clock Divider    |          | Data Serializer   |
   | Parallel-Serial    |          | Serial-Parallel   |
   +---------^----------+          +---------^----------+
             | SCL                         | SCL
```

---

## 🛠️ File Structure
```
├── I2C_master.v              # Top-level I2C master controller
├── I2C_master_FSM.v          # Master finite state machine
├── I2C_Slave.v               # I2C slave controller
├── I2C_slave_FSM.v           # Slave finite state machine
├── CLK_devider.v             # Generates SCL from system clock
├── parallel2serialcoverter.v # Converts parallel data to serial
├── serial2parallelconv.v     # Converts serial data to parallel
├── Slave_Data_serializer.v   # Slave data serialization
├── Slave_Data_deserializer.v # Slave data deserialization
├── I2C_Master_tb.v           # Testbench
```

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/I2C_Protocol_Verilog.git
cd I2C_Protocol_Verilog
```

### 2️⃣ Simulation (ModelSim/QuestaSim)
```tcl
vlog *.v
vsim work.I2C_Master_tb
run -all
```

### 3️⃣ FPGA Synthesis (Xilinx Vivado)
- Create a new project and add all `.v` files.
- Set `I2C_master.v` as the top module.
- Apply clock constraints for your board (recommended 50 MHz).
- Generate bitstream and program FPGA.

---

## 📖 I2C Protocol Overview
- **Start Condition:** SDA transitions LOW while SCL HIGH.
- **Stop Condition:** SDA transitions HIGH while SCL HIGH.
- **ACK/NACK:** Receiver sends ACK after each byte, or NACK to terminate.
- **Addressing:** 7-bit addressing mode supported.

| Operation | Description |
|-----------|------------|
| Write     | Master sends address + write bit (0) |
| Read      | Master sends address + read bit (1)  |

---

## 🧪 Testbench
A comprehensive testbench (`I2C_Master_tb.v`) is included:
- Generates clock/reset signals.
- Stimulates master to send/receive bytes.
- Validates ACK/NACK behavior.

Expected simulation output shows:
- Correct SCL and SDA waveforms.
- Proper start/stop and data transfer.

---

## 🔧 Future Enhancements
- Multi-master support.
- 10-bit addressing mode.
- Higher speed modes (Fast-mode, Fast-mode Plus).
- Interrupt-based data handling.

---

## 🤝 Contributing
Contributions are welcome! Please fork the repo and submit a pull request.

---

## 📜 License
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
