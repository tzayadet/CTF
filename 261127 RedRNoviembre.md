# RedR

## D · 10 puntos

Encuentra en las reglas una flag con formato `RxR{...}`.

1. **Navegador.** Abro **Rules** y busco `RxR{` con `Ctrl+F`.
2. Copio la flag y la pego en **First Dig**. Veo que el reto figura como `claimed`.

**Flag** `[oculta]`

## GD · Reverse · 100 puntos

> Something was buried here on a night without a moon.

### 1. Reviso el binario con `readelf` y `objdump`

```bash
readelf -h -SW grave_digger
objdump -d -M intel --start-address=0x401030 --stop-address=0x401446 grave_digger
objdump -s -j .data grave_digger
```

Obtengo `0x05144afa` como selector. Como difiere de `0xede6c641`, sigo la rutina de `0x4013b0`.

### 2. Recupero la flag con Python 3

Guardo el script junto al binario y lo ejecuto. Sumo `23*i` módulo 256 y aplico XOR con la clave y la máscara. Con `assert` compruebo que el resultado vuelve a producir los bytes originales.

```python
from pathlib import Path

raw = Path('grave_digger').read_bytes()
assert raw[:6] == b'\x7fELF\x02\x01', 'Se esperaba un ELF de 64 bits little-endian'
key = raw[0x8020:0x8030]
length = raw[0x8030]
encoded = raw[0x8031:0x8031 + length]
mask = bytes.fromhex('01 a0 81 3f 7a 54 5e b6')
assert len(encoded) == length

h = 0x811C9DC5
for byte in key:
    selector = h ^ byte
    h = (selector * 0x01000193) & 0xFFFFFFFF
assert selector == 0x05144AFA

def xor_key(i):
    return key[8 + i % 8] ^ mask[i % 8]

def encode(candidate):
    return bytes(((byte ^ xor_key(i)) - 23 * i) & 0xFF
                 for i, byte in enumerate(candidate))

flag = bytes(((byte + 23 * i) & 0xFF) ^ xor_key(i)
             for i, byte in enumerate(encoded))
assert encode(flag) == encoded
assert encode(b'X' + flag[1:]) != encoded
print(flag.decode('ascii'))
```

**Flag** `[oculta]`

## hu.man? · DFIR · 100 puntos

> sor.ry i ca.nt see!

### 1. Reviso el WAV con `strings` y `xxd`

```bash
strings -a transmission.wav | grep -F 'RxR{'
xxd -g 1 -s 0x70 -l 16 transmission.wav
```

Con `strings` encuentro el señuelo `[oculta]` en el comentario `ICMT`. Con `xxd` veo que a `LIST` le falta un byte de relleno y que el bloque `data` empieza en `0x75`.

### 2. Saco el espectrograma con Python 3 y NumPy

Ejecuto el script junto al WAV y abro `espectrograma.png`. Leo la flag de izquierda a derecha.

```python
from pathlib import Path
from struct import pack, unpack_from
from zlib import compress, crc32

import numpy as np

raw = Path('transmission.wav').read_bytes()
fmt, channels, rate, _, alignment, bits = unpack_from('<HHIIHH', raw, 20)
assert (fmt, channels, rate, alignment, bits) == (1, 1, 44100, 2, 16)
offset = raw.index(b'data', 100)
size, = unpack_from('<I', raw, offset + 4)
audio = raw[offset + 8:offset + 8 + size]
assert len(audio) == size and size % alignment == 0
pcm = np.frombuffer(audio, dtype='<i2')

nfft, hop = 1024, 80
frames = np.lib.stride_tricks.sliding_window_view(pcm, nfft)[::hop]
freq = np.fft.rfftfreq(nfft, d=1 / rate)
time = (np.arange(len(frames)) * hop + nfft / 2) / rate
band = (freq >= 2500) & (freq <= 5800)
span = (time >= 0.95) & (time < 6)

fft = np.fft.rfft(frames[span] * np.hanning(nfft), axis=1)
db = 20 * np.log10(np.maximum(np.abs(fft[:, band]), 1e-8))
pixels = np.clip((db - db.max() + 65) * (255 / 65), 0, 255)
image = np.repeat(pixels.T[::-1].astype('uint8'), 3, axis=0)
height, width = image.shape

def chunk(tag, data):
    return pack('>I', len(data)) + tag + data + pack('>I', crc32(tag + data))

header = pack('>IIBBBBB', width, height, 8, 0, 0, 0, 0)
rows = b''.join(b'\0' + row.tobytes() for row in image)
png = b'\x89PNG\r\n\x1a\n'
png += chunk(b'IHDR', header) + chunk(b'IDAT', compress(rows)) + chunk(b'IEND', b'')
Path('espectrograma.png').write_bytes(png)
```

**Flag** `[oculta]`
