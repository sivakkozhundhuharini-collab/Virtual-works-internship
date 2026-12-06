
#include <iostream>
using namespace std;

char board[3][3] = {
    {'1', '2', '3'},
    {'4', '5', '6'},
    {'7', '8', '9'}
};

// Display game board
void displayBoard() {
    cout << "\n";
    cout << "     |     |     \n";
    for (int i = 0; i < 3; i++) {
        cout << "  " << board[i][0] << "  |  "
             << board[i][1] << "  |  "
             << board[i][2] << endl;

        if (i < 2)
            cout << "_____|_____|_____\n";
    }
    cout << "     |     |     \n";
}

// Check winning condition
bool checkWinner(char player) {

    for (int i = 0; i < 3; i++) {
        if (board[i][0] == player &&
            board[i][1] == player &&
            board[i][2] == player)
            return true;

        if (board[0][i] == player &&
            board[1][i] == player &&
            board[2][i] == player)
            return true;
    }

    if (board[0][0] == player &&
        board[1][1] == player &&
        board[2][2] == player)
        return true;

    if (board[0][2] == player &&
        board[1][1] == player &&
        board[2][0] == player)
        return true;

    return false;
}

// Check whether board is full
bool isDraw() {
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (board[i][j] != 'X' &&
                board[i][j] != 'O')
                return false;
        }
    }
    return true;
}

// Main game
int main() {

    int position, row, col;
    char player = 'X';

    cout << "================================\n";
    cout << "       TIC-TAC-TOE GAME\n";
    cout << "================================\n";

    cout << "\nPlayer 1: X";
    cout << "\nPlayer 2: O\n";

    while (true) {

        displayBoard();

        cout << "\nPlayer " << player;
        cout << ", enter position (1-9): ";

        if (!(cin >> position)) {
            cout << "Invalid input! Enter a number.\n";
            cin.clear();
            cin.ignore(10000, '\n');
            continue;
        }

        if (position < 1 || position > 9) {
            cout << "Invalid position! Try again.\n";
            continue;
        }

        row = (position - 1) / 3;
        col = (position - 1) % 3;

        if (board[row][col] == 'X' ||
            board[row][col] == 'O') {
            cout << "Position already occupied!\n";
            continue;
        }

        board[row][col] = player;

        if (checkWinner(player)) {
            displayBoard();
            cout << "\nPlayer " << player
                 << " wins the game!\n";
            break;
        }

        if (isDraw()) {
            displayBoard();
            cout << "\nGame Draw!\n";
            break;
        }

        player = (player == 'X') ? 'O' : 'X';
    }

    cout << "\nThank you for playing!\n";

    return 0;
}
