# x86 / x86-64 Cheat Sheet (Intel Syntax)

## 1. General-Purpose Registers (x86-64)

| 64-bit | 32-bit | 16-bit | 8-bit (low) | Role / Notes |
| :--- | :--- | :--- | :--- | :--- |
| **RAX** | EAX | AX | AL | Accumulator / return value |
| **RBX** | EBX | BX | BL | Callee-saved (System V ABI) |
| **RCX** | ECX | CX | CL | Counter / 4th argument on Windows x64 |
| **RDX** | EDX | DX | DL | Data / arithmetic / 3rd argument on System V |
| **RSI** | ESI | SI | SIL | Source index / 2nd argument on System V |
| **RDI** | EDI | DI | DIL | Destination index / 1st argument on System V |
| **RBP** | EBP | BP | BPL | Frame pointer / callee-saved |
| **RSP** | ESP | SP | SPL | Stack pointer |
| **R8–R15** | R8D–R15D | R8W–R15W | R8B–R15B | Extra general-purpose registers |

> `AH`, `BH`, `CH`, `DH` are the high 8-bit parts of `AX`, `BX`, `CX`, `DX`. They cannot be encoded in instructions that use a REX prefix.

## 2. Special Registers & Flags

| Register / Flag | Meaning |
| :--- | :--- |
| `RIP` | Instruction pointer |
| `RFLAGS` | Processor status/control flags |
| `ZF` | Zero result |
| `CF` | Carry / unsigned borrow |
| `SF` | Sign bit of result |
| `OF` | Signed overflow |
| `DF` | Direction for string instructions |

## 3. Data Movement

| Instruction | Effect |
| :--- | :--- |
| `MOV dst, src` | Copy data |
| `MOVZX dst, src` | Zero-extend |
| `MOVSX dst, src` | Sign-extend |
| `MOVSXD dst, src` | Sign-extend 32 → 64 bits |
| `LEA dst, [mem]` | Compute effective address |
| `XCHG a, b` | Exchange operands |
| `PUSH src` / `POP dst` | Push / pop stack |
| `CMOVcc dst, src` | Conditional move |
| `SETcc dst` | Write 0 or 1 based on condition |

## 4. Arithmetic

| Instruction | Effect |
| :--- | :--- |
| `ADD dst, src` | Addition |
| `ADC dst, src` | Addition + carry |
| `SUB dst, src` | Subtraction |
| `SBB dst, src` | Subtraction + borrow |
| `INC` / `DEC` | Increment / decrement |
| `NEG dst` | `0 - dst` |
| `MUL src` | Unsigned multiply (implicit registers) |
| `IMUL dst, src` | Signed multiply |
| `DIV src` | Unsigned division |
| `IDIV src` | Signed division |
| `CQO` / `CDQ` | Sign-extend RAX/EAX into RDX:RAX / EDX:EAX |

## 5. Bitwise & Shifts

| Instruction | Effect |
| :--- | :--- |
| `AND dst, src` | Bitwise AND |
| `OR dst, src` | Bitwise OR |
| `XOR dst, src` | Bitwise XOR |
| `NOT dst` | Invert bits |
| `TEST a, b` | AND for flags only |
| `SHL` / `SAL` | Shift left |
| `SHR` | Logical shift right (zero-fill) |
| `SAR` | Arithmetic shift right (sign-preserving) |
| `ROL` / `ROR` | Rotate bits |

## 6. Compare & Conditional Jumps

Use `CMP a, b` to set flags as if calculating `a - b` (result is not stored).

| Instruction | Meaning | Comparison |
| :--- | :--- | :--- |
| `JE` / `JZ` | Equal / zero | Either |
| `JNE` / `JNZ` | Not equal / not zero | Either |
| `JG` / `JGE` | Greater / greater-or-equal | Signed |
| `JL` / `JLE` | Less / less-or-equal | Signed |
| `JA` / `JAE` | Above / above-or-equal | Unsigned |
| `JB` / `JBE` | Below / below-or-equal | Unsigned |
| `JC` / `JNC` | Carry / no carry | Unsigned |
| `JO` / `JNO` | Overflow / no overflow | Flags |
| `JS` / `JNS` | Negative / non-negative | Flags |
| `JMP label` | Unconditional jump | — |

## 7. Calls, Returns & Other Control

| Instruction | Effect |
| :--- | :--- |
| `CALL label` | Call function; pushes return address |
| `RET` | Return to caller |
| `NOP` | No operation |
| `SYSCALL` | System call (OS-specific convention) |
| `CPUID` | Query CPU features |
| `RDTSC` | Read timestamp counter |

## 8. Stack & String Instructions

| Instruction | Effect |
| :--- | :--- |
| `PUSH` / `POP` | Stack operations |
| `MOVSB/W/D/Q` | Copy string element |
| `STOSB/W/D/Q` | Store accumulator to memory |
| `LODSB/W/D/Q` | Load memory element into accumulator |
| `CMPSB/W/D/Q` | Compare string elements |
| `SCASB/W/D/Q` | Compare accumulator with memory |
| `REP` / `REPE` / `REPNE` | Repeat string operation |
| `CLD` / `STD` | Clear / set direction flag |

## 9. x86-64 Calling Conventions

| Purpose | Linux / System V AMD64 | Windows x64 |
| :--- | :--- | :--- |
| Integer args 1–4 | `RDI, RSI, RDX, RCX` | `RCX, RDX, R8, R9` |
| Integer args 5–6 | `R8, R9` | Stack |
| Return value | `RAX` | `RAX` |
| Caller-saved (examples) | `RAX, RCX, RDX, RSI, RDI, R8–R11` | `RAX, RCX, RDX, R8–R11` |
| Callee-saved (examples) | `RBX, RBP, R12–R15` | `RBX, RBP, RDI, RSI, R12–R15` |
| Extra rule | Stack alignment required | 32-byte shadow space + alignment |

## 10. Linux x86-64 `syscall` Registers

| Purpose | Register |
| :--- | :--- |
| Syscall number | `RAX` |
| Args 1–3 | `RDI`, `RSI`, `RDX` |
| Args 4–6 | `R10`, `R8`, `R9` |
| Return value | `RAX` |

```asm
; Linux x86-64: exit(0)
mov eax, 60
xor edi, edi
syscall
```

## 11. x86 vs x86-64: Quick Differences

| Feature | x86 (32-bit) | x86-64 |
| :--- | :--- | :--- |
| Main register names | `EAX`–`EDI` | `RAX`–`R15` |
| Instruction pointer | `EIP` | `RIP` |
| Stack pointer | `ESP` | `RSP` |
| Common integer width | 32 bits | 32 or 64 bits |
| Extra registers | — | `R8`–`R15` |
| Write to 32-bit subregister | Writes 32 bits | **Zeroes upper 32 bits** of matching 64-bit register |

```asm
mov rax, -1
mov eax, 1      ; RAX becomes 1
```

## 12. Tiny Examples

```asm
; Zero a register
xor eax, eax

; Compare and branch
cmp eax, ebx
je equal_label
jl less_signed
jb less_unsigned

; Read array[i] where each element is 4 bytes
mov eax, [rdi + rsi*4]

; Multiply by 3
lea eax, [eax + eax*2]
```

**Remember:** use `JG/JL` for signed comparisons and `JA/JB` for unsigned comparisons. Calling conventions and syscall numbers depend on the OS and ABI.
