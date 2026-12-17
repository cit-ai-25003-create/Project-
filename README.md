
#include <iostream>
#include <string>
#include <cstdlib>
#include <ctime>
using namespace std;
class Game {
private: string player;
protected: int score;
public:
    Game(string n): player(n), score(0) {}
    virtual ~Game(){ cout << "Game ended.\n"; }
    void showPlayer(){ cout << "Player: " << player << '\n'; }
    void setScore(int s){ score=s; }
    void setScore(int s,string msg){ score=s; cout<<msg<<'\n'; }
    virtual void play()=0;
};
class GuessGame : public Game {
private: int secret;
public:
    GuessGame(string n):Game(n),secret(rand()%5+1){}
    void play() override {
        int guess; showPlayer();
        cout<<"Guess a number (1-5): ";
        cin>>guess;
        if(guess==secret) { setScore(10); setScore(10,"Correct! You win."); }
        else { setScore(0); setScore(0,"Wrong! Try again next time."); }
        cout<<"Score: "<<score<<'\n';
    }
};
int main(){srand(time(0)); string name; cout<<"Enter name: "; getline(cin,name); GuessGame game(name); Game* p=&game; p->play(); return 0;}

