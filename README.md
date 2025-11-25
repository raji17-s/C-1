# C-1
Program to add 2programs
#include <stdio.h>
#include <stdlib.h>

#define WIDTH 20
#define HEIGHT 20

int x, y, fx, fy, score;
int gameOver = 0;

void draw() {
    system("clear");  // Use "cls" if on Windows

    for (int i = 0; i < WIDTH + 2; i++) printf("#");
    printf("\n");

    for (int i = 0; i < HEIGHT; i++) {
        for (int j = 0; j < WIDTH; j++) {
            if (j == 0) printf("#");

            if (i == y && j == x)
                printf("O");   // Snake head
            else if (i == fy && j == fx)
                printf("F");   // Food
            else
                printf(" ");

            if (j == WIDTH - 1) printf("#");
        }
        printf("\n");
    }

    for (int i = 0; i < WIDTH + 2; i++) printf("#");
    printf("\n");

    printf("Score: %d\n", score);
    printf("Use ARROW KEYS to move\n");
}

void input() {
    char ch = getchar();

    if (ch == 27) {     // Escape sequence
        getchar();      // skip [
        ch = getchar(); // actual arrow key

        if (ch == 'A') y--;     // Up
        if (ch == 'B') y++;     // Down
        if (ch == 'C') x++;     // Right
        if (ch == 'D') x--;     // Left
    }
}

void logic() {
    if (x < 0 || x >= WIDTH || y < 0 || y >= HEIGHT)
        gameOver = 1;

    if (x == fx && y == fy) {
        score += 10;
        fx = rand() % WIDTH;
        fy = rand() % HEIGHT;
    }
}

int main() {
    x = WIDTH / 2;
    y = HEIGHT / 2;
    fx = rand() % WIDTH;
    fy = rand() % HEIGHT;

    while (!gameOver) {
        draw();
        input();
        logic();
    }

    printf("\nGame Over! Final Score = %d\n", score);
    return 0;
}
