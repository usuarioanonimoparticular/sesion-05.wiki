#include "clase01.h"
#include "clase02.h"
#include "clase01.cpp"

#include <iostream>

using namespace std;

int main (){
    system('cls');
    int a = 8;
    float b = 9.3;
    CLASE01 objetoCLASE01(a,b);

    CLASE02 objetoCLASE01(5,6,CLASE01);
    cout<< objetoCLASE01 <<endl;
    cout << objetoCLASE02 <<endl;

    system('pause');
return 0;
}