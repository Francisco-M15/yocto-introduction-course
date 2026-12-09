# Toolchain prefix, e.g. CROSS_COMPILE=aarch64-linux-
CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

.PHONY: all clean

all: hello

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o hello

libmessage.so: message.o
	$(CC) -shared message.o -o libmessage.so

message.o: message.c message.h
	$(CC) -Wall -Wextra -fPIC -c message.c -o message.o

main.o: main.c message.h
	$(CC) -Wall -Wextra -c main.c -o main.o

clean:
	rm -f hello libmessage.so main.o message.o