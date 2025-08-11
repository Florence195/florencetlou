#include <iostream>
#include <map>
#include <string>
using namespace std;

map<char, string> morseCode = {
    {'A', ".-"},    {'B', "-..."},  {'C', "-.-."}, {'D', "-.."},   {'E', "."},
    {'F', "..-."},  {'G', "--."},   {'H', "...."}, {'I', ".."},    {'J', ".---"},
    {'K', "-.-"},   {'L', ".-.."},  {'M', "--"},   {'N', "-."},    {'O', "---"},
    {'P', ".--."},  {'Q', "--.-"},  {'R', ".-."},  {'S', "..."},   {'T', "-"},
    {'U', "..-"},   {'V', "...-"},  {'W', ".--"},  {'X', "-..-"},  {'Y', "-.--"},
    {'Z', "--.."},  {'1', ".----"}, {'2', "..---"},{'3', "...--"}, {'4', "....-"},
    {'5', "....."}, {'6', "-...."}, {'7', "--..."},{'8', "---.."}, {'9', "----."},
    {'0', "-----"}, {' ', "/"}
};

string toMorse(string text) {
    string morse = "";
    for (char c : text) {
        c = toupper(c);
        if (morseCode.count(c))
            morse += morseCode[c] + " ";
    }
    return morse;
}

int main() {
    string input;
    cout << "Enter English text: ";
    getline(cin, input);
    cout << "Morse Code: " << toMorse(input) << endl;
    return 0;
}

