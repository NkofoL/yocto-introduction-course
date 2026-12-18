CROSS_COMPILE ?= aarch64-linux-
CC := $(CROSS_COMPILE)gcc
READELF := $(CROSS_COMPILE)readelf

CFLAGS ?= -O2 -g
WARNINGS := -Wall -Wextra -Wpedantic

TARGET := hello
LIBRARY := libmessage.so
OBJECTS := main.o message.o

.PHONY: all clean inspect

all: $(TARGET) $(LIBRARY)

$(TARGET): main.o $(LIBRARY)
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' $(LDLIBS)

$(LIBRARY): message.o
	$(CC) $(LDFLAGS) -shared -Wl,-soname,$(LIBRARY) -o $@ $^ $(LDLIBS)

main.o: main.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) $(WARNINGS) -c -o $@ $<

message.o: message.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) $(WARNINGS) -fPIC -c -o $@ $<

inspect: all
	file $(TARGET) $(LIBRARY)
	$(READELF) -d $(TARGET)

clean:
	$(RM) $(TARGET) $(LIBRARY) $(OBJECTS)