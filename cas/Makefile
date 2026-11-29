CC = gcc
CFLAGS = -fPIC -Wall -Wextra -Werror -std=c11 -g -I utils $(shell pkg-config --cflags libuv) -D_DEFAULT_SOURCE
LDLIBS = $(shell pkg-config --libs libuv) -lcrypto

SRC = utils/dlist/dlist.c \
      utils/arg_parser/argument.c \
      utils/arg_parser/parser.c \
      utils/arg_parser/formatter.c \
      utils/cJSON/cJSON.c \
      utils/hash/hash.c \
      utils/hash_set/hash_set.c \
      utils/hash_map/hash_map.c \
      utils/distro/distro.c \
      utils/logger/logger.c \
      utils/cwalk/cwalk.c \
      utils/iniparser/dictionary.c \
      utils/iniparser/iniparser.c \
      configschema.c \
      commands/setup_home.c \
      plugins/build.c \
      plugins/checkout.c \
      plugins/clean.c \
      plugins/diff.c \
      plugins/dump.c \
      plugins/for_all_repos.c \
      plugins/lock.c \
      plugins/menu.c \
      plugins/shell.c \
      context.c \
      cas.c

OBJ = $(SRC:.c=.o)
BIN = cas

all: $(BIN)

$(BIN): $(OBJ)
	$(CC) $(OBJ) $(LDFLAGS) $(LDLIBS) -o $(BIN)

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(BIN) $(OBJ)

.PHONY : all clean

