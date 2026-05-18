#include <iostream>
#include <fstream>
using namespace std;

int main() {

    string line;
    ifstream MyReadFile("filename.txt");

    if (!MyReadFile) {
        cout << "File not found!" << endl;
        return 1;
    }

    while (getline(MyReadFile, line)) {

        string token = "";

        for (int i = 0; i < line.length(); i++) {

            if (line[i] == ' ' || line[i] == ';' || line[i] == '=' ||
                line[i] == '(' || line[i] == ')' ||
                line[i] == '{' || line[i] == '}' ||
                line[i] == '<' || line[i] == '>' ||
                line[i] == '"') {

                if (token != "") {

                    if (token == "int" || token == "return")
                        cout << token << " > Keyword" << endl;
                    else if (token[0] >= '0' && token[0] <= '9')
                        cout << token << " > Number" << endl;
                    else
                        cout << token << " > String" << endl;

                    token = "";
                }

                if (line[i] != ' ') {
                    if (line[i] == ';' || line[i] == '(' || line[i] == ')' ||
                        line[i] == '{' || line[i] == '}')
                        cout << line[i] << " > Punctuation" << endl;
                    else if (line[i] == '=' || line[i] == '<' || line[i] == '>')
                        cout << line[i] << " > Operator" << endl;
                    else if (line[i] == '"')
                        cout << line[i] << " > Quote" << endl;
                }
            }
            else {
                token = token + line[i];
            }
        }

        if (token != "") {
            if (token == "int" || token == "return")
                cout << token << " > Keyword" << endl;
            else if (token[0] >= '0' && token[0] <= '9')
                cout << token << " > Number" << endl;
            else
                cout << token << " > Identifier" << endl;
        }

        cout << " " << endl;
    }

    MyReadFile.close();
    return 0;
}
