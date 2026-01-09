# Makefile

# ------------------------------
# Compiler and Flags
# ------------------------------
CC = gcc
CFLAGS = -Wall -Wextra -std=c11 -I./brick_game/tetris/ -I./gui/cli/ -fprofile-arcs -ftest-coverage
LDFLAGS = -lncurses
TESTFLAGS = -lgcov -lcheck -lsubunit -lm

# ------------------------------
# Directories
# ------------------------------
SRC_DIR = .
TETRIS_DIR = $(SRC_DIR)/brick_game/tetris
GUI_DIR = $(SRC_DIR)/gui/cli
TEST_DIR = $(SRC_DIR)/tests
DOC_DIR = docs

# ------------------------------
# Source Files
# ------------------------------
TETRIS_SRC = $(TETRIS_DIR)/tetris.c \
             $(TETRIS_DIR)/game_logic.c \
             $(TETRIS_DIR)/pieces.c \
             $(TETRIS_DIR)/utils.c

GUI_SRC = $(GUI_DIR)/main.c \
          $(GUI_DIR)/render.c \
          $(GUI_DIR)/input.c 

# ------------------------------
# Object Files
# ------------------------------
TETRIS_OBJ = $(TETRIS_SRC:%.c=%.o)
GUI_OBJ = $(GUI_SRC:%.c=%.o)

# ------------------------------
# Test Files
# ------------------------------
TEST_SRC = $(TEST_DIR)/test_tetris.c
TEST_OBJ = $(TEST_SRC:.c=.o)

# ------------------------------
# Executables
# ------------------------------
TETRIS_EXEC = tetris
TEST_EXEC = $(TEST_DIR)/test_tetris

# ------------------------------
# Coverage Report
# ------------------------------
COVERAGE_DIR = coverage_report

# ------------------------------
# Documentation
# ------------------------------
DOXYFILE = Doxyfile

# ------------------------------
# Targets
# ------------------------------

all: $(TETRIS_EXEC)

$(TETRIS_EXEC): $(TETRIS_OBJ) $(GUI_OBJ)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

$(TETRIS_DIR)/%.o: $(TETRIS_DIR)/%.c
	$(CC) $(CFLAGS) -c $< -o $@

$(GUI_DIR)/%.o: $(GUI_DIR)/%.c
	$(CC) $(CFLAGS) -c $< -o $@

$(TEST_DIR)/%.o: $(TEST_DIR)/%.c
	$(CC) $(CFLAGS) -c $< -o $@

tests: $(TETRIS_OBJ)
	$(CC) $(CFLAGS) -o $(TEST_EXEC) $(TETRIS_OBJ) $(TEST_SRC) $(TESTFLAGS) $(LDFLAGS)



test: tests
	./$(TEST_EXEC)


gcov_report: test
	mkdir -p $(COVERAGE_DIR)
	lcov --capture --directory $(TETRIS_DIR) --output-file coverage.info
	lcov --remove coverage.info '/usr/*' --output-file coverage_filtered.info
	genhtml coverage_filtered.info --output-directory $(COVERAGE_DIR)
	@echo "Coverage report generated at $(COVERAGE_DIR)/index.html"
	open $(COVERAGE_DIR)/index.html


clean:
	rm -f $(TETRIS_DIR)/*.o $(GUI_DIR)/*.o $(TEST_DIR)/*.o $(TETRIS_EXEC) $(TEST_EXEC) $(TETRIS_DIR)/*.gcno $(TETRIS_DIR)/*.gcda \
	$(GUI_DIR)/*.gcno $(GUI_DIR)/*.gcda \
	$(TEST_DIR)/*.gcda $(TEST_DIR)/*.gcno coverage.info coverage_filtered.info
	rm -rf $(COVERAGE_DIR) report
	rm -rf docs

install: $(TETRIS_EXEC)
	@echo "Installing $(TETRIS_EXEC) to /usr/local/bin..."
	sudo cp $(TETRIS_EXEC) /usr/local/bin/
	@echo "Installation complete."

uninstall:
	@echo "Uninstalling $(TETRIS_EXEC) from /usr/local/bin..."
	sudo rm -f /usr/local/bin/$(TETRIS_EXEC)
	@echo "Uninstallation complete."

dvi: $(DOXYFILE)
	doxygen $(DOXYFILE)
	@echo "Documentation generated in $(DOC_DIR)/html/"
	open $(DOC_DIR)/html/index.html

dist: clean
	@echo "Building distribution package..."
	tar -czvf BrickGame_Tetris_v2.0.tar.gz $(SRC_DIR) $(TEST_DIR) Makefile $(DOXYFILE)
	@echo "Distribution package BrickGame_Tetris_v2.0.tar.gz created."

# ------------------------------
# Phony Targets
# ------------------------------
.PHONY: all clean install uninstall test tests gcov_report dvi dist
