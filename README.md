# Real-Time Mel Spectrogram on STM32

An end-to-end **PC ↔ STM32F446RE** pipeline that streams framed audio over UART, computes mel spectrogram features on the microcontroller, and visualizes the result on the host in near real time.

---

## Overview

Modern audio and speech systems often need spectral features that are compact, perceptually meaningful, and computed with low latency. This project implements that front end on an embedded MCU:

1. The **host PC** loads audio, resamples/normalizes it, and sends fixed-size PCM frames over serial.
2. The **STM32** receives frames, runs the DSP pipeline (window → FFT → mel filterbank → log compression), and returns mel vectors.
3. The **host** renders the returned features as a scrolling mel spectrogram heatmap.

The design keeps UART reception in a short ISR (ring buffer) and runs all heavy DSP in the main loop — a standard real-time embedded pattern.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Host PC                                 │
│  Load audio → resample/normalize → frame & packetize → UART TX  │
│  UART RX → parse mel packets → Tkinter heatmap visualization    │
└────────────────────────────┬────────────────────────────────────┘
                             │ UART (USART2)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    STM32F446RE (Cortex-M4 + FPU)                │
│  UART ISR → ring buffer → packet parser (main loop)              │
│  PCM frame → Hann window → CMSIS-DSP FFT → 40 mel bins → log  │
│  mel payload → UART TX                                          │
└─────────────────────────────────────────────────────────────────┘
```

| Block | Role |
|-------|------|
| STM32F446RE | Deterministic DSP and feature extraction |
| UART | Lightweight serial transport between host and MCU |
| Host PC | Control, framing, transmission, and visualization |

---

## Key Parameters

| Parameter | Value |
|-----------|-------|
| Sample rate | 16 kHz |
| Frame size | 512 samples (~32 ms) |
| FFT size | 512 |
| Mel bins | 40 |
| Window | Hann |
| Mel range | ~50 Hz to Nyquist |
| Log compression | `log(1 + energy)` |

---

## DSP Pipeline (Firmware)

For each incoming audio frame:

1. **Normalize & window** — PCM int16 samples are scaled to float and multiplied by a precomputed Hann window to reduce spectral leakage at frame edges.
2. **FFT** — 512-point real FFT using CMSIS-DSP (`arm_rfft_fast_f32`).
3. **Magnitude spectrum** — per-bin magnitude is computed from FFT output.
4. **Mel filterbank** — 40 overlapping triangular filters map the linear spectrum to the mel scale (perceptual spacing of frequency).
5. **Log compression** — `log(1 + e)` compresses dynamic range for stable visualization and downstream ML use.
6. **Quantize & send** — mel values are scaled to `uint16` and returned to the host in a mel packet.

Core implementation: `Core/Src/audio_pipeline.c`

---

## UART Protocol

Packets use explicit framing for robust sync on a byte stream:

```
| START | VER | TYPE | SEQ | LEN | PAYLOAD | END |
| 0xAA  | u8  |  u8  | u16 | u16 |  ...    |0x55 |
```

| Field | Purpose |
|-------|---------|
| `START` (0xAA) | Frame synchronization |
| `VER` (0x01) | Protocol version |
| `TYPE` | Packet kind (see below) |
| `SEQ` | Sequence number for ordering / loss detection |
| `LEN` | Payload length in bytes |
| `PAYLOAD` | PCM audio, mel data, or control bytes |
| `END` (0x55) | Frame completion marker |

**Packet types**

| Type | ID | Direction | Description |
|------|----|-----------|-------------|
| Audio frame | `0x01` | Host → MCU | 512 × int16 PCM samples (1024 bytes) |
| Mel frame | `0x81` | MCU → Host | `[n_mels: u8][mel₀…melₙ: u16 × n_mels]` |
| Ping | `0xF0` | Host → MCU | Link check |
| Pong | `0xF1` | MCU → Host | Ping response |
| Error | `0xFE` | MCU → Host | Invalid / unsupported packet |

Incoming UART bytes are stored in a **4096-byte ring buffer** inside the RX interrupt; the main loop parses complete packets without blocking the ISR.

---

## Project Structure

```
dsp_labhw_project/
├── Core/                  # Application firmware
│   ├── Inc/               # Headers (audio pipeline, UART stream)
│   ├── Src/               # main.c, audio_pipeline.c, uart_stream.c
│   └── Startup/           # Startup assembly
├── Drivers/               # STM32 HAL, CMSIS, CMSIS-DSP
├── host/
│   ├── realtime_mel_viewer.py   # Host GUI + serial streaming
│   └── requirements.txt
├── dsp_labhw_project.ioc  # STM32CubeMX configuration
└── README.md
```

Build outputs (`Debug/`, `Release/`) and Python virtualenvs are not part of the source tree.

---

## Hardware Requirements

- **NUCLEO-F446RE** (STM32F446RE) or equivalent board
- USB connection for ST-LINK virtual COM port (USART2)
- Host PC (Linux / Windows / macOS)

---

## Software Stack

**Firmware**
- STM32 HAL
- CMSIS-DSP (FFT and math kernels)

**Host**
- Python 3
- `numpy` — array handling and preprocessing
- `pyserial` — UART communication
- `soundfile` — audio file loading
- `resampy` — resampling to 16 kHz
- `tkinter` — lightweight real-time heatmap GUI

---

## Getting Started

### 1. Build and flash firmware

1. Open the project in **STM32CubeIDE**.
2. Build the **Debug** (or Release) configuration.
3. Flash to the NUCLEO-F446RE board.

On reset, the firmware initializes the audio pipeline and UART stream, then continuously calls `uart_stream_process()` in the main loop.

### 2. Set up the host environment

```bash
cd host
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Find the serial port

Examples:
- Linux: `/dev/ttyACM0`
- Windows: `COM3`
- macOS: `/dev/tty.usbmodem*`

### 4. Run the mel viewer

**Important:** UART baud rate on the host must match the firmware USART2 setting.

Current firmware default in `Core/Src/main.c` is **115200**:

```bash
python realtime_mel_viewer.py --port /dev/ttyACM0 --baud 115200
```

Optional flags:
- `--loop` — loop the loaded audio file continuously

In the GUI, click **Open Audio File**, choose a WAV/FLAC/OGG/MP3 file, and watch the mel spectrogram scroll in real time.

---

## Real-Time Behavior

- Each frame represents **32 ms** of audio at 16 kHz.
- Processing is frame-based, so computational load stays bounded.
- CMSIS-DSP accelerates the FFT and vector operations.
- The ring buffer decouples bursty UART arrivals from DSP work.
- The host paces transmission at one frame per 32 ms to match real-time streaming.

---

## Design Choices & Challenges

| Challenge | Solution |
|-----------|----------|
| UART sync loss | Start/end markers + versioned header |
| Bursty serial data | Ring buffer + ISR/main separation |
| Weak / quiet input | Host-side peak normalization before send |
| Spectral leakage | Hann window before FFT |
| High dynamic range | Log compression after mel filtering |
| Timing pressure | Fixed frame size + CMSIS-DSP FFT |

---

## Applications & Future Work

**Applications**
- Speech recognition front-end
- Audio event / condition monitoring
- Embedded acoustic sensing
- Feature extraction for on-device AI

**Possible extensions**
- MFCC extraction on top of the mel pipeline
- DMA-based UART for lower CPU overhead
- On-MCU microphone capture (standalone mode)
- Lightweight ML inference using mel features as input

---

## References

- Mel scale and filterbanks — standard speech/audio DSP literature
- [CMSIS-DSP documentation](https://www.keil.com/pack/doc/CMSIS/DSP/html/index.html)
- [STM32F446RE reference manual](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html)

---

## License Notes

Application code in `Core/` and `host/` is project work for the DSP lab course.  
`Drivers/` contains STMicroelectronics HAL and ARM CMSIS/CMSIS-DSP components under their respective licenses (see `Drivers/STM32F4xx_HAL_Driver/LICENSE.txt` and upstream CMSIS terms).
