```
Enter path to input source file: BASIC_PROTOTYPE.asm
Enter name for the output hex file: torture.hex
Pass 1 line 8, address = 0000:0000 -> define LEX_ID_PTR 0x00200000
Pass 1 line 9, address = 0000:0000 -> define LEX_NUM_PTR 0x00201000
Pass 1 line 10, address = 0000:0000 -> define LEX_SYM_PTR 0x00202000
Pass 1 line 11, address = 0000:0000 -> define LEX_STR_PTR 0x00203000
Pass 1 line 14, address = 0000:0000 -> define SYMBOL_TABLE_BASE 0x00300000
Pass 1 line 15, address = 0000:0000 -> define FUNCTION_TABLE_BASE 0x00400000
Pass 1 line 16, address = 0000:0000 -> define COMPILED_BINARY_BASE 0x00500000
Pass 1 line 19, address = 0000:0000 -> define MULT_REG_A 0xFFFD
Pass 1 line 20, address = 0000:0000 -> define MULT_REG_B 0xFFFC
Pass 1 line 21, address = 0000:0000 -> define MULT_REG_OUT 0xFFFB
Pass 1 line 30, address = 0000:0000 -> define HASH_IF_HIGH 0x0059
Pass 1 line 31, address = 0000:0000 -> define HASH_IF_LOW 0x7834
Pass 1 line 32, address = 0000:0000 -> define HASH_WHILE_HIGH 0x10A3
Pass 1 line 33, address = 0000:0000 -> define HASH_WHILE_LOW 0x387E
Pass 1 line 34, address = 0000:0000 -> define HASH_FUNC_HIGH 0x7C96
Pass 1 line 35, address = 0000:0000 -> define HASH_FUNC_LOW 0xFE71
Pass 1 line 36, address = 0000:0000 -> define HASH_FOR_HIGH 0x0B88
Pass 1 line 37, address = 0000:0000 -> define HASH_FOR_LOW 0x738C
Pass 1 line 38, address = 0000:0000 -> define HASH_PRINT_HIGH 0x102A
Pass 1 line 39, address = 0000:0000 -> define HASH_PRINT_LOW 0x0912
Pass 1 line 40, address = 0000:0000 -> define free_register_mask 0x0000FFFF
Pass 1 line 41, address = 0000:0000 -> define Print_Target_Addr 0x00010000
Pass 1 line 42, address = 0000:0000 -> define If_Placeholder_Address 0x000100FF
Pass 1 line 43, address = 0000:0000 -> define Loop_Start_Anchor 0x000101FF
Pass 1 line 44, address = 0000:0000 -> define Loop_Exit_Placeholder 0x000101FE
Pass 1 line 45, address = 0000:0000 -> define Target_Var_Address 0x000102FF
Pass 1 line 46, address = 0000:0000 -> define For_Var_Backup 0x000103FF
Pass 1 line 47, address = 0000:0000 -> define For_Condition_Anchor 0x000104FF
Pass 1 line 48, address = 0000:0000 -> define For_Exit_Placeholder 0x000105FF
Pass 1 line 49, address = 0000:0000 -> define Target_Func_Anchor_Address 0x000106FF
Pass 1 line 50, address = 0000:0000 -> define Rel_Placeholder_Address 0x000107FF
Pass 1 line 51, address = 0000:0000 -> define Rel_Skip_Placeholder 0x000108FF
Pass 1 line 52, address = 0000:0000 -> define Scratch0 0x000109F0
Pass 1 line 53, address = 0000:0000 -> define Scratch1 0x000109F1
Pass 1 line 54, address = 0000:0000 -> define Scratch2 0x000109F2
Pass 1 line 55, address = 0000:0000 -> define Scratch3 0x000109F3
Pass 1 line 56, address = 0000:0000 -> define Scratch4 0x000109F4
Pass 1 line 57, address = 0000:0000 -> define Scratch5 0x000109F5
Pass 1 line 58, address = 0000:0000 -> define Scratch6 0x000109F6
Pass 1 line 59, address = 0000:0000 -> define Scratch7 0x000109F7
Pass 1 line 60, address = 0000:0000 -> define token_stream_ptr 0x000109F8
Pass 1 line 66, address = 0000:0000 -> HEX 0052, 0052, 0031, 0036, 0058, 0020
Pass 1 line 67, address = 0000:0006 -> HEX 004D, 006B, 0020, 0038, 002E, 0031
Pass 1 line 68, address = 0000:000c -> HEX 0020, 0042, 0041, 0053, 0049, 0043
Pass 1 line 69, address = 0000:0012 -> HEX 000D, 000A
Pass 1 line 70, address = 0000:0014 -> HEX 0061, 006C, 006C, 0020, 0073, 0079
Pass 1 line 71, address = 0000:001a -> HEX 0073, 0074, 0065, 006D, 0073, 0020
Pass 1 line 72, address = 0000:0020 -> HEX 006F, 006E, 006C, 0069, 006E, 0065
Pass 1 line 73, address = 0000:0026 -> HEX 000D, 000A
Pass 1 line 74, address = 0000:0028 -> HEX 0052, 0045, 0041, 0044, 0059, 002E
Pass 1 line 75, address = 0000:002e -> HEX 0000
Pass 1 line 82, address = 0000:002f -> ADD R0 0x0000 0x0060
Pass 1 line 83, address = 0000:0032 -> STM M$[COMPILED_BINARY_BASE] R0
Pass 1 line 84, address = 0000:0038 -> ADD R0 0x0000 0x0081
Pass 1 line 85, address = 0000:003b -> STM M$[free_register_mask] R0
Pass 1 line 88, address = 0000:003d -> CAL transmit_ready_prompt
Pass 1 line 91, address = 0000:003f -> XOR R6 R6 R6
Pass 1 line 94, address = 0000:0040 -> EAM.SET 0x07FF
Pass 1 line 95, address = 0000:0042 -> LDM R1 M$[0xFFE5]
Pass 1 line 97, address = 0000:0044 -> LDM R0 M$[0xFFE6]
Pass 1 line 98, address = 0000:0046 -> EAM.SET 0x0000
Pass 1 line 100, address = 0000:0048 -> STJ .poll_keyboard_loop
Pass 1 line 101, address = 0000:004a -> JEQ R1 0x0000
Pass 1 line 104, address = 0000:004c -> STJ .execute_entered_line
Pass 1 line 105, address = 0000:004e -> JEQ R0 0x000D
Pass 1 line 108, address = 0000:0050 -> EAM.SET 0x0001
Pass 1 line 109, address = 0000:0052 -> STM M$[R6] R0
Pass 1 line 110, address = 0000:0053 -> EAM.SET 0x0000
Pass 1 line 111, address = 0000:0055 -> ADD R6 R6 0x0001
Pass 1 line 114, address = 0000:0057 -> EAM.SET 0x07FF
Pass 1 line 115, address = 0000:0059 -> STM M$[0xFFFF] R0
Pass 1 line 116, address = 0000:005b -> EAM.SET 0x0000
Pass 1 line 118, address = 0000:005d -> STJ .poll_keyboard_loop
Pass 1 line 119, address = 0000:005f -> JMP
Pass 1 line 123, address = 0000:0060 -> XOR R0 R0 R0
Pass 1 line 124, address = 0000:0061 -> EAM.SET 0x0001
Pass 1 line 125, address = 0000:0063 -> STM M$[R6] R0
Pass 1 line 126, address = 0000:0064 -> EAM.SET 0x0000
Pass 1 line 129, address = 0000:0066 -> EAM.SET 0x07FF
Pass 1 line 130, address = 0000:0068 -> STM M$[0xFFFF] 0x000D
Pass 1 line 131, address = 0000:006b -> STM M$[0xFFFF] 0x000A
Pass 1 line 132, address = 0000:006e -> EAM.SET 0x0000
Pass 1 line 136, address = 0000:0070 -> ADD R0 0x0000 0x0050
Pass 1 line 137, address = 0000:0073 -> STM M$[COMPILED_BINARY_BASE] R0
Pass 1 line 139, address = 0000:0079 -> CAL parse_line
Pass 1 line 140, address = 0000:007b -> CAL parse_program
Pass 1 line 144, address = 0000:007d -> EAM.SET 0x0050
Pass 1 line 145, address = 0000:007f -> STJ 0x0000
Pass 1 line 146, address = 0000:0081 -> JMP
Pass 1 line 150, address = 0000:0082 -> STJ BASIC_MACHINE_SHELL_START
Pass 1 line 151, address = 0000:0084 -> JMP
Pass 1 line 157, address = 0000:0085 -> ADD R0 0x0000 SYMBOL_TABLE_BASE
Pass 1 line 158, address = 0000:008c -> STM M$[SYMBOL_TABLE_BASE] R0
Pass 1 line 159, address = 0000:0092 -> STM M$[Scratch0] R0
Pass 1 line 160, address = 0000:0098 -> STM M$[Scratch1] R1
Pass 1 line 161, address = 0000:009e -> STM M$[Scratch2] R2
Pass 1 line 162, address = 0000:00a4 -> STM M$[Scratch3] R3
Pass 1 line 163, address = 0000:00aa -> STM M$[Scratch4] R4
Pass 1 line 165, address = 0000:00b0 -> ADD R0 0xFFFF 0x0000
Pass 1 line 166, address = 0000:00b3 -> ADD R1 LEX_ID_PTR 0x0000
Pass 1 line 167, address = 0000:00ba -> ADD R2 LEX_NUM_PTR 0x0000
Pass 1 line 168, address = 0000:00c1 -> ADD R3 LEX_SYM_PTR 0x0000
Pass 1 line 169, address = 0000:00c8 -> ADD R4 0x0000 0x0000
Pass 1 line 172, address = 0000:00cb -> ADD R0 R0 0x0001
Pass 1 line 173, address = 0000:00cd -> LDM R0 M$[*line]
Pass 1 line 175, address = 0000:00cf -> STJ exit
Pass 1 line 176, address = 0000:00d1 -> JEQ R0 0x0000
Pass 1 line 178, address = 0000:00d3 -> STJ StringMode
Pass 1 line 179, address = 0000:00d5 -> JEQ R4 0x0004
Pass 1 line 181, address = 0000:00d7 -> STJ handleWhitespace
Pass 1 line 182, address = 0000:00d9 -> JLE R0 0x0020
Pass 1 line 185, address = 0000:00db -> STJ stringEntry
Pass 1 line 186, address = 0000:00dd -> JEQ R0 0x0022
Pass 1 line 188, address = 0000:00df -> STJ pickMode
Pass 1 line 189, address = 0000:00e1 -> JNE R4 0x0000
Pass 1 line 192, address = 0000:00e3 -> STJ letterMode
Pass 1 line 193, address = 0000:00e5 -> JGE R0 0x0041
Pass 1 line 195, address = 0000:00e7 -> STJ numberMode
Pass 1 line 196, address = 0000:00e9 -> JGE R0 0x0030
Pass 1 line 198, address = 0000:00eb -> STJ SymMode
Pass 1 line 199, address = 0000:00ed -> JMP
Pass 1 line 203, address = 0000:00ee -> STJ flushID
Pass 1 line 204, address = 0000:00f0 -> JEQ R4 0x0001
Pass 1 line 205, address = 0000:00f2 -> STJ flushNum
Pass 1 line 206, address = 0000:00f4 -> JEQ R4 0x0002
Pass 1 line 207, address = 0000:00f6 -> STJ flushSym
Pass 1 line 208, address = 0000:00f8 -> JEQ R4 0x0003
Pass 1 line 209, address = 0000:00fa -> STJ loop
Pass 1 line 210, address = 0000:00fc -> JMP
Pass 1 line 213, address = 0000:00fd -> CAL dealWithID
Pass 1 line 214, address = 0000:00ff -> XOR R1 R1 R1
Pass 1 line 215, address = 0000:0100 -> XOR R4 R4 R4
Pass 1 line 216, address = 0000:0101 -> STJ loop
Pass 1 line 217, address = 0000:0103 -> JMP
Pass 1 line 220, address = 0000:0104 -> CAL dealWithNum
Pass 1 line 221, address = 0000:0106 -> XOR R2 R2 R2
Pass 1 line 222, address = 0000:0107 -> XOR R4 R4 R4
Pass 1 line 223, address = 0000:0108 -> STJ loop
Pass 1 line 224, address = 0000:010a -> JMP
Pass 1 line 227, address = 0000:010b -> CAL handleSym
Pass 1 line 228, address = 0000:010d -> XOR R3 R3 R3
Pass 1 line 229, address = 0000:010e -> XOR R4 R4 R4
Pass 1 line 230, address = 0000:010f -> STJ loop
Pass 1 line 231, address = 0000:0111 -> JMP
Pass 1 line 235, address = 0000:0112 -> STJ testLower
Pass 1 line 236, address = 0000:0114 -> JLT R0 0x0041
Pass 1 line 237, address = 0000:0116 -> JGT R0 0x005A
Pass 1 line 238, address = 0000:0118 -> STJ UpperLetter
Pass 1 line 239, address = 0000:011a -> JMP
Pass 1 line 242, address = 0000:011b -> STJ notLetter
Pass 1 line 243, address = 0000:011d -> JLT R0 0x0061
Pass 1 line 244, address = 0000:011f -> JGT R0 0x007A
Pass 1 line 245, address = 0000:0121 -> STJ LowerLetter
Pass 1 line 246, address = 0000:0123 -> JMP
Pass 1 line 248, address = 0000:0124 -> STJ notLetter
Pass 1 line 249, address = 0000:0126 -> JMP
Pass 1 line 253, address = 0000:0127 -> STM M$[R1] R0
Pass 1 line 254, address = 0000:0128 -> ADD R1 R1 0x0001
Pass 1 line 255, address = 0000:012a -> ADD R4 0x0001 0x0000
Pass 1 line 256, address = 0000:012d -> STJ loop
Pass 1 line 257, address = 0000:012f -> JMP
Pass 1 line 260, address = 0000:0130 -> CAL dealWithID
Pass 1 line 261, address = 0000:0132 -> XOR R1 R1 R1
Pass 1 line 262, address = 0000:0133 -> XOR R4 R4 R4
Pass 1 line 263, address = 0000:0134 -> STJ loop
Pass 1 line 264, address = 0000:0136 -> JMP
Pass 1 line 266, address = 0000:0137 -> STJ .string_from_id
Pass 1 line 267, address = 0000:0139 -> JEQ R4 0x0001
Pass 1 line 269, address = 0000:013b -> STJ .string_from_num
Pass 1 line 270, address = 0000:013d -> JEQ R4 0x0002
Pass 1 line 272, address = 0000:013f -> STJ .string_from_sym
Pass 1 line 273, address = 0000:0141 -> JEQ R4 0x0003
Pass 1 line 276, address = 0000:0143 -> STJ .begin_string
Pass 1 line 277, address = 0000:0145 -> JMP
Pass 1 line 280, address = 0000:0146 -> CAL dealWithID
Pass 1 line 281, address = 0000:0148 -> XOR R1 R1 R1
Pass 1 line 282, address = 0000:0149 -> XOR R4 R4 R4
Pass 1 line 283, address = 0000:014a -> STJ .begin_string
Pass 1 line 284, address = 0000:014c -> JMP
Pass 1 line 287, address = 0000:014d -> CAL dealWithNum
Pass 1 line 288, address = 0000:014f -> XOR R2 R2 R2
Pass 1 line 289, address = 0000:0150 -> XOR R4 R4 R4
Pass 1 line 290, address = 0000:0151 -> STJ .begin_string
Pass 1 line 291, address = 0000:0153 -> JMP
Pass 1 line 294, address = 0000:0154 -> CAL handleSym
Pass 1 line 295, address = 0000:0156 -> XOR R3 R3 R3
Pass 1 line 296, address = 0000:0157 -> XOR R4 R4 R4
Pass 1 line 303, address = 0000:0158 -> ADD R4 0x0004 0x0000
Pass 1 line 304, address = 0000:015b -> ADD R1 0x0000 LEX_STR_PTR
Pass 1 line 306, address = 0000:0162 -> STJ loop
Pass 1 line 307, address = 0000:0164 -> JMP
Pass 1 line 309, address = 0000:0165 -> STJ NotNum
Pass 1 line 310, address = 0000:0167 -> JLT R0 0x0030
Pass 1 line 311, address = 0000:0169 -> JGT R0 0x0039
Pass 1 line 312, address = 0000:016b -> ADD R4 0x0002 0x0000
Pass 1 line 313, address = 0000:016e -> STM M$[R2] R0
Pass 1 line 314, address = 0000:016f -> ADD R2 R2 0x0001
Pass 1 line 315, address = 0000:0171 -> STJ loop
Pass 1 line 316, address = 0000:0173 -> JMP
Pass 1 line 319, address = 0000:0174 -> CAL dealWithNum
Pass 1 line 320, address = 0000:0176 -> XOR R2 R2 R2
Pass 1 line 321, address = 0000:0177 -> XOR R4 R4 R4
Pass 1 line 322, address = 0000:0178 -> STJ loop
Pass 1 line 323, address = 0000:017a -> JMP
Pass 1 line 326, address = 0000:017b -> ADD R4 0x0003 0x0000
Pass 1 line 327, address = 0000:017e -> STM M$[R3] R0
Pass 1 line 328, address = 0000:017f -> ADD R3 R3 0x0001
Pass 1 line 329, address = 0000:0181 -> ADD R5 LEX_SYM_PTR 0x0000
Pass 1 line 330, address = 0000:0188 -> SUB R5 R5 R3
Pass 1 line 331, address = 0000:0189 -> STJ dontReset
Pass 1 line 332, address = 0000:018b -> JLT R5 0x0002
Pass 1 line 333, address = 0000:018d -> CAL handleSym
Pass 1 line 334, address = 0000:018f -> XOR R3 R3 R3
Pass 1 line 335, address = 0000:0190 -> XOR R4 R4 R4
Pass 1 line 337, address = 0000:0191 -> STJ loop
Pass 1 line 338, address = 0000:0193 -> JMP
Pass 1 line 341, address = 0000:0194 ->     STJ StringEnd
Pass 1 line 342, address = 0000:0196 ->     JEQ R0 0x0022
Pass 1 line 344, address = 0000:0198 ->     STM M$[R1] R0
Pass 1 line 345, address = 0000:0199 ->     ADD R1 R1 0x0001
Pass 1 line 347, address = 0000:019b ->     STJ loop
Pass 1 line 348, address = 0000:019d ->     JMP
Pass 1 line 351, address = 0000:019e ->     CAL dealWithString
Pass 1 line 353, address = 0000:01a0 ->     XOR R1 R1 R1
Pass 1 line 354, address = 0000:01a1 ->     XOR R4 R4 R4
Pass 1 line 356, address = 0000:01a2 ->     STJ loop
Pass 1 line 357, address = 0000:01a4 ->     JMP
Pass 1 line 360, address = 0000:01a5 -> STJ letterMode
Pass 1 line 361, address = 0000:01a7 -> JEQ R4 0x0001
Pass 1 line 362, address = 0000:01a9 -> STJ numberMode
Pass 1 line 363, address = 0000:01ab -> JEQ R4 0x0002
Pass 1 line 364, address = 0000:01ad -> STJ SymMode
Pass 1 line 365, address = 0000:01af -> JEQ R4 0x0003
Pass 1 line 366, address = 0000:01b1 -> STJ StringMode
Pass 1 line 367, address = 0000:01b3 -> JEQ R4 0x0004
Pass 1 line 368, address = 0000:01b5 -> STJ loop
Pass 1 line 369, address = 0000:01b7 -> JMP
Pass 1 line 372, address = 0000:01b8 -> STJ .exit_flush_id
Pass 1 line 373, address = 0000:01ba -> JEQ R4 0x0001
Pass 1 line 374, address = 0000:01bc -> STJ .exit_flush_num
Pass 1 line 375, address = 0000:01be -> JEQ R4 0x0002
Pass 1 line 376, address = 0000:01c0 -> STJ .exit_flush_sym
Pass 1 line 377, address = 0000:01c2 -> JEQ R4 0x0003
Pass 1 line 378, address = 0000:01c4 -> STJ .exit_flush_string
Pass 1 line 379, address = 0000:01c6 -> JEQ R4 0x0004
Pass 1 line 380, address = 0000:01c8 -> STJ .exit_restore
Pass 1 line 381, address = 0000:01ca -> JMP
Pass 1 line 384, address = 0000:01cb -> CAL dealWithID
Pass 1 line 385, address = 0000:01cd -> STJ .exit_restore
Pass 1 line 386, address = 0000:01cf -> JMP
Pass 1 line 389, address = 0000:01d0 -> CAL dealWithNum
Pass 1 line 390, address = 0000:01d2 -> STJ .exit_restore
Pass 1 line 391, address = 0000:01d4 -> JMP
Pass 1 line 394, address = 0000:01d5 -> CAL handleSym
Pass 1 line 395, address = 0000:01d7 -> STJ .exit_restore
Pass 1 line 396, address = 0000:01d9 -> JMP
Pass 1 line 398, address = 0000:01da ->     CAL trigger_syntax_error
Pass 1 line 399, address = 0000:01dc ->     STJ .exit_restore
Pass 1 line 400, address = 0000:01de ->     JMP
Pass 1 line 402, address = 0000:01df -> LDM R0 M$[Scratch0]
Pass 1 line 403, address = 0000:01e5 -> LDM R1 M$[Scratch1]
Pass 1 line 404, address = 0000:01eb -> LDM R2 M$[Scratch2]
Pass 1 line 405, address = 0000:01f1 -> LDM R3 M$[Scratch3]
Pass 1 line 406, address = 0000:01f7 -> LDM R4 M$[Scratch4]
Pass 1 line 407, address = 0000:01fd -> RET
Pass 1 line 412, address = 0000:01fe -> STM M$[Scratch5] R5
Pass 1 line 413, address = 0000:0204 -> STM M$[Scratch6] R6
Pass 1 line 414, address = 0000:020a -> STM M$[Scratch7] R7
Pass 1 line 415, address = 0000:0210 -> STM M$[Scratch3] R3
Pass 1 line 416, address = 0000:0216 -> STM M$[Scratch2] R2
Pass 1 line 417, address = 0000:021c -> STM M$[Scratch4] R4
Pass 1 line 418, address = 0000:0222 -> STM M$[Scratch1] R1
Pass 1 line 419, address = 0000:0228 -> STM M$[Scratch0] R0
Pass 1 line 420, address = 0000:022e -> STJ .empty_id
Pass 1 line 421, address = 0000:0230 -> JEQ R1 0x0000
Pass 1 line 423, address = 0000:0232 -> XOR R6 R6 R6
Pass 1 line 424, address = 0000:0233 -> ADD R5 0x0000 0x1505
Pass 1 line 425, address = 0000:0236 -> XOR R3 R3 R3
Pass 1 line 427, address = 0000:0237 -> ADD R7 0x0000 LEX_ID_PTR
Pass 1 line 428, address = 0000:023e -> ADD R7 R7 R3
Pass 1 line 429, address = 0000:023f -> LDM R7 M$[R7]
Pass 1 line 433, address = 0000:0240 -> STJ .not_upper
Pass 1 line 434, address = 0000:0242 -> JLT R7 0x0041
Pass 1 line 435, address = 0000:0244 -> JGT R7 0x005A
Pass 1 line 436, address = 0000:0246 -> ADD R7 R7 0x0020
Pass 1 line 440, address = 0000:0248 -> EAM.SET 0x07FF
Pass 1 line 441, address = 0000:024a -> STM M$[0xFFFD] R5
Pass 1 line 442, address = 0000:024c -> STM M$[0xFFFC] 0x0021
Pass 1 line 443, address = 0000:024f -> LDM R5 M$[0xFFFA]
Pass 1 line 444, address = 0000:0251 -> LDM R4 M$[0xFFFB]
Pass 1 line 445, address = 0000:0253 -> STM M$[0xFFEC] R5
Pass 1 line 446, address = 0000:0255 -> STM M$[0xFFED] R4
Pass 1 line 447, address = 0000:0257 -> STM M$[0xFFFD] R6
Pass 1 line 448, address = 0000:0259 -> STM M$[0xFFFC] 0x0000
Pass 1 line 449, address = 0000:025c -> LDM R6 M$[0xFFFB]
Pass 1 line 450, address = 0000:025e -> LDM R0 M$[0xFFFA]
Pass 1 line 451, address = 0000:0260 -> STM M$[0xFFEA] R0
Pass 1 line 452, address = 0000:0262 -> STM M$[0xFFEB] R6
Pass 1 line 453, address = 0000:0264 -> STM M$[0xFFE9] 0x0000
Pass 1 line 454, address = 0000:0267 -> LDM R5 M$[0xFFE8]
Pass 1 line 455, address = 0000:0269 -> LDM R6 M$[0xFFE7]
Pass 1 line 456, address = 0000:026b -> EAM.SET 0x0000
Pass 1 line 459, address = 0000:026d -> ADD R5 R5 R7
Pass 1 line 460, address = 0000:026e -> STJ .no_hash_carry
Pass 1 line 461, address = 0000:0270 -> JGE R5 R7
Pass 1 line 462, address = 0000:0271 -> ADD R6 R6 0x0001
Pass 1 line 465, address = 0000:0273 -> ADD R3 R3 0x0001
Pass 1 line 466, address = 0000:0275 -> STJ .hash_32bit_loop
Pass 1 line 467, address = 0000:0277 -> JNE R3 R1
Pass 1 line 470, address = 0000:0278 -> LDM R7 M$[token_stream_ptr]
Pass 1 line 471, address = 0000:027e -> ADD R4 0x1000 R1
Pass 1 line 472, address = 0000:0280 -> STM M$[R7] R4
Pass 1 line 473, address = 0000:0281 -> ADD R7 R7 0x0001
Pass 1 line 474, address = 0000:0283 -> STM M$[R7] R6
Pass 1 line 475, address = 0000:0284 -> ADD R7 R7 0x0001
Pass 1 line 476, address = 0000:0286 -> STM M$[R7] R5
Pass 1 line 477, address = 0000:0287 -> ADD R7 R7 0x0001
Pass 1 line 478, address = 0000:0289 -> STM M$[token_stream_ptr] R7
Pass 1 line 481, address = 0000:028f -> LDM R0 M$[Scratch0]
Pass 1 line 482, address = 0000:0295 -> LDM R1 M$[Scratch1]
Pass 1 line 483, address = 0000:029b -> LDM R2 M$[Scratch2]
Pass 1 line 484, address = 0000:02a1 -> LDM R3 M$[Scratch3]
Pass 1 line 485, address = 0000:02a7 -> LDM R4 M$[Scratch4]
Pass 1 line 486, address = 0000:02ad -> LDM R5 M$[Scratch5]
Pass 1 line 487, address = 0000:02b3 -> LDM R6 M$[Scratch6]
Pass 1 line 488, address = 0000:02b9 -> LDM R7 M$[Scratch7]
Pass 1 line 489, address = 0000:02bf -> RET
Pass 1 line 492, address = 0000:02c0 -> STM M$[Scratch5] R5
Pass 1 line 493, address = 0000:02c6 -> STM M$[Scratch6] R6
Pass 1 line 494, address = 0000:02cc -> STM M$[Scratch7] R7
Pass 1 line 495, address = 0000:02d2 -> STM M$[Scratch3] R3
Pass 1 line 496, address = 0000:02d8 -> STM M$[Scratch2] R2
Pass 1 line 497, address = 0000:02de -> STM M$[Scratch4] R4
Pass 1 line 499, address = 0000:02e4 -> STJ .empty_num
Pass 1 line 500, address = 0000:02e6 -> JEQ R2 0x0000
Pass 1 line 502, address = 0000:02e8 -> XOR R5 R5 R5
Pass 1 line 503, address = 0000:02e9 -> XOR R6 R6 R6
Pass 1 line 504, address = 0000:02ea -> XOR R3 R3 R3
Pass 1 line 507, address = 0000:02eb -> ADD R7 0x0000 LEX_NUM_PTR
Pass 1 line 508, address = 0000:02f2 -> ADD R7 R7 R3
Pass 1 line 509, address = 0000:02f3 -> LDM R7 M$[R7]
Pass 1 line 510, address = 0000:02f4 -> SUB R7 R7 0x0030
Pass 1 line 513, address = 0000:02f6 -> EAM.SET 0x07FF
Pass 1 line 514, address = 0000:02f8 -> STM M$[0xFFFD] R5
Pass 1 line 515, address = 0000:02fa -> STM M$[0xFFFC] 0x000A
Pass 1 line 516, address = 0000:02fd -> LDM R5 M$[0xFFFA]
Pass 1 line 517, address = 0000:02ff -> LDM R4 M$[0xFFFB]
Pass 1 line 518, address = 0000:0301 -> STM M$[0xFFEC] R5
Pass 1 line 519, address = 0000:0303 -> STM M$[0xFFED] R4
Pass 1 line 521, address = 0000:0305 -> STM M$[0xFFFD] R6
Pass 1 line 522, address = 0000:0307 -> STM M$[0xFFFC] 0x0000
Pass 1 line 523, address = 0000:030a -> LDM R6 M$[0xFFFB]
Pass 1 line 524, address = 0000:030c -> LDM R0 M$[0xFFFA]
Pass 1 line 525, address = 0000:030e -> STM M$[0xFFEA] R0
Pass 1 line 526, address = 0000:0310 -> STM M$[0xFFEB] R6
Pass 1 line 528, address = 0000:0312 -> STM M$[0xFFE9] 0x0000
Pass 1 line 529, address = 0000:0315 -> LDM R5 M$[0xFFE8]
Pass 1 line 530, address = 0000:0317 -> LDM R6 M$[0xFFE7]
Pass 1 line 531, address = 0000:0319 -> EAM.SET 0x0000
Pass 1 line 533, address = 0000:031b -> ADD R5 R5 R7
Pass 1 line 534, address = 0000:031c -> STJ .no_carry
Pass 1 line 535, address = 0000:031e -> JGE R5 R7
Pass 1 line 536, address = 0000:031f -> ADD R6 R6 0x0001
Pass 1 line 539, address = 0000:0321 -> ADD R3 R3 0x0001
Pass 1 line 540, address = 0000:0323 -> STJ .convert_32bit_loop
Pass 1 line 541, address = 0000:0325 -> JNE R3 R2
Pass 1 line 544, address = 0000:0326 -> LDM R7 M$[token_stream_ptr]
Pass 1 line 545, address = 0000:032c -> ADD R4 0x2000 R2
Pass 1 line 546, address = 0000:032e -> CAL EmitWordR4
Pass 1 line 547, address = 0000:0330 -> CAL EmitWordR6
Pass 1 line 548, address = 0000:0332 -> CAL EmitWordR5
Pass 1 line 551, address = 0000:0334 -> LDM R2 M$[Scratch2]
Pass 1 line 552, address = 0000:033a -> LDM R3 M$[Scratch3]
Pass 1 line 553, address = 0000:0340 -> LDM R4 M$[Scratch4]
Pass 1 line 554, address = 0000:0346 -> LDM R5 M$[Scratch5]
Pass 1 line 555, address = 0000:034c -> LDM R6 M$[Scratch6]
Pass 1 line 556, address = 0000:0352 -> LDM R7 M$[Scratch7]
Pass 1 line 557, address = 0000:0358 -> RET
Pass 1 line 560, address = 0000:0359 -> STM M$[Scratch5] R5
Pass 1 line 561, address = 0000:035f -> STM M$[Scratch6] R6
Pass 1 line 562, address = 0000:0365 -> STM M$[Scratch7] R7
Pass 1 line 563, address = 0000:036b -> STM M$[Scratch3] R3
Pass 1 line 564, address = 0000:0371 -> STM M$[Scratch2] R2
Pass 1 line 565, address = 0000:0377 -> STM M$[Scratch4] R4
Pass 1 line 567, address = 0000:037d -> STJ .empty_sym
Pass 1 line 568, address = 0000:037f -> JEQ R3 0x0000
Pass 1 line 570, address = 0000:0381 -> LDM R5 M$[LEX_SYM_PTR]
Pass 1 line 571, address = 0000:0387 -> ADD R6 0x3000 R5
Pass 1 line 572, address = 0000:0389 -> CAL EmitWordR6
Pass 1 line 575, address = 0000:038b -> LDM R2 M$[Scratch2]
Pass 1 line 576, address = 0000:0391 -> LDM R3 M$[Scratch3]
Pass 1 line 577, address = 0000:0397 -> LDM R4 M$[Scratch4]
Pass 1 line 578, address = 0000:039d -> LDM R5 M$[Scratch5]
Pass 1 line 579, address = 0000:03a3 -> LDM R6 M$[Scratch6]
Pass 1 line 580, address = 0000:03a9 -> LDM R7 M$[Scratch7]
Pass 1 line 581, address = 0000:03af -> RET
Pass 1 line 583, address = 0000:03b0 ->     STM M$[Scratch0] R0
Pass 1 line 584, address = 0000:03b6 ->     STM M$[Scratch1] R1
Pass 1 line 585, address = 0000:03bc ->     STM M$[Scratch2] R2
Pass 1 line 586, address = 0000:03c2 ->     STM M$[Scratch3] R3
Pass 1 line 587, address = 0000:03c8 ->     STM M$[Scratch4] R4
Pass 1 line 588, address = 0000:03ce ->     STM M$[Scratch5] R5
Pass 1 line 589, address = 0000:03d4 ->     STM M$[Scratch6] R6
Pass 1 line 590, address = 0000:03da ->     STM M$[Scratch7] R7
Pass 1 line 594, address = 0000:03e0 ->     ADD R2 0x0000 LEX_STR_PTR
Pass 1 line 595, address = 0000:03e7 ->     SUB R2 R1 R2
Pass 1 line 599, address = 0000:03e8 ->     ADD R4 0x4000 R2
Pass 1 line 600, address = 0000:03ea ->     CAL EmitWordR4
Pass 1 line 603, address = 0000:03ec ->     ADD R3 0x0000 LEX_STR_PTR
Pass 1 line 606, address = 0000:03f3 ->     STJ .string_emit_done
Pass 1 line 607, address = 0000:03f5 ->     JGE R3 R1
Pass 1 line 609, address = 0000:03f6 ->     LDM R0 M$[R3]
Pass 1 line 610, address = 0000:03f7 ->     CAL EmitWordR0
Pass 1 line 612, address = 0000:03f9 ->     ADD R3 R3 0x0001
Pass 1 line 614, address = 0000:03fb ->     STJ .string_emit_loop
Pass 1 line 615, address = 0000:03fd ->     JMP
Pass 1 line 619, address = 0000:03fe ->     LDM R0 M$[Scratch0]
Pass 1 line 620, address = 0000:0404 ->     LDM R1 M$[Scratch1]
Pass 1 line 621, address = 0000:040a ->     LDM R2 M$[Scratch2]
Pass 1 line 622, address = 0000:0410 ->     LDM R3 M$[Scratch3]
Pass 1 line 623, address = 0000:0416 ->     LDM R4 M$[Scratch4]
Pass 1 line 624, address = 0000:041c ->     LDM R5 M$[Scratch5]
Pass 1 line 625, address = 0000:0422 ->     LDM R6 M$[Scratch6]
Pass 1 line 626, address = 0000:0428 ->     LDM R7 M$[Scratch7]
Pass 1 line 628, address = 0000:042e ->     RET
Pass 1 line 630, address = 0000:042f ->     STM M$[scratch7] R7
Pass 1 line 631, address = 0000:0431 ->     STM M$[scratch0] R0
Pass 1 line 633, address = 0000:0433 ->     LDM R7 M$[token_stream_ptr]
Pass 1 line 634, address = 0000:0439 ->     STM M$[R7] R0
Pass 1 line 636, address = 0000:043a ->     ADD R7 R7 0x0001
Pass 1 line 637, address = 0000:043c ->     STM M$[token_stream_ptr] R7
Pass 1 line 639, address = 0000:0442 ->     LDM R7 M$[scratch7]
Pass 1 line 640, address = 0000:0444 ->     LDM R0 M$[scratch0]
Pass 1 line 642, address = 0000:0446 ->     RET
Pass 1 line 645, address = 0000:0447 -> STM M$[scratch7] R7
Pass 1 line 646, address = 0000:0449 -> STM M$[scratch6] R6
Pass 1 line 647, address = 0000:044b -> LDM R7 M$[token_stream_ptr]
Pass 1 line 648, address = 0000:0451 -> STM M$[R7] R6
Pass 1 line 649, address = 0000:0452 -> ADD R7 R7 0x0001
Pass 1 line 650, address = 0000:0454 -> STM M$[token_stream_ptr] R7
Pass 1 line 651, address = 0000:045a -> LDM R7 M$[scratch7]
Pass 1 line 652, address = 0000:045c -> LDM R6 M$[scratch6]
Pass 1 line 653, address = 0000:045e -> RET
Pass 1 line 656, address = 0000:045f -> STM M$[scratch7] R7
Pass 1 line 657, address = 0000:0461 -> STM M$[scratch5] R5
Pass 1 line 658, address = 0000:0463 -> LDM R7 M$[token_stream_ptr]
Pass 1 line 659, address = 0000:0469 -> STM M$[R7] R5
Pass 1 line 660, address = 0000:046a -> ADD R7 R7 0x0001
Pass 1 line 661, address = 0000:046c -> STM M$[token_stream_ptr] R7
Pass 1 line 662, address = 0000:0472 -> LDM R7 M$[scratch7]
Pass 1 line 663, address = 0000:0474 -> LDM R5 M$[scratch5]
Pass 1 line 664, address = 0000:0476 -> RET
Pass 1 line 667, address = 0000:0477 -> STM M$[scratch7] R7
Pass 1 line 668, address = 0000:0479 -> STM M$[scratch4] R4
Pass 1 line 669, address = 0000:047b -> LDM R7 M$[token_stream_ptr]
Pass 1 line 670, address = 0000:0481 -> STM M$[R7] R4
Pass 1 line 671, address = 0000:0482 -> ADD R7 R7 0x0001
Pass 1 line 672, address = 0000:0484 -> STM M$[token_stream_ptr] R7
Pass 1 line 673, address = 0000:048a -> LDM R7 M$[scratch7]
Pass 1 line 674, address = 0000:048c -> LDM R4 M$[scratch4]
Pass 1 line 675, address = 0000:048e -> RET
Pass 1 line 681, address = 0000:048f -> LDM R5 M$[R6]
Pass 1 line 682, address = 0000:0490 -> STJ .end_of_stream
Pass 1 line 683, address = 0000:0492 -> JEQ R5 0x0000
Pass 1 line 685, address = 0000:0494 -> AND R5 R5 0xF000
Pass 1 line 687, address = 0000:0496 -> STJ .parse_symbol
Pass 1 line 688, address = 0000:0498 -> JEQ R5 0x3000
Pass 1 line 689, address = 0000:049a -> STJ .parse_identifier
Pass 1 line 690, address = 0000:049c -> JEQ R5 0x1000
Pass 1 line 691, address = 0000:049e -> STJ .parse_number
Pass 1 line 692, address = 0000:04a0 -> JEQ R5 0x2000
Pass 1 line 693, address = 0000:04a2 -> STJ .parse_string
Pass 1 line 694, address = 0000:04a4 -> JEQ R5 0x4000
Pass 1 line 695, address = 0000:04a6 -> RET
Pass 1 line 698, address = 0000:04a7 -> LDM R4 M$[R6]
Pass 1 line 699, address = 0000:04a8 -> AND R4 R4 0x0FFF
Pass 1 line 700, address = 0000:04aa -> ADD R6 R6 0x0001
Pass 1 line 701, address = 0000:04ac -> RET
Pass 1 line 704, address = 0000:04ad -> ADD R6 R6 0x0001
Pass 1 line 705, address = 0000:04af -> LDM R2 M$[R6]
Pass 1 line 706, address = 0000:04b0 -> ADD R6 R6 0x0001
Pass 1 line 707, address = 0000:04b2 -> LDM R4 M$[R6]
Pass 1 line 708, address = 0000:04b3 -> ADD R6 R6 0x0001
Pass 1 line 709, address = 0000:04b5 -> RET
Pass 1 line 711, address = 0000:04b6 ->     ADD R6 R6 0x0001
Pass 1 line 712, address = 0000:04b8 ->     LDM R4 M$[R6]
Pass 1 line 714, address = 0000:04b9 ->     ADD R6 R6 0x0001
Pass 1 line 715, address = 0000:04bb ->     ADD R7 R6 0x0000
Pass 1 line 718, address = 0000:04bd ->     ADD R6 R6 R4
Pass 1 line 720, address = 0000:04be ->     RET
Pass 1 line 722, address = 0000:04bf -> ADD R6 R6 0x0001
Pass 1 line 723, address = 0000:04c1 -> LDM R4 M$[R6]
Pass 1 line 724, address = 0000:04c2 -> ADD R6 R6 0x0001
Pass 1 line 725, address = 0000:04c4 -> LDM R3 M$[R6]
Pass 1 line 726, address = 0000:04c5 -> ADD R6 R6 0x0001
Pass 1 line 727, address = 0000:04c7 -> RET
Pass 1 line 730, address = 0000:04c8 -> XOR R5 R5 R5
Pass 1 line 731, address = 0000:04c9 -> XOR R4 R4 R4
Pass 1 line 732, address = 0000:04ca -> RET
Pass 1 line 735, address = 0000:04cb -> ADD R6 0x0000 TOKEN_ARRAY_START
Pass 1 line 736, address = 0000:04ce -> CAL advanceToken
Pass 1 line 739, address = 0000:04d0 -> STJ parser_success
Pass 1 line 740, address = 0000:04d2 -> JEQ R5 0x0000
Pass 1 line 742, address = 0000:04d4 -> CAL parser_statement_dispatcher
Pass 1 line 743, address = 0000:04d6 -> STJ parser_main_loop
Pass 1 line 744, address = 0000:04d8 -> JMP
Pass 1 line 747, address = 0000:04d9 -> STJ .match_id
Pass 1 line 748, address = 0000:04db -> JEQ R5 0x1000
Pass 1 line 749, address = 0000:04dd -> STJ .match_sym
Pass 1 line 750, address = 0000:04df -> JEQ R5 0x3000
Pass 1 line 751, address = 0000:04e1 -> CAL trigger_syntax_error
Pass 1 line 752, address = 0000:04e3 -> STJ parser_fail
Pass 1 line 753, address = 0000:04e5 -> JMP
Pass 1 line 756, address = 0000:04e6 ->  STJ .not_if
Pass 1 line 757, address = 0000:04e8 ->     JNE R2 HASH_IF_HIGH
Pass 1 line 759, address = 0000:04ea ->     STJ .not_if
Pass 1 line 760, address = 0000:04ec ->     JNE R4 HASH_IF_LOW
Pass 1 line 762, address = 0000:04ee ->     CAL compile_if_statement
Pass 1 line 763, address = 0000:04f0 ->     RET
Pass 1 line 765, address = 0000:04f1 ->  STJ .not_while
Pass 1 line 766, address = 0000:04f3 ->     JNE R2 HASH_WHILE_HIGH
Pass 1 line 768, address = 0000:04f5 ->     STJ .not_while
Pass 1 line 769, address = 0000:04f7 ->     JNE R4 HASH_WHILE_LOW
Pass 1 line 771, address = 0000:04f9 ->     CAL compile_while_loop
Pass 1 line 772, address = 0000:04fb ->     RET
Pass 1 line 776, address = 0000:04fc ->  STJ .not_for_loop
Pass 1 line 777, address = 0000:04fe ->     JNE R2 HASH_FOR_HIGH
Pass 1 line 779, address = 0000:0500 ->     STJ .not_for_loop
Pass 1 line 780, address = 0000:0502 ->     JNE R4 HASH_FOR_LOW
Pass 1 line 782, address = 0000:0504 ->     CAL compile_for_loop
Pass 1 line 783, address = 0000:0506 ->     RET
Pass 1 line 786, address = 0000:0507 -> STJ .not_func_declaration
Pass 1 line 787, address = 0000:0509 ->     JNE R2 HASH_FUNC_HIGH
Pass 1 line 789, address = 0000:050b ->     STJ .not_func_declaration
Pass 1 line 790, address = 0000:050d ->     JNE R4 HASH_FUNC_LOW
Pass 1 line 792, address = 0000:050f ->     CAL parse_function_declaration
Pass 1 line 793, address = 0000:0511 ->     RET
Pass 1 line 806, address = 0000:0512 ->     ADD R1 R2 0x0000
Pass 1 line 807, address = 0000:0514 ->     ADD R0 R4 0x0000
Pass 1 line 809, address = 0000:0516 ->     CAL check_if_function_exists
Pass 1 line 811, address = 0000:0518 ->     STJ .not_a_function_call
Pass 1 line 812, address = 0000:051a ->     JEQ R3 0x0000
Pass 1 line 814, address = 0000:051c ->     CAL compile_function_call
Pass 1 line 815, address = 0000:051e ->     RET
Pass 1 line 824, address = 0000:051f ->     STJ .not_print
Pass 1 line 825, address = 0000:0521 ->     JNE R2 HASH_PRINT_HIGH
Pass 1 line 827, address = 0000:0523 ->     STJ .not_print
Pass 1 line 828, address = 0000:0525 ->     JNE R4 HASH_PRINT_LOW
Pass 1 line 830, address = 0000:0527 ->     CAL compile_print_statement
Pass 1 line 831, address = 0000:0529 ->     RET
Pass 1 line 840, address = 0000:052a ->     CAL compile_assignment
Pass 1 line 841, address = 0000:052c ->     RET
Pass 1 line 846, address = 0000:052d ->     CAL trigger_syntax_error
Pass 1 line 847, address = 0000:052f ->     STJ parser_fail
Pass 1 line 848, address = 0000:0531 ->     JMP
Pass 1 line 850, address = 0000:0532 -> ADD R0 0x0055 0x0000
Pass 1 line 851, address = 0000:0535 -> RET
Pass 1 line 866, address = 0000:0536 ->     CAL advanceToken
Pass 1 line 869, address = 0000:0538 ->     STJ .emit_string_print
Pass 1 line 870, address = 0000:053a ->     JEQ R5 0x4000
Pass 1 line 873, address = 0000:053c ->     STJ .print_syntax_error
Pass 1 line 874, address = 0000:053e ->     JNE R5 0x1000
Pass 1 line 876, address = 0000:0540 ->     ADD R1 R4 0x0000
Pass 1 line 877, address = 0000:0542 ->     CAL get_variable_address
Pass 1 line 878, address = 0000:0544 ->     STM M$[Print_Target_Addr] R3
Pass 1 line 882, address = 0000:054a ->     ADD R1 0x0009 0x0000
Pass 1 line 883, address = 0000:054d ->     ADD R2 0x00004 0x0000
Pass 1 line 884, address = 0000:0550 ->     XOR R3 R3 R3
Pass 1 line 885, address = 0000:0551 ->     XOR R4 R4 R4
Pass 1 line 886, address = 0000:0552 ->     XOR R5 R5 R5
Pass 1 line 887, address = 0000:0553 ->     CAL pack_and_emit_instruction
Pass 1 line 888, address = 0000:0555 ->     LDM R1 M$[Print_Target_Addr]
Pass 1 line 889, address = 0000:055b ->     CAL emit_word
Pass 1 line 893, address = 0000:055d ->     ADD R1 0x000D 0x0000
Pass 1 line 894, address = 0000:0560 ->     XOR R2 R2 R2
Pass 1 line 895, address = 0000:0561 ->     XOR R3 R3 R3
Pass 1 line 896, address = 0000:0562 ->     XOR R4 R4 R4
Pass 1 line 897, address = 0000:0563 ->     XOR R5 R5 R5
Pass 1 line 898, address = 0000:0564 ->     CAL pack_and_emit_instruction
Pass 1 line 899, address = 0000:0566 ->     ADD R1 0x0000 print_string_hardware
Pass 1 line 900, address = 0000:0569 ->     CAL emit_word
Pass 1 line 902, address = 0000:056b ->     STJ .print_clean_exit
Pass 1 line 903, address = 0000:056d ->     JMP
Pass 1 line 907, address = 0000:056e ->     ADD R4 R3 0x0000
Pass 1 line 910, address = 0000:0570 ->     ADD R1 13 0x0000
Pass 1 line 911, address = 0000:0573 ->     XOR R2 R2 R2
Pass 1 line 912, address = 0000:0574 ->     XOR R3 R3 R3
Pass 1 line 913, address = 0000:0575 ->     XOR R4 R4 R4
Pass 1 line 914, address = 0000:0576 ->     XOR R5 R5 R5
Pass 1 line 915, address = 0000:0577 ->     CAL pack_and_emit_instruction
Pass 1 line 916, address = 0000:0579 ->     ADD R1 0x0000 print_string_hardware
Pass 1 line 917, address = 0000:057c ->     CAL emit_word
Pass 1 line 920, address = 0000:057e ->     CAL advanceToken
Pass 1 line 921, address = 0000:0580 ->     CAL advanceToken
Pass 1 line 922, address = 0000:0582 ->     RET
Pass 1 line 925, address = 0000:0583 ->     CAL trigger_syntax_error
Pass 1 line 926, address = 0000:0585 ->     STJ parser_fail
Pass 1 line 927, address = 0000:0587 ->     JMP
Pass 1 line 933, address = 0000:0588 -> CAL advanceToken
Pass 1 line 934, address = 0000:058a -> STJ .if_syntax_error
Pass 1 line 935, address = 0000:058c -> JNE R5 0x3000
Pass 1 line 936, address = 0000:058e -> JNE R4 0x0028
Pass 1 line 937, address = 0000:0590 -> CAL advanceToken
Pass 1 line 939, address = 0000:0592 -> CAL compile_expression
Pass 1 line 941, address = 0000:0594 -> STJ .if_syntax_error
Pass 1 line 942, address = 0000:0596 -> JNE R5 0x3000
Pass 1 line 943, address = 0000:0598 -> JNE R4 0x0029
Pass 1 line 944, address = 0000:059a -> CAL advanceToken
Pass 1 line 951, address = 0000:059c -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 952, address = 0000:05a2 -> STM M$[If_Placeholder_Address] R7
Pass 1 line 955, address = 0000:05a8 -> ADD R1 12 0x0000
Pass 1 line 956, address = 0000:05ab -> ADD R2 R5 0x0000
Pass 1 line 957, address = 0000:05ad -> XOR R3 R3 R3
Pass 1 line 958, address = 0000:05ae -> XOR R4 R4 R4
Pass 1 line 959, address = 0000:05af -> XOR R5 R5 R5
Pass 1 line 960, address = 0000:05b0 -> CAL pack_and_emit_instruction
Pass 1 line 962, address = 0000:05b2 -> CAL parse_code_block
Pass 1 line 965, address = 0000:05b4 -> LDM R1 M$[If_Placeholder_Address]
Pass 1 line 966, address = 0000:05ba -> LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 967, address = 0000:05c0 -> CAL backpatch_jump
Pass 1 line 968, address = 0000:05c2 -> RET
Pass 1 line 971, address = 0000:05c3 -> CAL trigger_syntax_error
Pass 1 line 972, address = 0000:05c5 -> STJ parser_fail
Pass 1 line 973, address = 0000:05c7 -> JMP
Pass 1 line 979, address = 0000:05c8 -> CAL advanceToken
Pass 1 line 980, address = 0000:05ca -> STJ .while_syntax_error
Pass 1 line 981, address = 0000:05cc -> JNE R5 0x3000
Pass 1 line 982, address = 0000:05ce -> JNE R4 0x0028
Pass 1 line 983, address = 0000:05d0 -> CAL advanceToken
Pass 1 line 986, address = 0000:05d2 -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 987, address = 0000:05d8 -> STM M$[Loop_Start_Anchor] R7
Pass 1 line 989, address = 0000:05de -> CAL compile_expression
Pass 1 line 991, address = 0000:05e0 -> STJ .while_syntax_error
Pass 1 line 992, address = 0000:05e2 -> JNE R5 0x3000
Pass 1 line 993, address = 0000:05e4 -> JNE R4 0x0029
Pass 1 line 994, address = 0000:05e6 -> CAL advanceToken
Pass 1 line 999, address = 0000:05e8 -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1000, address = 0000:05ee -> STM M$[Loop_Exit_Placeholder] R7
Pass 1 line 1003, address = 0000:05f4 -> ADD R1 12 0x0000
Pass 1 line 1004, address = 0000:05f7 -> ADD R2 R5 0x0000
Pass 1 line 1005, address = 0000:05f9 -> XOR R3 R3 R3
Pass 1 line 1006, address = 0000:05fa -> XOR R4 R4 R4
Pass 1 line 1007, address = 0000:05fb -> XOR R5 R5 R5
Pass 1 line 1008, address = 0000:05fc -> CAL pack_and_emit_instruction
Pass 1 line 1010, address = 0000:05fe -> CAL parse_code_block
Pass 1 line 1013, address = 0000:0600 -> ADD R1 12 0x0000
Pass 1 line 1014, address = 0000:0603 -> XOR R2 R2 R2
Pass 1 line 1015, address = 0000:0604 -> XOR R3 R3 R3
Pass 1 line 1016, address = 0000:0605 -> XOR R4 R4 R4
Pass 1 line 1017, address = 0000:0606 -> XOR R5 R5 R5
Pass 1 line 1018, address = 0000:0607 -> CAL pack_and_emit_instruction
Pass 1 line 1020, address = 0000:0609 -> LDM R1 M$[COMPILED_BINARY_BASE]
Pass 1 line 1021, address = 0000:060f -> SUB R1 R1 0x0001
Pass 1 line 1022, address = 0000:0611 -> LDM R2 M$[Loop_Start_Anchor]
Pass 1 line 1023, address = 0000:0617 -> CAL backpatch_jump
Pass 1 line 1026, address = 0000:0619 -> LDM R1 M$[Loop_Exit_Placeholder]
Pass 1 line 1027, address = 0000:061f -> LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1028, address = 0000:0625 -> CAL backpatch_jump
Pass 1 line 1029, address = 0000:0627 -> RET
Pass 1 line 1032, address = 0000:0628 -> CAL trigger_syntax_error
Pass 1 line 1033, address = 0000:062a -> STJ parser_fail
Pass 1 line 1034, address = 0000:062c -> JMP
Pass 1 line 1040, address = 0000:062d -> ADD R1 R4 0x0000
Pass 1 line 1041, address = 0000:062f -> CAL get_variable_address
Pass 1 line 1042, address = 0000:0631 -> STM M$[Target_Var_Address] R3
Pass 1 line 1044, address = 0000:0637 -> CAL advanceToken
Pass 1 line 1045, address = 0000:0639 -> CAL advanceToken
Pass 1 line 1046, address = 0000:063b -> CAL compile_expression
Pass 1 line 1056, address = 0000:063d -> LDM R3 M$[Target_Var_Address]
Pass 1 line 1057, address = 0000:0643 -> ADD R1 0x000A 0x0000
Pass 1 line 1058, address = 0000:0646 -> XOR R2 R2 R2
Pass 1 line 1059, address = 0000:0647 -> XOR R3 R3 R3
Pass 1 line 1060, address = 0000:0648 -> ADD R4 R5 0x0000
Pass 1 line 1061, address = 0000:064a -> ADD R5 0x0080 0x0000
Pass 1 line 1062, address = 0000:064d -> CAL pack_and_emit_instruction
Pass 1 line 1063, address = 0000:064f -> LDM R1 M$[Target_Var_Address]
Pass 1 line 1064, address = 0000:0655 -> CAL emit_word
Pass 1 line 1065, address = 0000:0657 -> CAL free_register
Pass 1 line 1066, address = 0000:0659 -> CAL advanceToken
Pass 1 line 1067, address = 0000:065b -> RET
Pass 1 line 1073, address = 0000:065c -> CAL advanceToken
Pass 1 line 1074, address = 0000:065e -> ADD R1 R4 0x0000
Pass 1 line 1075, address = 0000:0660 -> STM M$[For_Var_Backup] R1
Pass 1 line 1077, address = 0000:0666 -> CAL advanceToken
Pass 1 line 1078, address = 0000:0668 -> CAL advanceToken
Pass 1 line 1079, address = 0000:066a -> CAL compile_expression
Pass 1 line 1083, address = 0000:066c -> LDM R1 M$[For_Var_Backup]
Pass 1 line 1084, address = 0000:0672 -> CAL get_variable_address
Pass 1 line 1085, address = 0000:0674 -> STM M$[Target_Var_Address] R3
Pass 1 line 1086, address = 0000:067a -> ADD R1 0x000A 0x0000
Pass 1 line 1087, address = 0000:067d -> XOR R2 R2 R2
Pass 1 line 1088, address = 0000:067e -> XOR R3 R3 R3
Pass 1 line 1089, address = 0000:067f -> ADD R4 R5 0x0000
Pass 1 line 1090, address = 0000:0681 -> ADD R5 0x0080 0x0000
Pass 1 line 1091, address = 0000:0684 -> CAL pack_and_emit_instruction
Pass 1 line 1092, address = 0000:0686 -> LDM R1 M$[Target_Var_Address]
Pass 1 line 1093, address = 0000:068c -> CAL emit_word
Pass 1 line 1094, address = 0000:068e -> CAL free_register
Pass 1 line 1095, address = 0000:0690 -> CAL advanceToken
Pass 1 line 1098, address = 0000:0692 -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1099, address = 0000:0698 -> STM M$[For_Condition_Anchor] R7
Pass 1 line 1101, address = 0000:069e -> CAL compile_expression
Pass 1 line 1104, address = 0000:06a0 -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1105, address = 0000:06a6 -> STM M$[For_Exit_Placeholder] R7
Pass 1 line 1106, address = 0000:06ac -> ADD R1 12 0x0000
Pass 1 line 1107, address = 0000:06af -> XOR R2 R2 R2
Pass 1 line 1108, address = 0000:06b0 -> XOR R3 R3 R3
Pass 1 line 1109, address = 0000:06b1 -> XOR R4 R4 R4
Pass 1 line 1110, address = 0000:06b2 -> XOR R5 R5 R5
Pass 1 line 1111, address = 0000:06b3 -> CAL pack_and_emit_instruction
Pass 1 line 1113, address = 0000:06b5 -> CAL parse_code_block
Pass 1 line 1119, address = 0000:06b7 -> LDM R1 M$[For_Var_Backup]
Pass 1 line 1120, address = 0000:06bd -> CAL get_variable_address
Pass 1 line 1121, address = 0000:06bf -> STM M$[Target_Var_Address] R3
Pass 1 line 1123, address = 0000:06c5 -> ADD R1 0x0009 0x0000
Pass 1 line 1124, address = 0000:06c8 -> CAL allocate_register
Pass 1 line 1125, address = 0000:06ca -> ADD R2 R0 0x0000
Pass 1 line 1126, address = 0000:06cc -> XOR R3 R3 R3
Pass 1 line 1127, address = 0000:06cd -> XOR R4 R4 R4
Pass 1 line 1128, address = 0000:06ce -> XOR R5 R5 R5
Pass 1 line 1129, address = 0000:06cf -> CAL pack_and_emit_instruction
Pass 1 line 1130, address = 0000:06d1 -> LDM R1 M$[Target_Var_Address]
Pass 1 line 1131, address = 0000:06d7 -> CAL emit_word
Pass 1 line 1133, address = 0000:06d9 -> ADD R1 0x0001 0x0000
Pass 1 line 1134, address = 0000:06dc -> ADD R3 R2 0x0000
Pass 1 line 1135, address = 0000:06de -> ADD R4 0x0001 0x0000
Pass 1 line 1136, address = 0000:06e1 -> ADD R5 0x0008 0x0000
Pass 1 line 1137, address = 0000:06e4 -> CAL pack_and_emit_instruction
Pass 1 line 1138, address = 0000:06e6 -> ADD R1 0x0001 0x0000
Pass 1 line 1139, address = 0000:06e9 -> CAL emit_word
Pass 1 line 1141, address = 0000:06eb -> ADD R1 0x000A 0x0000
Pass 1 line 1142, address = 0000:06ee -> XOR R2 R2 R2
Pass 1 line 1143, address = 0000:06ef -> XOR R3 R3 R3
Pass 1 line 1144, address = 0000:06f0 -> ADD R4 R2 0x0000
Pass 1 line 1145, address = 0000:06f2 -> ADD R5 0x0080 0x0000
Pass 1 line 1146, address = 0000:06f5 -> CAL pack_and_emit_instruction
Pass 1 line 1147, address = 0000:06f7 -> LDM R1 M$[Target_Var_Address]
Pass 1 line 1148, address = 0000:06fd -> CAL emit_word
Pass 1 line 1150, address = 0000:06ff -> ADD R1 R2 0x0000
Pass 1 line 1151, address = 0000:0701 -> CAL free_register
Pass 1 line 1154, address = 0000:0703 -> ADD R1 12 0x0000
Pass 1 line 1155, address = 0000:0706 -> XOR R2 R2 R2
Pass 1 line 1156, address = 0000:0707 -> XOR R3 R3 R3
Pass 1 line 1157, address = 0000:0708 -> XOR R4 R4 R4
Pass 1 line 1158, address = 0000:0709 -> XOR R5 R5 R5
Pass 1 line 1159, address = 0000:070a -> CAL pack_and_emit_instruction
Pass 1 line 1160, address = 0000:070c -> LDM R1 M$[COMPILED_BINARY_BASE]
Pass 1 line 1161, address = 0000:0712 -> SUB R1 R1 0x0001
Pass 1 line 1162, address = 0000:0714 -> LDM R2 M$[For_Condition_Anchor]
Pass 1 line 1163, address = 0000:071a -> CAL backpatch_jump
Pass 1 line 1166, address = 0000:071c -> LDM R1 M$[For_Exit_Placeholder]
Pass 1 line 1167, address = 0000:0722 -> LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1168, address = 0000:0728 -> CAL backpatch_jump
Pass 1 line 1169, address = 0000:072a -> RET
Pass 1 line 1172, address = 0000:072b -> ADD R1 13 0x0000
Pass 1 line 1173, address = 0000:072e -> XOR R2 R2 R2
Pass 1 line 1174, address = 0000:072f -> XOR R3 R3 R3
Pass 1 line 1175, address = 0000:0730 -> XOR R4 R4 R4
Pass 1 line 1176, address = 0000:0731 -> XOR R5 R5 R5
Pass 1 line 1177, address = 0000:0732 -> CAL pack_and_emit_instruction
Pass 1 line 1179, address = 0000:0734 -> LDM R1 M$[COMPILED_BINARY_BASE]
Pass 1 line 1180, address = 0000:073a -> SUB R1 R1 0x0001
Pass 1 line 1181, address = 0000:073c -> LDM R2 M$[Target_Func_Anchor_Address]
Pass 1 line 1182, address = 0000:0742 -> CAL backpatch_jump
Pass 1 line 1183, address = 0000:0744 -> RET
Pass 1 line 1186, address = 0000:0745 -> STJ .brace_error
Pass 1 line 1187, address = 0000:0747 -> JNE R5 0x3000
Pass 1 line 1188, address = 0000:0749 -> JNE R4 0x007B
Pass 1 line 1189, address = 0000:074b -> CAL advanceToken
Pass 1 line 1192, address = 0000:074d -> STJ .block_done
Pass 1 line 1193, address = 0000:074f -> JEQ R5 0x3000
Pass 1 line 1194, address = 0000:0751 -> STJ .continue_parsing
Pass 1 line 1195, address = 0000:0753 -> JMP
Pass 1 line 1198, address = 0000:0754 -> STJ .brace_error
Pass 1 line 1199, address = 0000:0756 -> JEQ R5 0x0000
Pass 1 line 1200, address = 0000:0758 -> CAL parser_statement_dispatcher
Pass 1 line 1201, address = 0000:075a -> STJ .statement_loop
Pass 1 line 1202, address = 0000:075c -> JMP
Pass 1 line 1205, address = 0000:075d -> STJ .continue_parsing
Pass 1 line 1206, address = 0000:075f -> JNE R4 0x007D
Pass 1 line 1207, address = 0000:0761 -> CAL advanceToken
Pass 1 line 1208, address = 0000:0763 -> RET
Pass 1 line 1211, address = 0000:0764 -> CAL trigger_syntax_error
Pass 1 line 1212, address = 0000:0766 -> STJ parser_fail
Pass 1 line 1213, address = 0000:0768 -> JMP
Pass 1 line 1216, address = 0000:0769 -> CAL advanceToken
Pass 1 line 1217, address = 0000:076b -> STJ .func_syntax_error
Pass 1 line 1218, address = 0000:076d -> JNE R5 0x1000
Pass 1 line 1219, address = 0000:076f -> ADD R1 R4 0x0000
Pass 1 line 1221, address = 0000:0771 -> LDM R7 M$[FUNCTION_TABLE_BASE]
Pass 1 line 1222, address = 0000:0777 -> STM M$[R7] R1
Pass 1 line 1223, address = 0000:0778 -> ADD R7 R7 0x0001
Pass 1 line 1224, address = 0000:077a -> STM M$[R7] R6
Pass 1 line 1225, address = 0000:077b -> ADD R7 R7 0x0001
Pass 1 line 1226, address = 0000:077d -> STM M$[FUNCTION_TABLE_BASE] R7
Pass 1 line 1228, address = 0000:0783 -> CAL advanceToken
Pass 1 line 1229, address = 0000:0785 -> STJ .func_syntax_error
Pass 1 line 1230, address = 0000:0787 -> JNE R5 0x3000
Pass 1 line 1231, address = 0000:0789 -> JNE R4 0x0028
Pass 1 line 1232, address = 0000:078b -> CAL advanceToken
Pass 1 line 1233, address = 0000:078d -> STJ .func_syntax_error
Pass 1 line 1234, address = 0000:078f -> JNE R5 0x3000
Pass 1 line 1235, address = 0000:0791 -> JNE R4 0x0029
Pass 1 line 1236, address = 0000:0793 -> CAL advanceToken
Pass 1 line 1238, address = 0000:0795 -> CAL skip_code_block
Pass 1 line 1239, address = 0000:0797 -> RET
Pass 1 line 1242, address = 0000:0798 -> CAL trigger_syntax_error
Pass 1 line 1243, address = 0000:079a ->  STJ parser_fail
Pass 1 line 1244, address = 0000:079c -> JMP
Pass 1 line 1250, address = 0000:079d -> STJ .left_is_variable
Pass 1 line 1251, address = 0000:079f -> JEQ R5 0x1000
Pass 1 line 1252, address = 0000:07a1 -> STJ .left_is_literal_num
Pass 1 line 1253, address = 0000:07a3 -> JEQ R5 0x2000
Pass 1 line 1254, address = 0000:07a5 -> STJ .left_is_parenthesized
Pass 1 line 1255, address = 0000:07a7 -> JEQ R5 0x3000
Pass 1 line 1256, address = 0000:07a9 -> CAL trigger_syntax_error
Pass 1 line 1257, address = 0000:07ab -> STJ parser_fail
Pass 1 line 1258, address = 0000:07ad ->  JMP
Pass 1 line 1260, address = 0000:07ae -> STJ .parenthesized_not_open
Pass 1 line 1261, address = 0000:07b0 -> JNE R4 0x0028
Pass 1 line 1263, address = 0000:07b2 -> CAL advanceToken
Pass 1 line 1264, address = 0000:07b4 -> CAL compile_expression
Pass 1 line 1269, address = 0000:07b6 -> STJ .parenthesized_missing_close
Pass 1 line 1270, address = 0000:07b8 -> JNE R4 0x0029
Pass 1 line 1272, address = 0000:07ba -> CAL advanceToken
Pass 1 line 1273, address = 0000:07bc -> JMP .check_operator_token
Pass 1 line 1277, address = 0000:07bd -> CAL trigger_syntax_error
Pass 1 line 1278, address = 0000:07bf -> STJ parser_fail
Pass 1 line 1279, address = 0000:07c1 -> JMP
Pass 1 line 1282, address = 0000:07c2 -> ADD R1 R4 0x0000
Pass 1 line 1283, address = 0000:07c4 -> CAL get_variable_address
Pass 1 line 1284, address = 0000:07c6 -> CAL allocate_register
Pass 1 line 1285, address = 0000:07c8 -> ADD R5 R0 0x0000
Pass 1 line 1288, address = 0000:07ca -> ADD R1 0x0009 0x0000
Pass 1 line 1289, address = 0000:07cd -> ADD R2 R5 0x0000
Pass 1 line 1290, address = 0000:07cf -> XOR R3 R3 R3
Pass 1 line 1291, address = 0000:07d0 -> XOR R4 R4 R4
Pass 1 line 1292, address = 0000:07d1 -> XOR R5 R5 R5
Pass 1 line 1293, address = 0000:07d2 -> CAL pack_and_emit_instruction
Pass 1 line 1294, address = 0000:07d4 -> ADD R1 R3 0x0000
Pass 1 line 1295, address = 0000:07d6 -> CAL emit_word
Pass 1 line 1296, address = 0000:07d8 -> STJ .check_for_operator
Pass 1 line 1297, address = 0000:07da -> JMP
Pass 1 line 1300, address = 0000:07db -> CAL allocate_register
Pass 1 line 1301, address = 0000:07dd -> ADD R5 R0 0x0000
Pass 1 line 1302, address = 0000:07df -> ADD R2 R5 0x0000
Pass 1 line 1303, address = 0000:07e1 -> ADD R3 R3 0x0000
Pass 1 line 1304, address = 0000:07e3 -> CAL compile_load_immediate
Pass 1 line 1305, address = 0000:07e5 -> STJ .check_for_operator
Pass 1 line 1306, address = 0000:07e7 -> JMP
Pass 1 line 1309, address = 0000:07e8 -> CAL advanceToken
Pass 1 line 1312, address = 0000:07ea -> STJ .expression_done
Pass 1 line 1313, address = 0000:07ec -> JNE R5 0x3000
Pass 1 line 1314, address = 0000:07ee -> JEQ R4 0x003B
Pass 1 line 1315, address = 0000:07f0 -> JEQ R4 0x0029
Pass 1 line 1317, address = 0000:07f2 -> ADD R1 R4 0x0000
Pass 1 line 1318, address = 0000:07f4 -> CAL advanceToken
Pass 1 line 1319, address = 0000:07f6 -> STJ .right_is_variable
Pass 1 line 1320, address = 0000:07f8 -> JEQ R5 0x1000
Pass 1 line 1321, address = 0000:07fa -> STJ .right_is_literal
Pass 1 line 1322, address = 0000:07fc -> JEQ R5 0x2000
Pass 1 line 1323, address = 0000:07fe -> CAL trigger_syntax_error
Pass 1 line 1324, address = 0000:0800 -> STJ parser_fail
Pass 1 line 1325, address = 0000:0802 -> JMP
Pass 1 line 1328, address = 0000:0803 -> STM M$[Scratch1] R1
Pass 1 line 1329, address = 0000:0809 -> STM M$[Scratch2] R5
Pass 1 line 1330, address = 0000:080f -> STM M$[Scratch3] R3
Pass 1 line 1331, address = 0000:0815 -> ADD R1 R4 0x0000
Pass 1 line 1332, address = 0000:0817 -> CAL get_variable_address
Pass 1 line 1333, address = 0000:0819 -> CAL allocate_register
Pass 1 line 1334, address = 0000:081b -> ADD R6 R0 0x0000
Pass 1 line 1337, address = 0000:081d -> ADD R1 9 0x0000
Pass 1 line 1338, address = 0000:0820 -> ADD R2 R6 0x0000
Pass 1 line 1339, address = 0000:0822 -> XOR R3 R3 R3
Pass 1 line 1340, address = 0000:0823 -> XOR R4 R4 R4
Pass 1 line 1341, address = 0000:0824 -> XOR R5 R5 R5
Pass 1 line 1342, address = 0000:0825 -> CAL pack_and_emit_instruction
Pass 1 line 1344, address = 0000:0827 -> ADD R1 R3 0x0000
Pass 1 line 1345, address = 0000:0829 -> CAL emit_word
Pass 1 line 1346, address = 0000:082b -> NIL
Pass 1 line 1347, address = 0000:082c -> LDM R1 M$[Scratch1]
Pass 1 line 1348, address = 0000:0832 -> LDM R2 M$[Scratch2]
Pass 1 line 1349, address = 0000:0838 -> LDM R4 M$[Scratch3]
Pass 1 line 1350, address = 0000:083e -> STJ .emit_math_instructions
Pass 1 line 1351, address = 0000:0840 -> JMP
Pass 1 line 1354, address = 0000:0841 -> CAL allocate_register
Pass 1 line 1355, address = 0000:0843 -> ADD R6 R0 0x0000
Pass 1 line 1356, address = 0000:0845 -> ADD R2 R6 0x0000
Pass 1 line 1357, address = 0000:0847 -> CAL compile_load_immediate
Pass 1 line 1358, address = 0000:0849 -> STJ .emit_math_instructions
Pass 1 line 1359, address = 0000:084b -> JMP
Pass 1 line 1365, address = 0000:084c ->     STJ .emit_subtraction
Pass 1 line 1366, address = 0000:084e ->     JEQ R1 0x002D
Pass 1 line 1368, address = 0000:0850 ->     STJ .emit_multiplication
Pass 1 line 1369, address = 0000:0852 ->     JEQ R1 0x002A
Pass 1 line 1371, address = 0000:0854 ->     STJ .emit_bitwise_and
Pass 1 line 1372, address = 0000:0856 ->     JEQ R1 0x0026
Pass 1 line 1374, address = 0000:0858 ->     STJ .emit_bitwise_or
Pass 1 line 1375, address = 0000:085a ->     JEQ R1 0x007C
Pass 1 line 1377, address = 0000:085c ->     NIL
Pass 1 line 1378, address = 0000:085d ->     STJ .emit_equality
Pass 1 line 1379, address = 0000:085f ->     JEQ R1 0x003D
Pass 1 line 1382, address = 0000:0861 ->     STJ .emit_less_than
Pass 1 line 1383, address = 0000:0863 ->     JEQ R1 0x003C
Pass 1 line 1385, address = 0000:0865 ->     STJ .emit_greater_than
Pass 1 line 1386, address = 0000:0867 ->     JEQ R1 0x003E
Pass 1 line 1390, address = 0000:0869 ->     ADD R1 0x0001 0x0000
Pass 1 line 1391, address = 0000:086c ->     ADD R3 R2 0x0000
Pass 1 line 1392, address = 0000:086e ->     ADD R4 R6 0x0000
Pass 1 line 1393, address = 0000:0870 ->     XOR R5 R5 R5
Pass 1 line 1394, address = 0000:0871 ->     CAL pack_and_emit_instruction
Pass 1 line 1397, address = 0000:0873 ->     ADD R1 R6 0x0000
Pass 1 line 1398, address = 0000:0875 ->     CAL free_register
Pass 1 line 1399, address = 0000:0877 ->     ADD R5 R2 0x0000
Pass 1 line 1400, address = 0000:0879 ->     STJ .expression_done
Pass 1 line 1401, address = 0000:087b ->     JMP
Pass 1 line 1408, address = 0000:087c ->     ADD R1 0x0800 0x0000
Pass 1 line 1409, address = 0000:087f ->     CAL emit_word
Pass 1 line 1412, address = 0000:0881 ->     ADD R1 10 0x0000
Pass 1 line 1413, address = 0000:0884 ->     ADD R2 R2 0x0000
Pass 1 line 1414, address = 0000:0886 ->     XOR R3 R3 R3
Pass 1 line 1415, address = 0000:0887 ->     XOR R4 R4 R4
Pass 1 line 1416, address = 0000:0888 ->     XOR R5 R5 R5
Pass 1 line 1417, address = 0000:0889 ->     CAL pack_and_emit_instruction
Pass 1 line 1418, address = 0000:088b ->     ADD R1 0x0000 0xFFFD
Pass 1 line 1419, address = 0000:088e ->     CAL emit_word
Pass 1 line 1422, address = 0000:0890 ->     ADD R1 10 0x0000
Pass 1 line 1423, address = 0000:0893 ->     ADD R2 R6 0x0000
Pass 1 line 1424, address = 0000:0895 ->     XOR R3 R3 R3
Pass 1 line 1425, address = 0000:0896 ->     XOR R4 R4 R4
Pass 1 line 1426, address = 0000:0897 ->     XOR R5 R5 R5
Pass 1 line 1427, address = 0000:0898 ->     CAL pack_and_emit_instruction
Pass 1 line 1428, address = 0000:089a ->     ADD R1 0x0000 0xFFFC
Pass 1 line 1429, address = 0000:089d ->     CAL emit_word
Pass 1 line 1432, address = 0000:089f ->     ADD R1 10 0x0000
Pass 1 line 1433, address = 0000:08a2 ->     XOR R2 R2 R2
Pass 1 line 1434, address = 0000:08a3 ->     XOR R3 R3 R3
Pass 1 line 1435, address = 0000:08a4 ->     XOR R4 R4 R4
Pass 1 line 1436, address = 0000:08a5 ->     XOR R5 R5 R5
Pass 1 line 1437, address = 0000:08a6 ->     CAL pack_and_emit_instruction
Pass 1 line 1438, address = 0000:08a8 ->     ADD R1 0x0000 0xFFE9
Pass 1 line 1439, address = 0000:08ab ->     CAL emit_word
Pass 1 line 1442, address = 0000:08ad ->     ADD R1 9 0x0000
Pass 1 line 1443, address = 0000:08b0 ->     ADD R2 R2 0x0000
Pass 1 line 1444, address = 0000:08b2 ->     XOR R3 R3 R3
Pass 1 line 1445, address = 0000:08b3 ->     XOR R4 R4 R4
Pass 1 line 1446, address = 0000:08b4 ->     XOR R5 R5 R5
Pass 1 line 1447, address = 0000:08b5 ->     CAL pack_and_emit_instruction
Pass 1 line 1448, address = 0000:08b7 ->     ADD R1 0x0000 0xFFFB
Pass 1 line 1449, address = 0000:08ba ->     CAL emit_word
Pass 1 line 1452, address = 0000:08bc ->     XOR R1 R1 R1
Pass 1 line 1453, address = 0000:08bd ->     CAL emit_word
Pass 1 line 1456, address = 0000:08bf ->     ADD R1 R6 0x0000
Pass 1 line 1457, address = 0000:08c1 ->     CAL free_register
Pass 1 line 1458, address = 0000:08c3 ->     ADD R5 R2 0x0000
Pass 1 line 1459, address = 0000:08c5 ->     STJ .expression_done
Pass 1 line 1460, address = 0000:08c7 ->     JMP
Pass 1 line 1466, address = 0000:08c8 ->     ADD R1 0x0800 0x0000
Pass 1 line 1467, address = 0000:08cb ->     CAL emit_word
Pass 1 line 1470, address = 0000:08cd ->     ADD R1 10 0x0000
Pass 1 line 1471, address = 0000:08d0 ->     ADD R2 R2 0x0000
Pass 1 line 1472, address = 0000:08d2 ->     XOR R3 R3 R3
Pass 1 line 1473, address = 0000:08d3 ->     XOR R4 R4 R4
Pass 1 line 1474, address = 0000:08d4 ->     XOR R5 R5 R5
Pass 1 line 1475, address = 0000:08d5 ->     CAL pack_and_emit_instruction
Pass 1 line 1476, address = 0000:08d7 ->     ADD R1 0x0000 0xFFED
Pass 1 line 1477, address = 0000:08da ->     CAL emit_word
Pass 1 line 1480, address = 0000:08dc ->     ADD R1 10 0x0000
Pass 1 line 1481, address = 0000:08df ->     ADD R2 R6 0x0000
Pass 1 line 1482, address = 0000:08e1 ->     XOR R3 R3 R3
Pass 1 line 1483, address = 0000:08e2 ->     XOR R4 R4 R4
Pass 1 line 1484, address = 0000:08e3 ->     XOR R5 R5 R5
Pass 1 line 1485, address = 0000:08e4 ->     CAL pack_and_emit_instruction
Pass 1 line 1486, address = 0000:08e6 ->     ADD R1 0x0000 0xFFEA
Pass 1 line 1487, address = 0000:08e9 ->     CAL emit_word
Pass 1 line 1490, address = 0000:08eb ->     ADD R1 10 0x0000
Pass 1 line 1491, address = 0000:08ee ->     XOR R2 R2 R2
Pass 1 line 1492, address = 0000:08ef ->     XOR R3 R3 R3
Pass 1 line 1493, address = 0000:08f0 ->     XOR R4 R4 R4
Pass 1 line 1494, address = 0000:08f1 ->     XOR R5 R5 R5
Pass 1 line 1495, address = 0000:08f2 ->     CAL pack_and_emit_instruction
Pass 1 line 1496, address = 0000:08f4 ->     ADD R1 0x0000 0xFFE9
Pass 1 line 1497, address = 0000:08f7 ->     CAL emit_word
Pass 1 line 1500, address = 0000:08f9 ->     ADD R1 9 0x0000
Pass 1 line 1501, address = 0000:08fc ->     ADD R2 R2 0x0000
Pass 1 line 1502, address = 0000:08fe ->     XOR R3 R3 R3
Pass 1 line 1503, address = 0000:08ff ->     XOR R4 R4 R4
Pass 1 line 1504, address = 0000:0900 ->     XOR R5 R5 R5
Pass 1 line 1505, address = 0000:0901 ->     CAL pack_and_emit_instruction
Pass 1 line 1506, address = 0000:0903 ->     ADD R1 0x0000 0xFFE8
Pass 1 line 1507, address = 0000:0906 ->     CAL emit_word
Pass 1 line 1510, address = 0000:0908 ->     XOR R1 R1 R1
Pass 1 line 1511, address = 0000:0909 ->     CAL emit_word
Pass 1 line 1513, address = 0000:090b ->     ADD R1 R6 0x0000
Pass 1 line 1514, address = 0000:090d ->     CAL free_register
Pass 1 line 1515, address = 0000:090f ->     ADD R5 R2 0x0000
Pass 1 line 1516, address = 0000:0911 ->     STJ .expression_done
Pass 1 line 1517, address = 0000:0913 ->     JMP
Pass 1 line 1523, address = 0000:0914 ->     ADD R1 3 0x0000
Pass 1 line 1524, address = 0000:0917 ->     ADD R3 R2 0x0000
Pass 1 line 1525, address = 0000:0919 ->     ADD R4 R6 0x0000
Pass 1 line 1526, address = 0000:091b ->     XOR R5 R5 R5
Pass 1 line 1527, address = 0000:091c ->     CAL pack_and_emit_instruction
Pass 1 line 1528, address = 0000:091e ->     ADD R1 R6 0x0000
Pass 1 line 1529, address = 0000:0920 ->     CAL free_register
Pass 1 line 1530, address = 0000:0922 ->     ADD R5 R2 0x0000
Pass 1 line 1531, address = 0000:0924 ->     STJ .expression_done
Pass 1 line 1532, address = 0000:0926 ->     JMP
Pass 1 line 1535, address = 0000:0927 ->     ADD R1 4 0x0000
Pass 1 line 1536, address = 0000:092a ->     ADD R3 R2 0x0000
Pass 1 line 1537, address = 0000:092c ->     ADD R4 R6 0x0000
Pass 1 line 1538, address = 0000:092e ->     XOR R5 R5 R5
Pass 1 line 1539, address = 0000:092f ->     CAL pack_and_emit_instruction
Pass 1 line 1540, address = 0000:0931 ->     ADD R1 R6 0x0000
Pass 1 line 1541, address = 0000:0933 ->     CAL free_register
Pass 1 line 1542, address = 0000:0935 ->     ADD R5 R2 0x0000
Pass 1 line 1543, address = 0000:0937 ->     STJ .expression_done
Pass 1 line 1544, address = 0000:0939 ->     JMP
Pass 1 line 1551, address = 0000:093a ->     ADD R1 2 0x0000
Pass 1 line 1552, address = 0000:093d ->     ADD R3 R2 0x0000
Pass 1 line 1553, address = 0000:093f ->     ADD R4 R6 0x0000
Pass 1 line 1554, address = 0000:0941 ->     XOR R5 R5 R5
Pass 1 line 1555, address = 0000:0942 ->     CAL pack_and_emit_instruction
Pass 1 line 1557, address = 0000:0944 ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1558, address = 0000:094a ->     STM M$[Rel_Placeholder_Address] R7
Pass 1 line 1561, address = 0000:0950 ->     ADD R1 12 0x0000
Pass 1 line 1562, address = 0000:0953 ->     ADD R2 R2 0x0000
Pass 1 line 1563, address = 0000:0955 ->     XOR R3 R3 R3
Pass 1 line 1564, address = 0000:0956 ->     XOR R4 R4 R4
Pass 1 line 1565, address = 0000:0957 ->     XOR R5 R5 R5
Pass 1 line 1566, address = 0000:0958 ->     CAL pack_and_emit_instruction
Pass 1 line 1569, address = 0000:095a ->     ADD R3 0x0001 0x0000
Pass 1 line 1570, address = 0000:095d ->     CAL compile_load_immediate
Pass 1 line 1571, address = 0000:095f ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1572, address = 0000:0965 ->     STM M$[Rel_Skip_Placeholder] R7
Pass 1 line 1575, address = 0000:096b ->     ADD R1 12 0x0000
Pass 1 line 1576, address = 0000:096e ->     XOR R2 R2 R2
Pass 1 line 1577, address = 0000:096f ->     XOR R3 R3 R3
Pass 1 line 1578, address = 0000:0970 ->     XOR R4 R4 R4
Pass 1 line 1579, address = 0000:0971 ->     XOR R5 R5 R5
Pass 1 line 1580, address = 0000:0972 ->     CAL pack_and_emit_instruction
Pass 1 line 1583, address = 0000:0974 ->     LDM R1 M$[Rel_Placeholder_Address]
Pass 1 line 1584, address = 0000:097a ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1585, address = 0000:0980 ->     CAL backpatch_jump
Pass 1 line 1586, address = 0000:0982 ->     ADD R3 0x0000 0x0000
Pass 1 line 1587, address = 0000:0985 ->     CAL compile_load_immediate
Pass 1 line 1590, address = 0000:0987 ->     LDM R1 M$[Rel_Skip_Placeholder]
Pass 1 line 1591, address = 0000:098d ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1592, address = 0000:0993 ->     CAL backpatch_jump
Pass 1 line 1593, address = 0000:0995 ->     ADD R1 R6 0x0000
Pass 1 line 1594, address = 0000:0997 ->     CAL free_register
Pass 1 line 1595, address = 0000:0999 ->     ADD R5 R2 0x0000
Pass 1 line 1596, address = 0000:099b ->     STJ .expression_done
Pass 1 line 1597, address = 0000:099d ->     JMP
Pass 1 line 1601, address = 0000:099e ->     ADD R1 2 0x0000
Pass 1 line 1602, address = 0000:09a1 ->     ADD R3 R2 0x0000
Pass 1 line 1603, address = 0000:09a3 ->     ADD R4 R6 0x0000
Pass 1 line 1604, address = 0000:09a5 ->     XOR R5 R5 R5
Pass 1 line 1605, address = 0000:09a6 ->     CAL pack_and_emit_instruction
Pass 1 line 1607, address = 0000:09a8 ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1608, address = 0000:09ae ->     STM M$[Rel_Placeholder_Address] R7
Pass 1 line 1611, address = 0000:09b4 ->     ADD R1 12 0x0000
Pass 1 line 1612, address = 0000:09b7 ->     ADD R2 R2 0x0000
Pass 1 line 1613, address = 0000:09b9 ->     XOR R3 R3 R3
Pass 1 line 1614, address = 0000:09ba ->     XOR R4 R4 R4
Pass 1 line 1615, address = 0000:09bb ->     XOR R5 R5 R5
Pass 1 line 1616, address = 0000:09bc ->     CAL pack_and_emit_instruction
Pass 1 line 1619, address = 0000:09be ->     ADD R3 0x0001 0x0000
Pass 1 line 1620, address = 0000:09c1 ->     CAL compile_load_immediate
Pass 1 line 1621, address = 0000:09c3 ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1622, address = 0000:09c9 ->     STM M$[Rel_Skip_Placeholder] R7
Pass 1 line 1625, address = 0000:09cf ->     ADD R1 12 0x0000
Pass 1 line 1626, address = 0000:09d2 ->     XOR R2 R2 R2
Pass 1 line 1627, address = 0000:09d3 ->     XOR R3 R3 R3
Pass 1 line 1628, address = 0000:09d4 ->     XOR R4 R4 R4
Pass 1 line 1629, address = 0000:09d5 ->     XOR R5 R5 R5
Pass 1 line 1630, address = 0000:09d6 ->     CAL pack_and_emit_instruction
Pass 1 line 1633, address = 0000:09d8 ->     LDM R1 M$[Rel_Placeholder_Address]
Pass 1 line 1634, address = 0000:09de ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1635, address = 0000:09e4 ->     CAL backpatch_jump
Pass 1 line 1636, address = 0000:09e6 ->     ADD R3 0x0000 0x0000
Pass 1 line 1637, address = 0000:09e9 ->     CAL compile_load_immediate
Pass 1 line 1640, address = 0000:09eb ->     LDM R1 M$[Rel_Skip_Placeholder]
Pass 1 line 1641, address = 0000:09f1 ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1642, address = 0000:09f7 ->     CAL backpatch_jump
Pass 1 line 1643, address = 0000:09f9 ->     ADD R1 R6 0x0000
Pass 1 line 1644, address = 0000:09fb ->     CAL free_register
Pass 1 line 1645, address = 0000:09fd ->     ADD R5 R2 0x0000
Pass 1 line 1646, address = 0000:09ff ->     STJ .expression_done
Pass 1 line 1647, address = 0000:0a01 ->     JMP
Pass 1 line 1651, address = 0000:0a02 ->     ADD R1 2 0x0000
Pass 1 line 1652, address = 0000:0a05 ->     ADD R3 R2 0x0000
Pass 1 line 1653, address = 0000:0a07 ->     ADD R4 R6 0x0000
Pass 1 line 1654, address = 0000:0a09 ->     XOR R5 R5 R5
Pass 1 line 1655, address = 0000:0a0a ->     CAL pack_and_emit_instruction
Pass 1 line 1657, address = 0000:0a0c ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1658, address = 0000:0a12 ->     STM M$[Rel_Placeholder_Address] R7
Pass 1 line 1661, address = 0000:0a18 ->     ADD R1 12 0x0000
Pass 1 line 1662, address = 0000:0a1b ->     ADD R2 R2 0x0000
Pass 1 line 1663, address = 0000:0a1d ->     XOR R3 R3 R3
Pass 1 line 1664, address = 0000:0a1e ->     XOR R4 R4 R4
Pass 1 line 1665, address = 0000:0a1f ->     XOR R5 R5 R5
Pass 1 line 1666, address = 0000:0a20 ->      CAL pack_and_emit_instruction
Pass 1 line 1669, address = 0000:0a22 ->     ADD R3 0x0001 0x0000
Pass 1 line 1670, address = 0000:0a25 ->     CAL compile_load_immediate
Pass 1 line 1671, address = 0000:0a27 ->     LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1672, address = 0000:0a2d ->     STM M$[Rel_Skip_Placeholder] R7
Pass 1 line 1675, address = 0000:0a33 ->     ADD R1 12 0x0000
Pass 1 line 1676, address = 0000:0a36 ->     XOR R2 R2 R2
Pass 1 line 1677, address = 0000:0a37 ->     XOR R3 R3 R3
Pass 1 line 1678, address = 0000:0a38 ->     XOR R4 R4 R4
Pass 1 line 1679, address = 0000:0a39 ->     XOR R5 R5 R5
Pass 1 line 1680, address = 0000:0a3a ->     CAL pack_and_emit_instruction
Pass 1 line 1683, address = 0000:0a3c ->     LDM R1 M$[Rel_Placeholder_Address]
Pass 1 line 1684, address = 0000:0a42 ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1685, address = 0000:0a48 ->     CAL backpatch_jump
Pass 1 line 1686, address = 0000:0a4a ->     ADD R3 0x0000 0x0000
Pass 1 line 1687, address = 0000:0a4d ->     CAL compile_load_immediate
Pass 1 line 1690, address = 0000:0a4f ->     LDM R1 M$[Rel_Skip_Placeholder]
Pass 1 line 1691, address = 0000:0a55 ->     LDM R2 M$[COMPILED_BINARY_BASE]
Pass 1 line 1692, address = 0000:0a5b ->     CAL backpatch_jump
Pass 1 line 1693, address = 0000:0a5d ->     ADD R1 R6 0x0000
Pass 1 line 1694, address = 0000:0a5f ->     CAL free_register
Pass 1 line 1695, address = 0000:0a61 ->     ADD R5 R2 0x0000
Pass 1 line 1696, address = 0000:0a63 ->     STJ .expression_done
Pass 1 line 1697, address = 0000:0a65 ->     JMP
Pass 1 line 1700, address = 0000:0a66 ->     RET
Pass 1 line 1706, address = 0000:0a67 -> STJ .skip_brace_error
Pass 1 line 1707, address = 0000:0a69 -> JNE R5 0x3000
Pass 1 line 1708, address = 0000:0a6b -> JNE R4 0x007B
Pass 1 line 1709, address = 0000:0a6d -> ADD R1 0x0001 0x0000
Pass 1 line 1712, address = 0000:0a70 -> CAL advanceToken
Pass 1 line 1713, address = 0000:0a72 -> STJ .skip_eof_error
Pass 1 line 1714, address = 0000:0a74 -> JEQ R5 0x0000
Pass 1 line 1715, address = 0000:0a76 -> STJ .check_symbol
Pass 1 line 1716, address = 0000:0a78 -> JEQ R5 0x3000
Pass 1 line 1717, address = 0000:0a7a -> STJ .skip_loop
Pass 1 line 1718, address = 0000:0a7c -> JMP
Pass 1 line 1721, address = 0000:0a7d -> STJ .found_open_brace
Pass 1 line 1722, address = 0000:0a7f -> JEQ R4 0x007B
Pass 1 line 1723, address = 0000:0a81 -> STJ .found_close_brace
Pass 1 line 1724, address = 0000:0a83 -> JEQ R4 0x007D
Pass 1 line 1725, address = 0000:0a85 -> STJ .skip_loop
Pass 1 line 1726, address = 0000:0a87 -> JMP
Pass 1 line 1729, address = 0000:0a88 -> ADD R1 R1 0x0001
Pass 1 line 1730, address = 0000:0a8a -> STJ .skip_loop
Pass 1 line 1731, address = 0000:0a8c -> JMP
Pass 1 line 1734, address = 0000:0a8d -> SUB R1 R1 0x0001
Pass 1 line 1735, address = 0000:0a8f -> STJ .check_depth_done
Pass 1 line 1736, address = 0000:0a91 -> JEQ R1 0x0000
Pass 1 line 1737, address = 0000:0a93 -> STJ .skip_loop
Pass 1 line 1738, address = 0000:0a95 -> JMP
Pass 1 line 1741, address = 0000:0a96 -> CAL advanceToken
Pass 1 line 1742, address = 0000:0a98 -> RET
Pass 1 line 1746, address = 0000:0a99 -> CAL trigger_syntax_error
Pass 1 line 1747, address = 0000:0a9b -> STJ parser_fail
Pass 1 line 1748, address = 0000:0a9d -> JMP
Pass 1 line 1752, address = 0000:0a9e -> CAL get_variable
Pass 1 line 1753, address = 0000:0aa0 -> STJ .allocate_new_data_slot
Pass 1 line 1754, address = 0000:0aa2 -> JMP
Pass 1 line 1757, address = 0000:0aa3 -> LDM R3 M$[COMPILED_BINARY_BASE]
Pass 1 line 1758, address = 0000:0aa9 -> XOR R2 R2 R2
Pass 1 line 1759, address = 0000:0aaa -> CAL set_variable
Pass 1 line 1760, address = 0000:0aac -> ADD R3 R3 0x0002
Pass 1 line 1761, address = 0000:0aae -> STM M$[COMPILED_BINARY_BASE] R3
Pass 1 line 1762, address = 0000:0ab4 -> SUB R3 R3 0x0002
Pass 1 line 1763, address = 0000:0ab6 -> RET
Pass 1 line 1766, address = 0000:0ab7 -> ADD R7 0x0000 SYMBOL_TABLE_BASE
Pass 1 line 1769, address = 0000:0abe -> LDM R0 M$[R7]
Pass 1 line 1770, address = 0000:0abf -> STJ .global_fallback_setup
Pass 1 line 1771, address = 0000:0ac1 -> JEQ R0 0x0000
Pass 1 line 1773, address = 0000:0ac3 -> STJ .check_local_scope
Pass 1 line 1774, address = 0000:0ac5 -> JEQ R0 R1
Pass 1 line 1777, address = 0000:0ac6 -> ADD R7 R7 0x0004
Pass 1 line 1778, address = 0000:0ac8 -> STJ .local_search_loop
Pass 1 line 1779, address = 0000:0aca -> JMP
Pass 1 line 1782, address = 0000:0acb -> ADD R7 R7 0x0001
Pass 1 line 1783, address = 0000:0acd -> LDM R0 M$[R7]
Pass 1 line 1784, address = 0000:0ace -> SUB R7 R7 0x0001
Pass 1 line 1785, address = 0000:0ad0 -> STJ .extract_value
Pass 1 line 1786, address = 0000:0ad2 -> JEQ R0 R5
Pass 1 line 1787, address = 0000:0ad3 -> STJ .advance_local_row
Pass 1 line 1788, address = 0000:0ad5 -> JMP
Pass 1 line 1791, address = 0000:0ad6 -> ADD R7 0x0000 SYMBOL_TABLE_BASE
Pass 1 line 1794, address = 0000:0add -> LDM R0 M$[R7]
Pass 1 line 1795, address = 0000:0ade -> STJ .variable_undefined_error
Pass 1 line 1796, address = 0000:0ae0 -> JEQ R0 0x0000
Pass 1 line 1798, address = 0000:0ae2 -> STJ .check_global_scope
Pass 1 line 1799, address = 0000:0ae4 -> JEQ R0 R1
Pass 1 line 1802, address = 0000:0ae5 -> ADD R7 R7 0x0004
Pass 1 line 1803, address = 0000:0ae7 -> STJ .global_search_loop
Pass 1 line 1804, address = 0000:0ae9 -> JMP
Pass 1 line 1807, address = 0000:0aea -> ADD R7 R7 0x0001
Pass 1 line 1808, address = 0000:0aec -> LDM R0 M$[R7]
Pass 1 line 1809, address = 0000:0aed -> SUB R7 R7 0x0001
Pass 1 line 1811, address = 0000:0aef -> STJ .extract_value
Pass 1 line 1812, address = 0000:0af1 -> JEQ R0 0x0000
Pass 1 line 1813, address = 0000:0af3 -> STJ .advance_global_row
Pass 1 line 1814, address = 0000:0af5 -> JMP
Pass 1 line 1817, address = 0000:0af6 -> ADD R7 R7 0x0002
Pass 1 line 1818, address = 0000:0af8 -> LDM R2 M$[R7]
Pass 1 line 1819, address = 0000:0af9 -> ADD R7 R7 0x0001
Pass 1 line 1820, address = 0000:0afb -> LDM R3 M$[R7]
Pass 1 line 1821, address = 0000:0afc -> RET
Pass 1 line 1824, address = 0000:0afd -> CAL trigger_syntax_error
Pass 1 line 1825, address = 0000:0aff -> STJ parser_fail
Pass 1 line 1826, address = 0000:0b01 -> JMP
Pass 1 line 1834, address = 0000:0b02 -> ADD R7 0x0000 FUNCTION_TABLE_BASE
Pass 1 line 1837, address = 0000:0b09 -> LDM R0 M$[R7]
Pass 1 line 1838, address = 0000:0b0a -> STJ .function_not_found_error
Pass 1 line 1839, address = 0000:0b0c -> JEQ R0 0x0000
Pass 1 line 1841, address = 0000:0b0e -> STJ .found_func_match
Pass 1 line 1842, address = 0000:0b10 -> JEQ R0 R1
Pass 1 line 1844, address = 0000:0b11 -> ADD R7 R7 0x0003
Pass 1 line 1845, address = 0000:0b13 -> STJ .func_lookup_loop
Pass 1 line 1846, address = 0000:0b15 -> JMP
Pass 1 line 1849, address = 0000:0b16 -> ADD R7 R7 0x0002
Pass 1 line 1850, address = 0000:0b18 -> LDM R0 M$[R7]
Pass 1 line 1851, address = 0000:0b19 -> RET
Pass 1 line 1854, address = 0000:0b1a -> CAL trigger_syntax_error
Pass 1 line 1855, address = 0000:0b1c -> STJ parser_fail
Pass 1 line 1856, address = 0000:0b1e -> JMP
Pass 1 line 1864, address = 0000:0b1f -> ADD R7 0x0000 FUNCTION_TABLE_BASE
Pass 1 line 1867, address = 0000:0b26 -> LDM R5 M$[R7]
Pass 1 line 1868, address = 0000:0b27 -> STJ .is_a_variable
Pass 1 line 1869, address = 0000:0b29 -> JEQ R5 0x0000
Pass 1 line 1871, address = 0000:0b2b -> STJ .check_low_word
Pass 1 line 1872, address = 0000:0b2d -> JEQ R5 R1
Pass 1 line 1875, address = 0000:0b2e -> ADD R7 R7 0x0003
Pass 1 line 1876, address = 0000:0b30 -> STJ .func_check_loop
Pass 1 line 1877, address = 0000:0b32 -> JMP
Pass 1 line 1880, address = 0000:0b33 -> ADD R7 R7 0x0001
Pass 1 line 1881, address = 0000:0b35 -> LDM R5 M$[R7]
Pass 1 line 1882, address = 0000:0b36 -> SUB R7 R7 0x0001
Pass 1 line 1884, address = 0000:0b38 -> STJ .is_a_function
Pass 1 line 1885, address = 0000:0b3a -> JEQ R5 R0
Pass 1 line 1886, address = 0000:0b3b -> STJ .advance_func_check_row
Pass 1 line 1887, address = 0000:0b3d -> JMP
Pass 1 line 1890, address = 0000:0b3e -> ADD R3 0x0001 0x0000
Pass 1 line 1891, address = 0000:0b41 -> RET
Pass 1 line 1894, address = 0000:0b42 -> XOR R3 R3 R3
Pass 1 line 1895, address = 0000:0b43 -> RET
Pass 1 line 1902, address = 0000:0b44 -> ADD R7 0x0000 SYMBOL_TABLE_BASE
Pass 1 line 1905, address = 0000:0b4b -> LDM R0 M$[R7]
Pass 1 line 1906, address = 0000:0b4c -> STJ .append_new
Pass 1 line 1907, address = 0000:0b4e -> JEQ R0 0x0000
Pass 1 line 1909, address = 0000:0b50 -> STJ .check_set_scope
Pass 1 line 1910, address = 0000:0b52 -> JEQ R0 R1
Pass 1 line 1913, address = 0000:0b53 -> ADD R7 R7 0x0004
Pass 1 line 1914, address = 0000:0b55 -> STJ .set_search_loop
Pass 1 line 1915, address = 0000:0b57 -> JMP
Pass 1 line 1918, address = 0000:0b58 -> ADD R7 R7 0x0001
Pass 1 line 1919, address = 0000:0b5a -> LDM R0 M$[R7]
Pass 1 line 1920, address = 0000:0b5b -> SUB R7 R7 0x0001
Pass 1 line 1922, address = 0000:0b5d -> STJ .update_existing
Pass 1 line 1923, address = 0000:0b5f -> JEQ R0 R5
Pass 1 line 1924, address = 0000:0b60 -> STJ .advance_set_row
Pass 1 line 1925, address = 0000:0b62 -> JMP
Pass 1 line 1928, address = 0000:0b63 -> ADD R7 R7 0x0002
Pass 1 line 1929, address = 0000:0b65 -> STM M$[R7] R2
Pass 1 line 1930, address = 0000:0b66 -> ADD R7 R7 0x0001
Pass 1 line 1931, address = 0000:0b68 -> STM M$[R7] R3
Pass 1 line 1932, address = 0000:0b69 -> RET
Pass 1 line 1935, address = 0000:0b6a -> LDM R7 M$[SYMBOL_TABLE_BASE]
Pass 1 line 1936, address = 0000:0b70 -> STM M$[R7] R1
Pass 1 line 1937, address = 0000:0b71 -> ADD R7 R7 0x0001
Pass 1 line 1938, address = 0000:0b73 -> STM M$[R7] R5
Pass 1 line 1939, address = 0000:0b74 -> ADD R7 R7 0x0001
Pass 1 line 1940, address = 0000:0b76 -> STM M$[R7] R2
Pass 1 line 1941, address = 0000:0b77 -> ADD R7 R7 0x0001
Pass 1 line 1942, address = 0000:0b79 -> STM M$[R7] R3
Pass 1 line 1943, address = 0000:0b7a -> ADD R7 R7 0x0001
Pass 1 line 1944, address = 0000:0b7c -> STM M$[SYMBOL_TABLE_BASE] R7
Pass 1 line 1945, address = 0000:0b82 -> RET
Pass 1 line 1951, address = 0000:0b83 -> LDM R7 M$[COMPILED_BINARY_BASE]
Pass 1 line 1952, address = 0000:0b89 -> STM M$[R7] R1
Pass 1 line 1953, address = 0000:0b8a -> ADD R7 R7 0x0001
Pass 1 line 1954, address = 0000:0b8c -> STM M$[COMPILED_BINARY_BASE] R7
Pass 1 line 1955, address = 0000:0b92 -> RET
Pass 1 line 1958, address = 0000:0b93 -> XOR R1 R1 R1
Pass 1 line 1959, address = 0000:0b94 -> ADD R1 0x1008 0x0000
Pass 1 line 1960, address = 0000:0b97 -> EAM.SET 0x07FF
Pass 1 line 1961, address = 0000:0b99 -> STM M$[MULT_REG_A] R2
Pass 1 line 1962, address = 0000:0b9b -> STM M$[MULT_REG_B] 0x0100
Pass 1 line 1963, address = 0000:0b9e -> LDM R0 M$[MULT_REG_OUT]
Pass 1 line 1964, address = 0000:0ba0 -> EAM.SET 0x0000
Pass 1 line 1965, address = 0000:0ba2 -> OR R1 R1 R0
Pass 1 line 1966, address = 0000:0ba3 -> CAL emit_word
Pass 1 line 1967, address = 0000:0ba5 -> ADD R1 R3 0x0000
Pass 1 line 1968, address = 0000:0ba7 -> CAL emit_word
Pass 1 line 1969, address = 0000:0ba9 -> RET
Pass 1 line 1972, address = 0000:0baa -> LDM R5 M$[free_register_mask]
Pass 1 line 1973, address = 0000:0bac -> ADD R0 0x0001 0x0000
Pass 1 line 1976, address = 0000:0baf -> EAM.SET 0x07FF
Pass 1 line 1977, address = 0000:0bb1 -> STM  M$[MULT_REG_A] 0x0001
Pass 1 line 1978, address = 0000:0bb4 -> STM  M$[MULT_REG_B] R0
Pass 1 line 1979, address = 0000:0bb6 -> LDM R2 M$[MULT_REG_OUT]
Pass 1 line 1980, address = 0000:0bb8 -> EAM.SET 0x0000
Pass 1 line 1982, address = 0000:0bba -> AND R1 R5 R2
Pass 1 line 1983, address = 0000:0bbb -> STJ .found_free_reg
Pass 1 line 1984, address = 0000:0bbd -> JEQ R1 0x0000
Pass 1 line 1986, address = 0000:0bbf -> ADD R0 R0 0x0001
Pass 1 line 1987, address = 0000:0bc1 -> STJ .alloc_search_loop
Pass 1 line 1988, address = 0000:0bc3 -> JLT R0 0x0007
Pass 1 line 1990, address = 0000:0bc5 -> CAL trigger_syntax_error
Pass 1 line 1991, address = 0000:0bc7 -> STJ parser_fail
Pass 1 line 1992, address = 0000:0bc9 -> JMP
Pass 1 line 1995, address = 0000:0bca -> OR R5 R5 R2
Pass 1 line 1996, address = 0000:0bcb -> STM M$[free_register_mask] R5
Pass 1 line 1997, address = 0000:0bcd -> RET
Pass 1 line 2000, address = 0000:0bce -> EAM.SET 0x07FF
Pass 1 line 2001, address = 0000:0bd0 -> STM M$[MULT_REG_A] 0x0001
Pass 1 line 2002, address = 0000:0bd3 -> STM M$[MULT_REG_B] R1
Pass 1 line 2003, address = 0000:0bd5 -> LDM R2 M$[MULT_REG_OUT]
Pass 1 line 2004, address = 0000:0bd7 -> EAM.SET 0x0000
Pass 1 line 2005, address = 0000:0bd9 -> XOR R2 R2 0xFFFF
Pass 1 line 2006, address = 0000:0bdb -> LDM R5 M$[free_register_mask]
Pass 1 line 2007, address = 0000:0bdd -> AND R5 R5 R2
Pass 1 line 2008, address = 0000:0bde -> STM M$[free_register_mask] R5
Pass 1 line 2009, address = 0000:0be0 -> RET
Pass 1 line 2012, address = 0000:0be1 -> LDM R5 M$[R1]
Pass 1 line 2013, address = 0000:0be2 -> AND R5 R5 0xF000
Pass 1 line 2014, address = 0000:0be4 -> OR R5 R5 R2
Pass 1 line 2015, address = 0000:0be5 -> STM M$[R1] R5
Pass 1 line 2016, address = 0000:0be6 -> RET
Pass 1 line 2019, address = 0000:0be7 -> EAM.SET 0x07FF
Pass 1 line 2020, address = 0000:0be9 -> STM M$[MULT_REG_A] R1
Pass 1 line 2021, address = 0000:0beb -> STM M$[MULT_REG_B] 0x1000
Pass 1 line 2022, address = 0000:0bee -> LDM R1 M$[MULT_REG_OUT]
Pass 1 line 2024, address = 0000:0bf0 -> STM  M$[MULT_REG_A] R2
Pass 1 line 2025, address = 0000:0bf2 -> STM  M$[MULT_REG_B] 0x0100
Pass 1 line 2026, address = 0000:0bf5 -> LDM R2 M$[MULT_REG_OUT]
Pass 1 line 2028, address = 0000:0bf7 -> STM  M$[MULT_REG_A] R3
Pass 1 line 2030, address = 0000:0bf9 -> STM M$[MULT_REG_B] 0x0010
Pass 1 line 2031, address = 0000:0bfc -> LDM R3 M$[MULT_REG_OUT]
Pass 1 line 2032, address = 0000:0bfe -> EAM.SET 0x0000
Pass 1 line 2033, address = 0000:0c00 -> OR R1 R1 R2
Pass 1 line 2034, address = 0000:0c01 -> OR R1 R1 R3
Pass 1 line 2035, address = 0000:0c02 -> OR R1 R1 R4
Pass 1 line 2036, address = 0000:0c03 -> OR R1 R1 R5
Pass 1 line 2037, address = 0000:0c04 -> CAL emit_word
Pass 1 line 2038, address = 0000:0c06 -> RET
Pass 1 line 2044, address = 0000:0c07 -> ADD R3 0x0000 prompt_text
Pass 1 line 2045, address = 0000:0c0a -> CAL print_string_hardware
Pass 1 line 2046, address = 0000:0c0c -> RET
Pass 1 line 2049, address = 0000:0c0d -> LDM R0 M$[R3]
Pass 1 line 2050, address = 0000:0c0e -> STJ .string_done
Pass 1 line 2051, address = 0000:0c10 -> JEQ R0 0x0000
Pass 1 line 2052, address = 0000:0c12 -> EAM.SET 0x07FF
Pass 1 line 2053, address = 0000:0c14 -> STM M$[0xFFFF] R0
Pass 1 line 2054, address = 0000:0c16 -> EAM.SET 0x0000
Pass 1 line 2055, address = 0000:0c18 -> ADD R3 R3 0x0001
Pass 1 line 2056, address = 0000:0c1a -> STJ .stream_loop
Pass 1 line 2057, address = 0000:0c1c -> JMP
Pass 1 line 2059, address = 0000:0c1d -> RET
Pass 1 line 2061, address = 0000:0c1e -> EAM.SET 0x07FF
Pass 1 line 2062, address = 0000:0c20 -> STM M$[0xFFFF] 0x0045
Pass 1 line 2063, address = 0000:0c23 -> STM M$[0xFFFF] 0x0052
Pass 1 line 2064, address = 0000:0c26 -> STM M$[0xFFFF] 0x0052
Pass 1 line 2065, address = 0000:0c29 -> STM M$[0xFFFF] 0x004F
Pass 1 line 2066, address = 0000:0c2c -> STM M$[0xFFFF] 0x0052
Pass 1 line 2067, address = 0000:0c2f -> STM M$[0xFFFF] 0x000D
Pass 1 line 2068, address = 0000:0c32 -> STM M$[0xFFFF] 0x000A
Pass 1 line 2069, address = 0000:0c35 -> EAM.SET 0x0000
Pass 1 line 2070, address = 0000:0c37 -> RET
Pass 1 line 2072, address = 0000:0c38 -> CAL trigger_syntax_error
Pass 1 line 2073, address = 0000:0c3a -> ADD R0 0x0054 0xDEAD
Pass 1 line 2074, address = 0000:0c3d -> ADD R0 0xDEAC 0x0000
Pass 1 line 2075, address = 0000:0c40 -> ADD R0 R0 0x0001
Pass 1 line 2076, address = 0000:0c42 -> ADD R0 R0 0x0000
Pass 1 line 2077, address = 0000:0c44 -> HLT
Starting Pass 2
ACTUAL EMIT: 0000 | ADD | opcode
ACTUAL EMIT: 0001 | ADD | immediate = 0000
ACTUAL EMIT: 0002 | ADD | immediate = 0060
  actual after = 0003
  emitted = 3
ACTUAL EMIT: 0003 | EAM.SET | opcode
ACTUAL EMIT: 0004 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0005 | STM | opcode
ACTUAL EMIT: 0006 | STM | immediate = 0000
ACTUAL EMIT: 0007 | EAM.SET | opcode
ACTUAL EMIT: 0008 | EAM.SET | immediate = 0000
  actual after = 0009
  emitted = 6
ACTUAL EMIT: 0009 | ADD | opcode
ACTUAL EMIT: 000A | ADD | immediate = 0000
ACTUAL EMIT: 000B | ADD | immediate = 0081
  actual after = 000C
  emitted = 3
ACTUAL EMIT: 000C | STM | opcode
ACTUAL EMIT: 000D | STM | immediate = FFFF
  actual after = 000E
  emitted = 2
ACTUAL EMIT: 000E | CAL | opcode
ACTUAL EMIT: 000F | CAL | immediate = 0C07
  actual after = 0010
  emitted = 2
ACTUAL EMIT: 0010 | XOR | opcode
  actual after = 0011
  emitted = 1
ACTUAL EMIT: 0011 | EAM.SET | opcode
ACTUAL EMIT: 0012 | EAM.SET | immediate = 07FF
  actual after = 0013
  emitted = 2
ACTUAL EMIT: 0013 | LDM | opcode
ACTUAL EMIT: 0014 | LDM | immediate = FFE5
  actual after = 0015
  emitted = 2
ACTUAL EMIT: 0015 | LDM | opcode
ACTUAL EMIT: 0016 | LDM | immediate = FFE6
  actual after = 0017
  emitted = 2
ACTUAL EMIT: 0017 | EAM.SET | opcode
ACTUAL EMIT: 0018 | EAM.SET | immediate = 0000
  actual after = 0019
  emitted = 2
ACTUAL EMIT: 0019 | STJ | opcode
ACTUAL EMIT: 001A | STJ | immediate = 0040
  actual after = 001B
  emitted = 2
ACTUAL EMIT: 001B | JEQ | opcode
ACTUAL EMIT: 001C | JEQ | immediate = 0000
  actual after = 001D
  emitted = 2
ACTUAL EMIT: 001D | STJ | opcode
ACTUAL EMIT: 001E | STJ | immediate = 0060
  actual after = 001F
  emitted = 2
ACTUAL EMIT: 001F | JEQ | opcode
ACTUAL EMIT: 0020 | JEQ | immediate = 000D
  actual after = 0021
  emitted = 2
ACTUAL EMIT: 0021 | EAM.SET | opcode
ACTUAL EMIT: 0022 | EAM.SET | immediate = 0001
  actual after = 0023
  emitted = 2
ACTUAL EMIT: 0023 | STM | opcode
  actual after = 0024
  emitted = 1
ACTUAL EMIT: 0024 | EAM.SET | opcode
ACTUAL EMIT: 0025 | EAM.SET | immediate = 0000
  actual after = 0026
  emitted = 2
ACTUAL EMIT: 0026 | ADD | opcode
ACTUAL EMIT: 0027 | ADD | immediate = 0001
  actual after = 0028
  emitted = 2
ACTUAL EMIT: 0028 | EAM.SET | opcode
ACTUAL EMIT: 0029 | EAM.SET | immediate = 07FF
  actual after = 002A
  emitted = 2
ACTUAL EMIT: 002A | STM | opcode
ACTUAL EMIT: 002B | STM | immediate = FFFF
  actual after = 002C
  emitted = 2
ACTUAL EMIT: 002C | EAM.SET | opcode
ACTUAL EMIT: 002D | EAM.SET | immediate = 0000
  actual after = 002E
  emitted = 2
ACTUAL EMIT: 002E | STJ | opcode
ACTUAL EMIT: 002F | STJ | immediate = 0040
  actual after = 0030
  emitted = 2
ACTUAL EMIT: 0030 | JMP | opcode
  actual after = 0031
  emitted = 1
ACTUAL EMIT: 0031 | XOR | opcode
  actual after = 0032
  emitted = 1
ACTUAL EMIT: 0032 | EAM.SET | opcode
ACTUAL EMIT: 0033 | EAM.SET | immediate = 0001
  actual after = 0034
  emitted = 2
ACTUAL EMIT: 0034 | STM | opcode
  actual after = 0035
  emitted = 1
ACTUAL EMIT: 0035 | EAM.SET | opcode
ACTUAL EMIT: 0036 | EAM.SET | immediate = 0000
  actual after = 0037
  emitted = 2
ACTUAL EMIT: 0037 | EAM.SET | opcode
ACTUAL EMIT: 0038 | EAM.SET | immediate = 07FF
  actual after = 0039
  emitted = 2
ACTUAL EMIT: 0039 | STM | opcode
ACTUAL EMIT: 003A | STM | immediate = FFFF
ACTUAL EMIT: 003B | STM | immediate = 000D
  actual after = 003C
  emitted = 3
ACTUAL EMIT: 003C | STM | opcode
ACTUAL EMIT: 003D | STM | immediate = FFFF
ACTUAL EMIT: 003E | STM | immediate = 000A
  actual after = 003F
  emitted = 3
ACTUAL EMIT: 003F | EAM.SET | opcode
ACTUAL EMIT: 0040 | EAM.SET | immediate = 0000
  actual after = 0041
  emitted = 2
ACTUAL EMIT: 0041 | ADD | opcode
ACTUAL EMIT: 0042 | ADD | immediate = 0000
ACTUAL EMIT: 0043 | ADD | immediate = 0050
  actual after = 0044
  emitted = 3
ACTUAL EMIT: 0044 | EAM.SET | opcode
ACTUAL EMIT: 0045 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0046 | STM | opcode
ACTUAL EMIT: 0047 | STM | immediate = 0000
ACTUAL EMIT: 0048 | EAM.SET | opcode
ACTUAL EMIT: 0049 | EAM.SET | immediate = 0000
  actual after = 004A
  emitted = 6
ACTUAL EMIT: 004A | CAL | opcode
ACTUAL EMIT: 004B | CAL | immediate = 0085
  actual after = 004C
  emitted = 2
ACTUAL EMIT: 004C | CAL | opcode
ACTUAL EMIT: 004D | CAL | immediate = 04CB
  actual after = 004E
  emitted = 2
ACTUAL EMIT: 004E | EAM.SET | opcode
ACTUAL EMIT: 004F | EAM.SET | immediate = 0050
  actual after = 0050
  emitted = 2
ACTUAL EMIT: 0050 | STJ | opcode
ACTUAL EMIT: 0051 | STJ | immediate = 0000
  actual after = 0052
  emitted = 2
ACTUAL EMIT: 0052 | JMP | opcode
  actual after = 0053
  emitted = 1
ACTUAL EMIT: 0053 | STJ | opcode
ACTUAL EMIT: 0054 | STJ | immediate = 002F
  actual after = 0055
  emitted = 2
ACTUAL EMIT: 0055 | JMP | opcode
  actual after = 0056
  emitted = 1
ACTUAL EMIT: 0056 | EAM.SET | opcode
ACTUAL EMIT: 0057 | EAM.SET | immediate = 0030
ACTUAL EMIT: 0058 | ADD | opcode
ACTUAL EMIT: 0059 | ADD | immediate = 0000
ACTUAL EMIT: 005A | ADD | immediate = 0000
ACTUAL EMIT: 005B | EAM.SET | opcode
ACTUAL EMIT: 005C | EAM.SET | immediate = 0000
  actual after = 005D
  emitted = 7
ACTUAL EMIT: 005D | EAM.SET | opcode
ACTUAL EMIT: 005E | EAM.SET | immediate = 0030
ACTUAL EMIT: 005F | STM | opcode
ACTUAL EMIT: 0060 | STM | immediate = 0000
ACTUAL EMIT: 0061 | EAM.SET | opcode
ACTUAL EMIT: 0062 | EAM.SET | immediate = 0000
  actual after = 0063
  emitted = 6
ACTUAL EMIT: 0063 | EAM.SET | opcode
ACTUAL EMIT: 0064 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0065 | STM | opcode
ACTUAL EMIT: 0066 | STM | immediate = 09F0
ACTUAL EMIT: 0067 | EAM.SET | opcode
ACTUAL EMIT: 0068 | EAM.SET | immediate = 0000
  actual after = 0069
  emitted = 6
ACTUAL EMIT: 0069 | EAM.SET | opcode
ACTUAL EMIT: 006A | EAM.SET | immediate = 0001
ACTUAL EMIT: 006B | STM | opcode
ACTUAL EMIT: 006C | STM | immediate = 09F1
ACTUAL EMIT: 006D | EAM.SET | opcode
ACTUAL EMIT: 006E | EAM.SET | immediate = 0000
  actual after = 006F
  emitted = 6
ACTUAL EMIT: 006F | EAM.SET | opcode
ACTUAL EMIT: 0070 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0071 | STM | opcode
ACTUAL EMIT: 0072 | STM | immediate = 09F2
ACTUAL EMIT: 0073 | EAM.SET | opcode
ACTUAL EMIT: 0074 | EAM.SET | immediate = 0000
  actual after = 0075
  emitted = 6
ACTUAL EMIT: 0075 | EAM.SET | opcode
ACTUAL EMIT: 0076 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0077 | STM | opcode
ACTUAL EMIT: 0078 | STM | immediate = 09F3
ACTUAL EMIT: 0079 | EAM.SET | opcode
ACTUAL EMIT: 007A | EAM.SET | immediate = 0000
  actual after = 007B
  emitted = 6
ACTUAL EMIT: 007B | EAM.SET | opcode
ACTUAL EMIT: 007C | EAM.SET | immediate = 0001
ACTUAL EMIT: 007D | STM | opcode
ACTUAL EMIT: 007E | STM | immediate = 09F4
ACTUAL EMIT: 007F | EAM.SET | opcode
ACTUAL EMIT: 0080 | EAM.SET | immediate = 0000
  actual after = 0081
  emitted = 6
ACTUAL EMIT: 0081 | ADD | opcode
ACTUAL EMIT: 0082 | ADD | immediate = FFFF
ACTUAL EMIT: 0083 | ADD | immediate = 0000
  actual after = 0084
  emitted = 3
ACTUAL EMIT: 0084 | EAM.SET | opcode
ACTUAL EMIT: 0085 | EAM.SET | immediate = 0020
ACTUAL EMIT: 0086 | ADD | opcode
ACTUAL EMIT: 0087 | ADD | immediate = 0000
ACTUAL EMIT: 0088 | ADD | immediate = 0000
ACTUAL EMIT: 0089 | EAM.SET | opcode
ACTUAL EMIT: 008A | EAM.SET | immediate = 0000
  actual after = 008B
  emitted = 7
ACTUAL EMIT: 008B | EAM.SET | opcode
ACTUAL EMIT: 008C | EAM.SET | immediate = 0020
ACTUAL EMIT: 008D | ADD | opcode
ACTUAL EMIT: 008E | ADD | immediate = 1000
ACTUAL EMIT: 008F | ADD | immediate = 0000
ACTUAL EMIT: 0090 | EAM.SET | opcode
ACTUAL EMIT: 0091 | EAM.SET | immediate = 0000
  actual after = 0092
  emitted = 7
ACTUAL EMIT: 0092 | EAM.SET | opcode
ACTUAL EMIT: 0093 | EAM.SET | immediate = 0020
ACTUAL EMIT: 0094 | ADD | opcode
ACTUAL EMIT: 0095 | ADD | immediate = 2000
ACTUAL EMIT: 0096 | ADD | immediate = 0000
ACTUAL EMIT: 0097 | EAM.SET | opcode
ACTUAL EMIT: 0098 | EAM.SET | immediate = 0000
  actual after = 0099
  emitted = 7
ACTUAL EMIT: 0099 | ADD | opcode
ACTUAL EMIT: 009A | ADD | immediate = 0000
ACTUAL EMIT: 009B | ADD | immediate = 0000
  actual after = 009C
  emitted = 3
ACTUAL EMIT: 009C | ADD | opcode
ACTUAL EMIT: 009D | ADD | immediate = 0001
  actual after = 009E
  emitted = 2
ACTUAL EMIT: 009E | LDM | opcode
ACTUAL EMIT: 009F | LDM | immediate = 0000
  actual after = 00A0
  emitted = 2
ACTUAL EMIT: 00A0 | STJ | opcode
ACTUAL EMIT: 00A1 | STJ | immediate = 01B8
  actual after = 00A2
  emitted = 2
ACTUAL EMIT: 00A2 | JEQ | opcode
ACTUAL EMIT: 00A3 | JEQ | immediate = 0000
  actual after = 00A4
  emitted = 2
ACTUAL EMIT: 00A4 | STJ | opcode
ACTUAL EMIT: 00A5 | STJ | immediate = 0194
  actual after = 00A6
  emitted = 2
ACTUAL EMIT: 00A6 | JEQ | opcode
ACTUAL EMIT: 00A7 | JEQ | immediate = 0004
  actual after = 00A8
  emitted = 2
ACTUAL EMIT: 00A8 | STJ | opcode
ACTUAL EMIT: 00A9 | STJ | immediate = 00EE
  actual after = 00AA
  emitted = 2
ACTUAL EMIT: 00AA | JLE | opcode
ACTUAL EMIT: 00AB | JLE | immediate = 0020
  actual after = 00AC
  emitted = 2
ACTUAL EMIT: 00AC | STJ | opcode
ACTUAL EMIT: 00AD | STJ | immediate = 0137
  actual after = 00AE
  emitted = 2
ACTUAL EMIT: 00AE | JEQ | opcode
ACTUAL EMIT: 00AF | JEQ | immediate = 0022
  actual after = 00B0
  emitted = 2
ACTUAL EMIT: 00B0 | STJ | opcode
ACTUAL EMIT: 00B1 | STJ | immediate = 01A5
  actual after = 00B2
  emitted = 2
ACTUAL EMIT: 00B2 | JNE | opcode
ACTUAL EMIT: 00B3 | JNE | immediate = 0000
  actual after = 00B4
  emitted = 2
ACTUAL EMIT: 00B4 | STJ | opcode
ACTUAL EMIT: 00B5 | STJ | immediate = 0112
  actual after = 00B6
  emitted = 2
ACTUAL EMIT: 00B6 | JGE | opcode
ACTUAL EMIT: 00B7 | JGE | immediate = 0041
  actual after = 00B8
  emitted = 2
ACTUAL EMIT: 00B8 | STJ | opcode
ACTUAL EMIT: 00B9 | STJ | immediate = 0165
  actual after = 00BA
  emitted = 2
ACTUAL EMIT: 00BA | JGE | opcode
ACTUAL EMIT: 00BB | JGE | immediate = 0030
  actual after = 00BC
  emitted = 2
ACTUAL EMIT: 00BC | STJ | opcode
ACTUAL EMIT: 00BD | STJ | immediate = 017B
  actual after = 00BE
  emitted = 2
ACTUAL EMIT: 00BE | JMP | opcode
  actual after = 00BF
  emitted = 1
ACTUAL EMIT: 00BF | STJ | opcode
ACTUAL EMIT: 00C0 | STJ | immediate = 00FD
  actual after = 00C1
  emitted = 2
ACTUAL EMIT: 00C1 | JEQ | opcode
ACTUAL EMIT: 00C2 | JEQ | immediate = 0001
  actual after = 00C3
  emitted = 2
ACTUAL EMIT: 00C3 | STJ | opcode
ACTUAL EMIT: 00C4 | STJ | immediate = 0104
  actual after = 00C5
  emitted = 2
ACTUAL EMIT: 00C5 | JEQ | opcode
ACTUAL EMIT: 00C6 | JEQ | immediate = 0002
  actual after = 00C7
  emitted = 2
ACTUAL EMIT: 00C7 | STJ | opcode
ACTUAL EMIT: 00C8 | STJ | immediate = 010B
  actual after = 00C9
  emitted = 2
ACTUAL EMIT: 00C9 | JEQ | opcode
ACTUAL EMIT: 00CA | JEQ | immediate = 0003
  actual after = 00CB
  emitted = 2
ACTUAL EMIT: 00CB | STJ | opcode
ACTUAL EMIT: 00CC | STJ | immediate = 00CB
  actual after = 00CD
  emitted = 2
ACTUAL EMIT: 00CD | JMP | opcode
  actual after = 00CE
  emitted = 1
ACTUAL EMIT: 00CE | CAL | opcode
ACTUAL EMIT: 00CF | CAL | immediate = 01FE
  actual after = 00D0
  emitted = 2
ACTUAL EMIT: 00D0 | XOR | opcode
  actual after = 00D1
  emitted = 1
ACTUAL EMIT: 00D1 | XOR | opcode
  actual after = 00D2
  emitted = 1
ACTUAL EMIT: 00D2 | STJ | opcode
ACTUAL EMIT: 00D3 | STJ | immediate = 00CB
  actual after = 00D4
  emitted = 2
ACTUAL EMIT: 00D4 | JMP | opcode
  actual after = 00D5
  emitted = 1
ACTUAL EMIT: 00D5 | CAL | opcode
ACTUAL EMIT: 00D6 | CAL | immediate = 02C0
  actual after = 00D7
  emitted = 2
ACTUAL EMIT: 00D7 | XOR | opcode
  actual after = 00D8
  emitted = 1
ACTUAL EMIT: 00D8 | XOR | opcode
  actual after = 00D9
  emitted = 1
ACTUAL EMIT: 00D9 | STJ | opcode
ACTUAL EMIT: 00DA | STJ | immediate = 00CB
  actual after = 00DB
  emitted = 2
ACTUAL EMIT: 00DB | JMP | opcode
  actual after = 00DC
  emitted = 1
ACTUAL EMIT: 00DC | CAL | opcode
ACTUAL EMIT: 00DD | CAL | immediate = 0359
  actual after = 00DE
  emitted = 2
ACTUAL EMIT: 00DE | XOR | opcode
  actual after = 00DF
  emitted = 1
ACTUAL EMIT: 00DF | XOR | opcode
  actual after = 00E0
  emitted = 1
ACTUAL EMIT: 00E0 | STJ | opcode
ACTUAL EMIT: 00E1 | STJ | immediate = 00CB
  actual after = 00E2
  emitted = 2
ACTUAL EMIT: 00E2 | JMP | opcode
  actual after = 00E3
  emitted = 1
ACTUAL EMIT: 00E3 | STJ | opcode
ACTUAL EMIT: 00E4 | STJ | immediate = 011B
  actual after = 00E5
  emitted = 2
ACTUAL EMIT: 00E5 | JLT | opcode
ACTUAL EMIT: 00E6 | JLT | immediate = 0041
  actual after = 00E7
  emitted = 2
ACTUAL EMIT: 00E7 | JGT | opcode
ACTUAL EMIT: 00E8 | JGT | immediate = 005A
  actual after = 00E9
  emitted = 2
ACTUAL EMIT: 00E9 | STJ | opcode
ACTUAL EMIT: 00EA | STJ | immediate = 0127
  actual after = 00EB
  emitted = 2
ACTUAL EMIT: 00EB | JMP | opcode
  actual after = 00EC
  emitted = 1
ACTUAL EMIT: 00EC | STJ | opcode
ACTUAL EMIT: 00ED | STJ | immediate = 0130
  actual after = 00EE
  emitted = 2
ACTUAL EMIT: 00EE | JLT | opcode
ACTUAL EMIT: 00EF | JLT | immediate = 0061
  actual after = 00F0
  emitted = 2
ACTUAL EMIT: 00F0 | JGT | opcode
ACTUAL EMIT: 00F1 | JGT | immediate = 007A
  actual after = 00F2
  emitted = 2
ACTUAL EMIT: 00F2 | STJ | opcode
ACTUAL EMIT: 00F3 | STJ | immediate = 0127
  actual after = 00F4
  emitted = 2
ACTUAL EMIT: 00F4 | JMP | opcode
  actual after = 00F5
  emitted = 1
ACTUAL EMIT: 00F5 | STJ | opcode
ACTUAL EMIT: 00F6 | STJ | immediate = 0130
  actual after = 00F7
  emitted = 2
ACTUAL EMIT: 00F7 | JMP | opcode
  actual after = 00F8
  emitted = 1
ACTUAL EMIT: 00F8 | STM | opcode
  actual after = 00F9
  emitted = 1
ACTUAL EMIT: 00F9 | ADD | opcode
ACTUAL EMIT: 00FA | ADD | immediate = 0001
  actual after = 00FB
  emitted = 2
ACTUAL EMIT: 00FB | ADD | opcode
ACTUAL EMIT: 00FC | ADD | immediate = 0001
ACTUAL EMIT: 00FD | ADD | immediate = 0000
  actual after = 00FE
  emitted = 3
ACTUAL EMIT: 00FE | STJ | opcode
ACTUAL EMIT: 00FF | STJ | immediate = 00CB
  actual after = 0100
  emitted = 2
ACTUAL EMIT: 0100 | JMP | opcode
  actual after = 0101
  emitted = 1
ACTUAL EMIT: 0101 | CAL | opcode
ACTUAL EMIT: 0102 | CAL | immediate = 01FE
  actual after = 0103
  emitted = 2
ACTUAL EMIT: 0103 | XOR | opcode
  actual after = 0104
  emitted = 1
ACTUAL EMIT: 0104 | XOR | opcode
  actual after = 0105
  emitted = 1
ACTUAL EMIT: 0105 | STJ | opcode
ACTUAL EMIT: 0106 | STJ | immediate = 00CB
  actual after = 0107
  emitted = 2
ACTUAL EMIT: 0107 | JMP | opcode
  actual after = 0108
  emitted = 1
ACTUAL EMIT: 0108 | STJ | opcode
ACTUAL EMIT: 0109 | STJ | immediate = 0146
  actual after = 010A
  emitted = 2
ACTUAL EMIT: 010A | JEQ | opcode
ACTUAL EMIT: 010B | JEQ | immediate = 0001
  actual after = 010C
  emitted = 2
ACTUAL EMIT: 010C | STJ | opcode
ACTUAL EMIT: 010D | STJ | immediate = 014D
  actual after = 010E
  emitted = 2
ACTUAL EMIT: 010E | JEQ | opcode
ACTUAL EMIT: 010F | JEQ | immediate = 0002
  actual after = 0110
  emitted = 2
ACTUAL EMIT: 0110 | STJ | opcode
ACTUAL EMIT: 0111 | STJ | immediate = 0154
  actual after = 0112
  emitted = 2
ACTUAL EMIT: 0112 | JEQ | opcode
ACTUAL EMIT: 0113 | JEQ | immediate = 0003
  actual after = 0114
  emitted = 2
ACTUAL EMIT: 0114 | STJ | opcode
ACTUAL EMIT: 0115 | STJ | immediate = 0158
  actual after = 0116
  emitted = 2
ACTUAL EMIT: 0116 | JMP | opcode
  actual after = 0117
  emitted = 1
ACTUAL EMIT: 0117 | CAL | opcode
ACTUAL EMIT: 0118 | CAL | immediate = 01FE
  actual after = 0119
  emitted = 2
ACTUAL EMIT: 0119 | XOR | opcode
  actual after = 011A
  emitted = 1
ACTUAL EMIT: 011A | XOR | opcode
  actual after = 011B
  emitted = 1
ACTUAL EMIT: 011B | STJ | opcode
ACTUAL EMIT: 011C | STJ | immediate = 0158
  actual after = 011D
  emitted = 2
ACTUAL EMIT: 011D | JMP | opcode
  actual after = 011E
  emitted = 1
ACTUAL EMIT: 011E | CAL | opcode
ACTUAL EMIT: 011F | CAL | immediate = 02C0
  actual after = 0120
  emitted = 2
ACTUAL EMIT: 0120 | XOR | opcode
  actual after = 0121
  emitted = 1
ACTUAL EMIT: 0121 | XOR | opcode
  actual after = 0122
  emitted = 1
ACTUAL EMIT: 0122 | STJ | opcode
ACTUAL EMIT: 0123 | STJ | immediate = 0158
  actual after = 0124
  emitted = 2
ACTUAL EMIT: 0124 | JMP | opcode
  actual after = 0125
  emitted = 1
ACTUAL EMIT: 0125 | CAL | opcode
ACTUAL EMIT: 0126 | CAL | immediate = 0359
  actual after = 0127
  emitted = 2
ACTUAL EMIT: 0127 | XOR | opcode
  actual after = 0128
  emitted = 1
ACTUAL EMIT: 0128 | XOR | opcode
  actual after = 0129
  emitted = 1
ACTUAL EMIT: 0129 | ADD | opcode
ACTUAL EMIT: 012A | ADD | immediate = 0004
ACTUAL EMIT: 012B | ADD | immediate = 0000
  actual after = 012C
  emitted = 3
ACTUAL EMIT: 012C | EAM.SET | opcode
ACTUAL EMIT: 012D | EAM.SET | immediate = 0020
ACTUAL EMIT: 012E | ADD | opcode
ACTUAL EMIT: 012F | ADD | immediate = 0000
ACTUAL EMIT: 0130 | ADD | immediate = 3000
ACTUAL EMIT: 0131 | EAM.SET | opcode
ACTUAL EMIT: 0132 | EAM.SET | immediate = 0000
  actual after = 0133
  emitted = 7
ACTUAL EMIT: 0133 | STJ | opcode
ACTUAL EMIT: 0134 | STJ | immediate = 00CB
  actual after = 0135
  emitted = 2
ACTUAL EMIT: 0135 | JMP | opcode
  actual after = 0136
  emitted = 1
ACTUAL EMIT: 0136 | STJ | opcode
ACTUAL EMIT: 0137 | STJ | immediate = 0174
  actual after = 0138
  emitted = 2
ACTUAL EMIT: 0138 | JLT | opcode
ACTUAL EMIT: 0139 | JLT | immediate = 0030
  actual after = 013A
  emitted = 2
ACTUAL EMIT: 013A | JGT | opcode
ACTUAL EMIT: 013B | JGT | immediate = 0039
  actual after = 013C
  emitted = 2
ACTUAL EMIT: 013C | ADD | opcode
ACTUAL EMIT: 013D | ADD | immediate = 0002
ACTUAL EMIT: 013E | ADD | immediate = 0000
  actual after = 013F
  emitted = 3
ACTUAL EMIT: 013F | STM | opcode
  actual after = 0140
  emitted = 1
ACTUAL EMIT: 0140 | ADD | opcode
ACTUAL EMIT: 0141 | ADD | immediate = 0001
  actual after = 0142
  emitted = 2
ACTUAL EMIT: 0142 | STJ | opcode
ACTUAL EMIT: 0143 | STJ | immediate = 00CB
  actual after = 0144
  emitted = 2
ACTUAL EMIT: 0144 | JMP | opcode
  actual after = 0145
  emitted = 1
ACTUAL EMIT: 0145 | CAL | opcode
ACTUAL EMIT: 0146 | CAL | immediate = 02C0
  actual after = 0147
  emitted = 2
ACTUAL EMIT: 0147 | XOR | opcode
  actual after = 0148
  emitted = 1
ACTUAL EMIT: 0148 | XOR | opcode
  actual after = 0149
  emitted = 1
ACTUAL EMIT: 0149 | STJ | opcode
ACTUAL EMIT: 014A | STJ | immediate = 00CB
  actual after = 014B
  emitted = 2
ACTUAL EMIT: 014B | JMP | opcode
  actual after = 014C
  emitted = 1
ACTUAL EMIT: 014C | ADD | opcode
ACTUAL EMIT: 014D | ADD | immediate = 0003
ACTUAL EMIT: 014E | ADD | immediate = 0000
  actual after = 014F
  emitted = 3
ACTUAL EMIT: 014F | STM | opcode
  actual after = 0150
  emitted = 1
ACTUAL EMIT: 0150 | ADD | opcode
ACTUAL EMIT: 0151 | ADD | immediate = 0001
  actual after = 0152
  emitted = 2
ACTUAL EMIT: 0152 | EAM.SET | opcode
ACTUAL EMIT: 0153 | EAM.SET | immediate = 0020
ACTUAL EMIT: 0154 | ADD | opcode
ACTUAL EMIT: 0155 | ADD | immediate = 2000
ACTUAL EMIT: 0156 | ADD | immediate = 0000
ACTUAL EMIT: 0157 | EAM.SET | opcode
ACTUAL EMIT: 0158 | EAM.SET | immediate = 0000
  actual after = 0159
  emitted = 7
ACTUAL EMIT: 0159 | SUB | opcode
  actual after = 015A
  emitted = 1
ACTUAL EMIT: 015A | STJ | opcode
ACTUAL EMIT: 015B | STJ | immediate = 0191
  actual after = 015C
  emitted = 2
ACTUAL EMIT: 015C | JLT | opcode
ACTUAL EMIT: 015D | JLT | immediate = 0002
  actual after = 015E
  emitted = 2
ACTUAL EMIT: 015E | CAL | opcode
ACTUAL EMIT: 015F | CAL | immediate = 0359
  actual after = 0160
  emitted = 2
ACTUAL EMIT: 0160 | XOR | opcode
  actual after = 0161
  emitted = 1
ACTUAL EMIT: 0161 | XOR | opcode
  actual after = 0162
  emitted = 1
ACTUAL EMIT: 0162 | STJ | opcode
ACTUAL EMIT: 0163 | STJ | immediate = 00CB
  actual after = 0164
  emitted = 2
ACTUAL EMIT: 0164 | JMP | opcode
  actual after = 0165
  emitted = 1
ACTUAL EMIT: 0165 | STJ | opcode
ACTUAL EMIT: 0166 | STJ | immediate = 019E
  actual after = 0167
  emitted = 2
ACTUAL EMIT: 0167 | JEQ | opcode
ACTUAL EMIT: 0168 | JEQ | immediate = 0022
  actual after = 0169
  emitted = 2
ACTUAL EMIT: 0169 | STM | opcode
  actual after = 016A
  emitted = 1
ACTUAL EMIT: 016A | ADD | opcode
ACTUAL EMIT: 016B | ADD | immediate = 0001
  actual after = 016C
  emitted = 2
ACTUAL EMIT: 016C | STJ | opcode
ACTUAL EMIT: 016D | STJ | immediate = 00CB
  actual after = 016E
  emitted = 2
ACTUAL EMIT: 016E | JMP | opcode
  actual after = 016F
  emitted = 1
ACTUAL EMIT: 016F | CAL | opcode
ACTUAL EMIT: 0170 | CAL | immediate = 03B0
  actual after = 0171
  emitted = 2
ACTUAL EMIT: 0171 | XOR | opcode
  actual after = 0172
  emitted = 1
ACTUAL EMIT: 0172 | XOR | opcode
  actual after = 0173
  emitted = 1
ACTUAL EMIT: 0173 | STJ | opcode
ACTUAL EMIT: 0174 | STJ | immediate = 00CB
  actual after = 0175
  emitted = 2
ACTUAL EMIT: 0175 | JMP | opcode
  actual after = 0176
  emitted = 1
ACTUAL EMIT: 0176 | STJ | opcode
ACTUAL EMIT: 0177 | STJ | immediate = 0112
  actual after = 0178
  emitted = 2
ACTUAL EMIT: 0178 | JEQ | opcode
ACTUAL EMIT: 0179 | JEQ | immediate = 0001
  actual after = 017A
  emitted = 2
ACTUAL EMIT: 017A | STJ | opcode
ACTUAL EMIT: 017B | STJ | immediate = 0165
  actual after = 017C
  emitted = 2
ACTUAL EMIT: 017C | JEQ | opcode
ACTUAL EMIT: 017D | JEQ | immediate = 0002
  actual after = 017E
  emitted = 2
ACTUAL EMIT: 017E | STJ | opcode
ACTUAL EMIT: 017F | STJ | immediate = 017B
  actual after = 0180
  emitted = 2
ACTUAL EMIT: 0180 | JEQ | opcode
ACTUAL EMIT: 0181 | JEQ | immediate = 0003
  actual after = 0182
  emitted = 2
ACTUAL EMIT: 0182 | STJ | opcode
ACTUAL EMIT: 0183 | STJ | immediate = 0194
  actual after = 0184
  emitted = 2
ACTUAL EMIT: 0184 | JEQ | opcode
ACTUAL EMIT: 0185 | JEQ | immediate = 0004
  actual after = 0186
  emitted = 2
ACTUAL EMIT: 0186 | STJ | opcode
ACTUAL EMIT: 0187 | STJ | immediate = 00CB
  actual after = 0188
  emitted = 2
ACTUAL EMIT: 0188 | JMP | opcode
  actual after = 0189
  emitted = 1
ACTUAL EMIT: 0189 | STJ | opcode
ACTUAL EMIT: 018A | STJ | immediate = 01CB
  actual after = 018B
  emitted = 2
ACTUAL EMIT: 018B | JEQ | opcode
ACTUAL EMIT: 018C | JEQ | immediate = 0001
  actual after = 018D
  emitted = 2
ACTUAL EMIT: 018D | STJ | opcode
ACTUAL EMIT: 018E | STJ | immediate = 01D0
  actual after = 018F
  emitted = 2
ACTUAL EMIT: 018F | JEQ | opcode
ACTUAL EMIT: 0190 | JEQ | immediate = 0002
  actual after = 0191
  emitted = 2
ACTUAL EMIT: 0191 | STJ | opcode
ACTUAL EMIT: 0192 | STJ | immediate = 01D5
  actual after = 0193
  emitted = 2
ACTUAL EMIT: 0193 | JEQ | opcode
ACTUAL EMIT: 0194 | JEQ | immediate = 0003
  actual after = 0195
  emitted = 2
ACTUAL EMIT: 0195 | STJ | opcode
ACTUAL EMIT: 0196 | STJ | immediate = 01DA
  actual after = 0197
  emitted = 2
ACTUAL EMIT: 0197 | JEQ | opcode
ACTUAL EMIT: 0198 | JEQ | immediate = 0004
  actual after = 0199
  emitted = 2
ACTUAL EMIT: 0199 | STJ | opcode
ACTUAL EMIT: 019A | STJ | immediate = 01DF
  actual after = 019B
  emitted = 2
ACTUAL EMIT: 019B | JMP | opcode
  actual after = 019C
  emitted = 1
ACTUAL EMIT: 019C | CAL | opcode
ACTUAL EMIT: 019D | CAL | immediate = 01FE
  actual after = 019E
  emitted = 2
ACTUAL EMIT: 019E | STJ | opcode
ACTUAL EMIT: 019F | STJ | immediate = 01DF
  actual after = 01A0
  emitted = 2
ACTUAL EMIT: 01A0 | JMP | opcode
  actual after = 01A1
  emitted = 1
ACTUAL EMIT: 01A1 | CAL | opcode
ACTUAL EMIT: 01A2 | CAL | immediate = 02C0
  actual after = 01A3
  emitted = 2
ACTUAL EMIT: 01A3 | STJ | opcode
ACTUAL EMIT: 01A4 | STJ | immediate = 01DF
  actual after = 01A5
  emitted = 2
ACTUAL EMIT: 01A5 | JMP | opcode
  actual after = 01A6
  emitted = 1
ACTUAL EMIT: 01A6 | CAL | opcode
ACTUAL EMIT: 01A7 | CAL | immediate = 0359
  actual after = 01A8
  emitted = 2
ACTUAL EMIT: 01A8 | STJ | opcode
ACTUAL EMIT: 01A9 | STJ | immediate = 01DF
  actual after = 01AA
  emitted = 2
ACTUAL EMIT: 01AA | JMP | opcode
  actual after = 01AB
  emitted = 1
ACTUAL EMIT: 01AB | CAL | opcode
ACTUAL EMIT: 01AC | CAL | immediate = 0C1E
  actual after = 01AD
  emitted = 2
ACTUAL EMIT: 01AD | STJ | opcode
ACTUAL EMIT: 01AE | STJ | immediate = 01DF
  actual after = 01AF
  emitted = 2
ACTUAL EMIT: 01AF | JMP | opcode
  actual after = 01B0
  emitted = 1
ACTUAL EMIT: 01B0 | EAM.SET | opcode
ACTUAL EMIT: 01B1 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01B2 | LDM | opcode
ACTUAL EMIT: 01B3 | LDM | immediate = 09F0
ACTUAL EMIT: 01B4 | EAM.SET | opcode
ACTUAL EMIT: 01B5 | EAM.SET | immediate = 0000
  actual after = 01B6
  emitted = 6
ACTUAL EMIT: 01B6 | EAM.SET | opcode
ACTUAL EMIT: 01B7 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01B8 | LDM | opcode
ACTUAL EMIT: 01B9 | LDM | immediate = 09F1
ACTUAL EMIT: 01BA | EAM.SET | opcode
ACTUAL EMIT: 01BB | EAM.SET | immediate = 0000
  actual after = 01BC
  emitted = 6
ACTUAL EMIT: 01BC | EAM.SET | opcode
ACTUAL EMIT: 01BD | EAM.SET | immediate = 0001
ACTUAL EMIT: 01BE | LDM | opcode
ACTUAL EMIT: 01BF | LDM | immediate = 09F2
ACTUAL EMIT: 01C0 | EAM.SET | opcode
ACTUAL EMIT: 01C1 | EAM.SET | immediate = 0000
  actual after = 01C2
  emitted = 6
ACTUAL EMIT: 01C2 | EAM.SET | opcode
ACTUAL EMIT: 01C3 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01C4 | LDM | opcode
ACTUAL EMIT: 01C5 | LDM | immediate = 09F3
ACTUAL EMIT: 01C6 | EAM.SET | opcode
ACTUAL EMIT: 01C7 | EAM.SET | immediate = 0000
  actual after = 01C8
  emitted = 6
ACTUAL EMIT: 01C8 | EAM.SET | opcode
ACTUAL EMIT: 01C9 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01CA | LDM | opcode
ACTUAL EMIT: 01CB | LDM | immediate = 09F4
ACTUAL EMIT: 01CC | EAM.SET | opcode
ACTUAL EMIT: 01CD | EAM.SET | immediate = 0000
  actual after = 01CE
  emitted = 6
ACTUAL EMIT: 01CE | RET | opcode
  actual after = 01CF
  emitted = 1
ACTUAL EMIT: 01CF | EAM.SET | opcode
ACTUAL EMIT: 01D0 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01D1 | STM | opcode
ACTUAL EMIT: 01D2 | STM | immediate = 09F5
ACTUAL EMIT: 01D3 | EAM.SET | opcode
ACTUAL EMIT: 01D4 | EAM.SET | immediate = 0000
  actual after = 01D5
  emitted = 6
ACTUAL EMIT: 01D5 | EAM.SET | opcode
ACTUAL EMIT: 01D6 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01D7 | STM | opcode
ACTUAL EMIT: 01D8 | STM | immediate = 09F6
ACTUAL EMIT: 01D9 | EAM.SET | opcode
ACTUAL EMIT: 01DA | EAM.SET | immediate = 0000
  actual after = 01DB
  emitted = 6
ACTUAL EMIT: 01DB | EAM.SET | opcode
ACTUAL EMIT: 01DC | EAM.SET | immediate = 0001
ACTUAL EMIT: 01DD | STM | opcode
ACTUAL EMIT: 01DE | STM | immediate = 09F7
ACTUAL EMIT: 01DF | EAM.SET | opcode
ACTUAL EMIT: 01E0 | EAM.SET | immediate = 0000
  actual after = 01E1
  emitted = 6
ACTUAL EMIT: 01E1 | EAM.SET | opcode
ACTUAL EMIT: 01E2 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01E3 | STM | opcode
ACTUAL EMIT: 01E4 | STM | immediate = 09F3
ACTUAL EMIT: 01E5 | EAM.SET | opcode
ACTUAL EMIT: 01E6 | EAM.SET | immediate = 0000
  actual after = 01E7
  emitted = 6
ACTUAL EMIT: 01E7 | EAM.SET | opcode
ACTUAL EMIT: 01E8 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01E9 | STM | opcode
ACTUAL EMIT: 01EA | STM | immediate = 09F2
ACTUAL EMIT: 01EB | EAM.SET | opcode
ACTUAL EMIT: 01EC | EAM.SET | immediate = 0000
  actual after = 01ED
  emitted = 6
ACTUAL EMIT: 01ED | EAM.SET | opcode
ACTUAL EMIT: 01EE | EAM.SET | immediate = 0001
ACTUAL EMIT: 01EF | STM | opcode
ACTUAL EMIT: 01F0 | STM | immediate = 09F4
ACTUAL EMIT: 01F1 | EAM.SET | opcode
ACTUAL EMIT: 01F2 | EAM.SET | immediate = 0000
  actual after = 01F3
  emitted = 6
ACTUAL EMIT: 01F3 | EAM.SET | opcode
ACTUAL EMIT: 01F4 | EAM.SET | immediate = 0001
ACTUAL EMIT: 01F5 | STM | opcode
ACTUAL EMIT: 01F6 | STM | immediate = 09F1
ACTUAL EMIT: 01F7 | EAM.SET | opcode
ACTUAL EMIT: 01F8 | EAM.SET | immediate = 0000
  actual after = 01F9
  emitted = 6
ACTUAL EMIT: 01F9 | EAM.SET | opcode
ACTUAL EMIT: 01FA | EAM.SET | immediate = 0001
ACTUAL EMIT: 01FB | STM | opcode
ACTUAL EMIT: 01FC | STM | immediate = 09F0
ACTUAL EMIT: 01FD | EAM.SET | opcode
ACTUAL EMIT: 01FE | EAM.SET | immediate = 0000
  actual after = 01FF
  emitted = 6
ACTUAL EMIT: 01FF | STJ | opcode
ACTUAL EMIT: 0200 | STJ | immediate = 028F
  actual after = 0201
  emitted = 2
ACTUAL EMIT: 0201 | JEQ | opcode
ACTUAL EMIT: 0202 | JEQ | immediate = 0000
  actual after = 0203
  emitted = 2
ACTUAL EMIT: 0203 | XOR | opcode
  actual after = 0204
  emitted = 1
ACTUAL EMIT: 0204 | ADD | opcode
ACTUAL EMIT: 0205 | ADD | immediate = 0000
ACTUAL EMIT: 0206 | ADD | immediate = 1505
  actual after = 0207
  emitted = 3
ACTUAL EMIT: 0207 | XOR | opcode
  actual after = 0208
  emitted = 1
ACTUAL EMIT: 0208 | EAM.SET | opcode
ACTUAL EMIT: 0209 | EAM.SET | immediate = 0020
ACTUAL EMIT: 020A | ADD | opcode
ACTUAL EMIT: 020B | ADD | immediate = 0000
ACTUAL EMIT: 020C | ADD | immediate = 0000
ACTUAL EMIT: 020D | EAM.SET | opcode
ACTUAL EMIT: 020E | EAM.SET | immediate = 0000
  actual after = 020F
  emitted = 7
ACTUAL EMIT: 020F | ADD | opcode
  actual after = 0210
  emitted = 1
ACTUAL EMIT: 0210 | LDM | opcode
  actual after = 0211
  emitted = 1
ACTUAL EMIT: 0211 | STJ | opcode
ACTUAL EMIT: 0212 | STJ | immediate = 0248
  actual after = 0213
  emitted = 2
ACTUAL EMIT: 0213 | JLT | opcode
ACTUAL EMIT: 0214 | JLT | immediate = 0041
  actual after = 0215
  emitted = 2
ACTUAL EMIT: 0215 | JGT | opcode
ACTUAL EMIT: 0216 | JGT | immediate = 005A
  actual after = 0217
  emitted = 2
ACTUAL EMIT: 0217 | ADD | opcode
ACTUAL EMIT: 0218 | ADD | immediate = 0020
  actual after = 0219
  emitted = 2
ACTUAL EMIT: 0219 | EAM.SET | opcode
ACTUAL EMIT: 021A | EAM.SET | immediate = 07FF
  actual after = 021B
  emitted = 2
ACTUAL EMIT: 021B | STM | opcode
ACTUAL EMIT: 021C | STM | immediate = FFFD
  actual after = 021D
  emitted = 2
ACTUAL EMIT: 021D | STM | opcode
ACTUAL EMIT: 021E | STM | immediate = FFFC
ACTUAL EMIT: 021F | STM | immediate = 0021
  actual after = 0220
  emitted = 3
ACTUAL EMIT: 0220 | LDM | opcode
ACTUAL EMIT: 0221 | LDM | immediate = FFFA
  actual after = 0222
  emitted = 2
ACTUAL EMIT: 0222 | LDM | opcode
ACTUAL EMIT: 0223 | LDM | immediate = FFFB
  actual after = 0224
  emitted = 2
ACTUAL EMIT: 0224 | STM | opcode
ACTUAL EMIT: 0225 | STM | immediate = FFEC
  actual after = 0226
  emitted = 2
ACTUAL EMIT: 0226 | STM | opcode
ACTUAL EMIT: 0227 | STM | immediate = FFED
  actual after = 0228
  emitted = 2
ACTUAL EMIT: 0228 | STM | opcode
ACTUAL EMIT: 0229 | STM | immediate = FFFD
  actual after = 022A
  emitted = 2
ACTUAL EMIT: 022A | STM | opcode
ACTUAL EMIT: 022B | STM | immediate = FFFC
ACTUAL EMIT: 022C | STM | immediate = 0000
  actual after = 022D
  emitted = 3
ACTUAL EMIT: 022D | LDM | opcode
ACTUAL EMIT: 022E | LDM | immediate = FFFB
  actual after = 022F
  emitted = 2
ACTUAL EMIT: 022F | LDM | opcode
ACTUAL EMIT: 0230 | LDM | immediate = FFFA
  actual after = 0231
  emitted = 2
ACTUAL EMIT: 0231 | STM | opcode
ACTUAL EMIT: 0232 | STM | immediate = FFEA
  actual after = 0233
  emitted = 2
ACTUAL EMIT: 0233 | STM | opcode
ACTUAL EMIT: 0234 | STM | immediate = FFEB
  actual after = 0235
  emitted = 2
ACTUAL EMIT: 0235 | STM | opcode
ACTUAL EMIT: 0236 | STM | immediate = FFE9
ACTUAL EMIT: 0237 | STM | immediate = 0000
  actual after = 0238
  emitted = 3
ACTUAL EMIT: 0238 | LDM | opcode
ACTUAL EMIT: 0239 | LDM | immediate = FFE8
  actual after = 023A
  emitted = 2
ACTUAL EMIT: 023A | LDM | opcode
ACTUAL EMIT: 023B | LDM | immediate = FFE7
  actual after = 023C
  emitted = 2
ACTUAL EMIT: 023C | EAM.SET | opcode
ACTUAL EMIT: 023D | EAM.SET | immediate = 0000
  actual after = 023E
  emitted = 2
ACTUAL EMIT: 023E | ADD | opcode
  actual after = 023F
  emitted = 1
ACTUAL EMIT: 023F | STJ | opcode
ACTUAL EMIT: 0240 | STJ | immediate = 0273
  actual after = 0241
  emitted = 2
ACTUAL EMIT: 0241 | JGE | opcode
  actual after = 0242
  emitted = 1
ACTUAL EMIT: 0242 | ADD | opcode
ACTUAL EMIT: 0243 | ADD | immediate = 0001
  actual after = 0244
  emitted = 2
ACTUAL EMIT: 0244 | ADD | opcode
ACTUAL EMIT: 0245 | ADD | immediate = 0001
  actual after = 0246
  emitted = 2
ACTUAL EMIT: 0246 | STJ | opcode
ACTUAL EMIT: 0247 | STJ | immediate = 0237
  actual after = 0248
  emitted = 2
ACTUAL EMIT: 0248 | JNE | opcode
  actual after = 0249
  emitted = 1
ACTUAL EMIT: 0249 | EAM.SET | opcode
ACTUAL EMIT: 024A | EAM.SET | immediate = 0001
ACTUAL EMIT: 024B | LDM | opcode
ACTUAL EMIT: 024C | LDM | immediate = 09F8
ACTUAL EMIT: 024D | EAM.SET | opcode
ACTUAL EMIT: 024E | EAM.SET | immediate = 0000
  actual after = 024F
  emitted = 6
ACTUAL EMIT: 024F | ADD | opcode
ACTUAL EMIT: 0250 | ADD | immediate = 1000
  actual after = 0251
  emitted = 2
ACTUAL EMIT: 0251 | STM | opcode
  actual after = 0252
  emitted = 1
ACTUAL EMIT: 0252 | ADD | opcode
ACTUAL EMIT: 0253 | ADD | immediate = 0001
  actual after = 0254
  emitted = 2
ACTUAL EMIT: 0254 | STM | opcode
  actual after = 0255
  emitted = 1
ACTUAL EMIT: 0255 | ADD | opcode
ACTUAL EMIT: 0256 | ADD | immediate = 0001
  actual after = 0257
  emitted = 2
ACTUAL EMIT: 0257 | STM | opcode
  actual after = 0258
  emitted = 1
ACTUAL EMIT: 0258 | ADD | opcode
ACTUAL EMIT: 0259 | ADD | immediate = 0001
  actual after = 025A
  emitted = 2
ACTUAL EMIT: 025A | EAM.SET | opcode
ACTUAL EMIT: 025B | EAM.SET | immediate = 0001
ACTUAL EMIT: 025C | STM | opcode
ACTUAL EMIT: 025D | STM | immediate = 09F8
ACTUAL EMIT: 025E | EAM.SET | opcode
ACTUAL EMIT: 025F | EAM.SET | immediate = 0000
  actual after = 0260
  emitted = 6
ACTUAL EMIT: 0260 | EAM.SET | opcode
ACTUAL EMIT: 0261 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0262 | LDM | opcode
ACTUAL EMIT: 0263 | LDM | immediate = 09F0
ACTUAL EMIT: 0264 | EAM.SET | opcode
ACTUAL EMIT: 0265 | EAM.SET | immediate = 0000
  actual after = 0266
  emitted = 6
ACTUAL EMIT: 0266 | EAM.SET | opcode
ACTUAL EMIT: 0267 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0268 | LDM | opcode
ACTUAL EMIT: 0269 | LDM | immediate = 09F1
ACTUAL EMIT: 026A | EAM.SET | opcode
ACTUAL EMIT: 026B | EAM.SET | immediate = 0000
  actual after = 026C
  emitted = 6
ACTUAL EMIT: 026C | EAM.SET | opcode
ACTUAL EMIT: 026D | EAM.SET | immediate = 0001
ACTUAL EMIT: 026E | LDM | opcode
ACTUAL EMIT: 026F | LDM | immediate = 09F2
ACTUAL EMIT: 0270 | EAM.SET | opcode
ACTUAL EMIT: 0271 | EAM.SET | immediate = 0000
  actual after = 0272
  emitted = 6
ACTUAL EMIT: 0272 | EAM.SET | opcode
ACTUAL EMIT: 0273 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0274 | LDM | opcode
ACTUAL EMIT: 0275 | LDM | immediate = 09F3
ACTUAL EMIT: 0276 | EAM.SET | opcode
ACTUAL EMIT: 0277 | EAM.SET | immediate = 0000
  actual after = 0278
  emitted = 6
ACTUAL EMIT: 0278 | EAM.SET | opcode
ACTUAL EMIT: 0279 | EAM.SET | immediate = 0001
ACTUAL EMIT: 027A | LDM | opcode
ACTUAL EMIT: 027B | LDM | immediate = 09F4
ACTUAL EMIT: 027C | EAM.SET | opcode
ACTUAL EMIT: 027D | EAM.SET | immediate = 0000
  actual after = 027E
  emitted = 6
ACTUAL EMIT: 027E | EAM.SET | opcode
ACTUAL EMIT: 027F | EAM.SET | immediate = 0001
ACTUAL EMIT: 0280 | LDM | opcode
ACTUAL EMIT: 0281 | LDM | immediate = 09F5
ACTUAL EMIT: 0282 | EAM.SET | opcode
ACTUAL EMIT: 0283 | EAM.SET | immediate = 0000
  actual after = 0284
  emitted = 6
ACTUAL EMIT: 0284 | EAM.SET | opcode
ACTUAL EMIT: 0285 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0286 | LDM | opcode
ACTUAL EMIT: 0287 | LDM | immediate = 09F6
ACTUAL EMIT: 0288 | EAM.SET | opcode
ACTUAL EMIT: 0289 | EAM.SET | immediate = 0000
  actual after = 028A
  emitted = 6
ACTUAL EMIT: 028A | EAM.SET | opcode
ACTUAL EMIT: 028B | EAM.SET | immediate = 0001
ACTUAL EMIT: 028C | LDM | opcode
ACTUAL EMIT: 028D | LDM | immediate = 09F7
ACTUAL EMIT: 028E | EAM.SET | opcode
ACTUAL EMIT: 028F | EAM.SET | immediate = 0000
  actual after = 0290
  emitted = 6
ACTUAL EMIT: 0290 | RET | opcode
  actual after = 0291
  emitted = 1
ACTUAL EMIT: 0291 | EAM.SET | opcode
ACTUAL EMIT: 0292 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0293 | STM | opcode
ACTUAL EMIT: 0294 | STM | immediate = 09F5
ACTUAL EMIT: 0295 | EAM.SET | opcode
ACTUAL EMIT: 0296 | EAM.SET | immediate = 0000
  actual after = 0297
  emitted = 6
ACTUAL EMIT: 0297 | EAM.SET | opcode
ACTUAL EMIT: 0298 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0299 | STM | opcode
ACTUAL EMIT: 029A | STM | immediate = 09F6
ACTUAL EMIT: 029B | EAM.SET | opcode
ACTUAL EMIT: 029C | EAM.SET | immediate = 0000
  actual after = 029D
  emitted = 6
ACTUAL EMIT: 029D | EAM.SET | opcode
ACTUAL EMIT: 029E | EAM.SET | immediate = 0001
ACTUAL EMIT: 029F | STM | opcode
ACTUAL EMIT: 02A0 | STM | immediate = 09F7
ACTUAL EMIT: 02A1 | EAM.SET | opcode
ACTUAL EMIT: 02A2 | EAM.SET | immediate = 0000
  actual after = 02A3
  emitted = 6
ACTUAL EMIT: 02A3 | EAM.SET | opcode
ACTUAL EMIT: 02A4 | EAM.SET | immediate = 0001
ACTUAL EMIT: 02A5 | STM | opcode
ACTUAL EMIT: 02A6 | STM | immediate = 09F3
ACTUAL EMIT: 02A7 | EAM.SET | opcode
ACTUAL EMIT: 02A8 | EAM.SET | immediate = 0000
  actual after = 02A9
  emitted = 6
ACTUAL EMIT: 02A9 | EAM.SET | opcode
ACTUAL EMIT: 02AA | EAM.SET | immediate = 0001
ACTUAL EMIT: 02AB | STM | opcode
ACTUAL EMIT: 02AC | STM | immediate = 09F2
ACTUAL EMIT: 02AD | EAM.SET | opcode
ACTUAL EMIT: 02AE | EAM.SET | immediate = 0000
  actual after = 02AF
  emitted = 6
ACTUAL EMIT: 02AF | EAM.SET | opcode
ACTUAL EMIT: 02B0 | EAM.SET | immediate = 0001
ACTUAL EMIT: 02B1 | STM | opcode
ACTUAL EMIT: 02B2 | STM | immediate = 09F4
ACTUAL EMIT: 02B3 | EAM.SET | opcode
ACTUAL EMIT: 02B4 | EAM.SET | immediate = 0000
  actual after = 02B5
  emitted = 6
ACTUAL EMIT: 02B5 | STJ | opcode
ACTUAL EMIT: 02B6 | STJ | immediate = 0334
  actual after = 02B7
  emitted = 2
ACTUAL EMIT: 02B7 | JEQ | opcode
ACTUAL EMIT: 02B8 | JEQ | immediate = 0000
  actual after = 02B9
  emitted = 2
ACTUAL EMIT: 02B9 | XOR | opcode
  actual after = 02BA
  emitted = 1
ACTUAL EMIT: 02BA | XOR | opcode
  actual after = 02BB
  emitted = 1
ACTUAL EMIT: 02BB | XOR | opcode
  actual after = 02BC
  emitted = 1
ACTUAL EMIT: 02BC | EAM.SET | opcode
ACTUAL EMIT: 02BD | EAM.SET | immediate = 0020
ACTUAL EMIT: 02BE | ADD | opcode
ACTUAL EMIT: 02BF | ADD | immediate = 0000
ACTUAL EMIT: 02C0 | ADD | immediate = 1000
ACTUAL EMIT: 02C1 | EAM.SET | opcode
ACTUAL EMIT: 02C2 | EAM.SET | immediate = 0000
  actual after = 02C3
  emitted = 7
ACTUAL EMIT: 02C3 | ADD | opcode
  actual after = 02C4
  emitted = 1
ACTUAL EMIT: 02C4 | LDM | opcode
  actual after = 02C5
  emitted = 1
ACTUAL EMIT: 02C5 | SUB | opcode
ACTUAL EMIT: 02C6 | SUB | immediate = 0030
  actual after = 02C7
  emitted = 2
ACTUAL EMIT: 02C7 | EAM.SET | opcode
ACTUAL EMIT: 02C8 | EAM.SET | immediate = 07FF
  actual after = 02C9
  emitted = 2
ACTUAL EMIT: 02C9 | STM | opcode
ACTUAL EMIT: 02CA | STM | immediate = FFFD
  actual after = 02CB
  emitted = 2
ACTUAL EMIT: 02CB | STM | opcode
ACTUAL EMIT: 02CC | STM | immediate = FFFC
ACTUAL EMIT: 02CD | STM | immediate = 000A
  actual after = 02CE
  emitted = 3
ACTUAL EMIT: 02CE | LDM | opcode
ACTUAL EMIT: 02CF | LDM | immediate = FFFA
  actual after = 02D0
  emitted = 2
ACTUAL EMIT: 02D0 | LDM | opcode
ACTUAL EMIT: 02D1 | LDM | immediate = FFFB
  actual after = 02D2
  emitted = 2
ACTUAL EMIT: 02D2 | STM | opcode
ACTUAL EMIT: 02D3 | STM | immediate = FFEC
  actual after = 02D4
  emitted = 2
ACTUAL EMIT: 02D4 | STM | opcode
ACTUAL EMIT: 02D5 | STM | immediate = FFED
  actual after = 02D6
  emitted = 2
ACTUAL EMIT: 02D6 | STM | opcode
ACTUAL EMIT: 02D7 | STM | immediate = FFFD
  actual after = 02D8
  emitted = 2
ACTUAL EMIT: 02D8 | STM | opcode
ACTUAL EMIT: 02D9 | STM | immediate = FFFC
ACTUAL EMIT: 02DA | STM | immediate = 0000
  actual after = 02DB
  emitted = 3
ACTUAL EMIT: 02DB | LDM | opcode
ACTUAL EMIT: 02DC | LDM | immediate = FFFB
  actual after = 02DD
  emitted = 2
ACTUAL EMIT: 02DD | LDM | opcode
ACTUAL EMIT: 02DE | LDM | immediate = FFFA
  actual after = 02DF
  emitted = 2
ACTUAL EMIT: 02DF | STM | opcode
ACTUAL EMIT: 02E0 | STM | immediate = FFEA
  actual after = 02E1
  emitted = 2
ACTUAL EMIT: 02E1 | STM | opcode
ACTUAL EMIT: 02E2 | STM | immediate = FFEB
  actual after = 02E3
  emitted = 2
ACTUAL EMIT: 02E3 | STM | opcode
ACTUAL EMIT: 02E4 | STM | immediate = FFE9
ACTUAL EMIT: 02E5 | STM | immediate = 0000
  actual after = 02E6
  emitted = 3
ACTUAL EMIT: 02E6 | LDM | opcode
ACTUAL EMIT: 02E7 | LDM | immediate = FFE8
  actual after = 02E8
  emitted = 2
ACTUAL EMIT: 02E8 | LDM | opcode
ACTUAL EMIT: 02E9 | LDM | immediate = FFE7
  actual after = 02EA
  emitted = 2
ACTUAL EMIT: 02EA | EAM.SET | opcode
ACTUAL EMIT: 02EB | EAM.SET | immediate = 0000
  actual after = 02EC
  emitted = 2
ACTUAL EMIT: 02EC | ADD | opcode
  actual after = 02ED
  emitted = 1
ACTUAL EMIT: 02ED | STJ | opcode
ACTUAL EMIT: 02EE | STJ | immediate = 0321
  actual after = 02EF
  emitted = 2
ACTUAL EMIT: 02EF | JGE | opcode
  actual after = 02F0
  emitted = 1
ACTUAL EMIT: 02F0 | ADD | opcode
ACTUAL EMIT: 02F1 | ADD | immediate = 0001
  actual after = 02F2
  emitted = 2
ACTUAL EMIT: 02F2 | ADD | opcode
ACTUAL EMIT: 02F3 | ADD | immediate = 0001
  actual after = 02F4
  emitted = 2
ACTUAL EMIT: 02F4 | STJ | opcode
ACTUAL EMIT: 02F5 | STJ | immediate = 02EB
  actual after = 02F6
  emitted = 2
ACTUAL EMIT: 02F6 | JNE | opcode
  actual after = 02F7
  emitted = 1
ACTUAL EMIT: 02F7 | EAM.SET | opcode
ACTUAL EMIT: 02F8 | EAM.SET | immediate = 0001
ACTUAL EMIT: 02F9 | LDM | opcode
ACTUAL EMIT: 02FA | LDM | immediate = 09F8
ACTUAL EMIT: 02FB | EAM.SET | opcode
ACTUAL EMIT: 02FC | EAM.SET | immediate = 0000
  actual after = 02FD
  emitted = 6
ACTUAL EMIT: 02FD | ADD | opcode
ACTUAL EMIT: 02FE | ADD | immediate = 2000
  actual after = 02FF
  emitted = 2
ACTUAL EMIT: 02FF | CAL | opcode
ACTUAL EMIT: 0300 | CAL | immediate = 0477
  actual after = 0301
  emitted = 2
ACTUAL EMIT: 0301 | CAL | opcode
ACTUAL EMIT: 0302 | CAL | immediate = 0447
  actual after = 0303
  emitted = 2
ACTUAL EMIT: 0303 | CAL | opcode
ACTUAL EMIT: 0304 | CAL | immediate = 045F
  actual after = 0305
  emitted = 2
ACTUAL EMIT: 0305 | EAM.SET | opcode
ACTUAL EMIT: 0306 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0307 | LDM | opcode
ACTUAL EMIT: 0308 | LDM | immediate = 09F2
ACTUAL EMIT: 0309 | EAM.SET | opcode
ACTUAL EMIT: 030A | EAM.SET | immediate = 0000
  actual after = 030B
  emitted = 6
ACTUAL EMIT: 030B | EAM.SET | opcode
ACTUAL EMIT: 030C | EAM.SET | immediate = 0001
ACTUAL EMIT: 030D | LDM | opcode
ACTUAL EMIT: 030E | LDM | immediate = 09F3
ACTUAL EMIT: 030F | EAM.SET | opcode
ACTUAL EMIT: 0310 | EAM.SET | immediate = 0000
  actual after = 0311
  emitted = 6
ACTUAL EMIT: 0311 | EAM.SET | opcode
ACTUAL EMIT: 0312 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0313 | LDM | opcode
ACTUAL EMIT: 0314 | LDM | immediate = 09F4
ACTUAL EMIT: 0315 | EAM.SET | opcode
ACTUAL EMIT: 0316 | EAM.SET | immediate = 0000
  actual after = 0317
  emitted = 6
ACTUAL EMIT: 0317 | EAM.SET | opcode
ACTUAL EMIT: 0318 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0319 | LDM | opcode
ACTUAL EMIT: 031A | LDM | immediate = 09F5
ACTUAL EMIT: 031B | EAM.SET | opcode
ACTUAL EMIT: 031C | EAM.SET | immediate = 0000
  actual after = 031D
  emitted = 6
ACTUAL EMIT: 031D | EAM.SET | opcode
ACTUAL EMIT: 031E | EAM.SET | immediate = 0001
ACTUAL EMIT: 031F | LDM | opcode
ACTUAL EMIT: 0320 | LDM | immediate = 09F6
ACTUAL EMIT: 0321 | EAM.SET | opcode
ACTUAL EMIT: 0322 | EAM.SET | immediate = 0000
  actual after = 0323
  emitted = 6
ACTUAL EMIT: 0323 | EAM.SET | opcode
ACTUAL EMIT: 0324 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0325 | LDM | opcode
ACTUAL EMIT: 0326 | LDM | immediate = 09F7
ACTUAL EMIT: 0327 | EAM.SET | opcode
ACTUAL EMIT: 0328 | EAM.SET | immediate = 0000
  actual after = 0329
  emitted = 6
ACTUAL EMIT: 0329 | RET | opcode
  actual after = 032A
  emitted = 1
ACTUAL EMIT: 032A | EAM.SET | opcode
ACTUAL EMIT: 032B | EAM.SET | immediate = 0001
ACTUAL EMIT: 032C | STM | opcode
ACTUAL EMIT: 032D | STM | immediate = 09F5
ACTUAL EMIT: 032E | EAM.SET | opcode
ACTUAL EMIT: 032F | EAM.SET | immediate = 0000
  actual after = 0330
  emitted = 6
ACTUAL EMIT: 0330 | EAM.SET | opcode
ACTUAL EMIT: 0331 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0332 | STM | opcode
ACTUAL EMIT: 0333 | STM | immediate = 09F6
ACTUAL EMIT: 0334 | EAM.SET | opcode
ACTUAL EMIT: 0335 | EAM.SET | immediate = 0000
  actual after = 0336
  emitted = 6
ACTUAL EMIT: 0336 | EAM.SET | opcode
ACTUAL EMIT: 0337 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0338 | STM | opcode
ACTUAL EMIT: 0339 | STM | immediate = 09F7
ACTUAL EMIT: 033A | EAM.SET | opcode
ACTUAL EMIT: 033B | EAM.SET | immediate = 0000
  actual after = 033C
  emitted = 6
ACTUAL EMIT: 033C | EAM.SET | opcode
ACTUAL EMIT: 033D | EAM.SET | immediate = 0001
ACTUAL EMIT: 033E | STM | opcode
ACTUAL EMIT: 033F | STM | immediate = 09F3
ACTUAL EMIT: 0340 | EAM.SET | opcode
ACTUAL EMIT: 0341 | EAM.SET | immediate = 0000
  actual after = 0342
  emitted = 6
ACTUAL EMIT: 0342 | EAM.SET | opcode
ACTUAL EMIT: 0343 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0344 | STM | opcode
ACTUAL EMIT: 0345 | STM | immediate = 09F2
ACTUAL EMIT: 0346 | EAM.SET | opcode
ACTUAL EMIT: 0347 | EAM.SET | immediate = 0000
  actual after = 0348
  emitted = 6
ACTUAL EMIT: 0348 | EAM.SET | opcode
ACTUAL EMIT: 0349 | EAM.SET | immediate = 0001
ACTUAL EMIT: 034A | STM | opcode
ACTUAL EMIT: 034B | STM | immediate = 09F4
ACTUAL EMIT: 034C | EAM.SET | opcode
ACTUAL EMIT: 034D | EAM.SET | immediate = 0000
  actual after = 034E
  emitted = 6
ACTUAL EMIT: 034E | STJ | opcode
ACTUAL EMIT: 034F | STJ | immediate = 038B
  actual after = 0350
  emitted = 2
ACTUAL EMIT: 0350 | JEQ | opcode
ACTUAL EMIT: 0351 | JEQ | immediate = 0000
  actual after = 0352
  emitted = 2
ACTUAL EMIT: 0352 | EAM.SET | opcode
ACTUAL EMIT: 0353 | EAM.SET | immediate = 0020
ACTUAL EMIT: 0354 | LDM | opcode
ACTUAL EMIT: 0355 | LDM | immediate = 2000
ACTUAL EMIT: 0356 | EAM.SET | opcode
ACTUAL EMIT: 0357 | EAM.SET | immediate = 0000
  actual after = 0358
  emitted = 6
ACTUAL EMIT: 0358 | ADD | opcode
ACTUAL EMIT: 0359 | ADD | immediate = 3000
  actual after = 035A
  emitted = 2
ACTUAL EMIT: 035A | CAL | opcode
ACTUAL EMIT: 035B | CAL | immediate = 0447
  actual after = 035C
  emitted = 2
ACTUAL EMIT: 035C | EAM.SET | opcode
ACTUAL EMIT: 035D | EAM.SET | immediate = 0001
ACTUAL EMIT: 035E | LDM | opcode
ACTUAL EMIT: 035F | LDM | immediate = 09F2
ACTUAL EMIT: 0360 | EAM.SET | opcode
ACTUAL EMIT: 0361 | EAM.SET | immediate = 0000
  actual after = 0362
  emitted = 6
ACTUAL EMIT: 0362 | EAM.SET | opcode
ACTUAL EMIT: 0363 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0364 | LDM | opcode
ACTUAL EMIT: 0365 | LDM | immediate = 09F3
ACTUAL EMIT: 0366 | EAM.SET | opcode
ACTUAL EMIT: 0367 | EAM.SET | immediate = 0000
  actual after = 0368
  emitted = 6
ACTUAL EMIT: 0368 | EAM.SET | opcode
ACTUAL EMIT: 0369 | EAM.SET | immediate = 0001
ACTUAL EMIT: 036A | LDM | opcode
ACTUAL EMIT: 036B | LDM | immediate = 09F4
ACTUAL EMIT: 036C | EAM.SET | opcode
ACTUAL EMIT: 036D | EAM.SET | immediate = 0000
  actual after = 036E
  emitted = 6
ACTUAL EMIT: 036E | EAM.SET | opcode
ACTUAL EMIT: 036F | EAM.SET | immediate = 0001
ACTUAL EMIT: 0370 | LDM | opcode
ACTUAL EMIT: 0371 | LDM | immediate = 09F5
ACTUAL EMIT: 0372 | EAM.SET | opcode
ACTUAL EMIT: 0373 | EAM.SET | immediate = 0000
  actual after = 0374
  emitted = 6
ACTUAL EMIT: 0374 | EAM.SET | opcode
ACTUAL EMIT: 0375 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0376 | LDM | opcode
ACTUAL EMIT: 0377 | LDM | immediate = 09F6
ACTUAL EMIT: 0378 | EAM.SET | opcode
ACTUAL EMIT: 0379 | EAM.SET | immediate = 0000
  actual after = 037A
  emitted = 6
ACTUAL EMIT: 037A | EAM.SET | opcode
ACTUAL EMIT: 037B | EAM.SET | immediate = 0001
ACTUAL EMIT: 037C | LDM | opcode
ACTUAL EMIT: 037D | LDM | immediate = 09F7
ACTUAL EMIT: 037E | EAM.SET | opcode
ACTUAL EMIT: 037F | EAM.SET | immediate = 0000
  actual after = 0380
  emitted = 6
ACTUAL EMIT: 0380 | RET | opcode
  actual after = 0381
  emitted = 1
ACTUAL EMIT: 0381 | EAM.SET | opcode
ACTUAL EMIT: 0382 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0383 | STM | opcode
ACTUAL EMIT: 0384 | STM | immediate = 09F0
ACTUAL EMIT: 0385 | EAM.SET | opcode
ACTUAL EMIT: 0386 | EAM.SET | immediate = 0000
  actual after = 0387
  emitted = 6
ACTUAL EMIT: 0387 | EAM.SET | opcode
ACTUAL EMIT: 0388 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0389 | STM | opcode
ACTUAL EMIT: 038A | STM | immediate = 09F1
ACTUAL EMIT: 038B | EAM.SET | opcode
ACTUAL EMIT: 038C | EAM.SET | immediate = 0000
  actual after = 038D
  emitted = 6
ACTUAL EMIT: 038D | EAM.SET | opcode
ACTUAL EMIT: 038E | EAM.SET | immediate = 0001
ACTUAL EMIT: 038F | STM | opcode
ACTUAL EMIT: 0390 | STM | immediate = 09F2
ACTUAL EMIT: 0391 | EAM.SET | opcode
ACTUAL EMIT: 0392 | EAM.SET | immediate = 0000
  actual after = 0393
  emitted = 6
ACTUAL EMIT: 0393 | EAM.SET | opcode
ACTUAL EMIT: 0394 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0395 | STM | opcode
ACTUAL EMIT: 0396 | STM | immediate = 09F3
ACTUAL EMIT: 0397 | EAM.SET | opcode
ACTUAL EMIT: 0398 | EAM.SET | immediate = 0000
  actual after = 0399
  emitted = 6
ACTUAL EMIT: 0399 | EAM.SET | opcode
ACTUAL EMIT: 039A | EAM.SET | immediate = 0001
ACTUAL EMIT: 039B | STM | opcode
ACTUAL EMIT: 039C | STM | immediate = 09F4
ACTUAL EMIT: 039D | EAM.SET | opcode
ACTUAL EMIT: 039E | EAM.SET | immediate = 0000
  actual after = 039F
  emitted = 6
ACTUAL EMIT: 039F | EAM.SET | opcode
ACTUAL EMIT: 03A0 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03A1 | STM | opcode
ACTUAL EMIT: 03A2 | STM | immediate = 09F5
ACTUAL EMIT: 03A3 | EAM.SET | opcode
ACTUAL EMIT: 03A4 | EAM.SET | immediate = 0000
  actual after = 03A5
  emitted = 6
ACTUAL EMIT: 03A5 | EAM.SET | opcode
ACTUAL EMIT: 03A6 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03A7 | STM | opcode
ACTUAL EMIT: 03A8 | STM | immediate = 09F6
ACTUAL EMIT: 03A9 | EAM.SET | opcode
ACTUAL EMIT: 03AA | EAM.SET | immediate = 0000
  actual after = 03AB
  emitted = 6
ACTUAL EMIT: 03AB | EAM.SET | opcode
ACTUAL EMIT: 03AC | EAM.SET | immediate = 0001
ACTUAL EMIT: 03AD | STM | opcode
ACTUAL EMIT: 03AE | STM | immediate = 09F7
ACTUAL EMIT: 03AF | EAM.SET | opcode
ACTUAL EMIT: 03B0 | EAM.SET | immediate = 0000
  actual after = 03B1
  emitted = 6
ACTUAL EMIT: 03B1 | EAM.SET | opcode
ACTUAL EMIT: 03B2 | EAM.SET | immediate = 0020
ACTUAL EMIT: 03B3 | ADD | opcode
ACTUAL EMIT: 03B4 | ADD | immediate = 0000
ACTUAL EMIT: 03B5 | ADD | immediate = 3000
ACTUAL EMIT: 03B6 | EAM.SET | opcode
ACTUAL EMIT: 03B7 | EAM.SET | immediate = 0000
  actual after = 03B8
  emitted = 7
ACTUAL EMIT: 03B8 | SUB | opcode
  actual after = 03B9
  emitted = 1
ACTUAL EMIT: 03B9 | ADD | opcode
ACTUAL EMIT: 03BA | ADD | immediate = 4000
  actual after = 03BB
  emitted = 2
ACTUAL EMIT: 03BB | CAL | opcode
ACTUAL EMIT: 03BC | CAL | immediate = 0477
  actual after = 03BD
  emitted = 2
ACTUAL EMIT: 03BD | EAM.SET | opcode
ACTUAL EMIT: 03BE | EAM.SET | immediate = 0020
ACTUAL EMIT: 03BF | ADD | opcode
ACTUAL EMIT: 03C0 | ADD | immediate = 0000
ACTUAL EMIT: 03C1 | ADD | immediate = 3000
ACTUAL EMIT: 03C2 | EAM.SET | opcode
ACTUAL EMIT: 03C3 | EAM.SET | immediate = 0000
  actual after = 03C4
  emitted = 7
ACTUAL EMIT: 03C4 | STJ | opcode
ACTUAL EMIT: 03C5 | STJ | immediate = 03FE
  actual after = 03C6
  emitted = 2
ACTUAL EMIT: 03C6 | JGE | opcode
  actual after = 03C7
  emitted = 1
ACTUAL EMIT: 03C7 | LDM | opcode
  actual after = 03C8
  emitted = 1
ACTUAL EMIT: 03C8 | CAL | opcode
ACTUAL EMIT: 03C9 | CAL | immediate = 042F
  actual after = 03CA
  emitted = 2
ACTUAL EMIT: 03CA | ADD | opcode
ACTUAL EMIT: 03CB | ADD | immediate = 0001
  actual after = 03CC
  emitted = 2
ACTUAL EMIT: 03CC | STJ | opcode
ACTUAL EMIT: 03CD | STJ | immediate = 03F3
  actual after = 03CE
  emitted = 2
ACTUAL EMIT: 03CE | JMP | opcode
  actual after = 03CF
  emitted = 1
ACTUAL EMIT: 03CF | EAM.SET | opcode
ACTUAL EMIT: 03D0 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03D1 | LDM | opcode
ACTUAL EMIT: 03D2 | LDM | immediate = 09F0
ACTUAL EMIT: 03D3 | EAM.SET | opcode
ACTUAL EMIT: 03D4 | EAM.SET | immediate = 0000
  actual after = 03D5
  emitted = 6
ACTUAL EMIT: 03D5 | EAM.SET | opcode
ACTUAL EMIT: 03D6 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03D7 | LDM | opcode
ACTUAL EMIT: 03D8 | LDM | immediate = 09F1
ACTUAL EMIT: 03D9 | EAM.SET | opcode
ACTUAL EMIT: 03DA | EAM.SET | immediate = 0000
  actual after = 03DB
  emitted = 6
ACTUAL EMIT: 03DB | EAM.SET | opcode
ACTUAL EMIT: 03DC | EAM.SET | immediate = 0001
ACTUAL EMIT: 03DD | LDM | opcode
ACTUAL EMIT: 03DE | LDM | immediate = 09F2
ACTUAL EMIT: 03DF | EAM.SET | opcode
ACTUAL EMIT: 03E0 | EAM.SET | immediate = 0000
  actual after = 03E1
  emitted = 6
ACTUAL EMIT: 03E1 | EAM.SET | opcode
ACTUAL EMIT: 03E2 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03E3 | LDM | opcode
ACTUAL EMIT: 03E4 | LDM | immediate = 09F3
ACTUAL EMIT: 03E5 | EAM.SET | opcode
ACTUAL EMIT: 03E6 | EAM.SET | immediate = 0000
  actual after = 03E7
  emitted = 6
ACTUAL EMIT: 03E7 | EAM.SET | opcode
ACTUAL EMIT: 03E8 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03E9 | LDM | opcode
ACTUAL EMIT: 03EA | LDM | immediate = 09F4
ACTUAL EMIT: 03EB | EAM.SET | opcode
ACTUAL EMIT: 03EC | EAM.SET | immediate = 0000
  actual after = 03ED
  emitted = 6
ACTUAL EMIT: 03ED | EAM.SET | opcode
ACTUAL EMIT: 03EE | EAM.SET | immediate = 0001
ACTUAL EMIT: 03EF | LDM | opcode
ACTUAL EMIT: 03F0 | LDM | immediate = 09F5
ACTUAL EMIT: 03F1 | EAM.SET | opcode
ACTUAL EMIT: 03F2 | EAM.SET | immediate = 0000
  actual after = 03F3
  emitted = 6
ACTUAL EMIT: 03F3 | EAM.SET | opcode
ACTUAL EMIT: 03F4 | EAM.SET | immediate = 0001
ACTUAL EMIT: 03F5 | LDM | opcode
ACTUAL EMIT: 03F6 | LDM | immediate = 09F6
ACTUAL EMIT: 03F7 | EAM.SET | opcode
ACTUAL EMIT: 03F8 | EAM.SET | immediate = 0000
  actual after = 03F9
  emitted = 6
ACTUAL EMIT: 03F9 | EAM.SET | opcode
ACTUAL EMIT: 03FA | EAM.SET | immediate = 0001
ACTUAL EMIT: 03FB | LDM | opcode
ACTUAL EMIT: 03FC | LDM | immediate = 09F7
ACTUAL EMIT: 03FD | EAM.SET | opcode
ACTUAL EMIT: 03FE | EAM.SET | immediate = 0000
  actual after = 03FF
  emitted = 6
ACTUAL EMIT: 03FF | RET | opcode
  actual after = 0400
  emitted = 1
ACTUAL EMIT: 0400 | STM | opcode
ACTUAL EMIT: 0401 | STM | immediate = 0000
  actual after = 0402
  emitted = 2
ACTUAL EMIT: 0402 | STM | opcode
ACTUAL EMIT: 0403 | STM | immediate = 0000
  actual after = 0404
  emitted = 2
ACTUAL EMIT: 0404 | EAM.SET | opcode
ACTUAL EMIT: 0405 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0406 | LDM | opcode
ACTUAL EMIT: 0407 | LDM | immediate = 09F8
ACTUAL EMIT: 0408 | EAM.SET | opcode
ACTUAL EMIT: 0409 | EAM.SET | immediate = 0000
  actual after = 040A
  emitted = 6
ACTUAL EMIT: 040A | STM | opcode
  actual after = 040B
  emitted = 1
ACTUAL EMIT: 040B | ADD | opcode
ACTUAL EMIT: 040C | ADD | immediate = 0001
  actual after = 040D
  emitted = 2
ACTUAL EMIT: 040D | EAM.SET | opcode
ACTUAL EMIT: 040E | EAM.SET | immediate = 0001
ACTUAL EMIT: 040F | STM | opcode
ACTUAL EMIT: 0410 | STM | immediate = 09F8
ACTUAL EMIT: 0411 | EAM.SET | opcode
ACTUAL EMIT: 0412 | EAM.SET | immediate = 0000
  actual after = 0413
  emitted = 6
ACTUAL EMIT: 0413 | LDM | opcode
ACTUAL EMIT: 0414 | LDM | immediate = 0000
  actual after = 0415
  emitted = 2
ACTUAL EMIT: 0415 | LDM | opcode
ACTUAL EMIT: 0416 | LDM | immediate = 0000
  actual after = 0417
  emitted = 2
ACTUAL EMIT: 0417 | RET | opcode
  actual after = 0418
  emitted = 1
ACTUAL EMIT: 0418 | STM | opcode
ACTUAL EMIT: 0419 | STM | immediate = 0000
  actual after = 041A
  emitted = 2
ACTUAL EMIT: 041A | STM | opcode
ACTUAL EMIT: 041B | STM | immediate = 0000
  actual after = 041C
  emitted = 2
ACTUAL EMIT: 041C | EAM.SET | opcode
ACTUAL EMIT: 041D | EAM.SET | immediate = 0001
ACTUAL EMIT: 041E | LDM | opcode
ACTUAL EMIT: 041F | LDM | immediate = 09F8
ACTUAL EMIT: 0420 | EAM.SET | opcode
ACTUAL EMIT: 0421 | EAM.SET | immediate = 0000
  actual after = 0422
  emitted = 6
ACTUAL EMIT: 0422 | STM | opcode
  actual after = 0423
  emitted = 1
ACTUAL EMIT: 0423 | ADD | opcode
ACTUAL EMIT: 0424 | ADD | immediate = 0001
  actual after = 0425
  emitted = 2
ACTUAL EMIT: 0425 | EAM.SET | opcode
ACTUAL EMIT: 0426 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0427 | STM | opcode
ACTUAL EMIT: 0428 | STM | immediate = 09F8
ACTUAL EMIT: 0429 | EAM.SET | opcode
ACTUAL EMIT: 042A | EAM.SET | immediate = 0000
  actual after = 042B
  emitted = 6
ACTUAL EMIT: 042B | LDM | opcode
ACTUAL EMIT: 042C | LDM | immediate = 0000
  actual after = 042D
  emitted = 2
ACTUAL EMIT: 042D | LDM | opcode
ACTUAL EMIT: 042E | LDM | immediate = 0000
  actual after = 042F
  emitted = 2
ACTUAL EMIT: 042F | RET | opcode
  actual after = 0430
  emitted = 1
ACTUAL EMIT: 0430 | STM | opcode
ACTUAL EMIT: 0431 | STM | immediate = 0000
  actual after = 0432
  emitted = 2
ACTUAL EMIT: 0432 | STM | opcode
ACTUAL EMIT: 0433 | STM | immediate = 0000
  actual after = 0434
  emitted = 2
ACTUAL EMIT: 0434 | EAM.SET | opcode
ACTUAL EMIT: 0435 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0436 | LDM | opcode
ACTUAL EMIT: 0437 | LDM | immediate = 09F8
ACTUAL EMIT: 0438 | EAM.SET | opcode
ACTUAL EMIT: 0439 | EAM.SET | immediate = 0000
  actual after = 043A
  emitted = 6
ACTUAL EMIT: 043A | STM | opcode
  actual after = 043B
  emitted = 1
ACTUAL EMIT: 043B | ADD | opcode
ACTUAL EMIT: 043C | ADD | immediate = 0001
  actual after = 043D
  emitted = 2
ACTUAL EMIT: 043D | EAM.SET | opcode
ACTUAL EMIT: 043E | EAM.SET | immediate = 0001
ACTUAL EMIT: 043F | STM | opcode
ACTUAL EMIT: 0440 | STM | immediate = 09F8
ACTUAL EMIT: 0441 | EAM.SET | opcode
ACTUAL EMIT: 0442 | EAM.SET | immediate = 0000
  actual after = 0443
  emitted = 6
ACTUAL EMIT: 0443 | LDM | opcode
ACTUAL EMIT: 0444 | LDM | immediate = 0000
  actual after = 0445
  emitted = 2
ACTUAL EMIT: 0445 | LDM | opcode
ACTUAL EMIT: 0446 | LDM | immediate = 0000
  actual after = 0447
  emitted = 2
ACTUAL EMIT: 0447 | RET | opcode
  actual after = 0448
  emitted = 1
ACTUAL EMIT: 0448 | STM | opcode
ACTUAL EMIT: 0449 | STM | immediate = 0000
  actual after = 044A
  emitted = 2
ACTUAL EMIT: 044A | STM | opcode
ACTUAL EMIT: 044B | STM | immediate = 0000
  actual after = 044C
  emitted = 2
ACTUAL EMIT: 044C | EAM.SET | opcode
ACTUAL EMIT: 044D | EAM.SET | immediate = 0001
ACTUAL EMIT: 044E | LDM | opcode
ACTUAL EMIT: 044F | LDM | immediate = 09F8
ACTUAL EMIT: 0450 | EAM.SET | opcode
ACTUAL EMIT: 0451 | EAM.SET | immediate = 0000
  actual after = 0452
  emitted = 6
ACTUAL EMIT: 0452 | STM | opcode
  actual after = 0453
  emitted = 1
ACTUAL EMIT: 0453 | ADD | opcode
ACTUAL EMIT: 0454 | ADD | immediate = 0001
  actual after = 0455
  emitted = 2
ACTUAL EMIT: 0455 | EAM.SET | opcode
ACTUAL EMIT: 0456 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0457 | STM | opcode
ACTUAL EMIT: 0458 | STM | immediate = 09F8
ACTUAL EMIT: 0459 | EAM.SET | opcode
ACTUAL EMIT: 045A | EAM.SET | immediate = 0000
  actual after = 045B
  emitted = 6
ACTUAL EMIT: 045B | LDM | opcode
ACTUAL EMIT: 045C | LDM | immediate = 0000
  actual after = 045D
  emitted = 2
ACTUAL EMIT: 045D | LDM | opcode
ACTUAL EMIT: 045E | LDM | immediate = 0000
  actual after = 045F
  emitted = 2
ACTUAL EMIT: 045F | RET | opcode
  actual after = 0460
  emitted = 1
ACTUAL EMIT: 0460 | LDM | opcode
  actual after = 0461
  emitted = 1
ACTUAL EMIT: 0461 | STJ | opcode
ACTUAL EMIT: 0462 | STJ | immediate = 04C8
  actual after = 0463
  emitted = 2
ACTUAL EMIT: 0463 | JEQ | opcode
ACTUAL EMIT: 0464 | JEQ | immediate = 0000
  actual after = 0465
  emitted = 2
ACTUAL EMIT: 0465 | AND | opcode
ACTUAL EMIT: 0466 | AND | immediate = F000
  actual after = 0467
  emitted = 2
ACTUAL EMIT: 0467 | STJ | opcode
ACTUAL EMIT: 0468 | STJ | immediate = 04A7
  actual after = 0469
  emitted = 2
ACTUAL EMIT: 0469 | JEQ | opcode
ACTUAL EMIT: 046A | JEQ | immediate = 3000
  actual after = 046B
  emitted = 2
ACTUAL EMIT: 046B | STJ | opcode
ACTUAL EMIT: 046C | STJ | immediate = 04AD
  actual after = 046D
  emitted = 2
ACTUAL EMIT: 046D | JEQ | opcode
ACTUAL EMIT: 046E | JEQ | immediate = 1000
  actual after = 046F
  emitted = 2
ACTUAL EMIT: 046F | STJ | opcode
ACTUAL EMIT: 0470 | STJ | immediate = 04BF
  actual after = 0471
  emitted = 2
ACTUAL EMIT: 0471 | JEQ | opcode
ACTUAL EMIT: 0472 | JEQ | immediate = 2000
  actual after = 0473
  emitted = 2
ACTUAL EMIT: 0473 | STJ | opcode
ACTUAL EMIT: 0474 | STJ | immediate = 04B6
  actual after = 0475
  emitted = 2
ACTUAL EMIT: 0475 | JEQ | opcode
ACTUAL EMIT: 0476 | JEQ | immediate = 4000
  actual after = 0477
  emitted = 2
ACTUAL EMIT: 0477 | RET | opcode
  actual after = 0478
  emitted = 1
ACTUAL EMIT: 0478 | LDM | opcode
  actual after = 0479
  emitted = 1
ACTUAL EMIT: 0479 | AND | opcode
ACTUAL EMIT: 047A | AND | immediate = 0FFF
  actual after = 047B
  emitted = 2
ACTUAL EMIT: 047B | ADD | opcode
ACTUAL EMIT: 047C | ADD | immediate = 0001
  actual after = 047D
  emitted = 2
ACTUAL EMIT: 047D | RET | opcode
  actual after = 047E
  emitted = 1
ACTUAL EMIT: 047E | ADD | opcode
ACTUAL EMIT: 047F | ADD | immediate = 0001
  actual after = 0480
  emitted = 2
ACTUAL EMIT: 0480 | LDM | opcode
  actual after = 0481
  emitted = 1
ACTUAL EMIT: 0481 | ADD | opcode
ACTUAL EMIT: 0482 | ADD | immediate = 0001
  actual after = 0483
  emitted = 2
ACTUAL EMIT: 0483 | LDM | opcode
  actual after = 0484
  emitted = 1
ACTUAL EMIT: 0484 | ADD | opcode
ACTUAL EMIT: 0485 | ADD | immediate = 0001
  actual after = 0486
  emitted = 2
ACTUAL EMIT: 0486 | RET | opcode
  actual after = 0487
  emitted = 1
ACTUAL EMIT: 0487 | ADD | opcode
ACTUAL EMIT: 0488 | ADD | immediate = 0001
  actual after = 0489
  emitted = 2
ACTUAL EMIT: 0489 | LDM | opcode
  actual after = 048A
  emitted = 1
ACTUAL EMIT: 048A | ADD | opcode
ACTUAL EMIT: 048B | ADD | immediate = 0001
  actual after = 048C
  emitted = 2
ACTUAL EMIT: 048C | ADD | opcode
ACTUAL EMIT: 048D | ADD | immediate = 0000
  actual after = 048E
  emitted = 2
ACTUAL EMIT: 048E | ADD | opcode
  actual after = 048F
  emitted = 1
ACTUAL EMIT: 048F | RET | opcode
  actual after = 0490
  emitted = 1
ACTUAL EMIT: 0490 | ADD | opcode
ACTUAL EMIT: 0491 | ADD | immediate = 0001
  actual after = 0492
  emitted = 2
ACTUAL EMIT: 0492 | LDM | opcode
  actual after = 0493
  emitted = 1
ACTUAL EMIT: 0493 | ADD | opcode
ACTUAL EMIT: 0494 | ADD | immediate = 0001
  actual after = 0495
  emitted = 2
ACTUAL EMIT: 0495 | LDM | opcode
  actual after = 0496
  emitted = 1
ACTUAL EMIT: 0496 | ADD | opcode
ACTUAL EMIT: 0497 | ADD | immediate = 0001
  actual after = 0498
  emitted = 2
ACTUAL EMIT: 0498 | RET | opcode
  actual after = 0499
  emitted = 1
ACTUAL EMIT: 0499 | XOR | opcode
  actual after = 049A
  emitted = 1
ACTUAL EMIT: 049A | XOR | opcode
  actual after = 049B
  emitted = 1
ACTUAL EMIT: 049B | RET | opcode
  actual after = 049C
  emitted = 1
ACTUAL EMIT: 049C | ADD | opcode
ACTUAL EMIT: 049D | ADD | immediate = 0000
ACTUAL EMIT: 049E | ADD | immediate = 0000
  actual after = 049F
  emitted = 3
ACTUAL EMIT: 049F | CAL | opcode
ACTUAL EMIT: 04A0 | CAL | immediate = 048F
  actual after = 04A1
  emitted = 2
ACTUAL EMIT: 04A1 | STJ | opcode
ACTUAL EMIT: 04A2 | STJ | immediate = 0532
  actual after = 04A3
  emitted = 2
ACTUAL EMIT: 04A3 | JEQ | opcode
ACTUAL EMIT: 04A4 | JEQ | immediate = 0000
  actual after = 04A5
  emitted = 2
ACTUAL EMIT: 04A5 | CAL | opcode
ACTUAL EMIT: 04A6 | CAL | immediate = 04D9
  actual after = 04A7
  emitted = 2
ACTUAL EMIT: 04A7 | STJ | opcode
ACTUAL EMIT: 04A8 | STJ | immediate = 04D0
  actual after = 04A9
  emitted = 2
ACTUAL EMIT: 04A9 | JMP | opcode
  actual after = 04AA
  emitted = 1
ACTUAL EMIT: 04AA | STJ | opcode
ACTUAL EMIT: 04AB | STJ | immediate = 04E6
  actual after = 04AC
  emitted = 2
ACTUAL EMIT: 04AC | JEQ | opcode
ACTUAL EMIT: 04AD | JEQ | immediate = 1000
  actual after = 04AE
  emitted = 2
ACTUAL EMIT: 04AE | STJ | opcode
ACTUAL EMIT: 04AF | STJ | immediate = 052D
  actual after = 04B0
  emitted = 2
ACTUAL EMIT: 04B0 | JEQ | opcode
ACTUAL EMIT: 04B1 | JEQ | immediate = 3000
  actual after = 04B2
  emitted = 2
ACTUAL EMIT: 04B2 | CAL | opcode
ACTUAL EMIT: 04B3 | CAL | immediate = 0C1E
  actual after = 04B4
  emitted = 2
ACTUAL EMIT: 04B4 | STJ | opcode
ACTUAL EMIT: 04B5 | STJ | immediate = 0C38
  actual after = 04B6
  emitted = 2
ACTUAL EMIT: 04B6 | JMP | opcode
  actual after = 04B7
  emitted = 1
ACTUAL EMIT: 04B7 | STJ | opcode
ACTUAL EMIT: 04B8 | STJ | immediate = 04F1
  actual after = 04B9
  emitted = 2
ACTUAL EMIT: 04B9 | JNE | opcode
ACTUAL EMIT: 04BA | JNE | immediate = 0059
  actual after = 04BB
  emitted = 2
ACTUAL EMIT: 04BB | STJ | opcode
ACTUAL EMIT: 04BC | STJ | immediate = 04F1
  actual after = 04BD
  emitted = 2
ACTUAL EMIT: 04BD | JNE | opcode
ACTUAL EMIT: 04BE | JNE | immediate = 7834
  actual after = 04BF
  emitted = 2
ACTUAL EMIT: 04BF | CAL | opcode
ACTUAL EMIT: 04C0 | CAL | immediate = 0588
  actual after = 04C1
  emitted = 2
ACTUAL EMIT: 04C1 | RET | opcode
  actual after = 04C2
  emitted = 1
ACTUAL EMIT: 04C2 | STJ | opcode
ACTUAL EMIT: 04C3 | STJ | immediate = 04FC
  actual after = 04C4
  emitted = 2
ACTUAL EMIT: 04C4 | JNE | opcode
ACTUAL EMIT: 04C5 | JNE | immediate = 10A3
  actual after = 04C6
  emitted = 2
ACTUAL EMIT: 04C6 | STJ | opcode
ACTUAL EMIT: 04C7 | STJ | immediate = 04FC
  actual after = 04C8
  emitted = 2
ACTUAL EMIT: 04C8 | JNE | opcode
ACTUAL EMIT: 04C9 | JNE | immediate = 387E
  actual after = 04CA
  emitted = 2
ACTUAL EMIT: 04CA | CAL | opcode
ACTUAL EMIT: 04CB | CAL | immediate = 05C8
  actual after = 04CC
  emitted = 2
ACTUAL EMIT: 04CC | RET | opcode
  actual after = 04CD
  emitted = 1
ACTUAL EMIT: 04CD | STJ | opcode
ACTUAL EMIT: 04CE | STJ | immediate = 0507
  actual after = 04CF
  emitted = 2
ACTUAL EMIT: 04CF | JNE | opcode
ACTUAL EMIT: 04D0 | JNE | immediate = 0B88
  actual after = 04D1
  emitted = 2
ACTUAL EMIT: 04D1 | STJ | opcode
ACTUAL EMIT: 04D2 | STJ | immediate = 0507
  actual after = 04D3
  emitted = 2
ACTUAL EMIT: 04D3 | JNE | opcode
ACTUAL EMIT: 04D4 | JNE | immediate = 738C
  actual after = 04D5
  emitted = 2
ACTUAL EMIT: 04D5 | CAL | opcode
ACTUAL EMIT: 04D6 | CAL | immediate = 065C
  actual after = 04D7
  emitted = 2
ACTUAL EMIT: 04D7 | RET | opcode
  actual after = 04D8
  emitted = 1
ACTUAL EMIT: 04D8 | STJ | opcode
ACTUAL EMIT: 04D9 | STJ | immediate = 0512
  actual after = 04DA
  emitted = 2
ACTUAL EMIT: 04DA | JNE | opcode
ACTUAL EMIT: 04DB | JNE | immediate = 7C96
  actual after = 04DC
  emitted = 2
ACTUAL EMIT: 04DC | STJ | opcode
ACTUAL EMIT: 04DD | STJ | immediate = 0512
  actual after = 04DE
  emitted = 2
ACTUAL EMIT: 04DE | JNE | opcode
ACTUAL EMIT: 04DF | JNE | immediate = FE71
  actual after = 04E0
  emitted = 2
ACTUAL EMIT: 04E0 | CAL | opcode
ACTUAL EMIT: 04E1 | CAL | immediate = 0769
  actual after = 04E2
  emitted = 2
ACTUAL EMIT: 04E2 | RET | opcode
  actual after = 04E3
  emitted = 1
ACTUAL EMIT: 04E3 | ADD | opcode
ACTUAL EMIT: 04E4 | ADD | immediate = 0000
  actual after = 04E5
  emitted = 2
ACTUAL EMIT: 04E5 | ADD | opcode
ACTUAL EMIT: 04E6 | ADD | immediate = 0000
  actual after = 04E7
  emitted = 2
ACTUAL EMIT: 04E7 | CAL | opcode
ACTUAL EMIT: 04E8 | CAL | immediate = 0B1F
  actual after = 04E9
  emitted = 2
ACTUAL EMIT: 04E9 | STJ | opcode
ACTUAL EMIT: 04EA | STJ | immediate = 051F
  actual after = 04EB
  emitted = 2
ACTUAL EMIT: 04EB | JEQ | opcode
ACTUAL EMIT: 04EC | JEQ | immediate = 0000
  actual after = 04ED
  emitted = 2
ACTUAL EMIT: 04ED | CAL | opcode
ACTUAL EMIT: 04EE | CAL | immediate = 072B
  actual after = 04EF
  emitted = 2
ACTUAL EMIT: 04EF | RET | opcode
  actual after = 04F0
  emitted = 1
ACTUAL EMIT: 04F0 | STJ | opcode
ACTUAL EMIT: 04F1 | STJ | immediate = 052A
  actual after = 04F2
  emitted = 2
ACTUAL EMIT: 04F2 | JNE | opcode
ACTUAL EMIT: 04F3 | JNE | immediate = 102A
  actual after = 04F4
  emitted = 2
ACTUAL EMIT: 04F4 | STJ | opcode
ACTUAL EMIT: 04F5 | STJ | immediate = 052A
  actual after = 04F6
  emitted = 2
ACTUAL EMIT: 04F6 | JNE | opcode
ACTUAL EMIT: 04F7 | JNE | immediate = 0912
  actual after = 04F8
  emitted = 2
ACTUAL EMIT: 04F8 | CAL | opcode
ACTUAL EMIT: 04F9 | CAL | immediate = 0536
  actual after = 04FA
  emitted = 2
ACTUAL EMIT: 04FA | RET | opcode
  actual after = 04FB
  emitted = 1
ACTUAL EMIT: 04FB | CAL | opcode
ACTUAL EMIT: 04FC | CAL | immediate = 062D
  actual after = 04FD
  emitted = 2
ACTUAL EMIT: 04FD | RET | opcode
  actual after = 04FE
  emitted = 1
ACTUAL EMIT: 04FE | CAL | opcode
ACTUAL EMIT: 04FF | CAL | immediate = 0C1E
  actual after = 0500
  emitted = 2
ACTUAL EMIT: 0500 | STJ | opcode
ACTUAL EMIT: 0501 | STJ | immediate = 0C38
  actual after = 0502
  emitted = 2
ACTUAL EMIT: 0502 | JMP | opcode
  actual after = 0503
  emitted = 1
ACTUAL EMIT: 0503 | ADD | opcode
ACTUAL EMIT: 0504 | ADD | immediate = 0055
ACTUAL EMIT: 0505 | ADD | immediate = 0000
  actual after = 0506
  emitted = 3
ACTUAL EMIT: 0506 | RET | opcode
  actual after = 0507
  emitted = 1
ACTUAL EMIT: 0507 | CAL | opcode
ACTUAL EMIT: 0508 | CAL | immediate = 048F
  actual after = 0509
  emitted = 2
ACTUAL EMIT: 0509 | STJ | opcode
ACTUAL EMIT: 050A | STJ | immediate = 056E
  actual after = 050B
  emitted = 2
ACTUAL EMIT: 050B | JEQ | opcode
ACTUAL EMIT: 050C | JEQ | immediate = 4000
  actual after = 050D
  emitted = 2
ACTUAL EMIT: 050D | STJ | opcode
ACTUAL EMIT: 050E | STJ | immediate = 0583
  actual after = 050F
  emitted = 2
ACTUAL EMIT: 050F | JNE | opcode
ACTUAL EMIT: 0510 | JNE | immediate = 1000
  actual after = 0511
  emitted = 2
ACTUAL EMIT: 0511 | ADD | opcode
ACTUAL EMIT: 0512 | ADD | immediate = 0000
  actual after = 0513
  emitted = 2
ACTUAL EMIT: 0513 | CAL | opcode
ACTUAL EMIT: 0514 | CAL | immediate = 0A9E
  actual after = 0515
  emitted = 2
ACTUAL EMIT: 0515 | EAM.SET | opcode
ACTUAL EMIT: 0516 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0517 | STM | opcode
ACTUAL EMIT: 0518 | STM | immediate = 0000
ACTUAL EMIT: 0519 | EAM.SET | opcode
ACTUAL EMIT: 051A | EAM.SET | immediate = 0000
  actual after = 051B
  emitted = 6
ACTUAL EMIT: 051B | ADD | opcode
ACTUAL EMIT: 051C | ADD | immediate = 0009
ACTUAL EMIT: 051D | ADD | immediate = 0000
  actual after = 051E
  emitted = 3
ACTUAL EMIT: 051E | ADD | opcode
ACTUAL EMIT: 051F | ADD | immediate = 0004
ACTUAL EMIT: 0520 | ADD | immediate = 0000
  actual after = 0521
  emitted = 3
ACTUAL EMIT: 0521 | XOR | opcode
  actual after = 0522
  emitted = 1
ACTUAL EMIT: 0522 | XOR | opcode
  actual after = 0523
  emitted = 1
ACTUAL EMIT: 0523 | XOR | opcode
  actual after = 0524
  emitted = 1
ACTUAL EMIT: 0524 | CAL | opcode
ACTUAL EMIT: 0525 | CAL | immediate = 0BE7
  actual after = 0526
  emitted = 2
ACTUAL EMIT: 0526 | EAM.SET | opcode
ACTUAL EMIT: 0527 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0528 | LDM | opcode
ACTUAL EMIT: 0529 | LDM | immediate = 0000
ACTUAL EMIT: 052A | EAM.SET | opcode
ACTUAL EMIT: 052B | EAM.SET | immediate = 0000
  actual after = 052C
  emitted = 6
ACTUAL EMIT: 052C | CAL | opcode
ACTUAL EMIT: 052D | CAL | immediate = 0B83
  actual after = 052E
  emitted = 2
ACTUAL EMIT: 052E | ADD | opcode
ACTUAL EMIT: 052F | ADD | immediate = 000D
ACTUAL EMIT: 0530 | ADD | immediate = 0000
  actual after = 0531
  emitted = 3
ACTUAL EMIT: 0531 | XOR | opcode
  actual after = 0532
  emitted = 1
ACTUAL EMIT: 0532 | XOR | opcode
  actual after = 0533
  emitted = 1
ACTUAL EMIT: 0533 | XOR | opcode
  actual after = 0534
  emitted = 1
ACTUAL EMIT: 0534 | XOR | opcode
  actual after = 0535
  emitted = 1
ACTUAL EMIT: 0535 | CAL | opcode
ACTUAL EMIT: 0536 | CAL | immediate = 0BE7
  actual after = 0537
  emitted = 2
ACTUAL EMIT: 0537 | ADD | opcode
ACTUAL EMIT: 0538 | ADD | immediate = 0000
ACTUAL EMIT: 0539 | ADD | immediate = 0C0D
  actual after = 053A
  emitted = 3
ACTUAL EMIT: 053A | CAL | opcode
ACTUAL EMIT: 053B | CAL | immediate = 0B83
  actual after = 053C
  emitted = 2
ACTUAL EMIT: 053C | STJ | opcode
ACTUAL EMIT: 053D | STJ | immediate = 057E
  actual after = 053E
  emitted = 2
ACTUAL EMIT: 053E | JMP | opcode
  actual after = 053F
  emitted = 1
ACTUAL EMIT: 053F | ADD | opcode
ACTUAL EMIT: 0540 | ADD | immediate = 0000
  actual after = 0541
  emitted = 2
ACTUAL EMIT: 0541 | ADD | opcode
ACTUAL EMIT: 0542 | ADD | immediate = 000D
ACTUAL EMIT: 0543 | ADD | immediate = 0000
  actual after = 0544
  emitted = 3
ACTUAL EMIT: 0544 | XOR | opcode
  actual after = 0545
  emitted = 1
ACTUAL EMIT: 0545 | XOR | opcode
  actual after = 0546
  emitted = 1
ACTUAL EMIT: 0546 | XOR | opcode
  actual after = 0547
  emitted = 1
ACTUAL EMIT: 0547 | XOR | opcode
  actual after = 0548
  emitted = 1
ACTUAL EMIT: 0548 | CAL | opcode
ACTUAL EMIT: 0549 | CAL | immediate = 0BE7
  actual after = 054A
  emitted = 2
ACTUAL EMIT: 054A | ADD | opcode
ACTUAL EMIT: 054B | ADD | immediate = 0000
ACTUAL EMIT: 054C | ADD | immediate = 0C0D
  actual after = 054D
  emitted = 3
ACTUAL EMIT: 054D | CAL | opcode
ACTUAL EMIT: 054E | CAL | immediate = 0B83
  actual after = 054F
  emitted = 2
ACTUAL EMIT: 054F | CAL | opcode
ACTUAL EMIT: 0550 | CAL | immediate = 048F
  actual after = 0551
  emitted = 2
ACTUAL EMIT: 0551 | CAL | opcode
ACTUAL EMIT: 0552 | CAL | immediate = 048F
  actual after = 0553
  emitted = 2
ACTUAL EMIT: 0553 | RET | opcode
  actual after = 0554
  emitted = 1
ACTUAL EMIT: 0554 | CAL | opcode
ACTUAL EMIT: 0555 | CAL | immediate = 0C1E
  actual after = 0556
  emitted = 2
ACTUAL EMIT: 0556 | STJ | opcode
ACTUAL EMIT: 0557 | STJ | immediate = 0C38
  actual after = 0558
  emitted = 2
ACTUAL EMIT: 0558 | JMP | opcode
  actual after = 0559
  emitted = 1
ACTUAL EMIT: 0559 | CAL | opcode
ACTUAL EMIT: 055A | CAL | immediate = 048F
  actual after = 055B
  emitted = 2
ACTUAL EMIT: 055B | STJ | opcode
ACTUAL EMIT: 055C | STJ | immediate = 05C3
  actual after = 055D
  emitted = 2
ACTUAL EMIT: 055D | JNE | opcode
ACTUAL EMIT: 055E | JNE | immediate = 3000
  actual after = 055F
  emitted = 2
ACTUAL EMIT: 055F | JNE | opcode
ACTUAL EMIT: 0560 | JNE | immediate = 0028
  actual after = 0561
  emitted = 2
ACTUAL EMIT: 0561 | CAL | opcode
ACTUAL EMIT: 0562 | CAL | immediate = 048F
  actual after = 0563
  emitted = 2
ACTUAL EMIT: 0563 | CAL | opcode
ACTUAL EMIT: 0564 | CAL | immediate = 079D
  actual after = 0565
  emitted = 2
ACTUAL EMIT: 0565 | STJ | opcode
ACTUAL EMIT: 0566 | STJ | immediate = 05C3
  actual after = 0567
  emitted = 2
ACTUAL EMIT: 0567 | JNE | opcode
ACTUAL EMIT: 0568 | JNE | immediate = 3000
  actual after = 0569
  emitted = 2
ACTUAL EMIT: 0569 | JNE | opcode
ACTUAL EMIT: 056A | JNE | immediate = 0029
  actual after = 056B
  emitted = 2
ACTUAL EMIT: 056B | CAL | opcode
ACTUAL EMIT: 056C | CAL | immediate = 048F
  actual after = 056D
  emitted = 2
ACTUAL EMIT: 056D | EAM.SET | opcode
ACTUAL EMIT: 056E | EAM.SET | immediate = 0050
ACTUAL EMIT: 056F | LDM | opcode
ACTUAL EMIT: 0570 | LDM | immediate = 0000
ACTUAL EMIT: 0571 | EAM.SET | opcode
ACTUAL EMIT: 0572 | EAM.SET | immediate = 0000
  actual after = 0573
  emitted = 6
ACTUAL EMIT: 0573 | EAM.SET | opcode
ACTUAL EMIT: 0574 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0575 | STM | opcode
ACTUAL EMIT: 0576 | STM | immediate = 00FF
ACTUAL EMIT: 0577 | EAM.SET | opcode
ACTUAL EMIT: 0578 | EAM.SET | immediate = 0000
  actual after = 0579
  emitted = 6
ACTUAL EMIT: 0579 | ADD | opcode
ACTUAL EMIT: 057A | ADD | immediate = 000C
ACTUAL EMIT: 057B | ADD | immediate = 0000
  actual after = 057C
  emitted = 3
ACTUAL EMIT: 057C | ADD | opcode
ACTUAL EMIT: 057D | ADD | immediate = 0000
  actual after = 057E
  emitted = 2
ACTUAL EMIT: 057E | XOR | opcode
  actual after = 057F
  emitted = 1
ACTUAL EMIT: 057F | XOR | opcode
  actual after = 0580
  emitted = 1
ACTUAL EMIT: 0580 | XOR | opcode
  actual after = 0581
  emitted = 1
ACTUAL EMIT: 0581 | CAL | opcode
ACTUAL EMIT: 0582 | CAL | immediate = 0BE7
  actual after = 0583
  emitted = 2
ACTUAL EMIT: 0583 | CAL | opcode
ACTUAL EMIT: 0584 | CAL | immediate = 0745
  actual after = 0585
  emitted = 2
ACTUAL EMIT: 0585 | EAM.SET | opcode
ACTUAL EMIT: 0586 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0587 | LDM | opcode
ACTUAL EMIT: 0588 | LDM | immediate = 00FF
ACTUAL EMIT: 0589 | EAM.SET | opcode
ACTUAL EMIT: 058A | EAM.SET | immediate = 0000
  actual after = 058B
  emitted = 6
ACTUAL EMIT: 058B | EAM.SET | opcode
ACTUAL EMIT: 058C | EAM.SET | immediate = 0050
ACTUAL EMIT: 058D | LDM | opcode
ACTUAL EMIT: 058E | LDM | immediate = 0000
ACTUAL EMIT: 058F | EAM.SET | opcode
ACTUAL EMIT: 0590 | EAM.SET | immediate = 0000
  actual after = 0591
  emitted = 6
ACTUAL EMIT: 0591 | CAL | opcode
ACTUAL EMIT: 0592 | CAL | immediate = 0BE1
  actual after = 0593
  emitted = 2
ACTUAL EMIT: 0593 | RET | opcode
  actual after = 0594
  emitted = 1
ACTUAL EMIT: 0594 | CAL | opcode
ACTUAL EMIT: 0595 | CAL | immediate = 0C1E
  actual after = 0596
  emitted = 2
ACTUAL EMIT: 0596 | STJ | opcode
ACTUAL EMIT: 0597 | STJ | immediate = 0C38
  actual after = 0598
  emitted = 2
ACTUAL EMIT: 0598 | JMP | opcode
  actual after = 0599
  emitted = 1
ACTUAL EMIT: 0599 | CAL | opcode
ACTUAL EMIT: 059A | CAL | immediate = 048F
  actual after = 059B
  emitted = 2
ACTUAL EMIT: 059B | STJ | opcode
ACTUAL EMIT: 059C | STJ | immediate = 0628
  actual after = 059D
  emitted = 2
ACTUAL EMIT: 059D | JNE | opcode
ACTUAL EMIT: 059E | JNE | immediate = 3000
  actual after = 059F
  emitted = 2
ACTUAL EMIT: 059F | JNE | opcode
ACTUAL EMIT: 05A0 | JNE | immediate = 0028
  actual after = 05A1
  emitted = 2
ACTUAL EMIT: 05A1 | CAL | opcode
ACTUAL EMIT: 05A2 | CAL | immediate = 048F
  actual after = 05A3
  emitted = 2
ACTUAL EMIT: 05A3 | EAM.SET | opcode
ACTUAL EMIT: 05A4 | EAM.SET | immediate = 0050
ACTUAL EMIT: 05A5 | LDM | opcode
ACTUAL EMIT: 05A6 | LDM | immediate = 0000
ACTUAL EMIT: 05A7 | EAM.SET | opcode
ACTUAL EMIT: 05A8 | EAM.SET | immediate = 0000
  actual after = 05A9
  emitted = 6
ACTUAL EMIT: 05A9 | EAM.SET | opcode
ACTUAL EMIT: 05AA | EAM.SET | immediate = 0001
ACTUAL EMIT: 05AB | STM | opcode
ACTUAL EMIT: 05AC | STM | immediate = 01FF
ACTUAL EMIT: 05AD | EAM.SET | opcode
ACTUAL EMIT: 05AE | EAM.SET | immediate = 0000
  actual after = 05AF
  emitted = 6
ACTUAL EMIT: 05AF | CAL | opcode
ACTUAL EMIT: 05B0 | CAL | immediate = 079D
  actual after = 05B1
  emitted = 2
ACTUAL EMIT: 05B1 | STJ | opcode
ACTUAL EMIT: 05B2 | STJ | immediate = 0628
  actual after = 05B3
  emitted = 2
ACTUAL EMIT: 05B3 | JNE | opcode
ACTUAL EMIT: 05B4 | JNE | immediate = 3000
  actual after = 05B5
  emitted = 2
ACTUAL EMIT: 05B5 | JNE | opcode
ACTUAL EMIT: 05B6 | JNE | immediate = 0029
  actual after = 05B7
  emitted = 2
ACTUAL EMIT: 05B7 | CAL | opcode
ACTUAL EMIT: 05B8 | CAL | immediate = 048F
  actual after = 05B9
  emitted = 2
ACTUAL EMIT: 05B9 | EAM.SET | opcode
ACTUAL EMIT: 05BA | EAM.SET | immediate = 0050
ACTUAL EMIT: 05BB | LDM | opcode
ACTUAL EMIT: 05BC | LDM | immediate = 0000
ACTUAL EMIT: 05BD | EAM.SET | opcode
ACTUAL EMIT: 05BE | EAM.SET | immediate = 0000
  actual after = 05BF
  emitted = 6
ACTUAL EMIT: 05BF | EAM.SET | opcode
ACTUAL EMIT: 05C0 | EAM.SET | immediate = 0001
ACTUAL EMIT: 05C1 | STM | opcode
ACTUAL EMIT: 05C2 | STM | immediate = 01FE
ACTUAL EMIT: 05C3 | EAM.SET | opcode
ACTUAL EMIT: 05C4 | EAM.SET | immediate = 0000
  actual after = 05C5
  emitted = 6
ACTUAL EMIT: 05C5 | ADD | opcode
ACTUAL EMIT: 05C6 | ADD | immediate = 000C
ACTUAL EMIT: 05C7 | ADD | immediate = 0000
  actual after = 05C8
  emitted = 3
ACTUAL EMIT: 05C8 | ADD | opcode
ACTUAL EMIT: 05C9 | ADD | immediate = 0000
  actual after = 05CA
  emitted = 2
ACTUAL EMIT: 05CA | XOR | opcode
  actual after = 05CB
  emitted = 1
ACTUAL EMIT: 05CB | XOR | opcode
  actual after = 05CC
  emitted = 1
ACTUAL EMIT: 05CC | XOR | opcode
  actual after = 05CD
  emitted = 1
ACTUAL EMIT: 05CD | CAL | opcode
ACTUAL EMIT: 05CE | CAL | immediate = 0BE7
  actual after = 05CF
  emitted = 2
ACTUAL EMIT: 05CF | CAL | opcode
ACTUAL EMIT: 05D0 | CAL | immediate = 0745
  actual after = 05D1
  emitted = 2
ACTUAL EMIT: 05D1 | ADD | opcode
ACTUAL EMIT: 05D2 | ADD | immediate = 000C
ACTUAL EMIT: 05D3 | ADD | immediate = 0000
  actual after = 05D4
  emitted = 3
ACTUAL EMIT: 05D4 | XOR | opcode
  actual after = 05D5
  emitted = 1
ACTUAL EMIT: 05D5 | XOR | opcode
  actual after = 05D6
  emitted = 1
ACTUAL EMIT: 05D6 | XOR | opcode
  actual after = 05D7
  emitted = 1
ACTUAL EMIT: 05D7 | XOR | opcode
  actual after = 05D8
  emitted = 1
ACTUAL EMIT: 05D8 | CAL | opcode
ACTUAL EMIT: 05D9 | CAL | immediate = 0BE7
  actual after = 05DA
  emitted = 2
ACTUAL EMIT: 05DA | EAM.SET | opcode
ACTUAL EMIT: 05DB | EAM.SET | immediate = 0050
ACTUAL EMIT: 05DC | LDM | opcode
ACTUAL EMIT: 05DD | LDM | immediate = 0000
ACTUAL EMIT: 05DE | EAM.SET | opcode
ACTUAL EMIT: 05DF | EAM.SET | immediate = 0000
  actual after = 05E0
  emitted = 6
ACTUAL EMIT: 05E0 | SUB | opcode
ACTUAL EMIT: 05E1 | SUB | immediate = 0001
  actual after = 05E2
  emitted = 2
ACTUAL EMIT: 05E2 | EAM.SET | opcode
ACTUAL EMIT: 05E3 | EAM.SET | immediate = 0001
ACTUAL EMIT: 05E4 | LDM | opcode
ACTUAL EMIT: 05E5 | LDM | immediate = 01FF
ACTUAL EMIT: 05E6 | EAM.SET | opcode
ACTUAL EMIT: 05E7 | EAM.SET | immediate = 0000
  actual after = 05E8
  emitted = 6
ACTUAL EMIT: 05E8 | CAL | opcode
ACTUAL EMIT: 05E9 | CAL | immediate = 0BE1
  actual after = 05EA
  emitted = 2
ACTUAL EMIT: 05EA | EAM.SET | opcode
ACTUAL EMIT: 05EB | EAM.SET | immediate = 0001
ACTUAL EMIT: 05EC | LDM | opcode
ACTUAL EMIT: 05ED | LDM | immediate = 01FE
ACTUAL EMIT: 05EE | EAM.SET | opcode
ACTUAL EMIT: 05EF | EAM.SET | immediate = 0000
  actual after = 05F0
  emitted = 6
ACTUAL EMIT: 05F0 | EAM.SET | opcode
ACTUAL EMIT: 05F1 | EAM.SET | immediate = 0050
ACTUAL EMIT: 05F2 | LDM | opcode
ACTUAL EMIT: 05F3 | LDM | immediate = 0000
ACTUAL EMIT: 05F4 | EAM.SET | opcode
ACTUAL EMIT: 05F5 | EAM.SET | immediate = 0000
  actual after = 05F6
  emitted = 6
ACTUAL EMIT: 05F6 | CAL | opcode
ACTUAL EMIT: 05F7 | CAL | immediate = 0BE1
  actual after = 05F8
  emitted = 2
ACTUAL EMIT: 05F8 | RET | opcode
  actual after = 05F9
  emitted = 1
ACTUAL EMIT: 05F9 | CAL | opcode
ACTUAL EMIT: 05FA | CAL | immediate = 0C1E
  actual after = 05FB
  emitted = 2
ACTUAL EMIT: 05FB | STJ | opcode
ACTUAL EMIT: 05FC | STJ | immediate = 0C38
  actual after = 05FD
  emitted = 2
ACTUAL EMIT: 05FD | JMP | opcode
  actual after = 05FE
  emitted = 1
ACTUAL EMIT: 05FE | ADD | opcode
ACTUAL EMIT: 05FF | ADD | immediate = 0000
  actual after = 0600
  emitted = 2
ACTUAL EMIT: 0600 | CAL | opcode
ACTUAL EMIT: 0601 | CAL | immediate = 0A9E
  actual after = 0602
  emitted = 2
ACTUAL EMIT: 0602 | EAM.SET | opcode
ACTUAL EMIT: 0603 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0604 | STM | opcode
ACTUAL EMIT: 0605 | STM | immediate = 02FF
ACTUAL EMIT: 0606 | EAM.SET | opcode
ACTUAL EMIT: 0607 | EAM.SET | immediate = 0000
  actual after = 0608
  emitted = 6
ACTUAL EMIT: 0608 | CAL | opcode
ACTUAL EMIT: 0609 | CAL | immediate = 048F
  actual after = 060A
  emitted = 2
ACTUAL EMIT: 060A | CAL | opcode
ACTUAL EMIT: 060B | CAL | immediate = 048F
  actual after = 060C
  emitted = 2
ACTUAL EMIT: 060C | CAL | opcode
ACTUAL EMIT: 060D | CAL | immediate = 079D
  actual after = 060E
  emitted = 2
ACTUAL EMIT: 060E | EAM.SET | opcode
ACTUAL EMIT: 060F | EAM.SET | immediate = 0001
ACTUAL EMIT: 0610 | LDM | opcode
ACTUAL EMIT: 0611 | LDM | immediate = 02FF
ACTUAL EMIT: 0612 | EAM.SET | opcode
ACTUAL EMIT: 0613 | EAM.SET | immediate = 0000
  actual after = 0614
  emitted = 6
ACTUAL EMIT: 0614 | ADD | opcode
ACTUAL EMIT: 0615 | ADD | immediate = 000A
ACTUAL EMIT: 0616 | ADD | immediate = 0000
  actual after = 0617
  emitted = 3
ACTUAL EMIT: 0617 | XOR | opcode
  actual after = 0618
  emitted = 1
ACTUAL EMIT: 0618 | XOR | opcode
  actual after = 0619
  emitted = 1
ACTUAL EMIT: 0619 | ADD | opcode
ACTUAL EMIT: 061A | ADD | immediate = 0000
  actual after = 061B
  emitted = 2
ACTUAL EMIT: 061B | ADD | opcode
ACTUAL EMIT: 061C | ADD | immediate = 0080
ACTUAL EMIT: 061D | ADD | immediate = 0000
  actual after = 061E
  emitted = 3
ACTUAL EMIT: 061E | CAL | opcode
ACTUAL EMIT: 061F | CAL | immediate = 0BE7
  actual after = 0620
  emitted = 2
ACTUAL EMIT: 0620 | EAM.SET | opcode
ACTUAL EMIT: 0621 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0622 | LDM | opcode
ACTUAL EMIT: 0623 | LDM | immediate = 02FF
ACTUAL EMIT: 0624 | EAM.SET | opcode
ACTUAL EMIT: 0625 | EAM.SET | immediate = 0000
  actual after = 0626
  emitted = 6
ACTUAL EMIT: 0626 | CAL | opcode
ACTUAL EMIT: 0627 | CAL | immediate = 0B83
  actual after = 0628
  emitted = 2
ACTUAL EMIT: 0628 | CAL | opcode
ACTUAL EMIT: 0629 | CAL | immediate = 0BCE
  actual after = 062A
  emitted = 2
ACTUAL EMIT: 062A | CAL | opcode
ACTUAL EMIT: 062B | CAL | immediate = 048F
  actual after = 062C
  emitted = 2
ACTUAL EMIT: 062C | RET | opcode
  actual after = 062D
  emitted = 1
ACTUAL EMIT: 062D | CAL | opcode
ACTUAL EMIT: 062E | CAL | immediate = 048F
  actual after = 062F
  emitted = 2
ACTUAL EMIT: 062F | ADD | opcode
ACTUAL EMIT: 0630 | ADD | immediate = 0000
  actual after = 0631
  emitted = 2
ACTUAL EMIT: 0631 | EAM.SET | opcode
ACTUAL EMIT: 0632 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0633 | STM | opcode
ACTUAL EMIT: 0634 | STM | immediate = 03FF
ACTUAL EMIT: 0635 | EAM.SET | opcode
ACTUAL EMIT: 0636 | EAM.SET | immediate = 0000
  actual after = 0637
  emitted = 6
ACTUAL EMIT: 0637 | CAL | opcode
ACTUAL EMIT: 0638 | CAL | immediate = 048F
  actual after = 0639
  emitted = 2
ACTUAL EMIT: 0639 | CAL | opcode
ACTUAL EMIT: 063A | CAL | immediate = 048F
  actual after = 063B
  emitted = 2
ACTUAL EMIT: 063B | CAL | opcode
ACTUAL EMIT: 063C | CAL | immediate = 079D
  actual after = 063D
  emitted = 2
ACTUAL EMIT: 063D | EAM.SET | opcode
ACTUAL EMIT: 063E | EAM.SET | immediate = 0001
ACTUAL EMIT: 063F | LDM | opcode
ACTUAL EMIT: 0640 | LDM | immediate = 03FF
ACTUAL EMIT: 0641 | EAM.SET | opcode
ACTUAL EMIT: 0642 | EAM.SET | immediate = 0000
  actual after = 0643
  emitted = 6
ACTUAL EMIT: 0643 | CAL | opcode
ACTUAL EMIT: 0644 | CAL | immediate = 0A9E
  actual after = 0645
  emitted = 2
ACTUAL EMIT: 0645 | EAM.SET | opcode
ACTUAL EMIT: 0646 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0647 | STM | opcode
ACTUAL EMIT: 0648 | STM | immediate = 02FF
ACTUAL EMIT: 0649 | EAM.SET | opcode
ACTUAL EMIT: 064A | EAM.SET | immediate = 0000
  actual after = 064B
  emitted = 6
ACTUAL EMIT: 064B | ADD | opcode
ACTUAL EMIT: 064C | ADD | immediate = 000A
ACTUAL EMIT: 064D | ADD | immediate = 0000
  actual after = 064E
  emitted = 3
ACTUAL EMIT: 064E | XOR | opcode
  actual after = 064F
  emitted = 1
ACTUAL EMIT: 064F | XOR | opcode
  actual after = 0650
  emitted = 1
ACTUAL EMIT: 0650 | ADD | opcode
ACTUAL EMIT: 0651 | ADD | immediate = 0000
  actual after = 0652
  emitted = 2
ACTUAL EMIT: 0652 | ADD | opcode
ACTUAL EMIT: 0653 | ADD | immediate = 0080
ACTUAL EMIT: 0654 | ADD | immediate = 0000
  actual after = 0655
  emitted = 3
ACTUAL EMIT: 0655 | CAL | opcode
ACTUAL EMIT: 0656 | CAL | immediate = 0BE7
  actual after = 0657
  emitted = 2
ACTUAL EMIT: 0657 | EAM.SET | opcode
ACTUAL EMIT: 0658 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0659 | LDM | opcode
ACTUAL EMIT: 065A | LDM | immediate = 02FF
ACTUAL EMIT: 065B | EAM.SET | opcode
ACTUAL EMIT: 065C | EAM.SET | immediate = 0000
  actual after = 065D
  emitted = 6
ACTUAL EMIT: 065D | CAL | opcode
ACTUAL EMIT: 065E | CAL | immediate = 0B83
  actual after = 065F
  emitted = 2
ACTUAL EMIT: 065F | CAL | opcode
ACTUAL EMIT: 0660 | CAL | immediate = 0BCE
  actual after = 0661
  emitted = 2
ACTUAL EMIT: 0661 | CAL | opcode
ACTUAL EMIT: 0662 | CAL | immediate = 048F
  actual after = 0663
  emitted = 2
ACTUAL EMIT: 0663 | EAM.SET | opcode
ACTUAL EMIT: 0664 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0665 | LDM | opcode
ACTUAL EMIT: 0666 | LDM | immediate = 0000
ACTUAL EMIT: 0667 | EAM.SET | opcode
ACTUAL EMIT: 0668 | EAM.SET | immediate = 0000
  actual after = 0669
  emitted = 6
ACTUAL EMIT: 0669 | EAM.SET | opcode
ACTUAL EMIT: 066A | EAM.SET | immediate = 0001
ACTUAL EMIT: 066B | STM | opcode
ACTUAL EMIT: 066C | STM | immediate = 04FF
ACTUAL EMIT: 066D | EAM.SET | opcode
ACTUAL EMIT: 066E | EAM.SET | immediate = 0000
  actual after = 066F
  emitted = 6
ACTUAL EMIT: 066F | CAL | opcode
ACTUAL EMIT: 0670 | CAL | immediate = 079D
  actual after = 0671
  emitted = 2
ACTUAL EMIT: 0671 | EAM.SET | opcode
ACTUAL EMIT: 0672 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0673 | LDM | opcode
ACTUAL EMIT: 0674 | LDM | immediate = 0000
ACTUAL EMIT: 0675 | EAM.SET | opcode
ACTUAL EMIT: 0676 | EAM.SET | immediate = 0000
  actual after = 0677
  emitted = 6
ACTUAL EMIT: 0677 | EAM.SET | opcode
ACTUAL EMIT: 0678 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0679 | STM | opcode
ACTUAL EMIT: 067A | STM | immediate = 05FF
ACTUAL EMIT: 067B | EAM.SET | opcode
ACTUAL EMIT: 067C | EAM.SET | immediate = 0000
  actual after = 067D
  emitted = 6
ACTUAL EMIT: 067D | ADD | opcode
ACTUAL EMIT: 067E | ADD | immediate = 000C
ACTUAL EMIT: 067F | ADD | immediate = 0000
  actual after = 0680
  emitted = 3
ACTUAL EMIT: 0680 | XOR | opcode
  actual after = 0681
  emitted = 1
ACTUAL EMIT: 0681 | XOR | opcode
  actual after = 0682
  emitted = 1
ACTUAL EMIT: 0682 | XOR | opcode
  actual after = 0683
  emitted = 1
ACTUAL EMIT: 0683 | XOR | opcode
  actual after = 0684
  emitted = 1
ACTUAL EMIT: 0684 | CAL | opcode
ACTUAL EMIT: 0685 | CAL | immediate = 0BE7
  actual after = 0686
  emitted = 2
ACTUAL EMIT: 0686 | CAL | opcode
ACTUAL EMIT: 0687 | CAL | immediate = 0745
  actual after = 0688
  emitted = 2
ACTUAL EMIT: 0688 | EAM.SET | opcode
ACTUAL EMIT: 0689 | EAM.SET | immediate = 0001
ACTUAL EMIT: 068A | LDM | opcode
ACTUAL EMIT: 068B | LDM | immediate = 03FF
ACTUAL EMIT: 068C | EAM.SET | opcode
ACTUAL EMIT: 068D | EAM.SET | immediate = 0000
  actual after = 068E
  emitted = 6
ACTUAL EMIT: 068E | CAL | opcode
ACTUAL EMIT: 068F | CAL | immediate = 0A9E
  actual after = 0690
  emitted = 2
ACTUAL EMIT: 0690 | EAM.SET | opcode
ACTUAL EMIT: 0691 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0692 | STM | opcode
ACTUAL EMIT: 0693 | STM | immediate = 02FF
ACTUAL EMIT: 0694 | EAM.SET | opcode
ACTUAL EMIT: 0695 | EAM.SET | immediate = 0000
  actual after = 0696
  emitted = 6
ACTUAL EMIT: 0696 | ADD | opcode
ACTUAL EMIT: 0697 | ADD | immediate = 0009
ACTUAL EMIT: 0698 | ADD | immediate = 0000
  actual after = 0699
  emitted = 3
ACTUAL EMIT: 0699 | CAL | opcode
ACTUAL EMIT: 069A | CAL | immediate = 0BAA
  actual after = 069B
  emitted = 2
ACTUAL EMIT: 069B | ADD | opcode
ACTUAL EMIT: 069C | ADD | immediate = 0000
  actual after = 069D
  emitted = 2
ACTUAL EMIT: 069D | XOR | opcode
  actual after = 069E
  emitted = 1
ACTUAL EMIT: 069E | XOR | opcode
  actual after = 069F
  emitted = 1
ACTUAL EMIT: 069F | XOR | opcode
  actual after = 06A0
  emitted = 1
ACTUAL EMIT: 06A0 | CAL | opcode
ACTUAL EMIT: 06A1 | CAL | immediate = 0BE7
  actual after = 06A2
  emitted = 2
ACTUAL EMIT: 06A2 | EAM.SET | opcode
ACTUAL EMIT: 06A3 | EAM.SET | immediate = 0001
ACTUAL EMIT: 06A4 | LDM | opcode
ACTUAL EMIT: 06A5 | LDM | immediate = 02FF
ACTUAL EMIT: 06A6 | EAM.SET | opcode
ACTUAL EMIT: 06A7 | EAM.SET | immediate = 0000
  actual after = 06A8
  emitted = 6
ACTUAL EMIT: 06A8 | CAL | opcode
ACTUAL EMIT: 06A9 | CAL | immediate = 0B83
  actual after = 06AA
  emitted = 2
ACTUAL EMIT: 06AA | ADD | opcode
ACTUAL EMIT: 06AB | ADD | immediate = 0001
ACTUAL EMIT: 06AC | ADD | immediate = 0000
  actual after = 06AD
  emitted = 3
ACTUAL EMIT: 06AD | ADD | opcode
ACTUAL EMIT: 06AE | ADD | immediate = 0000
  actual after = 06AF
  emitted = 2
ACTUAL EMIT: 06AF | ADD | opcode
ACTUAL EMIT: 06B0 | ADD | immediate = 0001
ACTUAL EMIT: 06B1 | ADD | immediate = 0000
  actual after = 06B2
  emitted = 3
ACTUAL EMIT: 06B2 | ADD | opcode
ACTUAL EMIT: 06B3 | ADD | immediate = 0008
ACTUAL EMIT: 06B4 | ADD | immediate = 0000
  actual after = 06B5
  emitted = 3
ACTUAL EMIT: 06B5 | CAL | opcode
ACTUAL EMIT: 06B6 | CAL | immediate = 0BE7
  actual after = 06B7
  emitted = 2
ACTUAL EMIT: 06B7 | ADD | opcode
ACTUAL EMIT: 06B8 | ADD | immediate = 0001
ACTUAL EMIT: 06B9 | ADD | immediate = 0000
  actual after = 06BA
  emitted = 3
ACTUAL EMIT: 06BA | CAL | opcode
ACTUAL EMIT: 06BB | CAL | immediate = 0B83
  actual after = 06BC
  emitted = 2
ACTUAL EMIT: 06BC | ADD | opcode
ACTUAL EMIT: 06BD | ADD | immediate = 000A
ACTUAL EMIT: 06BE | ADD | immediate = 0000
  actual after = 06BF
  emitted = 3
ACTUAL EMIT: 06BF | XOR | opcode
  actual after = 06C0
  emitted = 1
ACTUAL EMIT: 06C0 | XOR | opcode
  actual after = 06C1
  emitted = 1
ACTUAL EMIT: 06C1 | ADD | opcode
ACTUAL EMIT: 06C2 | ADD | immediate = 0000
  actual after = 06C3
  emitted = 2
ACTUAL EMIT: 06C3 | ADD | opcode
ACTUAL EMIT: 06C4 | ADD | immediate = 0080
ACTUAL EMIT: 06C5 | ADD | immediate = 0000
  actual after = 06C6
  emitted = 3
ACTUAL EMIT: 06C6 | CAL | opcode
ACTUAL EMIT: 06C7 | CAL | immediate = 0BE7
  actual after = 06C8
  emitted = 2
ACTUAL EMIT: 06C8 | EAM.SET | opcode
ACTUAL EMIT: 06C9 | EAM.SET | immediate = 0001
ACTUAL EMIT: 06CA | LDM | opcode
ACTUAL EMIT: 06CB | LDM | immediate = 02FF
ACTUAL EMIT: 06CC | EAM.SET | opcode
ACTUAL EMIT: 06CD | EAM.SET | immediate = 0000
  actual after = 06CE
  emitted = 6
ACTUAL EMIT: 06CE | CAL | opcode
ACTUAL EMIT: 06CF | CAL | immediate = 0B83
  actual after = 06D0
  emitted = 2
ACTUAL EMIT: 06D0 | ADD | opcode
ACTUAL EMIT: 06D1 | ADD | immediate = 0000
  actual after = 06D2
  emitted = 2
ACTUAL EMIT: 06D2 | CAL | opcode
ACTUAL EMIT: 06D3 | CAL | immediate = 0BCE
  actual after = 06D4
  emitted = 2
ACTUAL EMIT: 06D4 | ADD | opcode
ACTUAL EMIT: 06D5 | ADD | immediate = 000C
ACTUAL EMIT: 06D6 | ADD | immediate = 0000
  actual after = 06D7
  emitted = 3
ACTUAL EMIT: 06D7 | XOR | opcode
  actual after = 06D8
  emitted = 1
ACTUAL EMIT: 06D8 | XOR | opcode
  actual after = 06D9
  emitted = 1
ACTUAL EMIT: 06D9 | XOR | opcode
  actual after = 06DA
  emitted = 1
ACTUAL EMIT: 06DA | XOR | opcode
  actual after = 06DB
  emitted = 1
ACTUAL EMIT: 06DB | CAL | opcode
ACTUAL EMIT: 06DC | CAL | immediate = 0BE7
  actual after = 06DD
  emitted = 2
ACTUAL EMIT: 06DD | EAM.SET | opcode
ACTUAL EMIT: 06DE | EAM.SET | immediate = 0050
ACTUAL EMIT: 06DF | LDM | opcode
ACTUAL EMIT: 06E0 | LDM | immediate = 0000
ACTUAL EMIT: 06E1 | EAM.SET | opcode
ACTUAL EMIT: 06E2 | EAM.SET | immediate = 0000
  actual after = 06E3
  emitted = 6
ACTUAL EMIT: 06E3 | SUB | opcode
ACTUAL EMIT: 06E4 | SUB | immediate = 0001
  actual after = 06E5
  emitted = 2
ACTUAL EMIT: 06E5 | EAM.SET | opcode
ACTUAL EMIT: 06E6 | EAM.SET | immediate = 0001
ACTUAL EMIT: 06E7 | LDM | opcode
ACTUAL EMIT: 06E8 | LDM | immediate = 04FF
ACTUAL EMIT: 06E9 | EAM.SET | opcode
ACTUAL EMIT: 06EA | EAM.SET | immediate = 0000
  actual after = 06EB
  emitted = 6
ACTUAL EMIT: 06EB | CAL | opcode
ACTUAL EMIT: 06EC | CAL | immediate = 0BE1
  actual after = 06ED
  emitted = 2
ACTUAL EMIT: 06ED | EAM.SET | opcode
ACTUAL EMIT: 06EE | EAM.SET | immediate = 0001
ACTUAL EMIT: 06EF | LDM | opcode
ACTUAL EMIT: 06F0 | LDM | immediate = 05FF
ACTUAL EMIT: 06F1 | EAM.SET | opcode
ACTUAL EMIT: 06F2 | EAM.SET | immediate = 0000
  actual after = 06F3
  emitted = 6
ACTUAL EMIT: 06F3 | EAM.SET | opcode
ACTUAL EMIT: 06F4 | EAM.SET | immediate = 0050
ACTUAL EMIT: 06F5 | LDM | opcode
ACTUAL EMIT: 06F6 | LDM | immediate = 0000
ACTUAL EMIT: 06F7 | EAM.SET | opcode
ACTUAL EMIT: 06F8 | EAM.SET | immediate = 0000
  actual after = 06F9
  emitted = 6
ACTUAL EMIT: 06F9 | CAL | opcode
ACTUAL EMIT: 06FA | CAL | immediate = 0BE1
  actual after = 06FB
  emitted = 2
ACTUAL EMIT: 06FB | RET | opcode
  actual after = 06FC
  emitted = 1
ACTUAL EMIT: 06FC | ADD | opcode
ACTUAL EMIT: 06FD | ADD | immediate = 000D
ACTUAL EMIT: 06FE | ADD | immediate = 0000
  actual after = 06FF
  emitted = 3
ACTUAL EMIT: 06FF | XOR | opcode
  actual after = 0700
  emitted = 1
ACTUAL EMIT: 0700 | XOR | opcode
  actual after = 0701
  emitted = 1
ACTUAL EMIT: 0701 | XOR | opcode
  actual after = 0702
  emitted = 1
ACTUAL EMIT: 0702 | XOR | opcode
  actual after = 0703
  emitted = 1
ACTUAL EMIT: 0703 | CAL | opcode
ACTUAL EMIT: 0704 | CAL | immediate = 0BE7
  actual after = 0705
  emitted = 2
ACTUAL EMIT: 0705 | EAM.SET | opcode
ACTUAL EMIT: 0706 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0707 | LDM | opcode
ACTUAL EMIT: 0708 | LDM | immediate = 0000
ACTUAL EMIT: 0709 | EAM.SET | opcode
ACTUAL EMIT: 070A | EAM.SET | immediate = 0000
  actual after = 070B
  emitted = 6
ACTUAL EMIT: 070B | SUB | opcode
ACTUAL EMIT: 070C | SUB | immediate = 0001
  actual after = 070D
  emitted = 2
ACTUAL EMIT: 070D | EAM.SET | opcode
ACTUAL EMIT: 070E | EAM.SET | immediate = 0001
ACTUAL EMIT: 070F | LDM | opcode
ACTUAL EMIT: 0710 | LDM | immediate = 06FF
ACTUAL EMIT: 0711 | EAM.SET | opcode
ACTUAL EMIT: 0712 | EAM.SET | immediate = 0000
  actual after = 0713
  emitted = 6
ACTUAL EMIT: 0713 | CAL | opcode
ACTUAL EMIT: 0714 | CAL | immediate = 0BE1
  actual after = 0715
  emitted = 2
ACTUAL EMIT: 0715 | RET | opcode
  actual after = 0716
  emitted = 1
ACTUAL EMIT: 0716 | STJ | opcode
ACTUAL EMIT: 0717 | STJ | immediate = 0764
  actual after = 0718
  emitted = 2
ACTUAL EMIT: 0718 | JNE | opcode
ACTUAL EMIT: 0719 | JNE | immediate = 3000
  actual after = 071A
  emitted = 2
ACTUAL EMIT: 071A | JNE | opcode
ACTUAL EMIT: 071B | JNE | immediate = 007B
  actual after = 071C
  emitted = 2
ACTUAL EMIT: 071C | CAL | opcode
ACTUAL EMIT: 071D | CAL | immediate = 048F
  actual after = 071E
  emitted = 2
ACTUAL EMIT: 071E | STJ | opcode
ACTUAL EMIT: 071F | STJ | immediate = 075D
  actual after = 0720
  emitted = 2
ACTUAL EMIT: 0720 | JEQ | opcode
ACTUAL EMIT: 0721 | JEQ | immediate = 3000
  actual after = 0722
  emitted = 2
ACTUAL EMIT: 0722 | STJ | opcode
ACTUAL EMIT: 0723 | STJ | immediate = 0754
  actual after = 0724
  emitted = 2
ACTUAL EMIT: 0724 | JMP | opcode
  actual after = 0725
  emitted = 1
ACTUAL EMIT: 0725 | STJ | opcode
ACTUAL EMIT: 0726 | STJ | immediate = 0764
  actual after = 0727
  emitted = 2
ACTUAL EMIT: 0727 | JEQ | opcode
ACTUAL EMIT: 0728 | JEQ | immediate = 0000
  actual after = 0729
  emitted = 2
ACTUAL EMIT: 0729 | CAL | opcode
ACTUAL EMIT: 072A | CAL | immediate = 04D9
  actual after = 072B
  emitted = 2
ACTUAL EMIT: 072B | STJ | opcode
ACTUAL EMIT: 072C | STJ | immediate = 074D
  actual after = 072D
  emitted = 2
ACTUAL EMIT: 072D | JMP | opcode
  actual after = 072E
  emitted = 1
ACTUAL EMIT: 072E | STJ | opcode
ACTUAL EMIT: 072F | STJ | immediate = 0754
  actual after = 0730
  emitted = 2
ACTUAL EMIT: 0730 | JNE | opcode
ACTUAL EMIT: 0731 | JNE | immediate = 007D
  actual after = 0732
  emitted = 2
ACTUAL EMIT: 0732 | CAL | opcode
ACTUAL EMIT: 0733 | CAL | immediate = 048F
  actual after = 0734
  emitted = 2
ACTUAL EMIT: 0734 | RET | opcode
  actual after = 0735
  emitted = 1
ACTUAL EMIT: 0735 | CAL | opcode
ACTUAL EMIT: 0736 | CAL | immediate = 0C1E
  actual after = 0737
  emitted = 2
ACTUAL EMIT: 0737 | STJ | opcode
ACTUAL EMIT: 0738 | STJ | immediate = 0C38
  actual after = 0739
  emitted = 2
ACTUAL EMIT: 0739 | JMP | opcode
  actual after = 073A
  emitted = 1
ACTUAL EMIT: 073A | CAL | opcode
ACTUAL EMIT: 073B | CAL | immediate = 048F
  actual after = 073C
  emitted = 2
ACTUAL EMIT: 073C | STJ | opcode
ACTUAL EMIT: 073D | STJ | immediate = 0798
  actual after = 073E
  emitted = 2
ACTUAL EMIT: 073E | JNE | opcode
ACTUAL EMIT: 073F | JNE | immediate = 1000
  actual after = 0740
  emitted = 2
ACTUAL EMIT: 0740 | ADD | opcode
ACTUAL EMIT: 0741 | ADD | immediate = 0000
  actual after = 0742
  emitted = 2
ACTUAL EMIT: 0742 | EAM.SET | opcode
ACTUAL EMIT: 0743 | EAM.SET | immediate = 0040
ACTUAL EMIT: 0744 | LDM | opcode
ACTUAL EMIT: 0745 | LDM | immediate = 0000
ACTUAL EMIT: 0746 | EAM.SET | opcode
ACTUAL EMIT: 0747 | EAM.SET | immediate = 0000
  actual after = 0748
  emitted = 6
ACTUAL EMIT: 0748 | STM | opcode
  actual after = 0749
  emitted = 1
ACTUAL EMIT: 0749 | ADD | opcode
ACTUAL EMIT: 074A | ADD | immediate = 0001
  actual after = 074B
  emitted = 2
ACTUAL EMIT: 074B | STM | opcode
  actual after = 074C
  emitted = 1
ACTUAL EMIT: 074C | ADD | opcode
ACTUAL EMIT: 074D | ADD | immediate = 0001
  actual after = 074E
  emitted = 2
ACTUAL EMIT: 074E | EAM.SET | opcode
ACTUAL EMIT: 074F | EAM.SET | immediate = 0040
ACTUAL EMIT: 0750 | STM | opcode
ACTUAL EMIT: 0751 | STM | immediate = 0000
ACTUAL EMIT: 0752 | EAM.SET | opcode
ACTUAL EMIT: 0753 | EAM.SET | immediate = 0000
  actual after = 0754
  emitted = 6
ACTUAL EMIT: 0754 | CAL | opcode
ACTUAL EMIT: 0755 | CAL | immediate = 048F
  actual after = 0756
  emitted = 2
ACTUAL EMIT: 0756 | STJ | opcode
ACTUAL EMIT: 0757 | STJ | immediate = 0798
  actual after = 0758
  emitted = 2
ACTUAL EMIT: 0758 | JNE | opcode
ACTUAL EMIT: 0759 | JNE | immediate = 3000
  actual after = 075A
  emitted = 2
ACTUAL EMIT: 075A | JNE | opcode
ACTUAL EMIT: 075B | JNE | immediate = 0028
  actual after = 075C
  emitted = 2
ACTUAL EMIT: 075C | CAL | opcode
ACTUAL EMIT: 075D | CAL | immediate = 048F
  actual after = 075E
  emitted = 2
ACTUAL EMIT: 075E | STJ | opcode
ACTUAL EMIT: 075F | STJ | immediate = 0798
  actual after = 0760
  emitted = 2
ACTUAL EMIT: 0760 | JNE | opcode
ACTUAL EMIT: 0761 | JNE | immediate = 3000
  actual after = 0762
  emitted = 2
ACTUAL EMIT: 0762 | JNE | opcode
ACTUAL EMIT: 0763 | JNE | immediate = 0029
  actual after = 0764
  emitted = 2
ACTUAL EMIT: 0764 | CAL | opcode
ACTUAL EMIT: 0765 | CAL | immediate = 048F
  actual after = 0766
  emitted = 2
ACTUAL EMIT: 0766 | CAL | opcode
ACTUAL EMIT: 0767 | CAL | immediate = 0A67
  actual after = 0768
  emitted = 2
ACTUAL EMIT: 0768 | RET | opcode
  actual after = 0769
  emitted = 1
ACTUAL EMIT: 0769 | CAL | opcode
ACTUAL EMIT: 076A | CAL | immediate = 0C1E
  actual after = 076B
  emitted = 2
ACTUAL EMIT: 076B | STJ | opcode
ACTUAL EMIT: 076C | STJ | immediate = 0C38
  actual after = 076D
  emitted = 2
ACTUAL EMIT: 076D | JMP | opcode
  actual after = 076E
  emitted = 1
ACTUAL EMIT: 076E | STJ | opcode
ACTUAL EMIT: 076F | STJ | immediate = 07C2
  actual after = 0770
  emitted = 2
ACTUAL EMIT: 0770 | JEQ | opcode
ACTUAL EMIT: 0771 | JEQ | immediate = 1000
  actual after = 0772
  emitted = 2
ACTUAL EMIT: 0772 | STJ | opcode
ACTUAL EMIT: 0773 | STJ | immediate = 07DB
  actual after = 0774
  emitted = 2
ACTUAL EMIT: 0774 | JEQ | opcode
ACTUAL EMIT: 0775 | JEQ | immediate = 2000
  actual after = 0776
  emitted = 2
ACTUAL EMIT: 0776 | STJ | opcode
ACTUAL EMIT: 0777 | STJ | immediate = 07AE
  actual after = 0778
  emitted = 2
ACTUAL EMIT: 0778 | JEQ | opcode
ACTUAL EMIT: 0779 | JEQ | immediate = 3000
  actual after = 077A
  emitted = 2
ACTUAL EMIT: 077A | CAL | opcode
ACTUAL EMIT: 077B | CAL | immediate = 0C1E
  actual after = 077C
  emitted = 2
ACTUAL EMIT: 077C | STJ | opcode
ACTUAL EMIT: 077D | STJ | immediate = 0C38
  actual after = 077E
  emitted = 2
ACTUAL EMIT: 077E | JMP | opcode
  actual after = 077F
  emitted = 1
ACTUAL EMIT: 077F | STJ | opcode
ACTUAL EMIT: 0780 | STJ | immediate = 07BD
  actual after = 0781
  emitted = 2
ACTUAL EMIT: 0781 | JNE | opcode
ACTUAL EMIT: 0782 | JNE | immediate = 0028
  actual after = 0783
  emitted = 2
ACTUAL EMIT: 0783 | CAL | opcode
ACTUAL EMIT: 0784 | CAL | immediate = 048F
  actual after = 0785
  emitted = 2
ACTUAL EMIT: 0785 | CAL | opcode
ACTUAL EMIT: 0786 | CAL | immediate = 079D
  actual after = 0787
  emitted = 2
ACTUAL EMIT: 0787 | STJ | opcode
ACTUAL EMIT: 0788 | STJ | immediate = 07BD
  actual after = 0789
  emitted = 2
ACTUAL EMIT: 0789 | JNE | opcode
ACTUAL EMIT: 078A | JNE | immediate = 0029
  actual after = 078B
  emitted = 2
ACTUAL EMIT: 078B | CAL | opcode
ACTUAL EMIT: 078C | CAL | immediate = 048F
  actual after = 078D
  emitted = 2
ACTUAL EMIT: 078D | JMP | opcode
  actual after = 078E
  emitted = 1
ACTUAL EMIT: 078E | CAL | opcode
ACTUAL EMIT: 078F | CAL | immediate = 0C1E
  actual after = 0790
  emitted = 2
ACTUAL EMIT: 0790 | STJ | opcode
ACTUAL EMIT: 0791 | STJ | immediate = 0C38
  actual after = 0792
  emitted = 2
ACTUAL EMIT: 0792 | JMP | opcode
  actual after = 0793
  emitted = 1
ACTUAL EMIT: 0793 | ADD | opcode
ACTUAL EMIT: 0794 | ADD | immediate = 0000
  actual after = 0795
  emitted = 2
ACTUAL EMIT: 0795 | CAL | opcode
ACTUAL EMIT: 0796 | CAL | immediate = 0A9E
  actual after = 0797
  emitted = 2
ACTUAL EMIT: 0797 | CAL | opcode
ACTUAL EMIT: 0798 | CAL | immediate = 0BAA
  actual after = 0799
  emitted = 2
ACTUAL EMIT: 0799 | ADD | opcode
ACTUAL EMIT: 079A | ADD | immediate = 0000
  actual after = 079B
  emitted = 2
ACTUAL EMIT: 079B | ADD | opcode
ACTUAL EMIT: 079C | ADD | immediate = 0009
ACTUAL EMIT: 079D | ADD | immediate = 0000
  actual after = 079E
  emitted = 3
ACTUAL EMIT: 079E | ADD | opcode
ACTUAL EMIT: 079F | ADD | immediate = 0000
  actual after = 07A0
  emitted = 2
ACTUAL EMIT: 07A0 | XOR | opcode
  actual after = 07A1
  emitted = 1
ACTUAL EMIT: 07A1 | XOR | opcode
  actual after = 07A2
  emitted = 1
ACTUAL EMIT: 07A2 | XOR | opcode
  actual after = 07A3
  emitted = 1
ACTUAL EMIT: 07A3 | CAL | opcode
ACTUAL EMIT: 07A4 | CAL | immediate = 0BE7
  actual after = 07A5
  emitted = 2
ACTUAL EMIT: 07A5 | ADD | opcode
ACTUAL EMIT: 07A6 | ADD | immediate = 0000
  actual after = 07A7
  emitted = 2
ACTUAL EMIT: 07A7 | CAL | opcode
ACTUAL EMIT: 07A8 | CAL | immediate = 0B83
  actual after = 07A9
  emitted = 2
ACTUAL EMIT: 07A9 | STJ | opcode
ACTUAL EMIT: 07AA | STJ | immediate = 07E8
  actual after = 07AB
  emitted = 2
ACTUAL EMIT: 07AB | JMP | opcode
  actual after = 07AC
  emitted = 1
ACTUAL EMIT: 07AC | CAL | opcode
ACTUAL EMIT: 07AD | CAL | immediate = 0BAA
  actual after = 07AE
  emitted = 2
ACTUAL EMIT: 07AE | ADD | opcode
ACTUAL EMIT: 07AF | ADD | immediate = 0000
  actual after = 07B0
  emitted = 2
ACTUAL EMIT: 07B0 | ADD | opcode
ACTUAL EMIT: 07B1 | ADD | immediate = 0000
  actual after = 07B2
  emitted = 2
ACTUAL EMIT: 07B2 | ADD | opcode
ACTUAL EMIT: 07B3 | ADD | immediate = 0000
  actual after = 07B4
  emitted = 2
ACTUAL EMIT: 07B4 | CAL | opcode
ACTUAL EMIT: 07B5 | CAL | immediate = 0B93
  actual after = 07B6
  emitted = 2
ACTUAL EMIT: 07B6 | STJ | opcode
ACTUAL EMIT: 07B7 | STJ | immediate = 07E8
  actual after = 07B8
  emitted = 2
ACTUAL EMIT: 07B8 | JMP | opcode
  actual after = 07B9
  emitted = 1
ACTUAL EMIT: 07B9 | CAL | opcode
ACTUAL EMIT: 07BA | CAL | immediate = 048F
  actual after = 07BB
  emitted = 2
ACTUAL EMIT: 07BB | STJ | opcode
ACTUAL EMIT: 07BC | STJ | immediate = 0A66
  actual after = 07BD
  emitted = 2
ACTUAL EMIT: 07BD | JNE | opcode
ACTUAL EMIT: 07BE | JNE | immediate = 3000
  actual after = 07BF
  emitted = 2
ACTUAL EMIT: 07BF | JEQ | opcode
ACTUAL EMIT: 07C0 | JEQ | immediate = 003B
  actual after = 07C1
  emitted = 2
ACTUAL EMIT: 07C1 | JEQ | opcode
ACTUAL EMIT: 07C2 | JEQ | immediate = 0029
  actual after = 07C3
  emitted = 2
ACTUAL EMIT: 07C3 | ADD | opcode
ACTUAL EMIT: 07C4 | ADD | immediate = 0000
  actual after = 07C5
  emitted = 2
ACTUAL EMIT: 07C5 | CAL | opcode
ACTUAL EMIT: 07C6 | CAL | immediate = 048F
  actual after = 07C7
  emitted = 2
ACTUAL EMIT: 07C7 | STJ | opcode
ACTUAL EMIT: 07C8 | STJ | immediate = 0803
  actual after = 07C9
  emitted = 2
ACTUAL EMIT: 07C9 | JEQ | opcode
ACTUAL EMIT: 07CA | JEQ | immediate = 1000
  actual after = 07CB
  emitted = 2
ACTUAL EMIT: 07CB | STJ | opcode
ACTUAL EMIT: 07CC | STJ | immediate = 0841
  actual after = 07CD
  emitted = 2
ACTUAL EMIT: 07CD | JEQ | opcode
ACTUAL EMIT: 07CE | JEQ | immediate = 2000
  actual after = 07CF
  emitted = 2
ACTUAL EMIT: 07CF | CAL | opcode
ACTUAL EMIT: 07D0 | CAL | immediate = 0C1E
  actual after = 07D1
  emitted = 2
ACTUAL EMIT: 07D1 | STJ | opcode
ACTUAL EMIT: 07D2 | STJ | immediate = 0C38
  actual after = 07D3
  emitted = 2
ACTUAL EMIT: 07D3 | JMP | opcode
  actual after = 07D4
  emitted = 1
ACTUAL EMIT: 07D4 | EAM.SET | opcode
ACTUAL EMIT: 07D5 | EAM.SET | immediate = 0001
ACTUAL EMIT: 07D6 | STM | opcode
ACTUAL EMIT: 07D7 | STM | immediate = 09F1
ACTUAL EMIT: 07D8 | EAM.SET | opcode
ACTUAL EMIT: 07D9 | EAM.SET | immediate = 0000
  actual after = 07DA
  emitted = 6
ACTUAL EMIT: 07DA | EAM.SET | opcode
ACTUAL EMIT: 07DB | EAM.SET | immediate = 0001
ACTUAL EMIT: 07DC | STM | opcode
ACTUAL EMIT: 07DD | STM | immediate = 09F2
ACTUAL EMIT: 07DE | EAM.SET | opcode
ACTUAL EMIT: 07DF | EAM.SET | immediate = 0000
  actual after = 07E0
  emitted = 6
ACTUAL EMIT: 07E0 | EAM.SET | opcode
ACTUAL EMIT: 07E1 | EAM.SET | immediate = 0001
ACTUAL EMIT: 07E2 | STM | opcode
ACTUAL EMIT: 07E3 | STM | immediate = 09F3
ACTUAL EMIT: 07E4 | EAM.SET | opcode
ACTUAL EMIT: 07E5 | EAM.SET | immediate = 0000
  actual after = 07E6
  emitted = 6
ACTUAL EMIT: 07E6 | ADD | opcode
ACTUAL EMIT: 07E7 | ADD | immediate = 0000
  actual after = 07E8
  emitted = 2
ACTUAL EMIT: 07E8 | CAL | opcode
ACTUAL EMIT: 07E9 | CAL | immediate = 0A9E
  actual after = 07EA
  emitted = 2
ACTUAL EMIT: 07EA | CAL | opcode
ACTUAL EMIT: 07EB | CAL | immediate = 0BAA
  actual after = 07EC
  emitted = 2
ACTUAL EMIT: 07EC | ADD | opcode
ACTUAL EMIT: 07ED | ADD | immediate = 0000
  actual after = 07EE
  emitted = 2
ACTUAL EMIT: 07EE | ADD | opcode
ACTUAL EMIT: 07EF | ADD | immediate = 0009
ACTUAL EMIT: 07F0 | ADD | immediate = 0000
  actual after = 07F1
  emitted = 3
ACTUAL EMIT: 07F1 | ADD | opcode
ACTUAL EMIT: 07F2 | ADD | immediate = 0000
  actual after = 07F3
  emitted = 2
ACTUAL EMIT: 07F3 | XOR | opcode
  actual after = 07F4
  emitted = 1
ACTUAL EMIT: 07F4 | XOR | opcode
  actual after = 07F5
  emitted = 1
ACTUAL EMIT: 07F5 | XOR | opcode
  actual after = 07F6
  emitted = 1
ACTUAL EMIT: 07F6 | CAL | opcode
ACTUAL EMIT: 07F7 | CAL | immediate = 0BE7
  actual after = 07F8
  emitted = 2
ACTUAL EMIT: 07F8 | ADD | opcode
ACTUAL EMIT: 07F9 | ADD | immediate = 0000
  actual after = 07FA
  emitted = 2
ACTUAL EMIT: 07FA | CAL | opcode
ACTUAL EMIT: 07FB | CAL | immediate = 0B83
  actual after = 07FC
  emitted = 2
ACTUAL EMIT: 07FC | NIL | opcode
  actual after = 07FD
  emitted = 1
ACTUAL EMIT: 07FD | EAM.SET | opcode
ACTUAL EMIT: 07FE | EAM.SET | immediate = 0001
ACTUAL EMIT: 07FF | LDM | opcode
ACTUAL EMIT: 0800 | LDM | immediate = 09F1
ACTUAL EMIT: 0801 | EAM.SET | opcode
ACTUAL EMIT: 0802 | EAM.SET | immediate = 0000
  actual after = 0803
  emitted = 6
ACTUAL EMIT: 0803 | EAM.SET | opcode
ACTUAL EMIT: 0804 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0805 | LDM | opcode
ACTUAL EMIT: 0806 | LDM | immediate = 09F2
ACTUAL EMIT: 0807 | EAM.SET | opcode
ACTUAL EMIT: 0808 | EAM.SET | immediate = 0000
  actual after = 0809
  emitted = 6
ACTUAL EMIT: 0809 | EAM.SET | opcode
ACTUAL EMIT: 080A | EAM.SET | immediate = 0001
ACTUAL EMIT: 080B | LDM | opcode
ACTUAL EMIT: 080C | LDM | immediate = 09F3
ACTUAL EMIT: 080D | EAM.SET | opcode
ACTUAL EMIT: 080E | EAM.SET | immediate = 0000
  actual after = 080F
  emitted = 6
ACTUAL EMIT: 080F | STJ | opcode
ACTUAL EMIT: 0810 | STJ | immediate = 084C
  actual after = 0811
  emitted = 2
ACTUAL EMIT: 0811 | JMP | opcode
  actual after = 0812
  emitted = 1
ACTUAL EMIT: 0812 | CAL | opcode
ACTUAL EMIT: 0813 | CAL | immediate = 0BAA
  actual after = 0814
  emitted = 2
ACTUAL EMIT: 0814 | ADD | opcode
ACTUAL EMIT: 0815 | ADD | immediate = 0000
  actual after = 0816
  emitted = 2
ACTUAL EMIT: 0816 | ADD | opcode
ACTUAL EMIT: 0817 | ADD | immediate = 0000
  actual after = 0818
  emitted = 2
ACTUAL EMIT: 0818 | CAL | opcode
ACTUAL EMIT: 0819 | CAL | immediate = 0B93
  actual after = 081A
  emitted = 2
ACTUAL EMIT: 081A | STJ | opcode
ACTUAL EMIT: 081B | STJ | immediate = 084C
  actual after = 081C
  emitted = 2
ACTUAL EMIT: 081C | JMP | opcode
  actual after = 081D
  emitted = 1
ACTUAL EMIT: 081D | STJ | opcode
ACTUAL EMIT: 081E | STJ | immediate = 08C8
  actual after = 081F
  emitted = 2
ACTUAL EMIT: 081F | JEQ | opcode
ACTUAL EMIT: 0820 | JEQ | immediate = 002D
  actual after = 0821
  emitted = 2
ACTUAL EMIT: 0821 | STJ | opcode
ACTUAL EMIT: 0822 | STJ | immediate = 087C
  actual after = 0823
  emitted = 2
ACTUAL EMIT: 0823 | JEQ | opcode
ACTUAL EMIT: 0824 | JEQ | immediate = 002A
  actual after = 0825
  emitted = 2
ACTUAL EMIT: 0825 | STJ | opcode
ACTUAL EMIT: 0826 | STJ | immediate = 0914
  actual after = 0827
  emitted = 2
ACTUAL EMIT: 0827 | JEQ | opcode
ACTUAL EMIT: 0828 | JEQ | immediate = 0026
  actual after = 0829
  emitted = 2
ACTUAL EMIT: 0829 | STJ | opcode
ACTUAL EMIT: 082A | STJ | immediate = 0927
  actual after = 082B
  emitted = 2
ACTUAL EMIT: 082B | JEQ | opcode
ACTUAL EMIT: 082C | JEQ | immediate = 007C
  actual after = 082D
  emitted = 2
ACTUAL EMIT: 082D | NIL | opcode
  actual after = 082E
  emitted = 1
ACTUAL EMIT: 082E | STJ | opcode
ACTUAL EMIT: 082F | STJ | immediate = 093A
  actual after = 0830
  emitted = 2
ACTUAL EMIT: 0830 | JEQ | opcode
ACTUAL EMIT: 0831 | JEQ | immediate = 003D
  actual after = 0832
  emitted = 2
ACTUAL EMIT: 0832 | STJ | opcode
ACTUAL EMIT: 0833 | STJ | immediate = 099E
  actual after = 0834
  emitted = 2
ACTUAL EMIT: 0834 | JEQ | opcode
ACTUAL EMIT: 0835 | JEQ | immediate = 003C
  actual after = 0836
  emitted = 2
ACTUAL EMIT: 0836 | STJ | opcode
ACTUAL EMIT: 0837 | STJ | immediate = 0A02
  actual after = 0838
  emitted = 2
ACTUAL EMIT: 0838 | JEQ | opcode
ACTUAL EMIT: 0839 | JEQ | immediate = 003E
  actual after = 083A
  emitted = 2
ACTUAL EMIT: 083A | ADD | opcode
ACTUAL EMIT: 083B | ADD | immediate = 0001
ACTUAL EMIT: 083C | ADD | immediate = 0000
  actual after = 083D
  emitted = 3
ACTUAL EMIT: 083D | ADD | opcode
ACTUAL EMIT: 083E | ADD | immediate = 0000
  actual after = 083F
  emitted = 2
ACTUAL EMIT: 083F | ADD | opcode
ACTUAL EMIT: 0840 | ADD | immediate = 0000
  actual after = 0841
  emitted = 2
ACTUAL EMIT: 0841 | XOR | opcode
  actual after = 0842
  emitted = 1
ACTUAL EMIT: 0842 | CAL | opcode
ACTUAL EMIT: 0843 | CAL | immediate = 0BE7
  actual after = 0844
  emitted = 2
ACTUAL EMIT: 0844 | ADD | opcode
ACTUAL EMIT: 0845 | ADD | immediate = 0000
  actual after = 0846
  emitted = 2
ACTUAL EMIT: 0846 | CAL | opcode
ACTUAL EMIT: 0847 | CAL | immediate = 0BCE
  actual after = 0848
  emitted = 2
ACTUAL EMIT: 0848 | ADD | opcode
ACTUAL EMIT: 0849 | ADD | immediate = 0000
  actual after = 084A
  emitted = 2
ACTUAL EMIT: 084A | STJ | opcode
ACTUAL EMIT: 084B | STJ | immediate = 0A66
  actual after = 084C
  emitted = 2
ACTUAL EMIT: 084C | JMP | opcode
  actual after = 084D
  emitted = 1
ACTUAL EMIT: 084D | ADD | opcode
ACTUAL EMIT: 084E | ADD | immediate = 0800
ACTUAL EMIT: 084F | ADD | immediate = 0000
  actual after = 0850
  emitted = 3
ACTUAL EMIT: 0850 | CAL | opcode
ACTUAL EMIT: 0851 | CAL | immediate = 0B83
  actual after = 0852
  emitted = 2
ACTUAL EMIT: 0852 | ADD | opcode
ACTUAL EMIT: 0853 | ADD | immediate = 000A
ACTUAL EMIT: 0854 | ADD | immediate = 0000
  actual after = 0855
  emitted = 3
ACTUAL EMIT: 0855 | ADD | opcode
ACTUAL EMIT: 0856 | ADD | immediate = 0000
  actual after = 0857
  emitted = 2
ACTUAL EMIT: 0857 | XOR | opcode
  actual after = 0858
  emitted = 1
ACTUAL EMIT: 0858 | XOR | opcode
  actual after = 0859
  emitted = 1
ACTUAL EMIT: 0859 | XOR | opcode
  actual after = 085A
  emitted = 1
ACTUAL EMIT: 085A | CAL | opcode
ACTUAL EMIT: 085B | CAL | immediate = 0BE7
  actual after = 085C
  emitted = 2
ACTUAL EMIT: 085C | ADD | opcode
ACTUAL EMIT: 085D | ADD | immediate = 0000
ACTUAL EMIT: 085E | ADD | immediate = FFFD
  actual after = 085F
  emitted = 3
ACTUAL EMIT: 085F | CAL | opcode
ACTUAL EMIT: 0860 | CAL | immediate = 0B83
  actual after = 0861
  emitted = 2
ACTUAL EMIT: 0861 | ADD | opcode
ACTUAL EMIT: 0862 | ADD | immediate = 000A
ACTUAL EMIT: 0863 | ADD | immediate = 0000
  actual after = 0864
  emitted = 3
ACTUAL EMIT: 0864 | ADD | opcode
ACTUAL EMIT: 0865 | ADD | immediate = 0000
  actual after = 0866
  emitted = 2
ACTUAL EMIT: 0866 | XOR | opcode
  actual after = 0867
  emitted = 1
ACTUAL EMIT: 0867 | XOR | opcode
  actual after = 0868
  emitted = 1
ACTUAL EMIT: 0868 | XOR | opcode
  actual after = 0869
  emitted = 1
ACTUAL EMIT: 0869 | CAL | opcode
ACTUAL EMIT: 086A | CAL | immediate = 0BE7
  actual after = 086B
  emitted = 2
ACTUAL EMIT: 086B | ADD | opcode
ACTUAL EMIT: 086C | ADD | immediate = 0000
ACTUAL EMIT: 086D | ADD | immediate = FFFC
  actual after = 086E
  emitted = 3
ACTUAL EMIT: 086E | CAL | opcode
ACTUAL EMIT: 086F | CAL | immediate = 0B83
  actual after = 0870
  emitted = 2
ACTUAL EMIT: 0870 | ADD | opcode
ACTUAL EMIT: 0871 | ADD | immediate = 000A
ACTUAL EMIT: 0872 | ADD | immediate = 0000
  actual after = 0873
  emitted = 3
ACTUAL EMIT: 0873 | XOR | opcode
  actual after = 0874
  emitted = 1
ACTUAL EMIT: 0874 | XOR | opcode
  actual after = 0875
  emitted = 1
ACTUAL EMIT: 0875 | XOR | opcode
  actual after = 0876
  emitted = 1
ACTUAL EMIT: 0876 | XOR | opcode
  actual after = 0877
  emitted = 1
ACTUAL EMIT: 0877 | CAL | opcode
ACTUAL EMIT: 0878 | CAL | immediate = 0BE7
  actual after = 0879
  emitted = 2
ACTUAL EMIT: 0879 | ADD | opcode
ACTUAL EMIT: 087A | ADD | immediate = 0000
ACTUAL EMIT: 087B | ADD | immediate = FFE9
  actual after = 087C
  emitted = 3
ACTUAL EMIT: 087C | CAL | opcode
ACTUAL EMIT: 087D | CAL | immediate = 0B83
  actual after = 087E
  emitted = 2
ACTUAL EMIT: 087E | ADD | opcode
ACTUAL EMIT: 087F | ADD | immediate = 0009
ACTUAL EMIT: 0880 | ADD | immediate = 0000
  actual after = 0881
  emitted = 3
ACTUAL EMIT: 0881 | ADD | opcode
ACTUAL EMIT: 0882 | ADD | immediate = 0000
  actual after = 0883
  emitted = 2
ACTUAL EMIT: 0883 | XOR | opcode
  actual after = 0884
  emitted = 1
ACTUAL EMIT: 0884 | XOR | opcode
  actual after = 0885
  emitted = 1
ACTUAL EMIT: 0885 | XOR | opcode
  actual after = 0886
  emitted = 1
ACTUAL EMIT: 0886 | CAL | opcode
ACTUAL EMIT: 0887 | CAL | immediate = 0BE7
  actual after = 0888
  emitted = 2
ACTUAL EMIT: 0888 | ADD | opcode
ACTUAL EMIT: 0889 | ADD | immediate = 0000
ACTUAL EMIT: 088A | ADD | immediate = FFFB
  actual after = 088B
  emitted = 3
ACTUAL EMIT: 088B | CAL | opcode
ACTUAL EMIT: 088C | CAL | immediate = 0B83
  actual after = 088D
  emitted = 2
ACTUAL EMIT: 088D | XOR | opcode
  actual after = 088E
  emitted = 1
ACTUAL EMIT: 088E | CAL | opcode
ACTUAL EMIT: 088F | CAL | immediate = 0B83
  actual after = 0890
  emitted = 2
ACTUAL EMIT: 0890 | ADD | opcode
ACTUAL EMIT: 0891 | ADD | immediate = 0000
  actual after = 0892
  emitted = 2
ACTUAL EMIT: 0892 | CAL | opcode
ACTUAL EMIT: 0893 | CAL | immediate = 0BCE
  actual after = 0894
  emitted = 2
ACTUAL EMIT: 0894 | ADD | opcode
ACTUAL EMIT: 0895 | ADD | immediate = 0000
  actual after = 0896
  emitted = 2
ACTUAL EMIT: 0896 | STJ | opcode
ACTUAL EMIT: 0897 | STJ | immediate = 0A66
  actual after = 0898
  emitted = 2
ACTUAL EMIT: 0898 | JMP | opcode
  actual after = 0899
  emitted = 1
ACTUAL EMIT: 0899 | ADD | opcode
ACTUAL EMIT: 089A | ADD | immediate = 0800
ACTUAL EMIT: 089B | ADD | immediate = 0000
  actual after = 089C
  emitted = 3
ACTUAL EMIT: 089C | CAL | opcode
ACTUAL EMIT: 089D | CAL | immediate = 0B83
  actual after = 089E
  emitted = 2
ACTUAL EMIT: 089E | ADD | opcode
ACTUAL EMIT: 089F | ADD | immediate = 000A
ACTUAL EMIT: 08A0 | ADD | immediate = 0000
  actual after = 08A1
  emitted = 3
ACTUAL EMIT: 08A1 | ADD | opcode
ACTUAL EMIT: 08A2 | ADD | immediate = 0000
  actual after = 08A3
  emitted = 2
ACTUAL EMIT: 08A3 | XOR | opcode
  actual after = 08A4
  emitted = 1
ACTUAL EMIT: 08A4 | XOR | opcode
  actual after = 08A5
  emitted = 1
ACTUAL EMIT: 08A5 | XOR | opcode
  actual after = 08A6
  emitted = 1
ACTUAL EMIT: 08A6 | CAL | opcode
ACTUAL EMIT: 08A7 | CAL | immediate = 0BE7
  actual after = 08A8
  emitted = 2
ACTUAL EMIT: 08A8 | ADD | opcode
ACTUAL EMIT: 08A9 | ADD | immediate = 0000
ACTUAL EMIT: 08AA | ADD | immediate = FFED
  actual after = 08AB
  emitted = 3
ACTUAL EMIT: 08AB | CAL | opcode
ACTUAL EMIT: 08AC | CAL | immediate = 0B83
  actual after = 08AD
  emitted = 2
ACTUAL EMIT: 08AD | ADD | opcode
ACTUAL EMIT: 08AE | ADD | immediate = 000A
ACTUAL EMIT: 08AF | ADD | immediate = 0000
  actual after = 08B0
  emitted = 3
ACTUAL EMIT: 08B0 | ADD | opcode
ACTUAL EMIT: 08B1 | ADD | immediate = 0000
  actual after = 08B2
  emitted = 2
ACTUAL EMIT: 08B2 | XOR | opcode
  actual after = 08B3
  emitted = 1
ACTUAL EMIT: 08B3 | XOR | opcode
  actual after = 08B4
  emitted = 1
ACTUAL EMIT: 08B4 | XOR | opcode
  actual after = 08B5
  emitted = 1
ACTUAL EMIT: 08B5 | CAL | opcode
ACTUAL EMIT: 08B6 | CAL | immediate = 0BE7
  actual after = 08B7
  emitted = 2
ACTUAL EMIT: 08B7 | ADD | opcode
ACTUAL EMIT: 08B8 | ADD | immediate = 0000
ACTUAL EMIT: 08B9 | ADD | immediate = FFEA
  actual after = 08BA
  emitted = 3
ACTUAL EMIT: 08BA | CAL | opcode
ACTUAL EMIT: 08BB | CAL | immediate = 0B83
  actual after = 08BC
  emitted = 2
ACTUAL EMIT: 08BC | ADD | opcode
ACTUAL EMIT: 08BD | ADD | immediate = 000A
ACTUAL EMIT: 08BE | ADD | immediate = 0000
  actual after = 08BF
  emitted = 3
ACTUAL EMIT: 08BF | XOR | opcode
  actual after = 08C0
  emitted = 1
ACTUAL EMIT: 08C0 | XOR | opcode
  actual after = 08C1
  emitted = 1
ACTUAL EMIT: 08C1 | XOR | opcode
  actual after = 08C2
  emitted = 1
ACTUAL EMIT: 08C2 | XOR | opcode
  actual after = 08C3
  emitted = 1
ACTUAL EMIT: 08C3 | CAL | opcode
ACTUAL EMIT: 08C4 | CAL | immediate = 0BE7
  actual after = 08C5
  emitted = 2
ACTUAL EMIT: 08C5 | ADD | opcode
ACTUAL EMIT: 08C6 | ADD | immediate = 0000
ACTUAL EMIT: 08C7 | ADD | immediate = FFE9
  actual after = 08C8
  emitted = 3
ACTUAL EMIT: 08C8 | CAL | opcode
ACTUAL EMIT: 08C9 | CAL | immediate = 0B83
  actual after = 08CA
  emitted = 2
ACTUAL EMIT: 08CA | ADD | opcode
ACTUAL EMIT: 08CB | ADD | immediate = 0009
ACTUAL EMIT: 08CC | ADD | immediate = 0000
  actual after = 08CD
  emitted = 3
ACTUAL EMIT: 08CD | ADD | opcode
ACTUAL EMIT: 08CE | ADD | immediate = 0000
  actual after = 08CF
  emitted = 2
ACTUAL EMIT: 08CF | XOR | opcode
  actual after = 08D0
  emitted = 1
ACTUAL EMIT: 08D0 | XOR | opcode
  actual after = 08D1
  emitted = 1
ACTUAL EMIT: 08D1 | XOR | opcode
  actual after = 08D2
  emitted = 1
ACTUAL EMIT: 08D2 | CAL | opcode
ACTUAL EMIT: 08D3 | CAL | immediate = 0BE7
  actual after = 08D4
  emitted = 2
ACTUAL EMIT: 08D4 | ADD | opcode
ACTUAL EMIT: 08D5 | ADD | immediate = 0000
ACTUAL EMIT: 08D6 | ADD | immediate = FFE8
  actual after = 08D7
  emitted = 3
ACTUAL EMIT: 08D7 | CAL | opcode
ACTUAL EMIT: 08D8 | CAL | immediate = 0B83
  actual after = 08D9
  emitted = 2
ACTUAL EMIT: 08D9 | XOR | opcode
  actual after = 08DA
  emitted = 1
ACTUAL EMIT: 08DA | CAL | opcode
ACTUAL EMIT: 08DB | CAL | immediate = 0B83
  actual after = 08DC
  emitted = 2
ACTUAL EMIT: 08DC | ADD | opcode
ACTUAL EMIT: 08DD | ADD | immediate = 0000
  actual after = 08DE
  emitted = 2
ACTUAL EMIT: 08DE | CAL | opcode
ACTUAL EMIT: 08DF | CAL | immediate = 0BCE
  actual after = 08E0
  emitted = 2
ACTUAL EMIT: 08E0 | ADD | opcode
ACTUAL EMIT: 08E1 | ADD | immediate = 0000
  actual after = 08E2
  emitted = 2
ACTUAL EMIT: 08E2 | STJ | opcode
ACTUAL EMIT: 08E3 | STJ | immediate = 0A66
  actual after = 08E4
  emitted = 2
ACTUAL EMIT: 08E4 | JMP | opcode
  actual after = 08E5
  emitted = 1
ACTUAL EMIT: 08E5 | ADD | opcode
ACTUAL EMIT: 08E6 | ADD | immediate = 0003
ACTUAL EMIT: 08E7 | ADD | immediate = 0000
  actual after = 08E8
  emitted = 3
ACTUAL EMIT: 08E8 | ADD | opcode
ACTUAL EMIT: 08E9 | ADD | immediate = 0000
  actual after = 08EA
  emitted = 2
ACTUAL EMIT: 08EA | ADD | opcode
ACTUAL EMIT: 08EB | ADD | immediate = 0000
  actual after = 08EC
  emitted = 2
ACTUAL EMIT: 08EC | XOR | opcode
  actual after = 08ED
  emitted = 1
ACTUAL EMIT: 08ED | CAL | opcode
ACTUAL EMIT: 08EE | CAL | immediate = 0BE7
  actual after = 08EF
  emitted = 2
ACTUAL EMIT: 08EF | ADD | opcode
ACTUAL EMIT: 08F0 | ADD | immediate = 0000
  actual after = 08F1
  emitted = 2
ACTUAL EMIT: 08F1 | CAL | opcode
ACTUAL EMIT: 08F2 | CAL | immediate = 0BCE
  actual after = 08F3
  emitted = 2
ACTUAL EMIT: 08F3 | ADD | opcode
ACTUAL EMIT: 08F4 | ADD | immediate = 0000
  actual after = 08F5
  emitted = 2
ACTUAL EMIT: 08F5 | STJ | opcode
ACTUAL EMIT: 08F6 | STJ | immediate = 0A66
  actual after = 08F7
  emitted = 2
ACTUAL EMIT: 08F7 | JMP | opcode
  actual after = 08F8
  emitted = 1
ACTUAL EMIT: 08F8 | ADD | opcode
ACTUAL EMIT: 08F9 | ADD | immediate = 0004
ACTUAL EMIT: 08FA | ADD | immediate = 0000
  actual after = 08FB
  emitted = 3
ACTUAL EMIT: 08FB | ADD | opcode
ACTUAL EMIT: 08FC | ADD | immediate = 0000
  actual after = 08FD
  emitted = 2
ACTUAL EMIT: 08FD | ADD | opcode
ACTUAL EMIT: 08FE | ADD | immediate = 0000
  actual after = 08FF
  emitted = 2
ACTUAL EMIT: 08FF | XOR | opcode
  actual after = 0900
  emitted = 1
ACTUAL EMIT: 0900 | CAL | opcode
ACTUAL EMIT: 0901 | CAL | immediate = 0BE7
  actual after = 0902
  emitted = 2
ACTUAL EMIT: 0902 | ADD | opcode
ACTUAL EMIT: 0903 | ADD | immediate = 0000
  actual after = 0904
  emitted = 2
ACTUAL EMIT: 0904 | CAL | opcode
ACTUAL EMIT: 0905 | CAL | immediate = 0BCE
  actual after = 0906
  emitted = 2
ACTUAL EMIT: 0906 | ADD | opcode
ACTUAL EMIT: 0907 | ADD | immediate = 0000
  actual after = 0908
  emitted = 2
ACTUAL EMIT: 0908 | STJ | opcode
ACTUAL EMIT: 0909 | STJ | immediate = 0A66
  actual after = 090A
  emitted = 2
ACTUAL EMIT: 090A | JMP | opcode
  actual after = 090B
  emitted = 1
ACTUAL EMIT: 090B | ADD | opcode
ACTUAL EMIT: 090C | ADD | immediate = 0002
ACTUAL EMIT: 090D | ADD | immediate = 0000
  actual after = 090E
  emitted = 3
ACTUAL EMIT: 090E | ADD | opcode
ACTUAL EMIT: 090F | ADD | immediate = 0000
  actual after = 0910
  emitted = 2
ACTUAL EMIT: 0910 | ADD | opcode
ACTUAL EMIT: 0911 | ADD | immediate = 0000
  actual after = 0912
  emitted = 2
ACTUAL EMIT: 0912 | XOR | opcode
  actual after = 0913
  emitted = 1
ACTUAL EMIT: 0913 | CAL | opcode
ACTUAL EMIT: 0914 | CAL | immediate = 0BE7
  actual after = 0915
  emitted = 2
ACTUAL EMIT: 0915 | EAM.SET | opcode
ACTUAL EMIT: 0916 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0917 | LDM | opcode
ACTUAL EMIT: 0918 | LDM | immediate = 0000
ACTUAL EMIT: 0919 | EAM.SET | opcode
ACTUAL EMIT: 091A | EAM.SET | immediate = 0000
  actual after = 091B
  emitted = 6
ACTUAL EMIT: 091B | EAM.SET | opcode
ACTUAL EMIT: 091C | EAM.SET | immediate = 0001
ACTUAL EMIT: 091D | STM | opcode
ACTUAL EMIT: 091E | STM | immediate = 07FF
ACTUAL EMIT: 091F | EAM.SET | opcode
ACTUAL EMIT: 0920 | EAM.SET | immediate = 0000
  actual after = 0921
  emitted = 6
ACTUAL EMIT: 0921 | ADD | opcode
ACTUAL EMIT: 0922 | ADD | immediate = 000C
ACTUAL EMIT: 0923 | ADD | immediate = 0000
  actual after = 0924
  emitted = 3
ACTUAL EMIT: 0924 | ADD | opcode
ACTUAL EMIT: 0925 | ADD | immediate = 0000
  actual after = 0926
  emitted = 2
ACTUAL EMIT: 0926 | XOR | opcode
  actual after = 0927
  emitted = 1
ACTUAL EMIT: 0927 | XOR | opcode
  actual after = 0928
  emitted = 1
ACTUAL EMIT: 0928 | XOR | opcode
  actual after = 0929
  emitted = 1
ACTUAL EMIT: 0929 | CAL | opcode
ACTUAL EMIT: 092A | CAL | immediate = 0BE7
  actual after = 092B
  emitted = 2
ACTUAL EMIT: 092B | ADD | opcode
ACTUAL EMIT: 092C | ADD | immediate = 0001
ACTUAL EMIT: 092D | ADD | immediate = 0000
  actual after = 092E
  emitted = 3
ACTUAL EMIT: 092E | CAL | opcode
ACTUAL EMIT: 092F | CAL | immediate = 0B93
  actual after = 0930
  emitted = 2
ACTUAL EMIT: 0930 | EAM.SET | opcode
ACTUAL EMIT: 0931 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0932 | LDM | opcode
ACTUAL EMIT: 0933 | LDM | immediate = 0000
ACTUAL EMIT: 0934 | EAM.SET | opcode
ACTUAL EMIT: 0935 | EAM.SET | immediate = 0000
  actual after = 0936
  emitted = 6
ACTUAL EMIT: 0936 | EAM.SET | opcode
ACTUAL EMIT: 0937 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0938 | STM | opcode
ACTUAL EMIT: 0939 | STM | immediate = 08FF
ACTUAL EMIT: 093A | EAM.SET | opcode
ACTUAL EMIT: 093B | EAM.SET | immediate = 0000
  actual after = 093C
  emitted = 6
ACTUAL EMIT: 093C | ADD | opcode
ACTUAL EMIT: 093D | ADD | immediate = 000C
ACTUAL EMIT: 093E | ADD | immediate = 0000
  actual after = 093F
  emitted = 3
ACTUAL EMIT: 093F | XOR | opcode
  actual after = 0940
  emitted = 1
ACTUAL EMIT: 0940 | XOR | opcode
  actual after = 0941
  emitted = 1
ACTUAL EMIT: 0941 | XOR | opcode
  actual after = 0942
  emitted = 1
ACTUAL EMIT: 0942 | XOR | opcode
  actual after = 0943
  emitted = 1
ACTUAL EMIT: 0943 | CAL | opcode
ACTUAL EMIT: 0944 | CAL | immediate = 0BE7
  actual after = 0945
  emitted = 2
ACTUAL EMIT: 0945 | EAM.SET | opcode
ACTUAL EMIT: 0946 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0947 | LDM | opcode
ACTUAL EMIT: 0948 | LDM | immediate = 07FF
ACTUAL EMIT: 0949 | EAM.SET | opcode
ACTUAL EMIT: 094A | EAM.SET | immediate = 0000
  actual after = 094B
  emitted = 6
ACTUAL EMIT: 094B | EAM.SET | opcode
ACTUAL EMIT: 094C | EAM.SET | immediate = 0050
ACTUAL EMIT: 094D | LDM | opcode
ACTUAL EMIT: 094E | LDM | immediate = 0000
ACTUAL EMIT: 094F | EAM.SET | opcode
ACTUAL EMIT: 0950 | EAM.SET | immediate = 0000
  actual after = 0951
  emitted = 6
ACTUAL EMIT: 0951 | CAL | opcode
ACTUAL EMIT: 0952 | CAL | immediate = 0BE1
  actual after = 0953
  emitted = 2
ACTUAL EMIT: 0953 | ADD | opcode
ACTUAL EMIT: 0954 | ADD | immediate = 0000
ACTUAL EMIT: 0955 | ADD | immediate = 0000
  actual after = 0956
  emitted = 3
ACTUAL EMIT: 0956 | CAL | opcode
ACTUAL EMIT: 0957 | CAL | immediate = 0B93
  actual after = 0958
  emitted = 2
ACTUAL EMIT: 0958 | EAM.SET | opcode
ACTUAL EMIT: 0959 | EAM.SET | immediate = 0001
ACTUAL EMIT: 095A | LDM | opcode
ACTUAL EMIT: 095B | LDM | immediate = 08FF
ACTUAL EMIT: 095C | EAM.SET | opcode
ACTUAL EMIT: 095D | EAM.SET | immediate = 0000
  actual after = 095E
  emitted = 6
ACTUAL EMIT: 095E | EAM.SET | opcode
ACTUAL EMIT: 095F | EAM.SET | immediate = 0050
ACTUAL EMIT: 0960 | LDM | opcode
ACTUAL EMIT: 0961 | LDM | immediate = 0000
ACTUAL EMIT: 0962 | EAM.SET | opcode
ACTUAL EMIT: 0963 | EAM.SET | immediate = 0000
  actual after = 0964
  emitted = 6
ACTUAL EMIT: 0964 | CAL | opcode
ACTUAL EMIT: 0965 | CAL | immediate = 0BE1
  actual after = 0966
  emitted = 2
ACTUAL EMIT: 0966 | ADD | opcode
ACTUAL EMIT: 0967 | ADD | immediate = 0000
  actual after = 0968
  emitted = 2
ACTUAL EMIT: 0968 | CAL | opcode
ACTUAL EMIT: 0969 | CAL | immediate = 0BCE
  actual after = 096A
  emitted = 2
ACTUAL EMIT: 096A | ADD | opcode
ACTUAL EMIT: 096B | ADD | immediate = 0000
  actual after = 096C
  emitted = 2
ACTUAL EMIT: 096C | STJ | opcode
ACTUAL EMIT: 096D | STJ | immediate = 0A66
  actual after = 096E
  emitted = 2
ACTUAL EMIT: 096E | JMP | opcode
  actual after = 096F
  emitted = 1
ACTUAL EMIT: 096F | ADD | opcode
ACTUAL EMIT: 0970 | ADD | immediate = 0002
ACTUAL EMIT: 0971 | ADD | immediate = 0000
  actual after = 0972
  emitted = 3
ACTUAL EMIT: 0972 | ADD | opcode
ACTUAL EMIT: 0973 | ADD | immediate = 0000
  actual after = 0974
  emitted = 2
ACTUAL EMIT: 0974 | ADD | opcode
ACTUAL EMIT: 0975 | ADD | immediate = 0000
  actual after = 0976
  emitted = 2
ACTUAL EMIT: 0976 | XOR | opcode
  actual after = 0977
  emitted = 1
ACTUAL EMIT: 0977 | CAL | opcode
ACTUAL EMIT: 0978 | CAL | immediate = 0BE7
  actual after = 0979
  emitted = 2
ACTUAL EMIT: 0979 | EAM.SET | opcode
ACTUAL EMIT: 097A | EAM.SET | immediate = 0050
ACTUAL EMIT: 097B | LDM | opcode
ACTUAL EMIT: 097C | LDM | immediate = 0000
ACTUAL EMIT: 097D | EAM.SET | opcode
ACTUAL EMIT: 097E | EAM.SET | immediate = 0000
  actual after = 097F
  emitted = 6
ACTUAL EMIT: 097F | EAM.SET | opcode
ACTUAL EMIT: 0980 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0981 | STM | opcode
ACTUAL EMIT: 0982 | STM | immediate = 07FF
ACTUAL EMIT: 0983 | EAM.SET | opcode
ACTUAL EMIT: 0984 | EAM.SET | immediate = 0000
  actual after = 0985
  emitted = 6
ACTUAL EMIT: 0985 | ADD | opcode
ACTUAL EMIT: 0986 | ADD | immediate = 000C
ACTUAL EMIT: 0987 | ADD | immediate = 0000
  actual after = 0988
  emitted = 3
ACTUAL EMIT: 0988 | ADD | opcode
ACTUAL EMIT: 0989 | ADD | immediate = 0000
  actual after = 098A
  emitted = 2
ACTUAL EMIT: 098A | XOR | opcode
  actual after = 098B
  emitted = 1
ACTUAL EMIT: 098B | XOR | opcode
  actual after = 098C
  emitted = 1
ACTUAL EMIT: 098C | XOR | opcode
  actual after = 098D
  emitted = 1
ACTUAL EMIT: 098D | CAL | opcode
ACTUAL EMIT: 098E | CAL | immediate = 0BE7
  actual after = 098F
  emitted = 2
ACTUAL EMIT: 098F | ADD | opcode
ACTUAL EMIT: 0990 | ADD | immediate = 0001
ACTUAL EMIT: 0991 | ADD | immediate = 0000
  actual after = 0992
  emitted = 3
ACTUAL EMIT: 0992 | CAL | opcode
ACTUAL EMIT: 0993 | CAL | immediate = 0B93
  actual after = 0994
  emitted = 2
ACTUAL EMIT: 0994 | EAM.SET | opcode
ACTUAL EMIT: 0995 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0996 | LDM | opcode
ACTUAL EMIT: 0997 | LDM | immediate = 0000
ACTUAL EMIT: 0998 | EAM.SET | opcode
ACTUAL EMIT: 0999 | EAM.SET | immediate = 0000
  actual after = 099A
  emitted = 6
ACTUAL EMIT: 099A | EAM.SET | opcode
ACTUAL EMIT: 099B | EAM.SET | immediate = 0001
ACTUAL EMIT: 099C | STM | opcode
ACTUAL EMIT: 099D | STM | immediate = 08FF
ACTUAL EMIT: 099E | EAM.SET | opcode
ACTUAL EMIT: 099F | EAM.SET | immediate = 0000
  actual after = 09A0
  emitted = 6
ACTUAL EMIT: 09A0 | ADD | opcode
ACTUAL EMIT: 09A1 | ADD | immediate = 000C
ACTUAL EMIT: 09A2 | ADD | immediate = 0000
  actual after = 09A3
  emitted = 3
ACTUAL EMIT: 09A3 | XOR | opcode
  actual after = 09A4
  emitted = 1
ACTUAL EMIT: 09A4 | XOR | opcode
  actual after = 09A5
  emitted = 1
ACTUAL EMIT: 09A5 | XOR | opcode
  actual after = 09A6
  emitted = 1
ACTUAL EMIT: 09A6 | XOR | opcode
  actual after = 09A7
  emitted = 1
ACTUAL EMIT: 09A7 | CAL | opcode
ACTUAL EMIT: 09A8 | CAL | immediate = 0BE7
  actual after = 09A9
  emitted = 2
ACTUAL EMIT: 09A9 | EAM.SET | opcode
ACTUAL EMIT: 09AA | EAM.SET | immediate = 0001
ACTUAL EMIT: 09AB | LDM | opcode
ACTUAL EMIT: 09AC | LDM | immediate = 07FF
ACTUAL EMIT: 09AD | EAM.SET | opcode
ACTUAL EMIT: 09AE | EAM.SET | immediate = 0000
  actual after = 09AF
  emitted = 6
ACTUAL EMIT: 09AF | EAM.SET | opcode
ACTUAL EMIT: 09B0 | EAM.SET | immediate = 0050
ACTUAL EMIT: 09B1 | LDM | opcode
ACTUAL EMIT: 09B2 | LDM | immediate = 0000
ACTUAL EMIT: 09B3 | EAM.SET | opcode
ACTUAL EMIT: 09B4 | EAM.SET | immediate = 0000
  actual after = 09B5
  emitted = 6
ACTUAL EMIT: 09B5 | CAL | opcode
ACTUAL EMIT: 09B6 | CAL | immediate = 0BE1
  actual after = 09B7
  emitted = 2
ACTUAL EMIT: 09B7 | ADD | opcode
ACTUAL EMIT: 09B8 | ADD | immediate = 0000
ACTUAL EMIT: 09B9 | ADD | immediate = 0000
  actual after = 09BA
  emitted = 3
ACTUAL EMIT: 09BA | CAL | opcode
ACTUAL EMIT: 09BB | CAL | immediate = 0B93
  actual after = 09BC
  emitted = 2
ACTUAL EMIT: 09BC | EAM.SET | opcode
ACTUAL EMIT: 09BD | EAM.SET | immediate = 0001
ACTUAL EMIT: 09BE | LDM | opcode
ACTUAL EMIT: 09BF | LDM | immediate = 08FF
ACTUAL EMIT: 09C0 | EAM.SET | opcode
ACTUAL EMIT: 09C1 | EAM.SET | immediate = 0000
  actual after = 09C2
  emitted = 6
ACTUAL EMIT: 09C2 | EAM.SET | opcode
ACTUAL EMIT: 09C3 | EAM.SET | immediate = 0050
ACTUAL EMIT: 09C4 | LDM | opcode
ACTUAL EMIT: 09C5 | LDM | immediate = 0000
ACTUAL EMIT: 09C6 | EAM.SET | opcode
ACTUAL EMIT: 09C7 | EAM.SET | immediate = 0000
  actual after = 09C8
  emitted = 6
ACTUAL EMIT: 09C8 | CAL | opcode
ACTUAL EMIT: 09C9 | CAL | immediate = 0BE1
  actual after = 09CA
  emitted = 2
ACTUAL EMIT: 09CA | ADD | opcode
ACTUAL EMIT: 09CB | ADD | immediate = 0000
  actual after = 09CC
  emitted = 2
ACTUAL EMIT: 09CC | CAL | opcode
ACTUAL EMIT: 09CD | CAL | immediate = 0BCE
  actual after = 09CE
  emitted = 2
ACTUAL EMIT: 09CE | ADD | opcode
ACTUAL EMIT: 09CF | ADD | immediate = 0000
  actual after = 09D0
  emitted = 2
ACTUAL EMIT: 09D0 | STJ | opcode
ACTUAL EMIT: 09D1 | STJ | immediate = 0A66
  actual after = 09D2
  emitted = 2
ACTUAL EMIT: 09D2 | JMP | opcode
  actual after = 09D3
  emitted = 1
ACTUAL EMIT: 09D3 | ADD | opcode
ACTUAL EMIT: 09D4 | ADD | immediate = 0002
ACTUAL EMIT: 09D5 | ADD | immediate = 0000
  actual after = 09D6
  emitted = 3
ACTUAL EMIT: 09D6 | ADD | opcode
ACTUAL EMIT: 09D7 | ADD | immediate = 0000
  actual after = 09D8
  emitted = 2
ACTUAL EMIT: 09D8 | ADD | opcode
ACTUAL EMIT: 09D9 | ADD | immediate = 0000
  actual after = 09DA
  emitted = 2
ACTUAL EMIT: 09DA | XOR | opcode
  actual after = 09DB
  emitted = 1
ACTUAL EMIT: 09DB | CAL | opcode
ACTUAL EMIT: 09DC | CAL | immediate = 0BE7
  actual after = 09DD
  emitted = 2
ACTUAL EMIT: 09DD | EAM.SET | opcode
ACTUAL EMIT: 09DE | EAM.SET | immediate = 0050
ACTUAL EMIT: 09DF | LDM | opcode
ACTUAL EMIT: 09E0 | LDM | immediate = 0000
ACTUAL EMIT: 09E1 | EAM.SET | opcode
ACTUAL EMIT: 09E2 | EAM.SET | immediate = 0000
  actual after = 09E3
  emitted = 6
ACTUAL EMIT: 09E3 | EAM.SET | opcode
ACTUAL EMIT: 09E4 | EAM.SET | immediate = 0001
ACTUAL EMIT: 09E5 | STM | opcode
ACTUAL EMIT: 09E6 | STM | immediate = 07FF
ACTUAL EMIT: 09E7 | EAM.SET | opcode
ACTUAL EMIT: 09E8 | EAM.SET | immediate = 0000
  actual after = 09E9
  emitted = 6
ACTUAL EMIT: 09E9 | ADD | opcode
ACTUAL EMIT: 09EA | ADD | immediate = 000C
ACTUAL EMIT: 09EB | ADD | immediate = 0000
  actual after = 09EC
  emitted = 3
ACTUAL EMIT: 09EC | ADD | opcode
ACTUAL EMIT: 09ED | ADD | immediate = 0000
  actual after = 09EE
  emitted = 2
ACTUAL EMIT: 09EE | XOR | opcode
  actual after = 09EF
  emitted = 1
ACTUAL EMIT: 09EF | XOR | opcode
  actual after = 09F0
  emitted = 1
ACTUAL EMIT: 09F0 | XOR | opcode
  actual after = 09F1
  emitted = 1
ACTUAL EMIT: 09F1 | CAL | opcode
ACTUAL EMIT: 09F2 | CAL | immediate = 0BE7
  actual after = 09F3
  emitted = 2
ACTUAL EMIT: 09F3 | ADD | opcode
ACTUAL EMIT: 09F4 | ADD | immediate = 0001
ACTUAL EMIT: 09F5 | ADD | immediate = 0000
  actual after = 09F6
  emitted = 3
ACTUAL EMIT: 09F6 | CAL | opcode
ACTUAL EMIT: 09F7 | CAL | immediate = 0B93
  actual after = 09F8
  emitted = 2
ACTUAL EMIT: 09F8 | EAM.SET | opcode
ACTUAL EMIT: 09F9 | EAM.SET | immediate = 0050
ACTUAL EMIT: 09FA | LDM | opcode
ACTUAL EMIT: 09FB | LDM | immediate = 0000
ACTUAL EMIT: 09FC | EAM.SET | opcode
ACTUAL EMIT: 09FD | EAM.SET | immediate = 0000
  actual after = 09FE
  emitted = 6
ACTUAL EMIT: 09FE | EAM.SET | opcode
ACTUAL EMIT: 09FF | EAM.SET | immediate = 0001
ACTUAL EMIT: 0A00 | STM | opcode
ACTUAL EMIT: 0A01 | STM | immediate = 08FF
ACTUAL EMIT: 0A02 | EAM.SET | opcode
ACTUAL EMIT: 0A03 | EAM.SET | immediate = 0000
  actual after = 0A04
  emitted = 6
ACTUAL EMIT: 0A04 | ADD | opcode
ACTUAL EMIT: 0A05 | ADD | immediate = 000C
ACTUAL EMIT: 0A06 | ADD | immediate = 0000
  actual after = 0A07
  emitted = 3
ACTUAL EMIT: 0A07 | XOR | opcode
  actual after = 0A08
  emitted = 1
ACTUAL EMIT: 0A08 | XOR | opcode
  actual after = 0A09
  emitted = 1
ACTUAL EMIT: 0A09 | XOR | opcode
  actual after = 0A0A
  emitted = 1
ACTUAL EMIT: 0A0A | XOR | opcode
  actual after = 0A0B
  emitted = 1
ACTUAL EMIT: 0A0B | CAL | opcode
ACTUAL EMIT: 0A0C | CAL | immediate = 0BE7
  actual after = 0A0D
  emitted = 2
ACTUAL EMIT: 0A0D | EAM.SET | opcode
ACTUAL EMIT: 0A0E | EAM.SET | immediate = 0001
ACTUAL EMIT: 0A0F | LDM | opcode
ACTUAL EMIT: 0A10 | LDM | immediate = 07FF
ACTUAL EMIT: 0A11 | EAM.SET | opcode
ACTUAL EMIT: 0A12 | EAM.SET | immediate = 0000
  actual after = 0A13
  emitted = 6
ACTUAL EMIT: 0A13 | EAM.SET | opcode
ACTUAL EMIT: 0A14 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0A15 | LDM | opcode
ACTUAL EMIT: 0A16 | LDM | immediate = 0000
ACTUAL EMIT: 0A17 | EAM.SET | opcode
ACTUAL EMIT: 0A18 | EAM.SET | immediate = 0000
  actual after = 0A19
  emitted = 6
ACTUAL EMIT: 0A19 | CAL | opcode
ACTUAL EMIT: 0A1A | CAL | immediate = 0BE1
  actual after = 0A1B
  emitted = 2
ACTUAL EMIT: 0A1B | ADD | opcode
ACTUAL EMIT: 0A1C | ADD | immediate = 0000
ACTUAL EMIT: 0A1D | ADD | immediate = 0000
  actual after = 0A1E
  emitted = 3
ACTUAL EMIT: 0A1E | CAL | opcode
ACTUAL EMIT: 0A1F | CAL | immediate = 0B93
  actual after = 0A20
  emitted = 2
ACTUAL EMIT: 0A20 | EAM.SET | opcode
ACTUAL EMIT: 0A21 | EAM.SET | immediate = 0001
ACTUAL EMIT: 0A22 | LDM | opcode
ACTUAL EMIT: 0A23 | LDM | immediate = 08FF
ACTUAL EMIT: 0A24 | EAM.SET | opcode
ACTUAL EMIT: 0A25 | EAM.SET | immediate = 0000
  actual after = 0A26
  emitted = 6
ACTUAL EMIT: 0A26 | EAM.SET | opcode
ACTUAL EMIT: 0A27 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0A28 | LDM | opcode
ACTUAL EMIT: 0A29 | LDM | immediate = 0000
ACTUAL EMIT: 0A2A | EAM.SET | opcode
ACTUAL EMIT: 0A2B | EAM.SET | immediate = 0000
  actual after = 0A2C
  emitted = 6
ACTUAL EMIT: 0A2C | CAL | opcode
ACTUAL EMIT: 0A2D | CAL | immediate = 0BE1
  actual after = 0A2E
  emitted = 2
ACTUAL EMIT: 0A2E | ADD | opcode
ACTUAL EMIT: 0A2F | ADD | immediate = 0000
  actual after = 0A30
  emitted = 2
ACTUAL EMIT: 0A30 | CAL | opcode
ACTUAL EMIT: 0A31 | CAL | immediate = 0BCE
  actual after = 0A32
  emitted = 2
ACTUAL EMIT: 0A32 | ADD | opcode
ACTUAL EMIT: 0A33 | ADD | immediate = 0000
  actual after = 0A34
  emitted = 2
ACTUAL EMIT: 0A34 | STJ | opcode
ACTUAL EMIT: 0A35 | STJ | immediate = 0A66
  actual after = 0A36
  emitted = 2
ACTUAL EMIT: 0A36 | JMP | opcode
  actual after = 0A37
  emitted = 1
ACTUAL EMIT: 0A37 | RET | opcode
  actual after = 0A38
  emitted = 1
ACTUAL EMIT: 0A38 | STJ | opcode
ACTUAL EMIT: 0A39 | STJ | immediate = 0A99
  actual after = 0A3A
  emitted = 2
ACTUAL EMIT: 0A3A | JNE | opcode
ACTUAL EMIT: 0A3B | JNE | immediate = 3000
  actual after = 0A3C
  emitted = 2
ACTUAL EMIT: 0A3C | JNE | opcode
ACTUAL EMIT: 0A3D | JNE | immediate = 007B
  actual after = 0A3E
  emitted = 2
ACTUAL EMIT: 0A3E | ADD | opcode
ACTUAL EMIT: 0A3F | ADD | immediate = 0001
ACTUAL EMIT: 0A40 | ADD | immediate = 0000
  actual after = 0A41
  emitted = 3
ACTUAL EMIT: 0A41 | CAL | opcode
ACTUAL EMIT: 0A42 | CAL | immediate = 048F
  actual after = 0A43
  emitted = 2
ACTUAL EMIT: 0A43 | STJ | opcode
ACTUAL EMIT: 0A44 | STJ | immediate = 0A99
  actual after = 0A45
  emitted = 2
ACTUAL EMIT: 0A45 | JEQ | opcode
ACTUAL EMIT: 0A46 | JEQ | immediate = 0000
  actual after = 0A47
  emitted = 2
ACTUAL EMIT: 0A47 | STJ | opcode
ACTUAL EMIT: 0A48 | STJ | immediate = 0A7D
  actual after = 0A49
  emitted = 2
ACTUAL EMIT: 0A49 | JEQ | opcode
ACTUAL EMIT: 0A4A | JEQ | immediate = 3000
  actual after = 0A4B
  emitted = 2
ACTUAL EMIT: 0A4B | STJ | opcode
ACTUAL EMIT: 0A4C | STJ | immediate = 0A70
  actual after = 0A4D
  emitted = 2
ACTUAL EMIT: 0A4D | JMP | opcode
  actual after = 0A4E
  emitted = 1
ACTUAL EMIT: 0A4E | STJ | opcode
ACTUAL EMIT: 0A4F | STJ | immediate = 0A88
  actual after = 0A50
  emitted = 2
ACTUAL EMIT: 0A50 | JEQ | opcode
ACTUAL EMIT: 0A51 | JEQ | immediate = 007B
  actual after = 0A52
  emitted = 2
ACTUAL EMIT: 0A52 | STJ | opcode
ACTUAL EMIT: 0A53 | STJ | immediate = 0A8D
  actual after = 0A54
  emitted = 2
ACTUAL EMIT: 0A54 | JEQ | opcode
ACTUAL EMIT: 0A55 | JEQ | immediate = 007D
  actual after = 0A56
  emitted = 2
ACTUAL EMIT: 0A56 | STJ | opcode
ACTUAL EMIT: 0A57 | STJ | immediate = 0A70
  actual after = 0A58
  emitted = 2
ACTUAL EMIT: 0A58 | JMP | opcode
  actual after = 0A59
  emitted = 1
ACTUAL EMIT: 0A59 | ADD | opcode
ACTUAL EMIT: 0A5A | ADD | immediate = 0001
  actual after = 0A5B
  emitted = 2
ACTUAL EMIT: 0A5B | STJ | opcode
ACTUAL EMIT: 0A5C | STJ | immediate = 0A70
  actual after = 0A5D
  emitted = 2
ACTUAL EMIT: 0A5D | JMP | opcode
  actual after = 0A5E
  emitted = 1
ACTUAL EMIT: 0A5E | SUB | opcode
ACTUAL EMIT: 0A5F | SUB | immediate = 0001
  actual after = 0A60
  emitted = 2
ACTUAL EMIT: 0A60 | STJ | opcode
ACTUAL EMIT: 0A61 | STJ | immediate = 0A96
  actual after = 0A62
  emitted = 2
ACTUAL EMIT: 0A62 | JEQ | opcode
ACTUAL EMIT: 0A63 | JEQ | immediate = 0000
  actual after = 0A64
  emitted = 2
ACTUAL EMIT: 0A64 | STJ | opcode
ACTUAL EMIT: 0A65 | STJ | immediate = 0A70
  actual after = 0A66
  emitted = 2
ACTUAL EMIT: 0A66 | JMP | opcode
  actual after = 0A67
  emitted = 1
ACTUAL EMIT: 0A67 | CAL | opcode
ACTUAL EMIT: 0A68 | CAL | immediate = 048F
  actual after = 0A69
  emitted = 2
ACTUAL EMIT: 0A69 | RET | opcode
  actual after = 0A6A
  emitted = 1
ACTUAL EMIT: 0A6A | CAL | opcode
ACTUAL EMIT: 0A6B | CAL | immediate = 0C1E
  actual after = 0A6C
  emitted = 2
ACTUAL EMIT: 0A6C | STJ | opcode
ACTUAL EMIT: 0A6D | STJ | immediate = 0C38
  actual after = 0A6E
  emitted = 2
ACTUAL EMIT: 0A6E | JMP | opcode
  actual after = 0A6F
  emitted = 1
ACTUAL EMIT: 0A6F | CAL | opcode
ACTUAL EMIT: 0A70 | CAL | immediate = 0AB7
  actual after = 0A71
  emitted = 2
ACTUAL EMIT: 0A71 | STJ | opcode
ACTUAL EMIT: 0A72 | STJ | immediate = 0AA3
  actual after = 0A73
  emitted = 2
ACTUAL EMIT: 0A73 | JMP | opcode
  actual after = 0A74
  emitted = 1
ACTUAL EMIT: 0A74 | EAM.SET | opcode
ACTUAL EMIT: 0A75 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0A76 | LDM | opcode
ACTUAL EMIT: 0A77 | LDM | immediate = 0000
ACTUAL EMIT: 0A78 | EAM.SET | opcode
ACTUAL EMIT: 0A79 | EAM.SET | immediate = 0000
  actual after = 0A7A
  emitted = 6
ACTUAL EMIT: 0A7A | XOR | opcode
  actual after = 0A7B
  emitted = 1
ACTUAL EMIT: 0A7B | CAL | opcode
ACTUAL EMIT: 0A7C | CAL | immediate = 0B44
  actual after = 0A7D
  emitted = 2
ACTUAL EMIT: 0A7D | ADD | opcode
ACTUAL EMIT: 0A7E | ADD | immediate = 0002
  actual after = 0A7F
  emitted = 2
ACTUAL EMIT: 0A7F | EAM.SET | opcode
ACTUAL EMIT: 0A80 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0A81 | STM | opcode
ACTUAL EMIT: 0A82 | STM | immediate = 0000
ACTUAL EMIT: 0A83 | EAM.SET | opcode
ACTUAL EMIT: 0A84 | EAM.SET | immediate = 0000
  actual after = 0A85
  emitted = 6
ACTUAL EMIT: 0A85 | SUB | opcode
ACTUAL EMIT: 0A86 | SUB | immediate = 0002
  actual after = 0A87
  emitted = 2
ACTUAL EMIT: 0A87 | RET | opcode
  actual after = 0A88
  emitted = 1
ACTUAL EMIT: 0A88 | EAM.SET | opcode
ACTUAL EMIT: 0A89 | EAM.SET | immediate = 0030
ACTUAL EMIT: 0A8A | ADD | opcode
ACTUAL EMIT: 0A8B | ADD | immediate = 0000
ACTUAL EMIT: 0A8C | ADD | immediate = 0000
ACTUAL EMIT: 0A8D | EAM.SET | opcode
ACTUAL EMIT: 0A8E | EAM.SET | immediate = 0000
  actual after = 0A8F
  emitted = 7
ACTUAL EMIT: 0A8F | LDM | opcode
  actual after = 0A90
  emitted = 1
ACTUAL EMIT: 0A90 | STJ | opcode
ACTUAL EMIT: 0A91 | STJ | immediate = 0AD6
  actual after = 0A92
  emitted = 2
ACTUAL EMIT: 0A92 | JEQ | opcode
ACTUAL EMIT: 0A93 | JEQ | immediate = 0000
  actual after = 0A94
  emitted = 2
ACTUAL EMIT: 0A94 | STJ | opcode
ACTUAL EMIT: 0A95 | STJ | immediate = 0ACB
  actual after = 0A96
  emitted = 2
ACTUAL EMIT: 0A96 | JEQ | opcode
  actual after = 0A97
  emitted = 1
ACTUAL EMIT: 0A97 | ADD | opcode
ACTUAL EMIT: 0A98 | ADD | immediate = 0004
  actual after = 0A99
  emitted = 2
ACTUAL EMIT: 0A99 | STJ | opcode
ACTUAL EMIT: 0A9A | STJ | immediate = 0ABE
  actual after = 0A9B
  emitted = 2
ACTUAL EMIT: 0A9B | JMP | opcode
  actual after = 0A9C
  emitted = 1
ACTUAL EMIT: 0A9C | ADD | opcode
ACTUAL EMIT: 0A9D | ADD | immediate = 0001
  actual after = 0A9E
  emitted = 2
ACTUAL EMIT: 0A9E | LDM | opcode
  actual after = 0A9F
  emitted = 1
ACTUAL EMIT: 0A9F | SUB | opcode
ACTUAL EMIT: 0AA0 | SUB | immediate = 0001
  actual after = 0AA1
  emitted = 2
ACTUAL EMIT: 0AA1 | STJ | opcode
ACTUAL EMIT: 0AA2 | STJ | immediate = 0AF6
  actual after = 0AA3
  emitted = 2
ACTUAL EMIT: 0AA3 | JEQ | opcode
  actual after = 0AA4
  emitted = 1
ACTUAL EMIT: 0AA4 | STJ | opcode
ACTUAL EMIT: 0AA5 | STJ | immediate = 0AC6
  actual after = 0AA6
  emitted = 2
ACTUAL EMIT: 0AA6 | JMP | opcode
  actual after = 0AA7
  emitted = 1
ACTUAL EMIT: 0AA7 | EAM.SET | opcode
ACTUAL EMIT: 0AA8 | EAM.SET | immediate = 0030
ACTUAL EMIT: 0AA9 | ADD | opcode
ACTUAL EMIT: 0AAA | ADD | immediate = 0000
ACTUAL EMIT: 0AAB | ADD | immediate = 0000
ACTUAL EMIT: 0AAC | EAM.SET | opcode
ACTUAL EMIT: 0AAD | EAM.SET | immediate = 0000
  actual after = 0AAE
  emitted = 7
ACTUAL EMIT: 0AAE | LDM | opcode
  actual after = 0AAF
  emitted = 1
ACTUAL EMIT: 0AAF | STJ | opcode
ACTUAL EMIT: 0AB0 | STJ | immediate = 0AFD
  actual after = 0AB1
  emitted = 2
ACTUAL EMIT: 0AB1 | JEQ | opcode
ACTUAL EMIT: 0AB2 | JEQ | immediate = 0000
  actual after = 0AB3
  emitted = 2
ACTUAL EMIT: 0AB3 | STJ | opcode
ACTUAL EMIT: 0AB4 | STJ | immediate = 0AEA
  actual after = 0AB5
  emitted = 2
ACTUAL EMIT: 0AB5 | JEQ | opcode
  actual after = 0AB6
  emitted = 1
ACTUAL EMIT: 0AB6 | ADD | opcode
ACTUAL EMIT: 0AB7 | ADD | immediate = 0004
  actual after = 0AB8
  emitted = 2
ACTUAL EMIT: 0AB8 | STJ | opcode
ACTUAL EMIT: 0AB9 | STJ | immediate = 0ADD
  actual after = 0ABA
  emitted = 2
ACTUAL EMIT: 0ABA | JMP | opcode
  actual after = 0ABB
  emitted = 1
ACTUAL EMIT: 0ABB | ADD | opcode
ACTUAL EMIT: 0ABC | ADD | immediate = 0001
  actual after = 0ABD
  emitted = 2
ACTUAL EMIT: 0ABD | LDM | opcode
  actual after = 0ABE
  emitted = 1
ACTUAL EMIT: 0ABE | SUB | opcode
ACTUAL EMIT: 0ABF | SUB | immediate = 0001
  actual after = 0AC0
  emitted = 2
ACTUAL EMIT: 0AC0 | STJ | opcode
ACTUAL EMIT: 0AC1 | STJ | immediate = 0AF6
  actual after = 0AC2
  emitted = 2
ACTUAL EMIT: 0AC2 | JEQ | opcode
ACTUAL EMIT: 0AC3 | JEQ | immediate = 0000
  actual after = 0AC4
  emitted = 2
ACTUAL EMIT: 0AC4 | STJ | opcode
ACTUAL EMIT: 0AC5 | STJ | immediate = 0AE5
  actual after = 0AC6
  emitted = 2
ACTUAL EMIT: 0AC6 | JMP | opcode
  actual after = 0AC7
  emitted = 1
ACTUAL EMIT: 0AC7 | ADD | opcode
ACTUAL EMIT: 0AC8 | ADD | immediate = 0002
  actual after = 0AC9
  emitted = 2
ACTUAL EMIT: 0AC9 | LDM | opcode
  actual after = 0ACA
  emitted = 1
ACTUAL EMIT: 0ACA | ADD | opcode
ACTUAL EMIT: 0ACB | ADD | immediate = 0001
  actual after = 0ACC
  emitted = 2
ACTUAL EMIT: 0ACC | LDM | opcode
  actual after = 0ACD
  emitted = 1
ACTUAL EMIT: 0ACD | RET | opcode
  actual after = 0ACE
  emitted = 1
ACTUAL EMIT: 0ACE | CAL | opcode
ACTUAL EMIT: 0ACF | CAL | immediate = 0C1E
  actual after = 0AD0
  emitted = 2
ACTUAL EMIT: 0AD0 | STJ | opcode
ACTUAL EMIT: 0AD1 | STJ | immediate = 0C38
  actual after = 0AD2
  emitted = 2
ACTUAL EMIT: 0AD2 | JMP | opcode
  actual after = 0AD3
  emitted = 1
ACTUAL EMIT: 0AD3 | EAM.SET | opcode
ACTUAL EMIT: 0AD4 | EAM.SET | immediate = 0040
ACTUAL EMIT: 0AD5 | ADD | opcode
ACTUAL EMIT: 0AD6 | ADD | immediate = 0000
ACTUAL EMIT: 0AD7 | ADD | immediate = 0000
ACTUAL EMIT: 0AD8 | EAM.SET | opcode
ACTUAL EMIT: 0AD9 | EAM.SET | immediate = 0000
  actual after = 0ADA
  emitted = 7
ACTUAL EMIT: 0ADA | LDM | opcode
  actual after = 0ADB
  emitted = 1
ACTUAL EMIT: 0ADB | STJ | opcode
ACTUAL EMIT: 0ADC | STJ | immediate = 0B1A
  actual after = 0ADD
  emitted = 2
ACTUAL EMIT: 0ADD | JEQ | opcode
ACTUAL EMIT: 0ADE | JEQ | immediate = 0000
  actual after = 0ADF
  emitted = 2
ACTUAL EMIT: 0ADF | STJ | opcode
ACTUAL EMIT: 0AE0 | STJ | immediate = 0B16
  actual after = 0AE1
  emitted = 2
ACTUAL EMIT: 0AE1 | JEQ | opcode
  actual after = 0AE2
  emitted = 1
ACTUAL EMIT: 0AE2 | ADD | opcode
ACTUAL EMIT: 0AE3 | ADD | immediate = 0003
  actual after = 0AE4
  emitted = 2
ACTUAL EMIT: 0AE4 | STJ | opcode
ACTUAL EMIT: 0AE5 | STJ | immediate = 0B09
  actual after = 0AE6
  emitted = 2
ACTUAL EMIT: 0AE6 | JMP | opcode
  actual after = 0AE7
  emitted = 1
ACTUAL EMIT: 0AE7 | ADD | opcode
ACTUAL EMIT: 0AE8 | ADD | immediate = 0002
  actual after = 0AE9
  emitted = 2
ACTUAL EMIT: 0AE9 | LDM | opcode
  actual after = 0AEA
  emitted = 1
ACTUAL EMIT: 0AEA | RET | opcode
  actual after = 0AEB
  emitted = 1
ACTUAL EMIT: 0AEB | CAL | opcode
ACTUAL EMIT: 0AEC | CAL | immediate = 0C1E
  actual after = 0AED
  emitted = 2
ACTUAL EMIT: 0AED | STJ | opcode
ACTUAL EMIT: 0AEE | STJ | immediate = 0C38
  actual after = 0AEF
  emitted = 2
ACTUAL EMIT: 0AEF | JMP | opcode
  actual after = 0AF0
  emitted = 1
ACTUAL EMIT: 0AF0 | EAM.SET | opcode
ACTUAL EMIT: 0AF1 | EAM.SET | immediate = 0040
ACTUAL EMIT: 0AF2 | ADD | opcode
ACTUAL EMIT: 0AF3 | ADD | immediate = 0000
ACTUAL EMIT: 0AF4 | ADD | immediate = 0000
ACTUAL EMIT: 0AF5 | EAM.SET | opcode
ACTUAL EMIT: 0AF6 | EAM.SET | immediate = 0000
  actual after = 0AF7
  emitted = 7
ACTUAL EMIT: 0AF7 | LDM | opcode
  actual after = 0AF8
  emitted = 1
ACTUAL EMIT: 0AF8 | STJ | opcode
ACTUAL EMIT: 0AF9 | STJ | immediate = 0B42
  actual after = 0AFA
  emitted = 2
ACTUAL EMIT: 0AFA | JEQ | opcode
ACTUAL EMIT: 0AFB | JEQ | immediate = 0000
  actual after = 0AFC
  emitted = 2
ACTUAL EMIT: 0AFC | STJ | opcode
ACTUAL EMIT: 0AFD | STJ | immediate = 0B33
  actual after = 0AFE
  emitted = 2
ACTUAL EMIT: 0AFE | JEQ | opcode
  actual after = 0AFF
  emitted = 1
ACTUAL EMIT: 0AFF | ADD | opcode
ACTUAL EMIT: 0B00 | ADD | immediate = 0003
  actual after = 0B01
  emitted = 2
ACTUAL EMIT: 0B01 | STJ | opcode
ACTUAL EMIT: 0B02 | STJ | immediate = 0B26
  actual after = 0B03
  emitted = 2
ACTUAL EMIT: 0B03 | JMP | opcode
  actual after = 0B04
  emitted = 1
ACTUAL EMIT: 0B04 | ADD | opcode
ACTUAL EMIT: 0B05 | ADD | immediate = 0001
  actual after = 0B06
  emitted = 2
ACTUAL EMIT: 0B06 | LDM | opcode
  actual after = 0B07
  emitted = 1
ACTUAL EMIT: 0B07 | SUB | opcode
ACTUAL EMIT: 0B08 | SUB | immediate = 0001
  actual after = 0B09
  emitted = 2
ACTUAL EMIT: 0B09 | STJ | opcode
ACTUAL EMIT: 0B0A | STJ | immediate = 0B3E
  actual after = 0B0B
  emitted = 2
ACTUAL EMIT: 0B0B | JEQ | opcode
  actual after = 0B0C
  emitted = 1
ACTUAL EMIT: 0B0C | STJ | opcode
ACTUAL EMIT: 0B0D | STJ | immediate = 0B2E
  actual after = 0B0E
  emitted = 2
ACTUAL EMIT: 0B0E | JMP | opcode
  actual after = 0B0F
  emitted = 1
ACTUAL EMIT: 0B0F | ADD | opcode
ACTUAL EMIT: 0B10 | ADD | immediate = 0001
ACTUAL EMIT: 0B11 | ADD | immediate = 0000
  actual after = 0B12
  emitted = 3
ACTUAL EMIT: 0B12 | RET | opcode
  actual after = 0B13
  emitted = 1
ACTUAL EMIT: 0B13 | XOR | opcode
  actual after = 0B14
  emitted = 1
ACTUAL EMIT: 0B14 | RET | opcode
  actual after = 0B15
  emitted = 1
ACTUAL EMIT: 0B15 | EAM.SET | opcode
ACTUAL EMIT: 0B16 | EAM.SET | immediate = 0030
ACTUAL EMIT: 0B17 | ADD | opcode
ACTUAL EMIT: 0B18 | ADD | immediate = 0000
ACTUAL EMIT: 0B19 | ADD | immediate = 0000
ACTUAL EMIT: 0B1A | EAM.SET | opcode
ACTUAL EMIT: 0B1B | EAM.SET | immediate = 0000
  actual after = 0B1C
  emitted = 7
ACTUAL EMIT: 0B1C | LDM | opcode
  actual after = 0B1D
  emitted = 1
ACTUAL EMIT: 0B1D | STJ | opcode
ACTUAL EMIT: 0B1E | STJ | immediate = 0B6A
  actual after = 0B1F
  emitted = 2
ACTUAL EMIT: 0B1F | JEQ | opcode
ACTUAL EMIT: 0B20 | JEQ | immediate = 0000
  actual after = 0B21
  emitted = 2
ACTUAL EMIT: 0B21 | STJ | opcode
ACTUAL EMIT: 0B22 | STJ | immediate = 0B58
  actual after = 0B23
  emitted = 2
ACTUAL EMIT: 0B23 | JEQ | opcode
  actual after = 0B24
  emitted = 1
ACTUAL EMIT: 0B24 | ADD | opcode
ACTUAL EMIT: 0B25 | ADD | immediate = 0004
  actual after = 0B26
  emitted = 2
ACTUAL EMIT: 0B26 | STJ | opcode
ACTUAL EMIT: 0B27 | STJ | immediate = 0B4B
  actual after = 0B28
  emitted = 2
ACTUAL EMIT: 0B28 | JMP | opcode
  actual after = 0B29
  emitted = 1
ACTUAL EMIT: 0B29 | ADD | opcode
ACTUAL EMIT: 0B2A | ADD | immediate = 0001
  actual after = 0B2B
  emitted = 2
ACTUAL EMIT: 0B2B | LDM | opcode
  actual after = 0B2C
  emitted = 1
ACTUAL EMIT: 0B2C | SUB | opcode
ACTUAL EMIT: 0B2D | SUB | immediate = 0001
  actual after = 0B2E
  emitted = 2
ACTUAL EMIT: 0B2E | STJ | opcode
ACTUAL EMIT: 0B2F | STJ | immediate = 0B63
  actual after = 0B30
  emitted = 2
ACTUAL EMIT: 0B30 | JEQ | opcode
  actual after = 0B31
  emitted = 1
ACTUAL EMIT: 0B31 | STJ | opcode
ACTUAL EMIT: 0B32 | STJ | immediate = 0B53
  actual after = 0B33
  emitted = 2
ACTUAL EMIT: 0B33 | JMP | opcode
  actual after = 0B34
  emitted = 1
ACTUAL EMIT: 0B34 | ADD | opcode
ACTUAL EMIT: 0B35 | ADD | immediate = 0002
  actual after = 0B36
  emitted = 2
ACTUAL EMIT: 0B36 | STM | opcode
  actual after = 0B37
  emitted = 1
ACTUAL EMIT: 0B37 | ADD | opcode
ACTUAL EMIT: 0B38 | ADD | immediate = 0001
  actual after = 0B39
  emitted = 2
ACTUAL EMIT: 0B39 | STM | opcode
  actual after = 0B3A
  emitted = 1
ACTUAL EMIT: 0B3A | RET | opcode
  actual after = 0B3B
  emitted = 1
ACTUAL EMIT: 0B3B | EAM.SET | opcode
ACTUAL EMIT: 0B3C | EAM.SET | immediate = 0030
ACTUAL EMIT: 0B3D | LDM | opcode
ACTUAL EMIT: 0B3E | LDM | immediate = 0000
ACTUAL EMIT: 0B3F | EAM.SET | opcode
ACTUAL EMIT: 0B40 | EAM.SET | immediate = 0000
  actual after = 0B41
  emitted = 6
ACTUAL EMIT: 0B41 | STM | opcode
  actual after = 0B42
  emitted = 1
ACTUAL EMIT: 0B42 | ADD | opcode
ACTUAL EMIT: 0B43 | ADD | immediate = 0001
  actual after = 0B44
  emitted = 2
ACTUAL EMIT: 0B44 | STM | opcode
  actual after = 0B45
  emitted = 1
ACTUAL EMIT: 0B45 | ADD | opcode
ACTUAL EMIT: 0B46 | ADD | immediate = 0001
  actual after = 0B47
  emitted = 2
ACTUAL EMIT: 0B47 | STM | opcode
  actual after = 0B48
  emitted = 1
ACTUAL EMIT: 0B48 | ADD | opcode
ACTUAL EMIT: 0B49 | ADD | immediate = 0001
  actual after = 0B4A
  emitted = 2
ACTUAL EMIT: 0B4A | STM | opcode
  actual after = 0B4B
  emitted = 1
ACTUAL EMIT: 0B4B | ADD | opcode
ACTUAL EMIT: 0B4C | ADD | immediate = 0001
  actual after = 0B4D
  emitted = 2
ACTUAL EMIT: 0B4D | EAM.SET | opcode
ACTUAL EMIT: 0B4E | EAM.SET | immediate = 0030
ACTUAL EMIT: 0B4F | STM | opcode
ACTUAL EMIT: 0B50 | STM | immediate = 0000
ACTUAL EMIT: 0B51 | EAM.SET | opcode
ACTUAL EMIT: 0B52 | EAM.SET | immediate = 0000
  actual after = 0B53
  emitted = 6
ACTUAL EMIT: 0B53 | RET | opcode
  actual after = 0B54
  emitted = 1
ACTUAL EMIT: 0B54 | EAM.SET | opcode
ACTUAL EMIT: 0B55 | EAM.SET | immediate = 0050
ACTUAL EMIT: 0B56 | LDM | opcode
ACTUAL EMIT: 0B57 | LDM | immediate = 0000
ACTUAL EMIT: 0B58 | EAM.SET | opcode
ACTUAL EMIT: 0B59 | EAM.SET | immediate = 0000
  actual after = 0B5A
  emitted = 6
ACTUAL EMIT: 0B5A | STM | opcode
  actual after = 0B5B
  emitted = 1
ACTUAL EMIT: 0B5B | ADD | opcode
ACTUAL EMIT: 0B5C | ADD | immediate = 0001
  actual after = 0B5D
  emitted = 2
ACTUAL EMIT: 0B5D | EAM.SET | opcode
ACTUAL EMIT: 0B5E | EAM.SET | immediate = 0050
ACTUAL EMIT: 0B5F | STM | opcode
ACTUAL EMIT: 0B60 | STM | immediate = 0000
ACTUAL EMIT: 0B61 | EAM.SET | opcode
ACTUAL EMIT: 0B62 | EAM.SET | immediate = 0000
  actual after = 0B63
  emitted = 6
ACTUAL EMIT: 0B63 | RET | opcode
  actual after = 0B64
  emitted = 1
ACTUAL EMIT: 0B64 | XOR | opcode
  actual after = 0B65
  emitted = 1
ACTUAL EMIT: 0B65 | ADD | opcode
ACTUAL EMIT: 0B66 | ADD | immediate = 1008
ACTUAL EMIT: 0B67 | ADD | immediate = 0000
  actual after = 0B68
  emitted = 3
ACTUAL EMIT: 0B68 | EAM.SET | opcode
ACTUAL EMIT: 0B69 | EAM.SET | immediate = 07FF
  actual after = 0B6A
  emitted = 2
ACTUAL EMIT: 0B6A | STM | opcode
ACTUAL EMIT: 0B6B | STM | immediate = FFFD
  actual after = 0B6C
  emitted = 2
ACTUAL EMIT: 0B6C | STM | opcode
ACTUAL EMIT: 0B6D | STM | immediate = FFFC
ACTUAL EMIT: 0B6E | STM | immediate = 0100
  actual after = 0B6F
  emitted = 3
ACTUAL EMIT: 0B6F | LDM | opcode
ACTUAL EMIT: 0B70 | LDM | immediate = FFFB
  actual after = 0B71
  emitted = 2
ACTUAL EMIT: 0B71 | EAM.SET | opcode
ACTUAL EMIT: 0B72 | EAM.SET | immediate = 0000
  actual after = 0B73
  emitted = 2
ACTUAL EMIT: 0B73 | OR | opcode
  actual after = 0B74
  emitted = 1
ACTUAL EMIT: 0B74 | CAL | opcode
ACTUAL EMIT: 0B75 | CAL | immediate = 0B83
  actual after = 0B76
  emitted = 2
ACTUAL EMIT: 0B76 | ADD | opcode
ACTUAL EMIT: 0B77 | ADD | immediate = 0000
  actual after = 0B78
  emitted = 2
ACTUAL EMIT: 0B78 | CAL | opcode
ACTUAL EMIT: 0B79 | CAL | immediate = 0B83
  actual after = 0B7A
  emitted = 2
ACTUAL EMIT: 0B7A | RET | opcode
  actual after = 0B7B
  emitted = 1
ACTUAL EMIT: 0B7B | LDM | opcode
ACTUAL EMIT: 0B7C | LDM | immediate = FFFF
  actual after = 0B7D
  emitted = 2
ACTUAL EMIT: 0B7D | ADD | opcode
ACTUAL EMIT: 0B7E | ADD | immediate = 0001
ACTUAL EMIT: 0B7F | ADD | immediate = 0000
  actual after = 0B80
  emitted = 3
ACTUAL EMIT: 0B80 | EAM.SET | opcode
ACTUAL EMIT: 0B81 | EAM.SET | immediate = 07FF
  actual after = 0B82
  emitted = 2
ACTUAL EMIT: 0B82 | STM | opcode
ACTUAL EMIT: 0B83 | STM | immediate = FFFD
ACTUAL EMIT: 0B84 | STM | immediate = 0001
  actual after = 0B85
  emitted = 3
ACTUAL EMIT: 0B85 | STM | opcode
ACTUAL EMIT: 0B86 | STM | immediate = FFFC
  actual after = 0B87
  emitted = 2
ACTUAL EMIT: 0B87 | LDM | opcode
ACTUAL EMIT: 0B88 | LDM | immediate = FFFB
  actual after = 0B89
  emitted = 2
ACTUAL EMIT: 0B89 | EAM.SET | opcode
ACTUAL EMIT: 0B8A | EAM.SET | immediate = 0000
  actual after = 0B8B
  emitted = 2
ACTUAL EMIT: 0B8B | AND | opcode
  actual after = 0B8C
  emitted = 1
ACTUAL EMIT: 0B8C | STJ | opcode
ACTUAL EMIT: 0B8D | STJ | immediate = 0BCA
  actual after = 0B8E
  emitted = 2
ACTUAL EMIT: 0B8E | JEQ | opcode
ACTUAL EMIT: 0B8F | JEQ | immediate = 0000
  actual after = 0B90
  emitted = 2
ACTUAL EMIT: 0B90 | ADD | opcode
ACTUAL EMIT: 0B91 | ADD | immediate = 0001
  actual after = 0B92
  emitted = 2
ACTUAL EMIT: 0B92 | STJ | opcode
ACTUAL EMIT: 0B93 | STJ | immediate = 0BAF
  actual after = 0B94
  emitted = 2
ACTUAL EMIT: 0B94 | JLT | opcode
ACTUAL EMIT: 0B95 | JLT | immediate = 0007
  actual after = 0B96
  emitted = 2
ACTUAL EMIT: 0B96 | CAL | opcode
ACTUAL EMIT: 0B97 | CAL | immediate = 0C1E
  actual after = 0B98
  emitted = 2
ACTUAL EMIT: 0B98 | STJ | opcode
ACTUAL EMIT: 0B99 | STJ | immediate = 0C38
  actual after = 0B9A
  emitted = 2
ACTUAL EMIT: 0B9A | JMP | opcode
  actual after = 0B9B
  emitted = 1
ACTUAL EMIT: 0B9B | OR | opcode
  actual after = 0B9C
  emitted = 1
ACTUAL EMIT: 0B9C | STM | opcode
ACTUAL EMIT: 0B9D | STM | immediate = FFFF
  actual after = 0B9E
  emitted = 2
ACTUAL EMIT: 0B9E | RET | opcode
  actual after = 0B9F
  emitted = 1
ACTUAL EMIT: 0B9F | EAM.SET | opcode
ACTUAL EMIT: 0BA0 | EAM.SET | immediate = 07FF
  actual after = 0BA1
  emitted = 2
ACTUAL EMIT: 0BA1 | STM | opcode
ACTUAL EMIT: 0BA2 | STM | immediate = FFFD
ACTUAL EMIT: 0BA3 | STM | immediate = 0001
  actual after = 0BA4
  emitted = 3
ACTUAL EMIT: 0BA4 | STM | opcode
ACTUAL EMIT: 0BA5 | STM | immediate = FFFC
  actual after = 0BA6
  emitted = 2
ACTUAL EMIT: 0BA6 | LDM | opcode
ACTUAL EMIT: 0BA7 | LDM | immediate = FFFB
  actual after = 0BA8
  emitted = 2
ACTUAL EMIT: 0BA8 | EAM.SET | opcode
ACTUAL EMIT: 0BA9 | EAM.SET | immediate = 0000
  actual after = 0BAA
  emitted = 2
ACTUAL EMIT: 0BAA | XOR | opcode
ACTUAL EMIT: 0BAB | XOR | immediate = FFFF
  actual after = 0BAC
  emitted = 2
ACTUAL EMIT: 0BAC | LDM | opcode
ACTUAL EMIT: 0BAD | LDM | immediate = FFFF
  actual after = 0BAE
  emitted = 2
ACTUAL EMIT: 0BAE | AND | opcode
  actual after = 0BAF
  emitted = 1
ACTUAL EMIT: 0BAF | STM | opcode
ACTUAL EMIT: 0BB0 | STM | immediate = FFFF
  actual after = 0BB1
  emitted = 2
ACTUAL EMIT: 0BB1 | RET | opcode
  actual after = 0BB2
  emitted = 1
ACTUAL EMIT: 0BB2 | LDM | opcode
  actual after = 0BB3
  emitted = 1
ACTUAL EMIT: 0BB3 | AND | opcode
ACTUAL EMIT: 0BB4 | AND | immediate = F000
  actual after = 0BB5
  emitted = 2
ACTUAL EMIT: 0BB5 | OR | opcode
  actual after = 0BB6
  emitted = 1
ACTUAL EMIT: 0BB6 | STM | opcode
  actual after = 0BB7
  emitted = 1
ACTUAL EMIT: 0BB7 | RET | opcode
  actual after = 0BB8
  emitted = 1
ACTUAL EMIT: 0BB8 | EAM.SET | opcode
ACTUAL EMIT: 0BB9 | EAM.SET | immediate = 07FF
  actual after = 0BBA
  emitted = 2
ACTUAL EMIT: 0BBA | STM | opcode
ACTUAL EMIT: 0BBB | STM | immediate = FFFD
  actual after = 0BBC
  emitted = 2
ACTUAL EMIT: 0BBC | STM | opcode
ACTUAL EMIT: 0BBD | STM | immediate = FFFC
ACTUAL EMIT: 0BBE | STM | immediate = 1000
  actual after = 0BBF
  emitted = 3
ACTUAL EMIT: 0BBF | LDM | opcode
ACTUAL EMIT: 0BC0 | LDM | immediate = FFFB
  actual after = 0BC1
  emitted = 2
ACTUAL EMIT: 0BC1 | STM | opcode
ACTUAL EMIT: 0BC2 | STM | immediate = FFFD
  actual after = 0BC3
  emitted = 2
ACTUAL EMIT: 0BC3 | STM | opcode
ACTUAL EMIT: 0BC4 | STM | immediate = FFFC
ACTUAL EMIT: 0BC5 | STM | immediate = 0100
  actual after = 0BC6
  emitted = 3
ACTUAL EMIT: 0BC6 | LDM | opcode
ACTUAL EMIT: 0BC7 | LDM | immediate = FFFB
  actual after = 0BC8
  emitted = 2
ACTUAL EMIT: 0BC8 | STM | opcode
ACTUAL EMIT: 0BC9 | STM | immediate = FFFD
  actual after = 0BCA
  emitted = 2
ACTUAL EMIT: 0BCA | STM | opcode
ACTUAL EMIT: 0BCB | STM | immediate = FFFC
ACTUAL EMIT: 0BCC | STM | immediate = 0010
  actual after = 0BCD
  emitted = 3
ACTUAL EMIT: 0BCD | LDM | opcode
ACTUAL EMIT: 0BCE | LDM | immediate = FFFB
  actual after = 0BCF
  emitted = 2
ACTUAL EMIT: 0BCF | EAM.SET | opcode
ACTUAL EMIT: 0BD0 | EAM.SET | immediate = 0000
  actual after = 0BD1
  emitted = 2
ACTUAL EMIT: 0BD1 | OR | opcode
  actual after = 0BD2
  emitted = 1
ACTUAL EMIT: 0BD2 | OR | opcode
  actual after = 0BD3
  emitted = 1
ACTUAL EMIT: 0BD3 | OR | opcode
  actual after = 0BD4
  emitted = 1
ACTUAL EMIT: 0BD4 | OR | opcode
  actual after = 0BD5
  emitted = 1
ACTUAL EMIT: 0BD5 | CAL | opcode
ACTUAL EMIT: 0BD6 | CAL | immediate = 0B83
  actual after = 0BD7
  emitted = 2
ACTUAL EMIT: 0BD7 | RET | opcode
  actual after = 0BD8
  emitted = 1
ACTUAL EMIT: 0BD8 | ADD | opcode
ACTUAL EMIT: 0BD9 | ADD | immediate = 0000
ACTUAL EMIT: 0BDA | ADD | immediate = 0000
  actual after = 0BDB
  emitted = 3
ACTUAL EMIT: 0BDB | CAL | opcode
ACTUAL EMIT: 0BDC | CAL | immediate = 0C0D
  actual after = 0BDD
  emitted = 2
ACTUAL EMIT: 0BDD | RET | opcode
  actual after = 0BDE
  emitted = 1
ACTUAL EMIT: 0BDE | LDM | opcode
  actual after = 0BDF
  emitted = 1
ACTUAL EMIT: 0BDF | STJ | opcode
ACTUAL EMIT: 0BE0 | STJ | immediate = 0C1D
  actual after = 0BE1
  emitted = 2
ACTUAL EMIT: 0BE1 | JEQ | opcode
ACTUAL EMIT: 0BE2 | JEQ | immediate = 0000
  actual after = 0BE3
  emitted = 2
ACTUAL EMIT: 0BE3 | EAM.SET | opcode
ACTUAL EMIT: 0BE4 | EAM.SET | immediate = 07FF
  actual after = 0BE5
  emitted = 2
ACTUAL EMIT: 0BE5 | STM | opcode
ACTUAL EMIT: 0BE6 | STM | immediate = FFFF
  actual after = 0BE7
  emitted = 2
ACTUAL EMIT: 0BE7 | EAM.SET | opcode
ACTUAL EMIT: 0BE8 | EAM.SET | immediate = 0000
  actual after = 0BE9
  emitted = 2
ACTUAL EMIT: 0BE9 | ADD | opcode
ACTUAL EMIT: 0BEA | ADD | immediate = 0001
  actual after = 0BEB
  emitted = 2
ACTUAL EMIT: 0BEB | STJ | opcode
ACTUAL EMIT: 0BEC | STJ | immediate = 0C0D
  actual after = 0BED
  emitted = 2
ACTUAL EMIT: 0BED | JMP | opcode
  actual after = 0BEE
  emitted = 1
ACTUAL EMIT: 0BEE | RET | opcode
  actual after = 0BEF
  emitted = 1
ACTUAL EMIT: 0BEF | EAM.SET | opcode
ACTUAL EMIT: 0BF0 | EAM.SET | immediate = 07FF
  actual after = 0BF1
  emitted = 2
ACTUAL EMIT: 0BF1 | STM | opcode
ACTUAL EMIT: 0BF2 | STM | immediate = FFFF
ACTUAL EMIT: 0BF3 | STM | immediate = 0045
  actual after = 0BF4
  emitted = 3
ACTUAL EMIT: 0BF4 | STM | opcode
ACTUAL EMIT: 0BF5 | STM | immediate = FFFF
ACTUAL EMIT: 0BF6 | STM | immediate = 0052
  actual after = 0BF7
  emitted = 3
ACTUAL EMIT: 0BF7 | STM | opcode
ACTUAL EMIT: 0BF8 | STM | immediate = FFFF
ACTUAL EMIT: 0BF9 | STM | immediate = 0052
  actual after = 0BFA
  emitted = 3
ACTUAL EMIT: 0BFA | STM | opcode
ACTUAL EMIT: 0BFB | STM | immediate = FFFF
ACTUAL EMIT: 0BFC | STM | immediate = 004F
  actual after = 0BFD
  emitted = 3
ACTUAL EMIT: 0BFD | STM | opcode
ACTUAL EMIT: 0BFE | STM | immediate = FFFF
ACTUAL EMIT: 0BFF | STM | immediate = 0052
  actual after = 0C00
  emitted = 3
ACTUAL EMIT: 0C00 | STM | opcode
ACTUAL EMIT: 0C01 | STM | immediate = FFFF
ACTUAL EMIT: 0C02 | STM | immediate = 000D
  actual after = 0C03
  emitted = 3
ACTUAL EMIT: 0C03 | STM | opcode
ACTUAL EMIT: 0C04 | STM | immediate = FFFF
ACTUAL EMIT: 0C05 | STM | immediate = 000A
  actual after = 0C06
  emitted = 3
ACTUAL EMIT: 0C06 | EAM.SET | opcode
ACTUAL EMIT: 0C07 | EAM.SET | immediate = 0000
  actual after = 0C08
  emitted = 2
ACTUAL EMIT: 0C08 | RET | opcode
  actual after = 0C09
  emitted = 1
ACTUAL EMIT: 0C09 | CAL | opcode
ACTUAL EMIT: 0C0A | CAL | immediate = 0C1E
  actual after = 0C0B
  emitted = 2
ACTUAL EMIT: 0C0B | ADD | opcode
ACTUAL EMIT: 0C0C | ADD | immediate = 0054
ACTUAL EMIT: 0C0D | ADD | immediate = DEAD
  actual after = 0C0E
  emitted = 3
ACTUAL EMIT: 0C0E | ADD | opcode
ACTUAL EMIT: 0C0F | ADD | immediate = DEAC
ACTUAL EMIT: 0C10 | ADD | immediate = 0000
  actual after = 0C11
  emitted = 3
ACTUAL EMIT: 0C11 | ADD | opcode
ACTUAL EMIT: 0C12 | ADD | immediate = 0001
  actual after = 0C13
  emitted = 2
ACTUAL EMIT: 0C13 | ADD | opcode
ACTUAL EMIT: 0C14 | ADD | immediate = 0000
  actual after = 0C15
  emitted = 2
ACTUAL EMIT: 0C15 | HLT | opcode
  actual after = 0C16
  emitted = 1

========================================
PASS 2 ACTUAL WORDS: 0x0C16 (3094)
PASS 2 TRACKED ADDRESS: 0000:0C16
========================================

Success! Saved to 'torture.hex'
The resolved addresses of labels may be useful, so here they are:
prompt_text is at 0000:0000
BASIC_MACHINE_SHELL_START is at 0000:002f
.poll_keyboard_loop is at 0000:0040
.execute_entered_line is at 0000:0060
parse_line is at 0000:0085
loop is at 0000:00cb
handleWhitespace is at 0000:00ee
flushID is at 0000:00fd
flushNum is at 0000:0104
flushSym is at 0000:010b
letterMode is at 0000:0112
testLower is at 0000:011b
UpperLetter is at 0000:0127
LowerLetter is at 0000:0127
notLetter is at 0000:0130
stringEntry is at 0000:0137
.string_from_id is at 0000:0146
.string_from_num is at 0000:014d
.string_from_sym is at 0000:0154
.begin_string is at 0000:0158
numberMode is at 0000:0165
NotNum is at 0000:0174
SymMode is at 0000:017b
dontReset is at 0000:0191
StringMode is at 0000:0194
StringEnd is at 0000:019e
pickMode is at 0000:01a5
exit is at 0000:01b8
.exit_flush_id is at 0000:01cb
.exit_flush_num is at 0000:01d0
.exit_flush_sym is at 0000:01d5
.exit_flush_string is at 0000:01da
.exit_restore is at 0000:01df
dealWithID is at 0000:01fe
.hash_32bit_loop is at 0000:0237
.not_upper is at 0000:0248
.no_hash_carry is at 0000:0273
.empty_id is at 0000:028f
dealWithNum is at 0000:02c0
.convert_32bit_loop is at 0000:02eb
.no_carry is at 0000:0321
.empty_num is at 0000:0334
handleSym is at 0000:0359
.empty_sym is at 0000:038b
dealWithString is at 0000:03b0
.string_emit_loop is at 0000:03f3
.string_emit_done is at 0000:03fe
EmitWordR0 is at 0000:042f
EmitWordR6 is at 0000:0447
EmitWordR5 is at 0000:045f
EmitWordR4 is at 0000:0477
advanceToken is at 0000:048f
.parse_symbol is at 0000:04a7
.parse_identifier is at 0000:04ad
.parse_string is at 0000:04b6
.parse_number is at 0000:04bf
.end_of_stream is at 0000:04c8
parse_program is at 0000:04cb
parser_main_loop is at 0000:04d0
parser_statement_dispatcher is at 0000:04d9
.match_id is at 0000:04e6
.not_if is at 0000:04f1
.not_while is at 0000:04fc
.not_for_loop is at 0000:0507
.not_func_declaration is at 0000:0512
.not_a_function_call is at 0000:051f
.not_print is at 0000:052a
.match_sym is at 0000:052d
parser_success is at 0000:0532
compile_print_statement is at 0000:0536
.emit_string_print is at 0000:056e
.print_clean_exit is at 0000:057e
.print_syntax_error is at 0000:0583
compile_if_statement is at 0000:0588
.if_syntax_error is at 0000:05c3
compile_while_loop is at 0000:05c8
.while_syntax_error is at 0000:0628
compile_assignment is at 0000:062d
compile_for_loop is at 0000:065c
compile_function_call is at 0000:072b
parse_code_block is at 0000:0745
.statement_loop is at 0000:074d
.continue_parsing is at 0000:0754
.block_done is at 0000:075d
.brace_error is at 0000:0764
parse_function_declaration is at 0000:0769
.func_syntax_error is at 0000:0798
compile_expression is at 0000:079d
.left_is_parenthesized is at 0000:07ae
.parenthesized_not_open is at 0000:07bd
.parenthesized_missing_close is at 0000:07bd
.left_is_variable is at 0000:07c2
.left_is_literal_num is at 0000:07db
.check_for_operator is at 0000:07e8
.check_operator_token is at 0000:07ea
.right_is_variable is at 0000:0803
.right_is_literal is at 0000:0841
.emit_math_instructions is at 0000:084c
.emit_multiplication is at 0000:087c
.emit_subtraction is at 0000:08c8
.emit_bitwise_and is at 0000:0914
.emit_bitwise_or is at 0000:0927
.emit_equality is at 0000:093a
.emit_less_than is at 0000:099e
.emit_greater_than is at 0000:0a02
.expression_done is at 0000:0a66
skip_code_block is at 0000:0a67
.skip_loop is at 0000:0a70
.check_symbol is at 0000:0a7d
.found_open_brace is at 0000:0a88
.found_close_brace is at 0000:0a8d
.check_depth_done is at 0000:0a96
.skip_brace_error is at 0000:0a99
.skip_eof_error is at 0000:0a99
get_variable_address is at 0000:0a9e
.allocate_new_data_slot is at 0000:0aa3
get_variable is at 0000:0ab7
.local_search_loop is at 0000:0abe
.advance_local_row is at 0000:0ac6
.check_local_scope is at 0000:0acb
.global_fallback_setup is at 0000:0ad6
.global_search_loop is at 0000:0add
.advance_global_row is at 0000:0ae5
.check_global_scope is at 0000:0aea
.extract_value is at 0000:0af6
.variable_undefined_error is at 0000:0afd
lookup_function_anchor is at 0000:0b02
.func_lookup_loop is at 0000:0b09
.found_func_match is at 0000:0b16
.function_not_found_error is at 0000:0b1a
check_if_function_exists is at 0000:0b1f
.func_check_loop is at 0000:0b26
.advance_func_check_row is at 0000:0b2e
.check_low_word is at 0000:0b33
.is_a_function is at 0000:0b3e
.is_a_variable is at 0000:0b42
set_variable is at 0000:0b44
.set_search_loop is at 0000:0b4b
.advance_set_row is at 0000:0b53
.check_set_scope is at 0000:0b58
.update_existing is at 0000:0b63
.append_new is at 0000:0b6a
emit_word is at 0000:0b83
compile_load_immediate is at 0000:0b93
allocate_register is at 0000:0baa
.alloc_search_loop is at 0000:0baf
.found_free_reg is at 0000:0bca
free_register is at 0000:0bce
backpatch_jump is at 0000:0be1
pack_and_emit_instruction is at 0000:0be7
transmit_ready_prompt is at 0000:0c07
print_string_hardware is at 0000:0c0d
.stream_loop is at 0000:0c0d
.string_done is at 0000:0c1d
trigger_syntax_error is at 0000:0c1e
parser_fail is at 0000:0c38
Type 'exit' then press the 'enter' or 'return' key to exit
```