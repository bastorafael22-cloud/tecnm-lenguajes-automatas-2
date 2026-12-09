CC      ?= gcc
CFLAGS  ?= -std=c11 -Wall -Wextra -Werror -O2
SRC     := $(wildcard src/*.c)
HDR     := $(wildcard src/*.h)
BIN     := lenguajito

.PHONY: all test test-oficial test-hito1 test-hito2 test-hito3 test-hito4 test-propias clean

all: $(BIN)

$(BIN): $(SRC) $(HDR)
	$(CC) $(CFLAGS) -o $@ $(SRC)

test: test-oficial test-propias

test-oficial: $(BIN)
	python3 tests/run.py

test-hito1: $(BIN)
	python3 tests/run.py --hito1
	python3 tests/propias/run.py --hito1

test-hito2: $(BIN)
	python3 tests/run.py --hito2
	python3 tests/propias/run.py --hito2

test-hito3: $(BIN)
	python3 tests/run.py --hito3
	python3 tests/propias/run.py --hito3

test-hito4: $(BIN)
	python3 tests/run.py --hito4
	python3 tests/propias/test_backend.py

test-propias: $(BIN)
	python3 tests/propias/run.py
	python3 tests/propias/test_temporales.py
	python3 tests/propias/test_backend.py
	python3 pruebas_propias/run.py

clean:
	rm -f $(BIN)
