.PHONY: all clean

CC = gcc
WINDRES = windres
SRCS = bic.c
RES = bic_res.o
CFLAGS = -Wall -Wextra -Os
LDFLAGS = -mwindows -static -lws2_32 -lgdi32 -luser32 -s

all: bic.exe

$(RES): bic.rc icon.ico
	$(WINDRES) -i bic.rc -O coff -o $(RES)

bic.exe: $(SRCS) $(RES)
	$(CC) $(CFLAGS) $(SRCS) $(RES) -o bic.exe $(LDFLAGS)

clean:
	rm -f bic.exe $(RES)
