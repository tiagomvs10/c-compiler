# Toolchain Definitions
M4        := m4
ASM       := ./assembler
ABI_DEFS  := Step1/abi.m4
SPLITTER  := awk
# Build Flags
M4_FLAGS  :=
ASM_FLAGS :=
# Target Files (derived from SRC variable)
SRC       ?= ASM_test.asm
BASENAME  := $(basename $(SRC))
PRE       := build/$(BASENAME).asm
HEX       := build/$(BASENAME).hex
HI_HEX   := build/$(BASENAME)_hi.hex
LO_HEX   := build/$(BASENAME)_lo.hex
.PHONY: all clean build
all: Compile
# Step 0: Build lexer and parser
Step1/lex.yy.c: Step1/lexer.l
	flex -o Step1/lex.yy.c Step1/lexer.l
Step1/parser_tab.c: Step1/parser.y
	bison -d -o Step1/parser_tab.c Step1/parser.y
# Step 1: Create the assembler
Compile: Step1/lex.yy.c Step1/parser_tab.c
	@gcc main.c Util/symbol_table.c Util/statements_list.c Util/logger.c \
	Step1/lex.yy.c Step1/parser_tab.c Step2/code_generator.c -I. -IStep1 -o assembler
# Step 2: Preprocess with m4
$(PRE): $(SRC) $(ABI_DEFS) Compile
	@mkdir -p build
	$(M4) $(M4_FLAGS) $(ABI_DEFS) $(SRC) > $(PRE)
# Step 3: Assemble to 16-bit hex
$(HEX): $(PRE)
	$(ASM) $(PRE)
	@mv bleh.hex $(HEX)
# Step 4: Split into High and Low byte files
$(HI_HEX): $(HEX)
	$(SPLITTER) '{ print substr($$1, 1, 2) }' $(HEX) > $(HI_HEX)
$(LO_HEX): $(HEX)
	$(SPLITTER) '{ print substr($$1, 3, 2) }' $(HEX) > $(LO_HEX)
# Full pipeline: preprocess -> assemble -> split
build: $(HI_HEX) $(LO_HEX)
clean:
	rm -rf build/
	rm assembler
